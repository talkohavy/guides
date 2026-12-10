# Design a Ticket Booking System

> **Archetype: contention & correctness.** The core skills: preventing double booking, temporary holds, surviving a traffic spike, and making payments idempotent.

Prompt: _"Design Ticketmaster. Users pick seats for a concert and pay for them."_

---

## 1. Requirements

### Functional

1. Browse events and view a seat map with availability
2. Select seats and **hold** them for 10 minutes while paying
3. Pay, and get a confirmed booking
4. If payment doesn't complete in time, the seats are released

**Out of scope**: search and recommendations, ticket resale, dynamic pricing.

### Non-functional

- **No double booking. Ever.** Two people must never get the same seat.
- **Survive massive spikes**: a popular concert goes on sale at 10:00, and a million people show up for 50,000 seats.
- **Browsing** should be fast and highly available, and can be slightly stale.
- **Payments are never duplicated**, even when the client retries.

🗣️ "This system has **two very different halves**. Browsing is read-heavy, and can be **eventually consistent** and cached. Booking must be **strongly consistent**: I'd rather show an error than sell the same seat twice. So I'll make **different consistency choices for different paths**."

---

## 2. Estimates

```text
normal day:    modest traffic, a few hundred requests per second

on-sale spike: 1M users arrive at 10:00 for 50,000 seats
               if each refreshes the seat map every 2 seconds → 500,000 reads per second
               successful bookings are capped by inventory  → at most 50,000 writes in total
```

🗣️ "The interesting number isn't the average, it's the **spike**. The write volume is tiny and bounded by the number of seats. The danger is **500,000 reads per second** hammering the same event, and thousands of people **competing for the same rows**. So the design is about **contention** and **load shedding**, not raw throughput."

---

## 3. API

```text
GET  /v1/events/{eventId}                         → event details
GET  /v1/events/{eventId}/seats                   → seat map with status (cached, may be slightly stale)

POST /v1/reservations                             → hold seats
     headers: Idempotency-Key: 5f2c...
     body:    { eventId, seatIds: ["A-12", "A-13"] }
     → 201 { reservationId, expiresAt }
     → 409 if any seat is no longer available

POST /v1/reservations/{id}/checkout               → create a payment session
POST /v1/webhooks/payments                        → payment provider calls us
GET  /v1/reservations/{id}                        → status: HELD / CONFIRMED / EXPIRED
```

🗣️ "Creating a reservation takes an **Idempotency-Key**. If the user's connection drops and the app retries, they get back the **same** reservation instead of holding more seats."

---

## 4. Data model

Relational, in **PostgreSQL**. We need transactions and constraints, and the write volume is small.

```text
events        (event_id PK, venue_id, name, starts_at, on_sale_at)

seats         (event_id, seat_id, section, row, number, price,
               status        -- AVAILABLE / HELD / BOOKED
               reservation_id NULL,
               held_until     NULL,
               version        INT,
               PK (event_id, seat_id))

reservations  (reservation_id PK, user_id, event_id, status, expires_at,
               idempotency_key UNIQUE, created_at)

payments      (payment_id PK, reservation_id, provider_payment_id UNIQUE,
               amount, status, created_at)
```

🗣️ "I'd pick Postgres because correctness here depends on **ACID transactions** and **constraints**. The unique constraints on `idempotency_key` and `provider_payment_id` are a last line of defense against duplicates, no matter what bugs the application code has."

---

## 5. High-level design

```text
                     ┌───────────────┐
users ──► CDN ──►    │ Waiting Room  │  (only during on-sale spikes)
                     └───────┬───────┘
                             │ admitted users (signed token)
                             ▼
                     ┌───────────────┐       ┌─────────────────────┐
                     │ API Gateway   │ ────► │ Event / Seat-map    │ ◄──► Redis (seat map cache, 1-2s TTL)
                     │ (rate limit)  │       │ Service (reads)     │
                     └───────┬───────┘       └─────────────────────┘
                             │
                             ▼
                     ┌───────────────┐       ┌──────────────┐
                     │ Booking       │ ────► │  PostgreSQL  │  (source of truth)
                     │ Service       │       └──────────────┘
                     └───────┬───────┘
                             │ checkout
                             ▼
                     ┌───────────────┐   webhook   ┌─────────────────────┐
                     │ Payment       │ ◄────────── │ Payment provider    │
                     │ Service       │ ──────────► │ (Stripe)            │
                     └───────┬───────┘             └─────────────────────┘
                             │ BookingConfirmed (outbox)
                             ▼
                        queue ──► email / ticket PDF workers
```

Tracing a booking:

> "Bob picks seats A-12 and A-13. The Booking Service runs **one atomic conditional update** that flips both seats from AVAILABLE to HELD, only if they're still available. If both rows changed, Bob has a 10-minute hold and gets a reservation ID. If not, he gets a 409 and picks other seats. Then he checks out: we create a payment session with the provider, and redirect him to pay. When the provider's webhook says the payment succeeded, we mark the seats BOOKED and the reservation CONFIRMED in one transaction, and emit a `BookingConfirmed` event that sends him his tickets."

---

## 6. Deep dives

### - A. Preventing double booking (the main event)

**The problem**: Alice and Bob both see seat A-12 as free, and both click "reserve" in the same millisecond. A naive "read status, then write" lets both succeed. That's a **race condition**.

**Option 1: pessimistic locking**

```sql
BEGIN;
SELECT * FROM seats WHERE event_id = $1 AND seat_id IN ('A-12', 'A-13') FOR UPDATE;
-- check they're available, then update
COMMIT;
```

- ✅ Correct
- ❌ Under a spike, everyone queues behind row locks. Long transactions make it worse.

**Option 2: atomic conditional update (optimistic, the winner)**

```sql
UPDATE seats
SET status = 'HELD', reservation_id = $res, held_until = now() + interval '10 minutes',
    version = version + 1
WHERE event_id = $event
  AND seat_id IN ('A-12', 'A-13')
  AND (status = 'AVAILABLE' OR (status = 'HELD' AND held_until < now()));
```

Then check: **did exactly 2 rows change?** If yes, the hold is ours. If not, roll back the transaction and return 409.

- ✅ Correct: the database applies the condition and the write **atomically**, so only one transaction can win each seat
- ✅ No locks held while the user thinks, no long transactions
- ✅ Expired holds are reclaimed **in the same statement**

**Option 3: distributed lock in Redis** (`SET seat:A-12 bob NX PX 600000`)

- ✅ Takes load off the database
- ❌ Redis isn't the source of truth. Redis failover can lose a lock. Now two systems must agree.

🗣️ "I'd use an **atomic conditional update**: the `WHERE` clause re-checks availability, and I verify the number of affected rows. It's **optimistic concurrency control**: no locks are held while users browse, and the database guarantees only one writer wins each seat. Redis could be added in front to reject obvious losers early, but **the database stays the source of truth**."

**Releasing expired holds**:

- **Lazily**: the conditional update above already treats an expired hold as available.
- **Actively**: a background job every minute flips expired HELD seats back to AVAILABLE, so the seat map looks right.

🗣️ "Holds expire by **TTL semantics** in the data itself. The `held_until` condition makes expiry **lazy and correct**, and a sweeper job just keeps the seat map tidy."

### - B. Surviving the on-sale spike

**The problem**: 1 million people at 10:00:00. Even with perfect locking, the servers and the database will melt.

**1. Virtual waiting room**

```text
10:00  1M users arrive ──► waiting room (static page on a CDN, almost free to serve)
                              │ each user gets a random position + a signed token
                              ▼
       admitted in batches of ~2,000 per minute ──► booking flow
```

- The waiting room is a static page + a tiny queue service. It can absorb millions.
- Users are admitted at the rate the **booking flow can handle**. The rest wait with a progress bar, instead of getting errors.
- Admission is a **signed token** with an expiry, checked at the API gateway. No token → no access to the booking API.

**2. Cache the seat map aggressively**

The seat map is read 500,000 times per second, and changes constantly. Serve it from Redis with a **1-2 second TTL**. A seat might show as free when it was just taken. That's fine: the **booking write is the truth**, and the user gets a quick 409 and picks another seat.

**3. Rate limit per user**, so bots and scripts can't flood the booking endpoint. See [How to design a rate limiter?](../../how-to-design-a-rate-limiter.md).

🗣️ "For the spike I'd use a **virtual waiting room** to **shed load** before it reaches us, and admit users at the rate the booking flow can sustain. The seat map is **cached with a short TTL**: it can be stale for a second, because **the conditional write is the source of truth**. Reads are cheap and eventually consistent, writes are strongly consistent."

### - C. Payments & idempotency

**The problem**: payments involve an external system we don't control. Requests time out, webhooks arrive twice, users double-click.

1. **Idempotent reservation**: the client's `Idempotency-Key` is stored with the reservation (unique constraint). A retry returns the existing reservation.
2. **Idempotent checkout**: we pass our `reservationId` as the idempotency key to the payment provider. Calling it twice never charges twice.
3. **Idempotent webhook handler**: providers deliver webhooks **at least once**. We store `provider_payment_id` with a unique constraint. A second webhook for the same payment is a no-op.
4. **Confirm in one transaction**: mark the payment succeeded, the seats BOOKED, and the reservation CONFIRMED, **atomically**.
5. **Transactional outbox**: write the `BookingConfirmed` event into an `outbox` table in the **same transaction**. A relay publishes it to the queue. The email is never sent for a booking that didn't commit, and never lost for one that did.

**The nasty edge case**: the payment succeeds at minute 10:30, but the hold expired at minute 10:00, and someone else already took the seat.

🗣️ "That's a **compensating action**: we automatically **refund** the payment and notify the user. To make it rare, I'd extend the hold when the user starts the checkout, and make the hold slightly longer than the payment session's own timeout."

See [Transactional Outbox](../../../tech/devops/kafka/transactional-outbox.md).

---

## 7. Wrap up: bottlenecks & failures

| What fails                   | What happens                                                                                                                                                                |
| ---------------------------- | --------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| **Payment provider is down** | **Circuit breaker** opens, checkout fails fast with a clear message. Holds stay valid, users retry. We don't hammer a struggling provider.                                  |
| **Webhook never arrives**    | A reconciliation job polls the provider for reservations stuck in "payment pending".                                                                                        |
| **Postgres primary dies**    | Automatic failover to a synchronous standby (no committed booking is lost). A few seconds of booking errors, browsing continues from cache.                                 |
| **Seat map cache is down**   | Reads fall back to replicas, behind the waiting room's admission rate, so the database is protected.                                                                        |
| **Hot event, hot rows**      | All contention is on one event's rows. If one database ever isn't enough, **shard by event ID**: each event lives entirely on one shard, so a booking never crosses shards. |

---

## 8. Variations the interviewer may throw

- **"A flash sale with 1,000 units of one product?"** → Same archetype, but the inventory is a single counter: `UPDATE products SET stock = stock - 1 WHERE id = $1 AND stock > 0`. Same conditional-write trick. For extreme spikes, pre-load the stock into Redis and decrement atomically there, then persist orders asynchronously.
- **"Hotel booking?"** → The "seat" is a (room type, night) pair, with a count of available rooms. A booking of 3 nights must atomically decrement 3 rows.
- **"Why not just use a distributed lock?"** → "Locks with timeouts can expire while the holder is still working, and failover can lose them. For correctness I rely on the database's atomic conditional update. A lock is only an optimization."

---

## Lines to say (keep this)

> "Two halves: **browsing is eventually consistent and cached**, **booking is strongly consistent**."
>
> "No double booking with an **atomic conditional update**, which is **optimistic concurrency control**. I check the **affected row count**. **The database is the source of truth**."
>
> "Holds **expire lazily** through the `held_until` condition, plus a **sweeper job**."
>
> "A **virtual waiting room** **sheds load** at the edge and admits users at a sustainable rate."
>
> "Everything that can be retried is **idempotent**: an **idempotency key** on reservations, the reservation ID as the provider's key, and **deduplicated webhooks** by a unique constraint."
>
> "Confirmation and its event are committed together with a **transactional outbox**."
>
> "If payment succeeds after the hold expired, a **compensating action** refunds it."

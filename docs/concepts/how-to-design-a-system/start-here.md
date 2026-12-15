# How to design a system?

> **The interviewer isn't grading your boxes. They're grading how you drive: clarify, quantify, sketch, go deep, and name the trade-offs.**

---

## 1. The real problem

Most senior developers who "fail" a system design interview know the parts. They have used Redis, they have put things behind a load balancer, they have seen a queue.

What goes wrong is different:

- ❌ They start drawing boxes before agreeing on what they're building
- ❌ They go silent while thinking, and the interviewer can't follow
- ❌ They say "I'd use Kafka here" without saying **why**
- ❌ They jump around: database, then cache, then back to the API, then the database again
- ❌ They describe things in their own words, instead of the **shared vocabulary** the interviewer is listening for

So the gap isn't knowledge. **It's a script, a vocabulary, and reps**.

---

## 2. The plan: 3 layers

Memorizing 20 different answers doesn't work. 20 answers are too many to remember, and the interviewer will twist the question anyway.

What works is 3 layers, each one fixing a different problem:

| Layer                                                  | Fixes                                              |
| ------------------------------------------------------ | -------------------------------------------------- |
| [The Framework](./the-framework.md)                    | "I don't know where to start / I jump around"      |
| [The Vocabulary](./the-vocabulary.md)                  | "I know it, but I don't know what it's called"     |
| [Back-of-the-Envelope Math](./back-of-the-envelope.md) | "I can't justify my choices with numbers"          |
| 5 worked examples                                      | "I've never said it out loud from start to finish" |

**The framework is the same in every interview**. You run the same 7 steps whether the question is "design Twitter" or "design a parking lot app". Once the steps are automatic, your brain is free to think about the actual problem.

**The vocabulary is a phrase bank**. Every term comes with a sentence you can say out loud.

**The examples are the framework, applied 5 times**. Every example has the exact same sections, in the exact same order. That's on purpose: by the fifth one, the order is muscle memory.

---

## 3. Why these 5 examples?

Almost every system design question is a remix of a few **archetypes**. Each archetype has one core challenge. Learn the archetype, and you can answer all of its remixes.

| Archetype                         | Worked example                                 | The core challenge                                            | Same archetype as...                                          |
| --------------------------------- | ---------------------------------------------- | ------------------------------------------------------------- | ------------------------------------------------------------- |
| **Read-heavy lookup**             | [URL Shortener](./examples/url-shortener.md)   | Caching, unique ID generation, reads far outnumber writes     | Pastebin, config service, link previews                       |
| **Fan-out**                       | [News Feed](./examples/news-feed.md)           | One write must reach millions of readers                      | Twitter, Instagram, notifications, activity feed              |
| **Real-time**                     | [Chat App](./examples/chat-app.md)             | Persistent connections, message ordering, delivery guarantees | WhatsApp, Slack, live comments, multiplayer lobby             |
| **Contention & correctness**      | [Ticket Booking](./examples/ticket-booking.md) | Many users fighting over the same item, no double booking     | Ticketmaster, hotel booking, flash sales, payments, inventory |
| **Heavy media & async pipelines** | [Video Platform](./examples/video-platform.md) | Huge files, background processing, global delivery            | YouTube, Netflix, Dropbox, image upload                       |

Together they touch nearly every building block an interviewer expects: load balancers, caches, CDNs, SQL vs NoSQL, replication, sharding, queues, WebSockets, locking, idempotency, object storage, and background workers.

### A bonus example: adding a feature to an existing system

The five examples above start from a blank whiteboard. Real work (and some senior interviews) start from **"here's our system, add X"**. [Remote File Browser](./examples/remote-file-browser.md) is that scenario: a new feature inside an existing multi-tenant device-management SaaS. It adds a **Step 0: discovery** before the usual seven steps, and covers the **command & control** archetype: reaching one specific device among millions over persistent connections, and getting an answer back. Same archetype as MDM tools (Intune, Jamf), IoT fleet commands, and remote support tools.

You already have 3 more classic questions covered in these concept guides:

- [How to design a rate limiter?](../how-to-design-a-rate-limiter.md)
- [How to design a load balancer?](../how-to-design-a-load-balancer.md)
- [How to scale a database?](../how-to-scale-a-database.md)

And when you're ready for more, the next archetypes worth adding are:

- **Proximity search** (Uber, Yelp, "find drivers near me"): geohashes, quadtrees, [R-Trees](../geospatial/r-trees.md)
- **Search & typeahead** (autocomplete): tries, inverted indexes, Elasticsearch
- **Distributed job scheduler** (cron at scale): leases, exactly-once execution
- **Web crawler**: politeness, deduplication with a [Bloom Filter](../bloom-filter.md), a URL frontier

---

## 4. How to practice (the part most people skip)

Reading the examples is not enough. You fix "I can't express myself" only by **expressing yourself, out loud, a lot**.

### Day 1: the script

- Read [The Framework](./the-framework.md) and [The Vocabulary](./the-vocabulary.md).
- Memorize the **opening line** and the **closing line** of the framework word for word. They make the first and last 30 seconds feel confident, and those are the seconds that stick.

### Days 2-6: one example per day

For each example:

1. Read it once, fully.
2. Close the page.
3. Open a blank [Excalidraw](https://excalidraw.com), set a **45-minute timer**, and solve the same problem **out loud**, as if the interviewer is sitting next to you.
4. **Record yourself** (screen + voice). This is the single most effective trick on this page.
5. Listen back. Write down every moment where you went silent, said "thing" instead of the real term, or skipped a step.
6. Re-read the "Lines to say" section at the bottom of the example.

### Week 2: remixes

Pick a question from the "Same archetype as..." column, and solve it without reading anything first. Then do 1-2 mock interviews, with a friend or with an AI playing the interviewer. Ask it to interrupt you, push back, and change requirements mid-way, because real interviewers do exactly that.

---

## 5. What a senior answer sounds like

At the senior level, the interviewer is looking for these signals. Every one of them is something you **say**, not something you draw:

- ✅ **Drives the conversation**: "Here's how I'd like to structure the next 45 minutes..."
- ✅ **Scopes before designing**: "Before I draw anything, let me pin down the requirements."
- ✅ **Lets numbers make decisions**: "That's about 10k reads per second, so a cache in front of the database is a must."
- ✅ **Talks in trade-offs, never in "best"**: "I'm trading some consistency for availability here, and for a feed that's acceptable."
- ✅ **Goes deep in at least one area**: not just "add a cache", but cache-aside, TTLs, invalidation, and what happens on a cache stampede.
- ✅ **Plans for failure**: "What happens when this node dies?"
- ✅ **Starts simple, then evolves**: "This works for 10k users. Here's what breaks at 10M, and how I'd fix it."

---

## Minimal mental model (keep this)

> **System design interviews test communication more than knowledge.**
>
> Run the **same 7-step framework** every time. Use the **shared vocabulary**. Justify with **numbers**. Speak in **trade-offs**.
>
> Learn **5 archetypes**, not 50 answers: read-heavy lookup, fan-out, real-time, contention, and media pipelines.
>
> Practice **out loud, on a timer, recorded**. Listening back is where the improvement happens.

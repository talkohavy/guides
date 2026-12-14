# Hashes

A **Redis Hash** is a map of field-value pairs stored under a single key. Think of it like an object: `user:1000` holds `username`, `email`, `age`—each field has a name and a value. Commands like `HSET`, `HGET`, and `HGETALL` work with this structure. The `TYPE` command returns **`"hash"`** for keys holding a Hash.

**Hashes vs Sets:** A **Hash** stores named fields with values (e.g., `username` → `"Tal Kohavy"`). A **Set** stores an unordered collection of unique strings with no field names—just members (e.g., `"one"`, `"two"`, `"three"`). Use Hashes for objects/records; use Sets for membership lists, tags, or unique items.

<br/>

## - Command 1: HSET

**Syntax**

```bash
HSET key field value [field value ...]
```

**Description**

Sets the specified fields to their respective values in the hash stored at key. This command overwrites the values of specified fields that already exist in the hash. If key doesn't exist, a new key holding a hash is created.

The command can set multiple field-value pairs at once. The return value is the number of fields that were added to the hash (not including updates to existing fields).

Benefit - instead of going roundtrip n times, you can in one trip set many key-value pairs.

Examples:

```bash
> HSET user:1000 username antirez email john@example.com age 30
(integer) 3
> HGET user:1000 username
"antirez"
> HGETALL user:1000
1) "username"
2) "antirez"
3) "email"
4) "john@example.com"
5) "age"
6) "30"
```

<br/>

## - Command 2: HGET

**Syntax**

```bash
HGET key field
```

**Description**

Returns the value associated with field in the hash stored at key. If the field doesn't exist in the hash, or if the key doesn't exist, the command returns `nil`.

Unlike `HSET` which can set multiple fields at once, `HGET` retrieves the value of only one specific field from a hash. If you need to get multiple fields, use `HMGET` for multiple specific fields or `HGETALL` to get all fields and their values.

**Use Cases:**

- Retrieve a specific piece of information from a hash (e.g., just the username from a user profile)
- Check if a particular field exists in a hash
- Access individual properties of complex data structures stored as Redis hashes

Examples:

```bash
> HSET user:1000 username antirez email john@example.com age 30
(integer) 3
> HGET user:1000 username
"antirez"
> HGET user:1000 email
"john@example.com"
> HGET user:1000 nonexistent
(nil)
> HGET nonexistent:key username
(nil)
```

<br/>

## - Command 3: HGETALL

**Syntax**

```bash
HGETALL key
```

**Description**

Returns all fields and values of the hash stored at key. In the returned value, every field name is followed by its value, so the length of the reply is twice the size of the hash.

If the key doesn't exist, the command returns an empty list. This command is useful when you need to retrieve all the data from a hash at once, but be careful with large hashes as it can be memory intensive.

**Use Cases:**

- Retrieve complete user profiles or configuration objects
- Debug or inspect the entire contents of a hash
- Export all data from a hash structure
- Check what fields exist in a hash

**Performance Note:**
For large hashes, consider using `HSCAN` instead of `HGETALL` to avoid blocking the Redis server.

Examples:

```bash
> HSET user:1000 username antirez email john@example.com age 30 country USA
(integer) 4
> HGETALL user:1000
1) "username"
2) "antirez"
3) "email"
4) "john@example.com"
5) "age"
6) "30"
7) "country"
8) "USA"
> HGETALL nonexistent:key
(empty array)
```

<br/>

## - Command 4: HSCAN

**Syntax**

```bash
HSCAN key cursor [MATCH pattern] [COUNT count]
```

**Description**

Incrementally iterates over the fields and values of a hash stored at key. This command is the hash-specific version of the `SCAN` command and is designed to handle large hashes without blocking the Redis server.

The `HSCAN` command returns:

1. A new cursor value (to be used in the next call)
2. An array of field-value pairs from the hash

Like `SCAN`, the iteration starts with cursor 0 and ends when the returned cursor is 0.

**Options:**

- `MATCH pattern` - Only return fields that match the given pattern (supports glob-style patterns)
- `COUNT count` - Hint about how many elements to return per call (default is usually around 10)

**Use Cases:**

- Safely iterate through large hashes in production
- Search for specific fields in a hash using pattern matching
- Process hash data in chunks to avoid memory issues
- Inspect hash contents without risking server blocking

**When to use HSCAN vs HGETALL:**

- Use `HSCAN` for large hashes (>1000 fields) or in production environments
- Use `HGETALL` for small hashes or development/debugging

Examples:

```bash
> HSET user:1000 username antirez email john@example.com age 30 country USA city SF phone 555-1234
(integer) 6
> HSCAN user:1000 0
1) "0"
2) 1) "username"
   2) "antirez"
   3) "email"
   4) "john@example.com"
   5) "age"
   6) "30"
   7) "country"
   8) "USA"
   9) "city"
  10) "SF"
  11) "phone"
  12) "555-1234"
> HSCAN user:1000 0 MATCH *e*
1) "0"
2) 1) "username"
   2) "antirez"
   3) "email"
   4) "john@example.com"
   5) "phone"
   6) "555-1234"
> HSCAN user:1000 0 COUNT 2
1) "0"
2) 1) "username"
   2) "antirez"
   3) "email"
   4) "john@example.com"
```

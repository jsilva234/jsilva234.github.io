---
title: Redis
topic: System design
subtopic: Services
order: 1
---

### Open the CLI

```
redis-cli                          # connects to localhost:6379
redis-cli -h host -p 6379          # another host and port
redis-cli -a password              # with a password
redis-cli -n 1                     # picks database 1 (default 0)
redis-cli GET name                 # runs one command and exits
```

### Key-value

```
SET name ana            # OK
SET name ana EX 60      # expires in 60 seconds
SET name ana NX         # only sets if the key doesn't exist
GET name                # "ana", or (nil) if the key doesn't exist
INCR visits             # +1, creates the key at 0 first if missing
```

### Lists

Ordered, duplicates allowed.

```
RPUSH jobs a b c     # appends to the right, returns the new length
LPUSH jobs z         # adds to the left
LRANGE jobs 0 -1     # "z" "a" "b" "c", -1 = last element
LPOP jobs            # removes and returns the left element
RPOP jobs            # removes and returns the right element
LLEN jobs            # length
```

### Hashes

Field-value pairs under one key, like a small object.

```
HSET user:1 name ana age 30   # sets fields, returns how many were new
HGET user:1 name              # "ana"
HGETALL user:1                # every field and value
HDEL user:1 age               # removes a field
HEXISTS user:1 name           # 1 or 0
HINCRBY user:1 age 1          # +1 on a numeric field
```

### Sets

Unordered, no duplicates.

```
SADD tags a b b      # 2, the second b is ignored
SMEMBERS tags        # every member
SISMEMBER tags a     # 1 or 0
SREM tags a          # removes a member
SCARD tags           # size
SINTER tags other    # members in both sets
```

### PING

```
PING          # PONG, checks the connection
```

### DEL

```
DEL name      # 1 if deleted, 0 if it didn't exist
```

### EXISTS

```
EXISTS name   # 1 or 0
```

### EXPIRE

```
EXPIRE name 60    # deleted after 60 seconds
```

### TTL

```
TTL name      # seconds left, -1 = no expiry, -2 = key doesn't exist
```

### KEYS

```
KEYS user:*   # every matching key, blocks the server on big datasets
```

### SCAN

```
SCAN 0 MATCH user:*   # a batch plus a cursor, repeat with the cursor until it returns 0
```

### FLUSHALL

```
FLUSHALL      # deletes every key in every database
```

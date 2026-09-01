# redis-from-scratch-cpp
A Redis-like in-memory key-value server built from scratch in C++17 — no external libraries, no frameworks.

The project implements the core systems behind a Redis-style server: non-blocking TCP networking, Linux epoll, a custom binary protocol, intrusive data structures, incremental hash-table resizing, AVL trees, TTL scheduling, and a POSIX thread pool.


> **Note:** This is an educational, Redis-inspired server — not a drop-in replacement. It speaks a custom binary protocol, not RESP.

---

## Features

* Single-threaded, event-driven TCP server using Linux `epoll`
* Non-blocking socket I/O
* Custom length-prefixed binary protocol
* Typed response serialization
* Custom intrusive hash table with incremental resizing
* Self-balancing AVL tree with rank-aware sorted sets
* Min-heap based TTL scheduler
* Intrusive idle-connection tracking
* POSIX thread pool (4 workers)
* Fully in-memory storage
* Linux / WSL support

---

## Supported Commands

```
# Key-Value
GET    key               → get value (nil if not found)
SET    key value         → set value
DEL    key               → delete key, returns count deleted
KEYS                     → list all keys

# TTL / Expiration
EXPIRE key ms            → set TTL in milliseconds
TTL    key               → remaining TTL (-1 = no expiry, -2 = not found)

# Sorted Sets
ZADD   zset score member → add/update member with score
ZREM   zset member       → remove member, returns count removed
ZSCORE zset member       → get score of member
ZRANK  zset member       → get 0-based rank of member (sorted by score)
ZRANGE zset start end    → get members by rank range (supports negative indices)
```

| Command    | Complexity   |
| ---------- | -----------: |
| `GET/SET/DEL` | O(1) avg. |
| `KEYS`     |        O(n) |
| `EXPIRE`   |   O(log n) |
| `TTL`      |       O(1) |
| `ZADD/ZREM`|   O(log n) |
| `ZSCORE`   |    O(1) avg. |
| `ZRANK`    |     O(log n) |
| `ZRANGE`   | O(log n + k) |

`k` = number of elements returned.

---

## Architecture

```
Client
  │  TCP (port 1234)
  ▼
Event Loop  ←── epoll_wait (single thread, non-blocking)
  │
  ├── New connection → accept → Conn{STATE_REQ}
  │
  └── Ready fd → connection_io()
                    │
                    ├── STATE_REQ → read into rbuf → parse frame
                    │               → do_request() → build response
                    │               → switch STATE_RES
                    │
                    └── STATE_RES → flush wbuf → switch STATE_REQ

do_request()
  ├── GET/SET/DEL/KEYS  →  HMap  (custom hashtable)
  ├── EXPIRE/TTL        →  g_heap (min-heap)
  └── ZADD/ZRANGE/etc   →  ZSet  (AVL tree + HMap)

process_timers()  — called every event loop iteration
  ├── drain expired TTL keys from heap top
  └── close idle connections from linked list head

ThreadPool  — 4 workers, mutex-protected deque
```

### Main Components

| Component        | Implementation        | Purpose                                |
| ---------------- | --------------------- | -------------------------------------- |
| Event loop       | `epoll`               | Monitor many sockets efficiently       |
| Network I/O      | Non-blocking TCP      | Prevent the event loop from blocking   |
| Protocol         | Custom binary framing | Preserve message boundaries            |
| Serialization    | Typed binary values   | Encode responses deterministically     |
| Key-value store  | Custom hash table     | Average O(1) key lookup                |
| Sorted sets      | AVL + hash table      | Fast lookup + ordered/rank operations  |
| TTL              | Min-heap              | Efficient expiration scheduling        |
| Idle timeout     | Intrusive linked list | Track inactive connections             |
| Async work       | POSIX thread pool     | Execute background tasks               |

---

## Key Design Decisions

### Why `epoll` over thread-per-connection?

One thread + `epoll` handles thousands of simultaneous clients with minimal memory. Each OS thread costs 1–8 MB of stack — 10,000 clients with a thread-per-connection model could require up to 80 GB of RAM just for stacks. The event loop instead blocks in `epoll_wait` (never in `read`/`write`) and processes only sockets that are actually ready.

The important property isn't "one thread is faster" — it's that **network waiting is delegated to the kernel** rather than represented by one blocked OS thread per connection.

```
                         ┌──────────────────────┐
                         │       Client         │
                         └──────────┬───────────┘
                                    │ TCP
                                    ▼
                         ┌──────────────────────┐
                         │   epoll Event Loop   │
                         │    Single-threaded   │
                         └──────────┬───────────┘
                                    │
                         ┌──────────┴──────────┐
                         │                     │
                    New connection        Ready socket
                         │                     │
                         ▼                     ▼
                      accept()          connection_io()
```

### Why an intrusive hash table?

A conventional design allocates a separate hash-table node that points to the stored object — two allocations per entry. An intrusive design embeds the node directly inside the object:

```cpp
struct Entry {
    HNode node;
    // key/value data
};

#define container_of(ptr, type, member) \
    ((type *)((char *)(ptr) - offsetof(type, member)))
```

One allocation instead of two, and better cache locality since the node and the data live together.

### Why incremental resizing?

Rehashing a million keys at once causes a latency spike visible to clients:

```
1,000,000 entries → rehash everything → large latency spike
```

Instead, two tables (`ht1`, `ht2`) coexist during a resize. Every operation migrates a bounded number of entries (128) from the old table into the new one, so the cost is spread across thousands of normal operations instead of one blocking pause.

### Why two structures for sorted sets?

No single structure serves every ZSET operation efficiently:

| Operation | Needs | Complexity |
|---|---|---|
| `ZSCORE` — lookup by name | Hashtable | O(1) avg. |
| `ZRANK` — rank by score | AVL tree | O(log n) |
| `ZRANGE` — range by rank | AVL tree | O(log n + k) |

Both structures reference the same `ZNode` allocation — one allocation, two memberships, no duplicated data.

### Why a min-heap for TTL?

The soonest-expiring key is always at heap index 0 — O(1) access. Each `Entry` stores its own heap index, so `EXPIRE` updates a key's position in O(log n) without scanning. The `epoll_wait` timeout is set to `min(idle_timeout, next_heap_expiry)`, so the server sleeps exactly until real work is due:

```
              earliest
                 │
                 ▼
               [100]
              /     \
           [250]    [400]
           /  \      /  \
        [300][350] [500][600]
```

---

## Implementation Highlights

### Length-prefix framing

TCP is a byte stream with no message boundaries. Every message is framed as:

```
┌───────────────┬──────────────────────────┐
│ 4-byte length │       request body       │
└───────────────┴──────────────────────────┘
```

`read_full()` loops until exactly N bytes are received, so it transparently handles partial reads, multiple messages in one read, and messages split across packets.

### Typed serialization

Every response carries a type tag:

```
SER_NIL = 0   → null (key not found)
SER_STR = 2   → [4-byte len][bytes]
SER_INT = 3   → [8-byte int64]
SER_ARR = 4   → [4-byte count][elements...]
```

Clients know exactly how to parse each response without guessing or relying on textual parsing.

### AVL tree rotations

Four cases handled after every insert/delete, each an O(1) pointer reassignment:

```
Left-Left   → single right rotation
Right-Right → single left rotation
Left-Right  → left rotate child, then right rotate node
Right-Left  → right rotate child, then left rotate node
```

Tree height stays O(log n) after arbitrary insertions and deletions. Rank queries use subtree-size information to locate a node's position without a full traversal.

### Thread pool synchronization

```
                 ┌──────────────┐
                 │  Task Queue   │
                 └──────┬───────┘
                        │ mutex + condition
          ┌─────────────┼─────────────┐
          ▼             ▼             ▼
      Worker 1       Worker 2       Worker 3 / 4
```

Workers sleep on a condition variable — zero CPU while idle. The mutex protecting the queue is released **before** executing a task, so other workers can pick up work concurrently. The condition wait uses a `while` loop (not `if`) to correctly handle spurious wakeups.

---

## Complexity Overview

| Component  | Operation      |        Complexity |
| ---------- | -------------- | ----------------: |
| Hash table | Lookup / Insert / Delete | O(1) average |
| Hash table | Resize step    | O(1) bounded work |
| AVL tree   | Search / Insert / Delete | O(log n) |
| AVL tree   | Rank           |          O(log n) |
| AVL tree   | Range          |      O(log n + k) |
| Min-heap   | Get minimum    |              O(1) |
| Min-heap   | Insert / Remove min |     O(log n) |
| Idle list  | Insert/remove  |              O(1) |

---

## Project Structure

```
redis-from-scratch-cpp/
├── src/
│   ├── server.cpp      — complete server (event loop, protocol, timers)
│   └── client.cpp      — test client
├── include/
│   ├── avl.h            — AVL tree (rotations, rank queries)
│   ├── hashtable.h       — intrusive hashtable (incremental resize)
│   ├── zset.h             — sorted set (AVL + hashtable)
│   └── threads.h           — POSIX thread pool
├── Makefile
├── .gitignore
├── LICENSE
└── README.md
```

---

## Build & Run

**Requirements:** Linux or WSL, `g++` (C++17), `make`

```bash
git clone https://github.com/siddiquizaid23/redis-from-scratch-cpp.git
cd redis-from-scratch-cpp

# build
make

# terminal 1 — start server (listens on 127.0.0.1:1234)
./server

# terminal 2 — run test client
./client
```

**Expected client output:**

```
=== KV Store ===
(nil)           ← SET name Alice
(str) Alice     ← GET name
(nil)           ← GET missing key
(int) 1         ← DEL name
(arr) len=2     ← KEYS

=== TTL / Expiry ===
(int) 1         ← EXPIRE set
(int) ~1999     ← TTL remaining ms
waiting 3 seconds...
(nil)           ← GET after expiry
(int) -2        ← TTL — key gone

=== Sorted Set ===
(arr) len=6     ← ZRANGE — sorted by score
(str) Alice
(str) 100
(str) Charlie
(str) 150
(str) Bob
(str) 200
(arr) end
```






## What I Learned

Building this project meant implementing and understanding several systems-level concepts first-hand:

* Linux TCP socket programming and non-blocking I/O
* `epoll` and event-driven architecture
* TCP message framing and binary serialization
* Hash-table collision handling and incremental rehashing
* Intrusive data structures, `container_of`, and pointer arithmetic
* AVL rotations, height maintenance, and rank queries via subtree sizes
* Min-heaps and TTL scheduling
* Intrusive linked lists for idle-connection tracking
* POSIX threads, mutexes, and condition variables (producer–consumer synchronization)

The goal wasn't to reproduce every Redis command — it was to understand the **systems primitives and data structures underneath an in-memory server**.

---

## Learning Resources

* [Build Your Own Redis](https://build-your-own.org/redis/) — primary implementation reference
* [Beej's Guide to Network Programming](https://beej.us/guide/bgnet/) — socket programming reference

---

## License

MIT License. See LICENSE for details.

---

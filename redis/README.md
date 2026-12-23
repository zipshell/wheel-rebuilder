# redis

A small Redis in C++. Milestones 1-4 are the core; after those, stopping is fine.

- [ ] **1. TCP server:** `redis-cli ping` returns `PONG`
- [ ] **2. RESP parser:** handles input fed one byte at a time
- [ ] **3. `GET`, `SET`, `DEL`:** work from `redis-cli`, using `std::unordered_map`
- [ ] **4. Event loop:** `redis-benchmark -t get,set` runs with 50 clients on one thread
- [ ] **5. Own hash table:** replaces `unordered_map`, with both measured
- [ ] **6. Key expiry:** `EXPIRE` and `TTL` work, and unread keys get freed too
- [ ] **7. Append-only file:** data survives `kill -9`

Then at most one of: sorted sets, pub/sub, replication.

Out of scope: clustering, Lua, modules, full command coverage.

## Run

Put source files in `src/`, then:

```sh
make        # build with warnings and sanitizers
make run    # build and start
make bench  # optimized build without sanitizers, for benchmarks
```

`redis-cli` and `redis-benchmark` come with `brew install redis`.

## References

- [RESP protocol spec](https://redis.io/docs/latest/develop/reference/protocol-spec/)
- [Beej's Guide to Network Programming](https://beej.us/guide/bgnet/)

# PairDB Benchmarks

Independently measured results for PairDB on a local 3-node cluster. These are *measured*
numbers from a load test, not the design targets in the README.

## Setup

- **Topology:** 3 storage nodes + 1 coordinator + 1 API gateway, plus PostgreSQL 16 and Redis.
- **Replication factor:** 3 (every key replicated to all 3 nodes).
- **Consistency:** quorum (writes need 2/3 acks, reads need 2/3).
- **Durability:** buffered WAL (`sync_writes=false`) for the headline numbers; fsync-per-write
  results also reported below.
- **Workload:** 100,000 PUTs then 100,000 GETs, unique keys, 100-byte values.
- **Concurrency:** 64 clients (throughput sweet spot); 128 for the peak probe.
- **Machine:** Apple M4 Pro (14-core), 48 GB RAM, macOS 15.7 — all processes on one host
  (loopback networking).
- **Driver:** a dependency-free Go load generator against the gateway HTTP API
  (`POST`/`GET /v1/key-value`), with per-op latency capture, sorted-array percentiles, and
  warmup excluded.

## Results — buffered WAL, quorum, RF=3, 64 clients

| Operation | Throughput | p50 | p95 | p99 | max |
|---|---|---|---|---|---|
| Write (PUT) | **14,491 ops/s** | 4.14 ms | 7.12 ms | 9.60 ms | 78 ms |
| Read (GET)  | **25,764 ops/s** | 2.27 ms | 4.26 ms | 7.42 ms | 23 ms |

**Peak probe (128 clients):** writes 15,824 ops/s (p50 7.5 / p99 23.7 ms); reads 28,020 ops/s
(p50 4.2 / p99 14.9 ms). Throughput flattens while latency grows — near the single-machine
ceiling, so 64 clients is the balanced operating point.

**Correctness:** 0 errors across 200,000 operations; all 100,000 keys read back correctly.

## Durable mode — fsync per write (`sync_writes=true`, repo default)

Same cluster: writes **~82 ops/s** (p50 194 ms @ 16 clients, 388 ms @ 32 clients); reads
~20,000–23,000 ops/s. Write throughput stays flat as concurrency rises because the commit log
serializes every write behind a single `File.Sync()` under a global mutex (amplified by macOS
`F_FULLFSYNC` on one disk). Group/batch commit would be the fix.

## Caveats

- **Single machine, loopback networking** — inflates throughput and deflates latency versus a
  real multi-host cluster. The distributed topology is genuine (3 separate node processes,
  real gRPC, quorum, consistent hashing) but co-located.
- Each write is read-modify-write across all replicas, so a PUT ≈ RF reads + RF writes
  end-to-end.
- No SSTable flush occurred (100k × 100B fit within the 64 MB memtable), so these numbers
  reflect the commit-log + memtable + cache path, not heavy compaction.
- The gateway's app-level rate limiter (default 1,000 rps) was disabled for the test; it is
  request protection, not a storage-engine limit.

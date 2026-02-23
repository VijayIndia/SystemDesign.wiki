

# Best Practices :

i) Needed to do Capacity calculation for QPS, peak QPS, storage, cache, number of server <br>


Time Conversions | Rounded Value
-- | --
Seconds in a day | ~100,000 (actually 86,400)
Seconds in a month | ~2.5 million
Seconds in a year | ~30 million


Data Sizes | Size
-- | --
UUID | 16 bytes
Typical JSON object | 1-5 KB
Average image (compressed) | 200 KB - 1 MB
Average video (1 min, compressed) | 50-100 MB


Latency | Time
-- | --
Memory access (RAM) | 100 ns
SSD random read | 100 μs (0.1 ms)
Network within datacenter | 0.5 ms
Network cross-continent | 100-150 ms
Database query (indexed) | 1-10 ms
Database query (full scan) | 100+ ms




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

### Text Only Capacity calculation : 

1 Ascii character = 1 Byte 

Ascii Characters count| Memory 
--|--
1 Thousand |1 KB
1 Million |1 MB
1 Billion |1 GB
1 Trillion |1 TB
1 Quadrillion |1 PB

Availability % | Downtime per day | Downtime per week | Downtime per month | Downtime per year
-- | -- | -- | -- | --
99% | 14.40 minutes | 1.68 hours | 7.31 hours | 3.65 days
99.99% | 8.64 seconds | 1.01 minutes | 4.38 minutes | 52.60 minutes
99.999% | 864.00 milliseconds | 6.05 seconds | 26.30 seconds | 5.26 minutes
99.9999% | 86.40 milliseconds | 604.80 | 2.63 seconds | 31.56 seconds


QPS | Count 
-- | --
QPS handled by MySQL | 1000
QPS handled by key-value store | 10,000
QPS handled by cache server | 100,000–1 M



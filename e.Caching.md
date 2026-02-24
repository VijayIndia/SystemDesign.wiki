# When is Caching required:
 When data is read frequently but not modified frequently.

# Speed factor: 
|Storage Type      |              Access Time |
------------------|--------------------------------
| L1 Cache           |             ~1 ns |
| L2 Cache           |             ~4 ns |
| L3 Cache           |             ~10 ns |
| RAM                |            ~100 ns |
| Caching - RAM+ Network call | ~100 ns + network call (~500 us) -> ~500us |
| SSD Random Read    |             ~150 us (150,000 ns) |
| HDD Random Read    |            ~10 ms (10,000,000 ns) |
| Network Round Trip (same DC)  |  ~500 us |
| Network Round Trip (cross DC) |  ~50-150 ms |
| Database Query (simple)       |  ~1-10 ms |
| Database Query (complex)      |  ~100-1000 ms |

# Factors to decide the Caching Strategy:

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;i)Read access patterns (Read:Write)>10:1<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;ii)frequency of data changing<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;iii)Longer the cache storage<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;iv)data type and size<br>

# What all things to be decided when adding a cache: 

 &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;i)Cache Strategy<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;ii)Eviction policy - When cache is full, how to overwrite the existing data<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;iii)Cache Invalidation strategy/Expiration policy<br> 
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;iv)Cache Stampede<br>

**Note:** (Important)
when an application is both read heavy and write heavy then it used "append-only" log. Ex: Kafka<br>

Cache strategy |Read or Write heavy|Advantage|Disadvantage
--|--|--|--
Cache Aside strategy (Most common pattern) |Read-heavy|i)Checks cache first, if data is present then we return data from cache or else will fetch from DB and updates cache and then returns data(Updating cache is done by App)<br>ii)Easy to implement|i)Data Incosistency between Cache and DB<br>ii)Extra latency due to Network round-trips<br>
read-through cache ||Read from cache, if not present read from DB and update cache (Updating cache is done by Cache itself)<br>|
write-through cache ||Write to both cache and DB|high latency as we needed to wait for writing to both cache and DB
write-around cache ||Writes only to DB, reads will update cache only if it happens|
write-back cache ||Writes to cache first, asynchronously update to DB|

# Cache Eviction:

Policy | How It Works | Best For
-- | -- | --
LRU (Least Recently Used)(Most Commonly used)| Remove the item accessed longest ago | General purpose, most common
LFU (Least Frequently Used) | Remove the item accessed fewest times | Data with stable popularity patterns
FIFO (First In First Out) | Remove the oldest item | Simple, deterministic behavior
TTL (Time To Live) | Remove items after a set time | Data that has a natural expiration

# Cache Invalidation : 

Policy|How it Works| Best for
--|--|--
TTL-based Expiration |Time-to-live automatically expires after a specified time|Simplest,Each entry has 
Event-based Expiration |When data changes in DB, you explicitly delete or update Cache entry|Where Consistency is required with lesser changes/writes
Version-based keys ||

# Cache Stampede :

When popular Cache Entry expires, millions of requests simulataneously hit the database to refresh it
|Approach|pros|cons
|---|---|---|
|Lock the Cache Entry while refreshing it|i)Our app will add temp entry in Cache as temp:key<br>ii) This will prevent same key from making an DB call<br>iii)Once we fetch the data from DB we will update in Cache again<br>||
|Add Jitters to TTLs|This||
|Proactively refresh entries before they expire|i)This is the most common way<br>||
|Lease Token Validation|This prevents stale data|

## Considerations for Cache:

&nbsp;&nbsp;&nbsp;i)Maintaining Data Consistency between DB and Cache is difficult when it is distributed or different regions<br>
&nbsp;&nbsp;&nbsp;ii)When we are updating some entry in DB,we don't update that in Cache instead we delete that entry in cache because deletes are idempotent<br>
&nbsp;&nbsp;&nbsp;iii)Cache Low Latency is inverserly proportional to Low Cache Miss, Fewer nodes means less network hops but large cache miss, whereas more nodes means more network hops so high latency<br>

# Overall:

|Used for|Read or Write Heavy | Cache Provider Name|Cache Strategy|Cache Eviction|Cache Expiration/Invalidation|Cache Stampede|Cons|
|----|--|--|---|---|--|--|--|
|Most commonly used|Both|Cache Aside Strategy | LRU | TTL based Expiration |Proactively refresh entries before they expire|Cache miss penalty, possible stale data
|High Availability|Read Heavy|Memcache|Read Through|LRU|TTL based Expiration|Lease Tokens / Request Coalescing|Eventual consistency, stale reads possible
|High Availability|Write Heavy|Redis / Kafka + Cache|Write Behind (Async)|LRU|TTL + Async flush to DB|Buffered writes / batching|Risk of data loss if cache crashes before flush
|High Consistency | Read Heavy | Redis | Read Through + Write Through | LFU | Event-driven Invalidation (explicit invalidate on write) | Distributed Locks / Lease Tokens | Higher latency on reads, more complex invalidation logic
|High Consistency|Write Heavy|Redis|Write Through / Write Behind|LFU|Event-driven Invalidation (explicit delete/update on write)|Distributed Locks (SETNX)|Higher write latency (Write Through), complexity

# Memcache :

   &nbsp;&nbsp;&nbsp;iii)It slightly exposes slight stale(Out-of-date) data in exchange to prevent excessive workloads in backend storage systems<br>
   &nbsp;&nbsp;&nbsp;vi)Parallel request & batching - 24 key requests and it internally uses DAG(Directed Acyclic Graph)<br>

Memcache | Redis
--|--
Fastest Read|Comparitively Slower Read
Its an in-memory hashtable running only on a single server, whereas distribution is achieved is by running independent nodes|its an in-memory hashtable where we run with multiple distribution nodes<br>
Multi-threaded Read/Write|Single Threaded Read/Write
No Persistence|Persist Data using append Only log
Data is In-memory, so data restart or crash means all data is lost| Durable , as Data is persisted 
Only single server|Data is replicated and horizontal Scaling 
Cache Stampede is possible during restart or Crash | Cache Stampede can be avoided as Persisted 
Only Caching|It supports Sorted sets(Top k leaderboard),sets,Hashing(without DeSerialization we can update a json in O(1)),streams
Which node contains data is choosen on Client side as each Server node is not aware of other server node |Which node contains data is choosen on Server side, because it wants everything to be on Server side<br>
all-to-all communication pattern , All Clients are connected to all server nodes which creates O(n^2) connections which is not optimal|Each client knows only 1 server node, so its efficient<br> 
Memcache is stateless - No knowledge of other nodes | Redis is stateful - Persisted,Knowledge of other nodes,No replication state,No Persistent state<br>
Its designed for Availability<br> | Its designed for Consistency<br>

## Q & A:
4)How Memcache keeps data consistent across multiple cache servers ?<br>
 &nbsp;&nbsp;&nbsp;i)Write-Through with Invalidation Instead of Updating Cache(Asynchronous Updates) - Invalidate cache and then write in DB (so cache won't contain stale data)<br>
 &nbsp;&nbsp;&nbsp;ii)Lease Mechanism (To Prevent Thundering Herd Problem) - When multiple threads try to update same cache miss entry,We solve this by assigning lease token to only one thread and which will prevent this problem<br>
 &nbsp;&nbsp;&nbsp;iii)Failure Handling (Graceful Degradation) - <br>
 &nbsp;&nbsp;&nbsp;iv)Atomic Read-Modify-Write Using Compare-And-Swap (CAS)<br>
 &nbsp;&nbsp;&nbsp;v)Write <br>
5)Why can't we store data in Cache Permanently instead of storing in DB <br>
     &nbsp;&nbsp;&nbsp;i)Its a volatile memory, if we restart, data will be lost<br>
     &nbsp;&nbsp;&nbsp;ii)<br>
6)In failover cases, when traffic is routed to a different data center , how is Cache is present in failed region will be replicated to other region<br>
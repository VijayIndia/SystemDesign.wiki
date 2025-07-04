# Factors to decide the Caching Strategy:

  i)data type, 
 ii)size, and 
iii)access patterns.

Cache strategy |Read or Write heavy|Advantage|Disadvantage
--|--|--|--
Cache Aside strategy |Read-heavy|Easy to implement|i)Data Incosistency between Cache and DB<br>ii)Extra latency due to Network round-trips<br>
Write through cache ||
read-through cache ||Read from cache, if not present read from DB and update cache |
write-through cache ||Write to both cache and DB
write-around cache ||Writes only to DB, reads will update cache only if it happens|
write-back cache ||Writes to cache first, asynchronously update to DB|

## Considerations for Cache:

&nbsp;&nbsp;&nbsp;i)When data is read frequently,but not modified frequently<br>
&nbsp;&nbsp;&nbsp;ii)Configure TTL(Expiration policy)<br>
&nbsp;&nbsp;&nbsp;iii)Maintaining Data Consistency between DB and Cache is difficult when it is distributed or different regions<br>
&nbsp;&nbsp;&nbsp;iv)Eviction policy - When cache is full, how to overwrite the existing data Ex:LRU,Least frequently used algorithm<br>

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

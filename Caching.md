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



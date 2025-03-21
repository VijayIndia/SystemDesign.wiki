# Vertical Scaling vs Horizontal Scaling :

Vertical Scaling | Horizontal Scaling
--|--
i)When traffic is low|i)When traffic is high
ii)Disadvantages :<br><br> i)Hardware capacity is limited<br>ii)Doesn't support failover and redundancy(duplicates)<br>|

# Load Balancers :

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;i)User calls GeoDNS(DNS),it will provide the nearest Public IP address of Load balancer directly.<br> 
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;ii)Web servers internally uses Private IP's. Load balancer will invoke these private Ips <br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;iii)Load Balancer uses Webserver pool to choose the webserver to send the data<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;iv)Webserver needed to be added and removed from that Webserver pool<br>

There are 2 types of requests<br>
&nbsp;&nbsp;&nbsp;i)Stateless requests - Every request is independent, so no needed to remember anything<br>
&nbsp;&nbsp;&nbsp;ii)Stateful requests - We needed to remember everything related to that user.This can be achieved by maintaining Session.But that session can be maintained only in 1 Server.so Every request from User needs to be sent to the same Data server<br>
<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Sessions are maintained by 2 ways<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;a)Sticky session<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;b)Storing session in DB<br>

Sticky Session | Storing Session in DB 
--|--
1 User(client) is assigned to 1 Web-server |
Load-balancer maintains the mapping between User vs which Web-server is handling that |


# Database :

### Relational DB:


### Nosql DB:

 They classify into 4 types<br> 
     &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;i)key-value stores,<br>
    &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;ii)graph stores,<br>
    &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;iii)column stores,<br>
    &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;iv)document stores<br>

key-value stores|document stores|column stores|graph stores|Search-Based NoSQL Databases
---|---|---|--|--
i)Stores like a Key-value pair(HashMap,Dictionary) and faster lookup by key|i)Stores like Json|i)Stores data in Columns instead of Rows, suited for analytical purpose<br>|i)Stores data as nodes and relationships(edges) for connected data<br>|i)Designed for full-text search and complex queries<br>
ii)Used for Cache,Session management<br>|ii)Used where Schema(datastructure) changes frequently<br> |ii)Used for high-speed reads/writes<br>ii)Event-driven applications<br>||ii)It uses inverted indexing for faster lookups<br>
Ex:Redis,Memcache|Ex:Couch DB,Mongo DB|Ex: Apache Cassandra, HBase<br>|Ex: Neo4j|Ex: Elastic Search 

 Its used for the following scenarios<br> 
      &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;i)super-low latency<br>
     &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;ii)Data is unstructured<br>
    &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;iii)Don't have any relational data<br>
     &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;iv)Store massive amount of data<br>
      &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;v)Needed only to serialize and deserialize data (JSON, XML, YAML, etc.)<br>

### Database Replication:<br>

Different architectures of Database replication<br>

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;i)Master-Slave architecture - original(master) and copies(slaves)<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;a)Master database will take care of write operation(insert,delete,update)<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;b)As in most applications "Number of reads > Number of writes", so number of slaves are more in number<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;c)If none of the slave nodes are available due to failure, temporarily Master will take care of that read operation , until slave nodes are available<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;d)If master node goes offline, a slave node will become next master,but there are some difficulties in achieving this as slave won't be up-to-date.<br>

They can be of 2 types od Database replicas<br>
&nbsp;&nbsp;&nbsp;i)same-region - This is cost-effective and mostly used<br>
&nbsp;&nbsp;&nbsp;ii)cross-region - This will be helpful, if the entire Datacenter goes down.This is mostly for DR<br>

# Caching:

&nbsp;&nbsp;&nbsp;i)read-through cache - Read from cache, if not present read from DB and update cache <br>
&nbsp;&nbsp;&nbsp;ii)write-through cache - Write to both cache and DB<br>
&nbsp;&nbsp;&nbsp;iii)write-around cache - Writes only to DB, reads will update cache only if it happens<br>
&nbsp;&nbsp;&nbsp;iv)write-back cache - Writes to cache first, asynchronously update to DB<br>

## Considerations for Cache:

&nbsp;&nbsp;&nbsp;i)When data is read frequently,but not modified frequently<br>
&nbsp;&nbsp;&nbsp;ii)Configure TTL(Expiration policy)<br>
&nbsp;&nbsp;&nbsp;iii)Maintaining Data Consistency between DB and Cache is difficult when it is distributed or different regions<br>
&nbsp;&nbsp;&nbsp;iv)Eviction policy - When cache is full, how to overwrite the existing data Ex:LRU,Least frequently used algorithm<br>

# Q & A:

1)How to avoid failover and redundancy in Webserver:<br>
   &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;i)Have multiple webservers<br>

2)How to avoid failover and redundancy in Database:<br>
   &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;i)Database replication<br>

3)How to make sure slave node replaces master node efficiently:<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;i)When slave is not up-to-date, we try to recover data from failed master and update slave node<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;ii)Some other replication factors like multi-masters and circular replication will also help<br>

4)How Memcache keeps data consistent across multiple cache servers ?<br>
 &nbsp;&nbsp;&nbsp;i)Write-Through with Invalidation Instead of Updating Cache(Asynchronous Updates) - Invalidate cache and then write in DB (so cache won't contain stale data)<br>
 &nbsp;&nbsp;&nbsp;ii)Lease Mechanism (To Prevent Thundering Herd Problem) - When multiple threads try to update same cache miss entry,We solve this by assigning lease token to only one thread and which will prevent this problem<br>
 &nbsp;&nbsp;&nbsp;iii)Failure Handling (Graceful Degradation) - <br>
 &nbsp;&nbsp;&nbsp;iv)Atomic Read-Modify-Write Using Compare-And-Swap (CAS)<br>
 &nbsp;&nbsp;&nbsp;v)Write <br>

5)Why can't we store data in Cache Permanently instead of storing in DB <br>
     &nbsp;&nbsp;&nbsp;i)Its a volatile memory, if we restart, data will be lost<br>
     &nbsp;&nbsp;&nbsp;ii)<br>


6)Diff between Web server and application server <br>
7)Design Load balancer for Stateful application<br>
8)How does the redirection to Slave happens in DB<br>
9)How many DB replicas are required<br>




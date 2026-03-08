# Choosing Relation vs Nosql DB:

 
# Relational vs Nosql DB Datastructure:

Relational DB | Nosql DB
--|--
B tree | LSM tree
Disk reading is expensive, so we needed to reduce the number of Disk reads which B tree is very good at it| Memory Write -> then flush to Sequential write to Level 0 SST Disk then its compacted(removed Tombstones,Deduplicated) -> then goes to Level 1 SST Disk -> so on
At every level Each node utilizes the entire 4KB Disk Page, as disk read will always read the entire 4kB disk page |
Internally uses Binary Search to search at each level |
 
# Relational DB:

**Database Schema :**<br>
&nbsp;&nbsp;&nbsp;i)Data partition<br>
&nbsp;&nbsp;&nbsp;ii)Data replication - Cross DC replication<br>
&nbsp;&nbsp;&nbsp;iii)Consistency - N - replicas,W - write quorum,R - read quorum , <br>
          &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;a)R = 1 and W = N for faster reads, <br>
          &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;b)W = 1 and R = N for faster write, <br>
          &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;c)R+W > N for Strong consistency <br>
          &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Eventual Consistency is preferred for general scenarios (i.e Currently its not consistent,if we give some more time to replicate,it will eventually become more consistent)<br>
&nbsp;&nbsp;&nbsp;iv)Database Indexing<br>

Consistency Level|Requirements | What it means|Example
--|--|--|--|
Strong Consistency|Highly consistent when W+R>N |Advantage: Every read sees the latest write <br>Disadvantage : Less availability as we needed to wait for old data to be consistent before we add new data<br>|Bank balance: you must see your deposit immediately
Eventual Consistency||Advantages:Its currently not consistent, but give some time it will replicate and become Consistent<br>Disadvantage:Reads eventually return the latest write (delay is bounded but not zero)<br>||
Causal Consistency||Operations that are causally related are seen in order|If I reply to your comment, everyone sees your comment before my reply
Weak Consistency|W+R<=N , Current Read is not reading the latest value||High Availability
Read Your Writes||A user always sees their own writes | After updating my profile, I see the change immediately 


&nbsp;&nbsp;&nbsp;iv)Relational DB - Isolation levels - Read_Uncommited, Write_Uncommited, 
## Database Shard vs Partitioning<br>

Shard | Partitioning
--|--
Distributes data across multiple servers|
Shard Strategies <br>&nbsp;&nbsp;&nbsp;i)Range Based Sharding - <br>&nbsp;&nbsp;&nbsp;ii)Hash Based Sharding - Consistent Hashing, <br>&nbsp;&nbsp;&nbsp;iii)Directory Based Sharding - <br>|

## Database Replication:<br>

Different architectures of Database replication<br>


&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;i)Master-Slave architecture - original(master) and copies(slaves)<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;ii)As in most applications "Number of reads > Number of writes", so number of slaves are more in number<br>

Scenarios|Master DB | Slave DB
--|--|--
Main Operation|Write|Read
Offline|SlaveDB will act as Master DB temporarily,but there are some difficulties in achieving this as slave won't be up-to-date|If none exist,Master DB will act as a Slave DB temporarily or else an health Slave DB will take care of read operation<br>


They can be of 2 types od Database replicas<br>
&nbsp;&nbsp;&nbsp;i)same-region - This is cost-effective and mostly used<br>
&nbsp;&nbsp;&nbsp;ii)cross-region - This will be helpful, if the entire Datacenter goes down.This is mostly for DR<br>

Replication Type | How It Works | Trade-off
-- | -- | --
Synchronous | Primary waits until replicas confirm the write | Guaranteed durability, but higher latency
Asynchronous | Primary confirms immediately, replicas catch up later | Fast writes, but risk of data loss if primary fails
Semi-synchronous | Primary waits for one replica, others catch up async | Middle ground

**Asynchronous write** is most preferred way to write<br>

## Database Scaling : 

Horizontal Scaling | Vertical Scaling
--|--
Its adding multiple servers and its called as `Sharding` <br>|Adding more Hardware to a single machine<br>
Its comparitively cheaper<br>|Its expensive<br>
All shards contain same schema, but actual data is unique to that shard<br>|Schema and data is present only in 1 place<br>
Consistent Hashing is used to fetch record from correct shard<br>|Data is stored in a different place<br>
Lot of disadvantages with shard due to which hashing to use like <br> i)Resharding data - Too much data in same shard<br>ii)Celebrity problem - Same users data is too much<br>|

# Database Indexing : 
Without indexes, every query scans the entire table.With Indexing With a million rows you're down to about 20 comparisons(2 ^ 20 => 1 million)

&nbsp;&nbsp;&nbsp;Primary Index - Primary key<br>
&nbsp;&nbsp;&nbsp;Secondary Index - Frequently queried columns<br>
&nbsp;&nbsp;&nbsp;Composite Index - Multiple Frequently queried columns<br>
&nbsp;&nbsp;&nbsp;Unique index    - no two rows can have the same value<br>
&nbsp;&nbsp;&nbsp;Covering Indexes - Index contains all columns needed by query<br>


&nbsp;&nbsp;&nbsp;Columns which are frequently queried such as Where clause,Join condition,Order by, distinct values<br>
TradeOffs:<br>
 |Advantage|Disadvantage|
 |--|--|
 |&nbsp;&nbsp;&nbsp;Indexes speeds read| whereas slow down writes|
 |&nbsp;&nbsp;&nbsp;Read-heavy -> Indexes heavily | Write-heavy -> Index only necessary<br> 

## PostgresSql:

i)Full ACID Compliance<br>
ii)MVCC (Multi Version Concurrency Control) - No lock while reading table
iii)Native support to Json<br>

Disadvantage:<br>
i)Its not suitable for highly scalable and key-value lookups<br>

|Indexing|Usage|
|--|--|
|GIN index|Full text search and array containment|
|GIST index|Geometric search, when you care about subset of rows|
|B-tree|for every indexed column , we will have a seperate B-tree|
|Full table scan|For non-indexed column,we do every row ,full table scan|

## Mysql:

i)Reads are faster in Mysql than PostgreSql, so Mysql is best suited for Read heavy app with ACID transactions with Read replicas and simple queries<br>
ii)We can store and retrieve json , but we can't search json columns and no index on json columns<br>

# Nosql DB:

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

|RDBMS|Mongo DB|
|--|--|
|It uses B tree|It uses B tree|
|It stores as Tables|It stores as Tables|
|Read Throughput is slow|Known for High Read throughput (Refer below points)<br>|
|It locks the entire table while reading(In Mysql but Not in Postgres)|It only locks the current document while reading|
|Joins Different tables|It refers only 1 document|
|Single node reads -> |More Shards means high Throughput|
||Frequently accessed documents are stored in cache|

# SAGA pattern :

## Requirements :
      In a game we wanted to show multiple users data in a single place (in a multi-player game) and When each User data is present in a different partition.
## Problem :
    Even if one of the user's DB partition has faced partition failure ,The data might not follow ACID properties
        Ex: Consistency - Data is not consistent as some partition has failures
            Atomicity   - While maintaining Atomic writes for each partition and reverting all the other writes when a specific partition write fails is impossible
## Saga Pattern :
      ->Instead of maintaining a Single Large Transaction , we will maintain many sub transactions and when a sub transaction fails, we will do compensation instead of reverting the transaction.
      ->Compensation is like doing a cancellation , instead of reverting the previous sub-transaction.
## Advantages:
   i)The advantage is it doesn't require a lock on remote resources which is good for highly scalable environments.<br> 
  ii)It uses compensation instead of revert transaction, so it scales well.<br>
 iii)Its a good architectural choice when new Database Partitions are added over time<br>

## Disadvantages: 

## Internal Working of Saga Pattern : 
We maintain an Orchestrator and that orchestrator will take care of ()

## Reference :
https://newsletter.systemdesign.one/p/saga-design-pattern

# Patterns used in Transactions :
i)SAGA pattern<br>

# Rollbacks:

i)Semantic Rollback<br>
ii)Syntatic Rollback<br>

# Q & A:

2)How to avoid failover and redundancy in Database:<br>
   &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;i)Database replication<br>

3)How to make sure slave node replaces master node efficiently:<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;i)When slave is not up-to-date, we try to recover data from failed master and update slave node<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;ii)Some other replication factors like multi-masters and circular replication will also help<br>

8)How does the redirection to Slave happens in DB<br>
9)How many DB replicas are required<br>
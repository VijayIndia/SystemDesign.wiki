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
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;ii)As in most applications "Number of reads > Number of writes", so number of slaves are more in number<br>

Scenarios|Master DB | Slave DB
--|--|--
Main Operation|Write|Read
Offline|SlaveDB will act as Master DB temporarily,but there are some difficulties in achieving this as slave won't be up-to-date|If none exist,Master DB will act as a Slave DB temporarily or else an health Slave DB will take care of read operation<br>


They can be of 2 types od Database replicas<br>
&nbsp;&nbsp;&nbsp;i)same-region - This is cost-effective and mostly used<br>
&nbsp;&nbsp;&nbsp;ii)cross-region - This will be helpful, if the entire Datacenter goes down.This is mostly for DR<br>

# Q & A:

2)How to avoid failover and redundancy in Database:<br>
   &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;i)Database replication<br>

3)How to make sure slave node replaces master node efficiently:<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;i)When slave is not up-to-date, we try to recover data from failed master and update slave node<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;ii)Some other replication factors like multi-masters and circular replication will also help<br>

8)How does the redirection to Slave happens in DB<br>
9)How many DB replicas are required<br>




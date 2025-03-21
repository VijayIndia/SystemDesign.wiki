**Relational DB:**


**Nosql DB :**

 They classify into 4 types<br> 
     &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;i)key-value stores,<br>
    &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;ii)graph stores,<br>
    &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;iii)column stores,<br>
    &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;iv)document stores<br>

 Its used for the following scenarios<br> 
      &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;i)super-low latency<br>
     &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;ii)Data is unstructured<br>
    &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;iii)Don't have any relational data<br>
     &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;iv)Store massive amount of data<br>
      &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;v)Needed only to serialize and deserialize data (JSON, XML, YAML, etc.)<br>

**Vertical Scaling vs Horizontal Scaling :** <br>

Vertical Scaling | Horizontal Scaling
--|--
i)When traffic is low|i)When traffic is high
ii)Disadvantages :<br><br> i)Hardware capacity is limited<br>ii)Doesn't support failover and redundancy(duplicates)<br>|

**Load Balancers :** <br>

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;i)Users call Public IP address of Load Balancers directly.<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;ii)Web servers internally uses Private IP's. Load balancer will invoke these private Ips <br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;iii)Load Balancer uses Webserver pool to choose the webserver to send the data<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;iv)Webserver needed to be added and removed from that Webserver pool<br>

How to avoid failover and redundancy in Webserver:<br>
   &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;i)Have multiple webservers<br>

How to avoid failover and redundancy in Database:<br>
   &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;i)Database replication<br>

**Database Replication:** <br><br>
    Different architectures of Database replication<br>
    &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;i)Master-Slave architecture - original(master) and copies(slaves)<br>
         &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;a)Master database will take care of write operation(insert,delete,update)<br>
 &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;b)As in most applications "Number of reads > Number of writes", so number of slaves are more in number<br>


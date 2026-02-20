# Stateful vs Stateless request :

Scenario|Stateful Request|Stateless Request
--|--|--
What is ?|Every request is dependent on previous requests|Every request is independent (idempotent)<br>
is Session Required ?|i)Session is required<br> ii)Load balancer maintains sticky session which will redirect a sessions request to same pod<br>|Session is not required<br>
Advantage|Same request goes to same machine, so authentication is faster|Authentication requires a network call<br>As we can auto-scale easily ,we can have reduced latency<br>
Disadvantage|i)Can't scale as needed<br>ii)Overhead on Load balancer as LB maintains mapping between User vs which Web-server is handling that<br>|Can be auto-scaled based on need<br>
Can be converted to other format | Session can be moved to a distributed Persistent Layer(cache/DB)<br>Stateful can be converted to Stateless by retrieving the session from persistent layer<br>| - 

# Best Practices:
i)Memory has faster retrieval than Disk retrieval<br>
ii)Compression is faster and network calls are slower ,so compress before sending via network<br>

# Communication Protocols : 

i)Rest - Stateless communication standard over http<br>
ii)grpc - High Performance framework using binary format<br>
iii)graphql - Api query language to request specific data<br>
iv)Web socket - Bidirectional Real time protocol<br>
v)Mqtt protocol - Lightweight messaging protocol , similar to Kafka<br>
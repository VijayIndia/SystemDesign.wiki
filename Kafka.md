# What is Kafka :
It stores msg in memory and serves asynchronous communication<br>

# Why Kafka:

&nbsp;&nbsp;&nbsp;i)Pub/sub - Single Topic can be consumed by Multiple consumers,Order within Partition is maintained<br>
&nbsp;&nbsp;&nbsp;ii)Durable Storage - It writes to Disk (Persistence Storage) <br>
&nbsp;&nbsp;&nbsp;iii)Replay Msg<br>
&nbsp;&nbsp;&nbsp;iv)Msg wont be deleted until Retention<br>

# Message Delivery Gurantees:

Guarantee | What It Means | Trade-off
-- | -- | --
At-most-once | Message might be lost, but never duplicated | Fastest, simplest
At-least-once (Most commonly used) | Message will arrive, possibly multiple times | Requires idempotent consumers
Exactly-once | Message delivered exactly once | Complex to implement correctly



# Security :
 
It uses mTlS (Mutual TLS) which is a two-way authentication.<br> 
It uses Keystore to prove client identity to broker.(As it contains privateKey)<br>
Client uses Truststore to Validate broker's identity <br>
Broker uses Truststore to Validate Clients identity <br>
(Here client referes to both Producer and Consumer) <br>

|Traditional Messaging Queue|Event Streaming Platform|
|--|--|
|Producer puts a msg and Consumer consumes a msg|Along with Traditional Queue, it can replay the msg and msg can be retained for hours in queue|
||It uses Append-only logs mechanism|
|Msg order is not preserved|Msg order is preserved|
||Producer and Consumers are Client, whereas Kafka is Server|
|It uses "Point-to-Point" model, when a msg is read it will be removed from Messaging Queue|It uses "Publisher-Subscriber" model|

RabbitMQ | Kafka |
--|---|
|10k msg/sec per broker|1 million msg/sec per broker high throughput|
|Low Latency|Very Low Latency|
|Push based(Broker pushes),so consumer will be overwhelmed and crashes | Pull based(Consumer Pulls) , so consumer wont be overhelmed|
|They use Round robin for msg delivery + Fanout Exchange|This is via consumerGroups|

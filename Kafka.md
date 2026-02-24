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
At-least-once (Most commonly used) | Message will arrive, possibly multiple times | Requires idempotent consumers
At-most-once | Message might be lost, but never duplicated | Fastest, simplest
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
|Msg deleted after consumption|Msg read as distributed log and it gets deleted as it ages|
|With Userdefined config in exchanges and bindings,<br>Ex:<br> 1. Declare the Exchange → type, name, durability<br>2. Declare the Queues      → billing_queue, shipping_queue<br>3. Create Bindings → which queue listens to which routing key<br><br>you can route messages based on patterns, headers, or topics. <br>Ex:Need to send order messages to both the billing queue and the shipping queue||

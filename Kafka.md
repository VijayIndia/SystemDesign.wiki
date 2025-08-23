# What is Kafka :
It stores msg in memory and serves asynchronous communication<br>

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


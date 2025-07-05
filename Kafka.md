# What is Kafka :
It stores msg in memory and serves asynchronous communication<br>

# Security :
 
It uses mTlS (Mutual TLS) which is a two-way authentication.<br> 
It uses Keystore to prove client identity to broker.(As it contains privateKey)<br>
Client uses Truststore to Validate broker's identity <br>
Broker uses Truststore to Validate Clients identity <br>
(Here client referes to both Producer and Consumer) <br>

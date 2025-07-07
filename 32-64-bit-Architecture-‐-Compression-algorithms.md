# 32/64 bit Processor:

Processor is related to RAM.

Architecture |Details
--|--
32 bit | It can hold 2^32 bytes in memory -> 4 GB RAM
64 bit | It can hold 2^64 bytes in memory -> 18,000 PB RAM (i.e its theoretical , but actually it can max support till 2 TB)

# Serialization formats : 

Details|Protobuf | Avro
--|--|--
Application|Best suited for Microservices with high frequency service calls|Best suited for Kafka pipelines
Serialization/Deserialization |Faster for Serialization/Deserialization| Slower for Serialization/Deserialization
Schema |It has code generated for schema | Schema is present in Json 
gRPC support | Native gRPC support | no native gRPC support

# Compression Apis:



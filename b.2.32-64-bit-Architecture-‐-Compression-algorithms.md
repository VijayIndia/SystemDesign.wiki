# 32/64 bit Processor:

Processor is related to RAM.

Architecture |Details
--|--
32 bit | It can hold 2^32 bytes in memory -> 4 GB RAM
64 bit | It can hold 2^64 bytes in memory -> 18,000 PB RAM (i.e its theoretical , but actually it can max support till 2 TB)

# Serialization formats : 

Details|Protobuf | Avro
--|--|--
Application|Best suited for Microservices with high frequency service calls<br>(JSON String → ProtoObject → ByteArray → Base64 String)|Best suited for Kafka pipelines
Serialization/Deserialization |Faster for Serialization/Deserialization| Slower for Serialization/Deserialization
Schema |It has code generated for schema | Schema is present in Json 
gRPC support | Native gRPC support | no native gRPC support

# Encoding formats :
&nbsp;&nbsp;&nbsp;&nbsp;Converting from one format to other is called 'encoding'<br>

Types of Encoding|From format to format| Encoding type
--|--|--
Text Encoding|Converting Binary to Text|Base64
Character Encoding|Mapping a number to a character|Ascii,UTF-8
Video Encoding|Converting from MP3 to Mp4 or other formats|AV1

# Need for Text Encoding :

**Problem Statement :** <br>
     &nbsp;&nbsp;&nbsp;&nbsp;In a email , When a pdf is sent over the network, when receiver opens the file, file will be corrupted.<br>
**Actual Problem Details:** <br>
     &nbsp;&nbsp;&nbsp;&nbsp;i)Along with Email String contents(User message), if we send a pdf in a msg<br>
     &nbsp;&nbsp;&nbsp;&nbsp;ii)pdf will be converted to binary digits(Pdf binary digits) and send it along the original string<br> 
     &nbsp;&nbsp;&nbsp;&nbsp;iii)At receiver end , original string and binary digits are present, now it doesn't know which is string and binary and considers binary also as a string<br>
     &nbsp;&nbsp;&nbsp;&nbsp;iv)But the binary present is not regular binary, its pdf binary, As it doesn't know what kind of encoding it uses, so we can't translate directly to string <br>
     &nbsp;&nbsp;&nbsp;&nbsp;v)Pdf binary which might represent null or some other (0x111111)full characters, can't be translated directly will be mis-interpreted and receiver end will consider that pdf file as corrupted<br>

**Resolution:**<br>
    &nbsp;&nbsp;&nbsp;&nbsp;Encoding the pdf binary data to string before sending over network, will help to avoid this problem. we will decode at the receiver end from string to pdf binary data before using it back.<br>

Encoding | Example
--|--
base32 | Grouping binary digits by 5 digits (i.e 2^5 = 32)
base64 | Grouping binary digits by 6 digits (i.e 2^6 = 64)

# Need for Video Encoding formats :

Purpose of video Encoding is entirely different from Text Encoding.<br>
      Video Encoding main purpose is to compress and reduce the size of video.Also inorder to switch between various formats.<br>

# Compression Apis:

 &nbsp;&nbsp;&nbsp;&nbsp;They have 2 parameters<br> 
   &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;i)Compression ratio<br>
  &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;ii)Speed<br>
 
Compression api for Microservice/DB/Kafka:<br>
      &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;i)Lz4 - Faster DeCompression algorithms & moderate Compression ratio<br>
      &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;ii)Zstd - Highly Configurable compression ratio & it has internal dictionary , where it stores pre-computed compression examples<br>


# Hashing Algorithm: 
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;This is only used for file transmitted over network is received correctly.We also send Hashing value from sender size.Also hashing algorithm will try to generate SHA-256 will generate 256 bits of 2^256 combinations.Sample Hashing algorithms<br>
       &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;i)SHA -256 algorithm<br> 
       &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;ii)MD5<br>


Hash Function | Speed | Output Size | Use Case
-- | -- | -- | --
MurmurHash3 | Very fast | 32/128-bit | Hash tables, bloom filters
xxHash | Fastest | 64-bit | High-throughput hashing
MD5 | Fast | 128-bit | Checksums (not for security)
SHA-256 | Slower | 256-bit | Security, blockchain, integrity
CRC32 | Very fast | 32-bit | Error detection

# Encryption Algorithm:

Input Data + Encrypted SecretKey = output Encrypted Data<br>
SecretKey can be encrypted to 2<br>

Ex:<br> 
Input Data: "Hello World"<br>
Secret Key : "Password123@"<br>
SHA-256 bit : "a114gagtatqtwtw" // This will be of 256 bit<br>
Encrypted Secret Key : "a114gagtatqtwtw"<br>
Output Encrypted Data : "Hello World" + Encrypted Secret Key<br>

Encryption algorithm|Number of Possible value to Encrypt Secret Key|Usage
--|--|--
AES - 128 bit| 2^128 possible values|Its can't be cracked by Classic computers
AES - 256 bit| 2^256 possible values|Its very difficult to find Secret Key, It can't be cracked by Quantum computers
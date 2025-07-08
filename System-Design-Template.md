# Functional Requirements:

  &nbsp;&nbsp;&nbsp;&nbsp;i)Business case question about functionality ?<br>
  &nbsp;&nbsp;&nbsp;&nbsp;ii)How long does the data needed to be stored (Back of Envelope)?<br>
 &nbsp;&nbsp;&nbsp;&nbsp;iii)is Encoding required in Http api Data Exchange<br>


# Non-Functional Requirements:
  &nbsp;&nbsp;&nbsp;&nbsp;i)Client side or Server side implementation required ?(HLD)<br>
  &nbsp;&nbsp;&nbsp;&nbsp;ii)What is the scale of the system ? Traffic volume ?(Back of Envelope)<br>
  &nbsp;&nbsp;&nbsp;&nbsp;iii)Will design required in Distributed Env ?(HLD)<br>
  &nbsp;&nbsp;&nbsp;&nbsp;iv)CAP theorem ?  we needed to decide Availability or consistency ?(HLD)<br>
  &nbsp;&nbsp;&nbsp;&nbsp;vi)is Encryption required and Compression ?(HLD)<br>
  &nbsp;&nbsp;&nbsp;&nbsp;v)How to handle Error Scenario (API design)?<br>


# Back of Envelope : 

**I/P:**<br>
&nbsp;&nbsp;&nbsp;&nbsp;i)Total Active Users<br>
&nbsp;&nbsp;&nbsp;&nbsp;ii)Figure out whether we needed to store Text only or Media <br>
&nbsp;&nbsp;&nbsp;&nbsp;iii)Read to Write ratio (10:1) to decide Read or Write heavy<br>
&nbsp;&nbsp;&nbsp;&nbsp;iv)How long does the data needed to be stored<br>

### Text Only Capacity calculation : 

1 Ascii character = 1 Byte 

Ascii Characters count| Memory 
--|--
1 Thousand |1 KB
1 Million |1 MB
1 Billion |1 GB
1 Trillion |1 TB
1 Quadrillion |1 PB

**O/P:**<br>

&nbsp;&nbsp;&nbsp;&nbsp;i)Daily Active Users(DAU) = x% of Total Active Users<br>
&nbsp;&nbsp;&nbsp;&nbsp;i)QPS = DAU * Data Usage/per second<br>
&nbsp;&nbsp;&nbsp;&nbsp;ii)Peek QPS=Approximately 2*QPS<br>
&nbsp;&nbsp;&nbsp;&nbsp;i)Read operations per second<br>
&nbsp;&nbsp;&nbsp;&nbsp;ii)Write operaions per second<br>
&nbsp;&nbsp;&nbsp;&nbsp;iii)storage = Duration of data to be stored * QPS <br>
&nbsp;&nbsp;&nbsp;&nbsp;iv)cache<br>
&nbsp;&nbsp;&nbsp;&nbsp;v)number of servers<br>

# Further Optimizations:

&nbsp;&nbsp;&nbsp;&nbsp;i) Compressing the data storage<br>


**Requirement Gathering Questions :**

i)Is it a mobile app or web app ?<br>
ii)Do we needed to do design for Startup or big company with larger users<br>
iii)Will the system work in a distributed environment<br>
i)Which specific module to develop in this ?<br>
ii)Whether i needed to <br>
       &nbsp;&nbsp;&nbsp;a)Design API,Database Schemas<br>
       &nbsp;&nbsp;&nbsp;b)UML diagram<br>
       &nbsp;&nbsp;&nbsp;c)Back of Envelope Calculations <br>
       &nbsp;&nbsp;&nbsp;d)Users count,Storage days,Storage content<br>
iii)Overall goals and feature scope<br>
iv)Sketched high level overall design<br>
v)Have decided on the Deep dive areas to focus - some interviewers might give hints of the area 'a' or 'b' <br> 
        &nbsp;&nbsp;&nbsp;a)High level design<br>
       &nbsp;&nbsp;&nbsp;b)System performance characteristics - bottlenecks and resource estimation<br>
vi)Please notify interviewer, If area of focus is not relevant <br>
vii)How to handle Error cases (server failure, network loss, etc.)<br>
viii)How do you monitor metrics and error logs, deployment<br>
ix)How to scale up to the next curve From 1 million to 10 million<br>
x)Any other leftover ideas,if we have more time to cover<br>


**Designing :**<br>
&nbsp;&nbsp;&nbsp;i)Design for Single server <br>
&nbsp;&nbsp;&nbsp;ii)Expand it to Distributed Server. Choose between CP or AP as partition tolerance means network failures which is unavoidable<br>
 &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;a)Availability - Heartbeat Mapping using Gossip protocol,<br>
 &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;b)Consistency - Versioning,<br>
iii)Horizontal or Vertical Scaling<br>
iv)Rate Limiter,CDN,Load Balancers<br> 

**Database Schema :**<br>
&nbsp;&nbsp;&nbsp;i)Data partition<br>
&nbsp;&nbsp;&nbsp;ii)Data replication - Cross DC replication<br>
&nbsp;&nbsp;&nbsp;iii)Consistency - N - replicas,W - write quorum,R - read quorum , <br>
          &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;a)R = 1 and W = N for faster reads, <br>
          &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;b)W = 1 and R = N for faster write, <br>
          &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Eventual Consistency is preferred for general scenarios<br>
&nbsp;&nbsp;&nbsp;iv)Relational DB - Isolation levels - Read_Uncommited, Write_Uncommited, 

**Cache Schema:**<br>
&nbsp;&nbsp;&nbsp;i)Ready heavy application<br>
&nbsp;&nbsp;&nbsp;ii)Write-through cache,Read-through cache, write around cache<br>

**Back of Envelope Calculations:** <br>
&nbsp;&nbsp;&nbsp;i)1 character=1byte<br>

**Status code:** <br>

i)429  - Too Many requests - Used for Rate limiting <br>
ii)301 - Redirect - Used for Url redirection<br> 

**Bit lengths:** <br><br>
md5 hash   - 128 bit<br>
sha-1 hash - 160 bit<br> 

**Time :**

Step 1: Understand the problem and establish design scope: 3 - 10 minutes<br>
Step 2: Propose high-level design and get buy-in: 10 - 15 minutes<br>
Step 3: Design deep dive: 10 - 25 minutes<br>
Step 4: Wrap: 3 - 5 minutes<br>


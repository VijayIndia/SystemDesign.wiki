**HTTP Status Codes**

|Kind|Type|
|--|--|
|1XX|Information|
|2XX|Success|
|3XX|Redirection|
|4XX|Client Error Ex:Page Not Found|
|5XX|Server Error|

**Detailed HTTP Status Codes**
<table>
<tr>
<td>

|Status Codes | Detailed Kind | 
|--|--|                
|200|OK|        
|201|Created|
|204|No Content|

</td>
<td>

|Status Code|Detailed Kind|
|-----|-|
|301|Moved Permanently|
|304|Not Modified|
|307|Temporary Redirection|

</td>
<td>

|Status Code|Detailed Kind|
|-----|-|
|400|Bad Request|
|401|Unauthorized response|
|403|Forbidden request|
|404|Not Found|
|429|Too Many Requests|

</td>
<td>

|Status Code|Detailed Kind|
|-----|-|
|500|Internal Server Error|
|502|Bad Gateway|
|503|Service Unavailable|

</td>
</tr>
</table>

**Content Negotiation:**

Request & Response format are negotiated betweeen client & Server.
Ex:Both agree data exchange for i/p & o/p as Json format

They are 2 ways to achieve it

        i)Headers

        ii)Url-extensions


**Headers:**

Request & Response formats are set using the following:

|Request|Response|
|-|-|
|Accept Header|Content-Type|

**Url Extensions:**

Url Extensions (it is in which dataformat can be speicified in the url itselfs Ex:post.json,so response will be a json file)


# Stateful vs Stateless request :

Scenario|Stateful Request|Stateless Request
--|--|--
What is ?|Every request is dependent on previous requests|Every request is independent (idempotent)<br>
is Session Required ?|i)Session is required<br> ii)Load balancer maintains sticky session which will redirect a sessions request to same pod<br>|Session is not required<br>
Advantage|Same request goes to same machine, so authentication is faster|Authentication requires a network call<br>As we can auto-scale easily ,we can have reduced latency<br>
Disadvantage|i)Can't scale as needed<br>ii)Overhead on Load balancer as LB maintains mapping between User vs which Web-server is handling that<br>|Can be auto-scaled based on need<br>
Can be converted to other format | Session can be moved to a distributed Persistent Layer(cache/DB)<br>Stateful can be converted to Stateless by retrieving the session from persistent layer<br>| - 
Avoid Duplicates||Client Sends some unique-id for every request,we store that uniqueid in app data layer,if that unique-id is already present then we ignore that |

# Best Practices:
i)Memory has faster retrieval than Disk retrieval<br>
ii)Compression is faster and network calls are slower ,so compress before sending via network<br>

# Communication Protocols : 

i)Rest - Stateless communication standard over http<br>
ii)grpc - High Performance framework using binary format<br>
iii)graphql - Api query language to request specific data<br>
iv)Web socket - Bidirectional Real time protocol<br>
v)Mqtt protocol - Lightweight messaging protocol , similar to Kafka<br>
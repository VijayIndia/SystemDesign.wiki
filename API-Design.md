Idempotent API:
  Inorder to avoid 


There are 2 types of requests<br>
&nbsp;&nbsp;&nbsp;i)Stateless requests - Every request is independent, so no needed to remember anything<br>
&nbsp;&nbsp;&nbsp;ii)Stateful requests - We needed to remember everything related to that user.This can be achieved by maintaining Session.But that session can be maintained only in 1 Server.so Every request from User needs to be sent to the same Data server<br>
<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Sessions are maintained by 2 ways<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;a)Sticky session<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;b)Storing session in DB<br>

Sticky Session | Storing Session in DB 
--|--
1 User(client) is assigned to 1 Web-server |
Load-balancer maintains the mapping between User vs which Web-server is handling that |

**Stateful Services:**

Type|Scaling strategies|Advantages|Disadvantages
--|--|--|--
Application|Stateless Service |i)Maintain session in a distributed session storage.<br>ii)As its stateless(no sticky sessions), we can easily auto-scale<br>|
Application|Auto-scaling|i)Reduces latency,<br>ii)Node failures<br>

**Stateless Services:**

Type|Scaling strategies|Advantages|Disadvantages
--|--|--|--
DB or Cache |Stateless Service|

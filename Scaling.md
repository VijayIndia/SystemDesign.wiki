# Scaling Types:<br>

Data|Horizontal Scaling|Vertical Scaling|Hybrid Scaling(Diagonal Scaling)
---|---|---|--
Traffic type| High|Low|--
When traffic increases| Increasing pods count<br>| Increasing Hardware resources<br>|Increasing both Pods count and Hardware resources
Disadvantages||i)Hardware capacity is limited<br>ii)Doesn't support failover and redundancy(duplicates)<br>||

# Load Balancer:<br>

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;i)User calls GeoDNS(DNS),it will provide the nearest Public IP address of Load balancer directly.<br> 
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;ii)Web servers internally uses Private IP's. Load balancer will invoke these private Ips <br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;iii)Load Balancer uses Webserver pool to choose the webserver to send the data<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;iv)Webserver needed to be added and removed from that Webserver pool<br>

<img src=https://github.com/user-attachments/assets/35f97fb4-c3a0-4705-9345-39049043d468 width="1000" height="500">

# Deployment Types:

Deployment Types|Usage
--|--
Blue-green Deployment | Have 2 different envs,<br> &nbsp;&nbsp;&nbsp;i)Blue env is stable,<br> &nbsp;&nbsp;&nbsp;ii)Green env is new version to be deployed<br> Blue and Green env will have equal number of pods, when green is succesfull we will have 100% traffic switch<br>
Canary Deployment | Gradual deployment 5->10->15->..->100


**Availability:**

i)'Erlang' language uses Hot loads (similar to Intellij Hot-swaps),where when a code change is done,we don't require any restart<br>

# Retry Mechanism:

i)Thundering Herd Problem - Too many requests which are sent for retry are awakend at the same time.To avoid this problem we use Exponential backoff algorithm , so every request sent for retry will be invoked at a different interval.<br>
ii)

# Best Practices :

i) For highly available systems we try to achieve 99.999% (atleast 99 to 100 %) <br>
ii) Needed to do Capacity calculation for QPS, peak QPS, storage, cache, number of server <br>

# Q & A:

1)How to avoid failover and redundancy in Webserver:
      i)Have multiple webservers
6)Diff between Web server and application server <br>
7)Design Load balancer for Stateful application<br>


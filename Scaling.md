# Scaling Types:<br>

i)Horizontal Scaling - Increasing Pods count<br>
ii)Vertical Scaling  - Increasing Hardware resources<br>
iii)Hybrid Scaling(Diagonal Scaling) - Increasing both Pods count and Hardware resources<br>

# Load Balancer:<br>
<img src=https://github.com/user-attachments/assets/35f97fb4-c3a0-4705-9345-39049043d468 width="1000" height="500">

# Best Practices with Scaling 

**Stateful Services:**

Type|Scaling strategies|Advantages|Disadvantages
--|--|--|--
Application|Stateless Service |i)Maintain session in a distributed session storage.<br>ii)As its stateless(no sticky sessions), we can easily auto-scale<br>|
Application|Auto-scaling|i)Reduces latency,<br>ii)Node failures<br>

**Stateless Services:**

Type|Scaling strategies|Advantages|Disadvantages
--|--|--|--
DB or Cache |Stateless Service|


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

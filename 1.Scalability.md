# Horizontal Scaling :
 
   We needed to choose Horizontal Scaling always<br>
  
  |Pros|Cons|
  |--|--| 
  |i)Easier to Scale up and Scale down without down time<br> |i)Requires Distributed handling|
  |ii)Reduces usage Cost<br> | Needed to maintain Load balancer & zookeeper|
  |iii)Avoids Single point of failure |ii)Needed to identify failure nodes|

# Load Balancer : 

  &nbsp;&nbsp;&nbsp;* Load Balancer Primary purpose is distribute traffic evenly but it has multiple purposes<br> 
       &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;i)Stopping DDos attack by Rate limiting<br>
       &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;ii)

  &nbsp;&nbsp;&nbsp;* Load Balancer works in Layer 4 and Layer 7<br>
   |Layer 4 |Layer 7|
   |---|---|
   |TCP and UDP level|Http level|
   |Its in Network layer|Its in Application layer|
   |Redirects based on general principles|Redirects based on url or Http headers|
   |Its faster|Its slower|
   |**"we use Layer4 in our companies"** because we wanted LB only as pass-through layer and avoids LB scaling concerns and lets the app control business logics such as message skipping & metric logging|N/A|

# Horizontal Scaling Deployment Types : 

Deployment Types|Usage
--|--
Blue-green Deployment | Have 2 different envs,<br> &nbsp;&nbsp;&nbsp;i)Blue env is stable,<br> &nbsp;&nbsp;&nbsp;ii)Green env is new version to be deployed<br> Blue and Green env will have equal number of pods, when green is succesfull we will have 100% traffic switch<br>
Canary Deployment | Gradual deployment 5->10->15->..->100

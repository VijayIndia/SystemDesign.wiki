# How does Front End Pages loads data:<br>

&emsp;&emsp;&emsp;&emsp;i)CDN (Content-Delivery Network)<br>
&emsp;&emsp;&emsp;&emsp;ii)Serverless - Lambda<br>

CDN|Serverless|
--|--|
i)Its cheap|i)Its Expensive
ii)Its suited for static webpage i.e for static contents like videos,images|ii)Its suited for Dynamic Webpage
iii)Internal Working of CDN : We will have a public folder where our files will be present and CDN network will constantly monitor that folder , if there is a change in that folder like file is modified or newly added, CDN will reflect that change and distribute it across CDN network.<br><br>Ex: AWS S3 - we can create public folder with contents like text,Description,Images,Videos<br> |
Ex: CDN - AWS Cloud Front,Akamai<br>|Ex: Dynamic Inventory data - Serverless

**Hybdird solution:**<br>
  &emsp;&emsp;&emsp;&emsp;As CDN and Serverless each has its advantages/disadvantages , so we are gonna use a hybrid solution including CDN and Serverless.<br>
         &emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;i)CDN -> Static Data<br>
 &emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;ii)Serverless -> Dynamic Data<br>

# How does DNS Server works :<br>
&emsp;&emsp;&emsp;&emsp;User ---> Web --> DNS --> Godaddy or Aws Route 53 (DNS server)

# How to Debug an issue :<br>

&emsp;&emsp;&emsp;&emsp;i)Logging and Monitoring - AWS CloudWatch<br>
&emsp;&emsp;&emsp;&emsp;ii)Observalibity & Anamoly detection(Graph) - Google Analytics,Tableau<br>
&emsp;&emsp;&emsp;&emsp;iii)Having a backup for every service<br>

# What are the metrics to measure things before choosing:<br>

&emsp;&emsp;&emsp;&emsp;i)Fidelity<br> 
&emsp;&emsp;&emsp;&emsp;ii)Simplicty<br> 
&emsp;&emsp;&emsp;&emsp;iii)Cost Effectiveness<br> 

# General Questions to ask :<br>

&emsp;&emsp;&emsp;&emsp;i)Should we move to Microservices.<br>
&emsp;&emsp;&emsp;&emsp;ii)Are we good to use Python or Java, as its easy to hire developers.<br>
&emsp;&emsp;&emsp;&emsp;iii)Whether this programming language is slower than the other programming language ?If we use a slower programming language then we needed to spend a lot on cloud cost<br>

# Reducing Cost :<br>

&emsp;&emsp;&emsp;&emsp;i)When using AWS serverless architecture, Inorder to reduce cost, the possible options are <br>
               &emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;a)Switching to a low-cost different service provider(Ex: Google) or <br>
               &emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;b)migrating from serverless to server maintenance by us<br>
 


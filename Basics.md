Front End Pages can be loaded in<br>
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

i)Local Machine or Cloud Service provider 
ii)
i)Server or Serverless 


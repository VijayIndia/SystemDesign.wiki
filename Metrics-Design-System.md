# Functional Requirements : 

       i)Do we needed to support Short lived jobs such as Batch jobs which completed in 30s <br>

# Non-Functional Requirement : 

# Core Design :

## Overall Architecture:

<img width="634" height="773" alt="Screenshot 2026-02-28 at 2 10 21 PM" src="https://github.com/user-attachments/assets/e8e9153b-30f3-4397-82ba-79a35ed3e9cd" />

## i)Pull model:
        This is the primary and its used for long running jobs<br>
&nbsp;&nbsp;&nbsp;a)It uses service discovery to identify pods/apps which are running by getting the list from Kubernetes.It doesn't update this list in real-time instead fetches every 30 or 60 seconds as we dont need to maintain consistency<br>
&nbsp;&nbsp;&nbsp;b)Prometheus Server can pull at the pace to avoid backpressure it wants rather than multiple clients dictating the phase<br>
&nbsp;&nbsp;&nbsp;c)It knows whether the client is reachable or not <br>
&nbsp;&nbsp;&nbsp;d)Its localhost:8080/metrics<br>


## Push gateway model:

       This is the secondary and its used for Shorter jobs which completes before the pull frequency . For ex if the job completes in 20 s,whereas prometheus pulls every 60 s then when prometheus is pulling the job itself wouldn't exist<br>
 &nbsp;&nbsp;&nbsp;a)

## It also stores data similar to Cassandra 

&nbsp;&nbsp;&nbsp;i)Temp write in RAM(Memory) + WAL for crash prevention<br>
&nbsp;&nbsp;&nbsp;ii)It combines the data in RAM for 2 hrs, flushes the data write to Disk as Sequential Write, but the only difference is it writes in 2 hr TSDB blocks and those 2hr blocks are merged together later and form a bigger 24hr block or so<br>
&nbsp;&nbsp;&nbsp;iii)

## PromoQL: 

&nbsp;&nbsp;&nbsp;i)Counter<br>
&nbsp;&nbsp;&nbsp;ii)Gauge<br>
&nbsp;&nbsp;&nbsp;iii)Histogram<br>
&nbsp;&nbsp;&nbsp;iv)Summary - This is special , its same as Histogram but calculated at Prometheus Client and its used when we wanted accurate details<br>

Histogram | Summary
--|--
Same logic|Same logic
Its calculated at server side|Its calculated at client side
Data is inaccurate | Data is accurate
Its inaccurate because all the data is not stored in server side , instead we have buckets which maintains only count , but the actual value is not sent<br>&nbsp;&nbsp;&nbsp;<50ms - 1 (count),<br>&nbsp;&nbsp;&nbsp;>50ms and <60 ms - 5,<br>&nbsp;&nbsp;&nbsp;>60 ms and <80 ms - 3<br>Lets say the actual value is 55ms instead of considering that value we will consider as >50ms and <60ms bucket, graffana will choose a random value between those values|It calculates the exact value on client side and sends it to the server<br>


 
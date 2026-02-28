# Functional Requirements : 

       i)Do we needed to support Short lived jobs such as Batch jobs which completed in 30s <br>

# Non-Functional Requirement : 

# Core Design :

## i)Pull model:
 
&nbsp;&nbsp;&nbsp;a)It uses service discovery to identify pods/apps which are running by getting the list from Kubernetes.It doesn't update this list in real-time instead fetches every 30 or 60 seconds as we dont need to maintain consistency<br>
&nbsp;&nbsp;&nbsp;b)Prometheus Server can pull at the pace to avoid backpressure it wants rather than multiple clients dictating the phase<br>
&nbsp;&nbsp;&nbsp;c)It knows whether the client is reachable or not <br>
&nbsp;&nbsp;&nbsp;d)
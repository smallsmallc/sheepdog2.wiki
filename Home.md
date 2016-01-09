# Purpose
* Build a fully usable distributed block storage for VMs, like aws EBS, using the experience from real Public and Private Cloud System.
* It's able to support a cluster containing thousands of nodes theoretically. But it's focused on 200 nodes level of cluster currently, because it's more reasonable to maintain multiple small clusters in real cloud system. Like 25 clusters, each cluster contains 200 nodes, totally 25 * 200 = 5000 nodes.

# Example
A cluster of 200 nodes, each node contains 20TB disks. Average block device size is 128GB. Total 10666 block devices, 65,536,000 chunks.

# General Ideas
## A master group
1. A master group consists of 3 or 5 nodes, master-slave mode. The master of them provides service. 
2. Store following data:  
File management data in local disks.  
Super-meta data(meta of meta) in local disks like zookeeper(about 21MB for 200 nodes).  
Temporary chunk management data in memory(several GBs for 200 nodes)  
3. Provide following service: 
Chunk management service.   
File tree service.  
File super-meta data management service.  
File session service with 1 min heartbeat from clients.  

**Notes: **This master group is a single failure point. It's fine because it keeps very lightweight and has very high usability.   
If masters are gone, the whole system can still provide normal service for quite a long time, long enough for masters restored. 
# Purpose
1. Start from sheepdog and make massively changes to build a fully usable distributed block storage for VMs, like aws EBS, using the experience from real Public and Private Cloud Storage System.
2. High performance, usability, availability and safety. No critical single failure, 3 copy storage.
3. It's able to support a cluster containing thousands of nodes theoretically. But it's focused on 200 nodes level of cluster currently, because it's more reasonable to maintain multiple small clusters in real cloud system. Like 25 clusters, each cluster contains 200 nodes, totally 25 * 200 = 5000 nodes.

# Example
A cluster of 200 nodes, each node contains 20TB disks.  
Average block device size is 128GB.  
Total 10666 block devices, 2MB chunk, 2,097,152,000 chunks.

# General Ideas
## A lightweight master group
1. A master group consists of 3 or 5 nodes, Paxos protocol, master-slave mode. The master of them provides service. 
2. Store following data:  
File management data in local disks.  
Super-meta data(meta of meta) in local disks like zookeeper(about 21MB for 200 nodes).  
Temporary chunk management data in memory(several GBs for 200 nodes).  
3. Provide following service:   
Lightweight Chunk management service.   
Resource management service.  
File tree service.  
File super-meta data management service.  
File session service with 1 min heartbeat from clients.  (This is only single failure point that matters, will fix later)

**Notes**:This master group is a single failure point. It's fine because it keeps very lightweight and has very high usability. If masters are gone, the whole system can still provide most service for quite a long time, long enough for masters restored.   
**Currently File session service is a single failure point, will fix later.**

## Heavy client
1. Create a file session from master and maintain it through heartbeat to master.
2. Load file-meta from chunkserver according to super-meta from master.
3. Manage file-meta by self.

## Chunkserver
1. Local chunk management service.
2. Local resource management service.
3. Data replication module.  

# Mechanism
## Version control
1. Each chunk has 3 copies, and each copy has a version number.
2. Data consistency relies on version.

# Global Techs
1. Like GFS, master-client-chunkserver;
2. 2MB chunk to increase small data range concurrent;
3. Lightweight master, 2 level meta-data, most meta-data stores in data nodes;
4. Independent meta data for each file;
5. File lock dependents on meta data;
6. Lazy delete; 
7. RPC with Google Protocol Buff;
8. Network with libev;
9. Linux aio;
10. Coroutine thread pool;
11. CGroup;
12. Docker; 
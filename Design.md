# Purpose
1. Start from sheepdog and make massively changes to build a fully usable distributed block storage for VMs, like aws EBS, using the experience from real Public and Private Cloud Storage System.
2. High performance, usability, availability and safety. No critical single failure, 3 copy storage.
3. It's able to support a cluster containing thousands of nodes theoretically. But it's focused on 200 nodes level of cluster currently, because it's more reasonable to maintain multiple small clusters in real cloud system. Like 25 clusters, each cluster contains 200 nodes, totally 25 * 200 = 5000 nodes.

# Example
A cluster of 200 nodes, each node contains 20TB disks.  
Average block device size is 128GB.  
Total 10666 block devices, 2MB chunk, 2,097,152,000 chunks.

# General Ideas
## Highlights
1. Like GFS, master-client-chunkserver;
2. High performance with high robustness, no single failure point;
2. 2MB chunk to increase small data range concurrent;
3. Lightweight master, 2 level meta-data, most meta-data stores in data nodes;
4. Independent meta data for each file and stored in data nodes;
5. File lock dependents on meta data;
6. Event driven(hardware failure, etc.);
7. Lazy action(data recovery, data deletion, etc.);  
8. Hide many kinds of system burst(network, cpu, disk);   

## A lightweight master group
1. A master group consists of 3 or 5 nodes, Paxos protocol, like zookeeper, master-slave mode(1 primary, 2 secondaries). The primary master provides service. 
2. Store following data:  
File management data in local disks.  
Super-meta data(meta of meta) in local disks like zookeeper(about 21MB for 200 nodes).  
Temporary chunk management data in memory(several GBs for 200 nodes).  
3. Provide following service:   
Lightweight Chunk management service.   
Resource management service(Chunkserver, disk, etc.).  
File tree service.  
File super-meta data(meta location info) management service.  

**Notes**:This master group looks like a "single failure point". It's fine because it keeps very lightweight and has very high usability. If masters are gone, the whole system can still provide most service for quite a long time, long enough for masters restored. The client and chunkserver won't access master at most of the time.

## Heavy client
1. Create a file session from master and maintain it through heartbeat to session.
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

## File lock service relies on file meta data
1. Each file has a meta data, and it's stored in normal chunks with 3 copies in chunkserver.
2. To avoid Split Brain Problem, a file session/lock data stores in file meta data.
3. Two file open modes: read-only and read-write. Only one read-write client at one time for single file.
4. To open the file, send request to master firstly. A file session will be created by master for this client.
5. The file session is maintained by client through 1 min heartbeat from client to 3 copies of file session to keep session alive.
6. Once any change happens in 3-copy session not triggered by current client, the master will be included to ensure only 1 client owns the write-only file lock.

# Global Techs
1. RPC with Google Protocol Buff;
2. Network with libev;
3. Linux aio;
4. Coroutine thread pool;
5. CGroup;
6. Docker; 
7. Tcmalloc for memory;
8. Dynamic configuration;
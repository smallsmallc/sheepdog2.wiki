# Purpose
Increase consistency and decrease write latency inside Chunkserver.

# General Idea
1. Inside a Chunkserver, there are several disks. We reserve one or two whole disks or even SSDs as a journal disk.
2. At most of time, the journal disk only serves the append only write requests without any read or random write. Each write request will be packed as a log entry before written into journal disk. In this way, the journal disk can achieve the highest throughput, lowest latency and high consistency(as it is a log file system).  
3. For each write request, there will be 3 writes happening parallel: one into memory, one into journal disk and one into data disk. The write request is returned once either disk writes succeed. The memory will be released after disk writes are over.
4. If the data fails to be written into data disk and data in memory is also lost, the background process will read data from journal disk and write into data disk.
5. If the memory is not enough, new write request will be written into journal disk directly. And the background process will transfer it into data disk.

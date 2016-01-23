# Purpose
Thread Pool and Network layer is the key to the high performance of a distributed storage system.
This system will start building from the thread pool model and network layer.

# Properties
1. Based on libev, RPC, Google Protocol Buff;
2. Thin architecture, not like thrift;
3. Coroutine thread pool;
4. Built-in Performance profiling tool;
5. Dynamic configuration;

# Solutions
1. Remove redundant codes from libev, fully focus on epoll mechanism and socket IO.
2. Integrate libev with coroutine thread pool.

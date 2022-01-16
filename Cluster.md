Kvrocks provides two way to implement cluster.

# Pre-sharding
You can deploy multiple replication group, and use a proxy to route requests, like twemproxy solution. And use sentinel for failure-tolerant.

# Redis cluster mode
Please see

https://github.com/KvrocksLabs/kvrocks/issues/219

https://github.com/KvrocksLabs/kvrocks/pull/302
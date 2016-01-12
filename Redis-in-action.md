### 0.配置详解

[Redis配置文件详解](http://blog.csdn.net/neubuffer/article/details/17003909)

### 1. Some Command


**ZREVRANGEBYSCORE** myzset +inf -inf   //此命令max在前边


**info commandstats**:The commandstats section provides statistics based on the command type, including the number of calls, the total **CPU time** consumed by these commands, and the **average CPU consumed** per command execution.
For each command type, the following line is added:
cmdstat_XXX:calls=XXX,usec=XXX,usecpercall=XXX

只需要简单地执行 CONFIG RESETSTAT 命令就可以重置，这样你就可以得到一个全新的统计结果。

### 2.redis的过期设置

expire EXPIREAT PEXPIRE PEXPIREAT 都可设置过期，但这些都是对单个key生效，如果想对集合中的某些key进行过期设置就无能为力了，可以考虑用sortedsort进行维护，其score设置为要过期的时间，然后单起一个后台线程，zrangebyscore 找到过期的key值，然后进行删除操作

### 3. Sharding 分片到一个结点上

对于某些数据如果分散到多个结点上，将很难操作，可以通过客户端进行分片。

{user:123}:name {user:123}:age 则取花括号中的值作为分片的key，这样可以保证 user:123的key都在一个结点上，便可以进行 hmget等操作了 
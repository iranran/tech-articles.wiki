### 0.配置详解

[Redis配置文件详解](http://blog.csdn.net/neubuffer/article/details/17003909)

### 1. Some Command


**ZREVRANGEBYSCORE** myzset +inf -inf   //此命令max在前边


**info commandstats**:The commandstats section provides statistics based on the command type, including the number of calls, the total **CPU time** consumed by these commands, and the **average CPU consumed** per command execution.
For each command type, the following line is added:
cmdstat_XXX:calls=XXX,usec=XXX,usecpercall=XXX

只需要简单地执行 CONFIG RESETSTAT 命令就可以重置，这样你就可以得到一个全新的统计结果。

### . Sharding 分片到一个结点上

对于某些数据如果分散到多个结点上，将很难操作，可以通过客户端进行分片。

{user:123}:name {user:123}:age 则取花括号中的值作为分片的key，这样可以保证 user:123的key都在一个结点上，便可以进行 hmget等操作了 
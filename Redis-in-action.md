### 1. Some Command

**info commandstats**:The commandstats section provides statistics based on the command type, including the number of calls, the total **CPU time** consumed by these commands, and the **average CPU consumed** per command execution.
For each command type, the following line is added:
cmdstat_XXX:calls=XXX,usec=XXX,usecpercall=XXX

### . Sharding 分片到一个结点上

对于 list set zset等聚合结构，如果分散到多个结点上，将很难操作
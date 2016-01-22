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

### 5.原子性

redis是单线程运行的，对于单条语句具有原子性。对于多个客户端并发执行时，不保证顺序性了，可以通过redis提供的事务（MULTI, EXEC, DISCARD and WATCH）。对于事务操作，尽量在时间上要花费少，否则影响其它客户端，单线程的哟。另外可以通过lua script进行扩展，可以将多条语句封装在lua里面，相当于执行一条语句，具有原子性，从而去掉事务，另外也减少与客户端的往返次数，减少开销。

### 4. 工作中的几个应用场景

* 计数器： 可以用redis做为发号器，为了保证分表数据库的id连续性可以使用redis进行计数。

* 分布式锁：利用redis的原子性，可以结合setnx pexpired psetex组合实现一个简易的分布式锁

* 排行榜：存储表情包下载次数，选用sorted set结构，支持排序，下载次数当做score

* 消息队列：延迟更新，我们将数据先存redis，然后将id保存到队列中,由单独的后台线程进行数据处理，再保存到数据库中。

### 5.分布式锁的简单实现

```
//lock 的 lua脚本
String script = 
"if redis.call('exists', KEYS[1]) == 0 then "+
"     return redis.call('psetex', KEYS[1], unpack(ARGV))"+
"end;"


//unlock的 lua脚本
"if redis.call('get', KEYS[1]) == ARGV[1] then"+
    "return redis.call('del', KEYS[1]) or true"+
"end;"
``` 
整体思路：

加锁时首先检查lockedkey是否被设置，未设置的则将设置该lockedkey的过期时间，其值设置为要过期的时间值，这个值要在对象中保存，解锁时会使用。

解锁时首先获取lockedkey是否存在，存在以下几种情况：

1. 其值等于lockedkey中设置的值，正常删除即可释放锁

1. 不存在的话可能是任务执行时间过长，超过加锁的超时时间，锁自动释放了

1. 存在但不等于lockedkey中设置的值，此种情况无需做任何操作

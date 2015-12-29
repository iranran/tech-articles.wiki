经典面试题目，也是通过代码发现他们之间的区别及联系

* **类的定义**

```
public class HashMap<K,V>   extends AbstractMap<K,V>  
                           implements Map<K,V>, Cloneable, Serializable
public class Hashtable<K,V> extends Dictionary<K,V>   
                           implements Map<K,V>, Cloneable, java.io.Serializable
public class ConcurrentHashMap<K, V> extends AbstractMap<K, V>  
                           implements ConcurrentMap<K, V>, Serializable
```

* **功能**

都是实现key到value的映射

* **对 null Object的处理**

 HashMap的key、value都可以是null,类中定义了putForNullKey(V value)方法来存储null key，将其放在table数组的0索引下

 Hashtable的key、value都不可以是null,put方法如果key或者value是null的话则抛出NullPointerException异常

 ConcurrentHashMap 同Hashtable一样

* **线程安全**

 HashMap线程不安全，可以通过Collections.synchronizedMap(Map)，返回一个SynchronizedMap来实现线程安全，通过源码可以看到实际上就是SynchronizedMap装饰了原始的Map操作，在操作之前都要通过synchronized (mutex)进行同步处理。Collections中还有SynchronizedSet、SynchronizedList等同步集合的实现，原理一样。

 Hashtable线程安全，每个操作方法前都有synchronized修饰

 ConcurrentHashMap也是线程安全，但是它是分段加锁的，效率上要远高于Hashtable，它的读操作是不加锁的。

* **有趣的问题**

[HashMap多线程死循环问题](http://blog.csdn.net/xuefeng0707/article/details/40797085)

[HashMap的工作原理](http://www.importnew.com/7099.html)
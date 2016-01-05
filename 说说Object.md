### 1.Object - the root of the class hierarchy

　　位于java.lang包中，Object类是类层次结构的根，Java中所有的类从根本上都继承自这个类。我们定义的每一个类都显示或者隐示的继续了Object。

### 2.toString
```java
    public String toString() {
        return getClass().getName() + "@" + Integer.toHexString(hashCode());
    }
```

Returns a string representation of the object,返回一串用来代表此对象的字符串。默认返回的是类名字@hashcode的二进制字符串，这个值一般来说没有太大意义，所以建议每个类重写此方法来满足自己的需求。

调用System.out.println()时，会自动调用对象的toString()方法，打印出引用所指的对象的toString()方法的返回值。
如System.out.println(new HashMap()); 和 System.out.println(new HashMap().toString()); 是一样的。原因可以看看代码，如果传的Object最终也要调用toString方法转化成字符串进行打印。另外扯一句System.out.print的相关方法都是同步的，如果程序中大量打印还是有性能损耗的。 
```java
    public void println(Object x) {
        String s = String.valueOf(x);
        synchronized (this) {
            print(s);
            newLine();
        }
    }
    
    public static String valueOf(Object obj) {
        return (obj == null) ? "null" : obj.toString();
    }
```
### 3.equals
```
    public boolean equals(Object obj) {
        return (this == obj);
    }
```

判断其它对象是否与本对“相等”，而“==”运算符判断两个引用是否指向同一个对象，Object的原始实现这两个比较结果是一样的。但是如果子类重写此方法时如果 x.equals(y) ,x==y不一定成立。

equals具有如下特性：

> * It is reflexive(自反性): for any non-null reference value x, x.equals(x) should return true.
> * It is symmetric(对称性): for any non-null reference values x and y, x.equals(y) should return true if and only if y.equals(x) returns true.
> * It is transitive(传递性): for any non-null reference values x, y, and z, if x.equals(y) returns true and y.equals(z) returns true, then x.equals(z) should return true.
> * It is consistent(一致性): for any non-null reference values x and y, multiple invocations of x.equals(y) consistently return true or consistently return false, provided no information used in equals comparisons on the objects is modified.
> * For any non-null reference value x, x.equals(null) **should** return false.

最后一条是约定，当然你重写时可以违反此约定也是可以的，如 equals(){return true;}。

### 4.hashcode

返回一个对象的hash值，此方法主要使用在哈希表数据结构的相关类上，如：HashMap、Hashtable、HashSet等。

hashCode的一般性契约如下：

1. 在程序执行期间，只要equals方法的比较操作用到的信息没有被修改，那么对这同一个对象调用多次，hashCode方法必须始终如一地返回同一个整数。
1. 如果两个对象根据equals方法比较是相等的，那么调用两个对象的hashCode方法必须返回相同的整数结果。
1. 如果两个对象根据equals方法比较是不等的，则hashCode方法不一定得返回不同的整数。也就是说，两个对象用equals()方法比较返回false，它们的hashCode可以相同也可以不同。但是，应该意识到，为两个不相等的对象产生两个不同的hashCode可以改善哈希表的性能。

### 5.hashcode and equals

hashcode有什么用呢，其实主要用在散列集合中，它与equals判断两个key是否相等。下面是HashMap中的一段代码
```java
        transient Entry<K,V>[] table = (Entry<K,V>[]) EMPTY_TABLE;

        int hash = hash(key);
        int i = indexFor(hash, table.length);
        for (Entry<K,V> e = table[i]; e != null; e = e.next) {
            Object k;
            if (e.hash == hash && ((k = e.key) == key || key.equals(k))) {
                //省略......
                return oldValue;
            }
        }
```

第一步通过hashcode找到在table中位置，再遍历链表根据hashcode和equals找到对应的结点。具体说明可以从参考文章中体会。

### 6.wait and notify

wait and notify是成对出现的，是**两个线程**间的通信。

参考：

[浅谈Java中的hashcode方法](http://www.cnblogs.com/dolphin0520/p/3681042.html)

[sleep和wait的区别](https://github.com/iranran/tech-articles/wiki/sleep%E5%92%8Cwait%E7%9A%84%E5%8C%BA%E5%88%AB)
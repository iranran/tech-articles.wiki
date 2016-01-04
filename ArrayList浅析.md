### 1.**ArrayList是什么**

ArrayList是一个动态数组的实现，利用它可以灵活对Array进行增加、删除而不用手动进行扩容。它实现了List接口，它是基于数组实现的，本质上就是数组的加强版本。

```
public class ArrayList<E> extends AbstractList<E> 
  implements List<E>, RandomAccess, Cloneable, Serializable
```

### 2.**变量定义**
```
    /**
     * 默认的初始化容量
     */
    private static final int DEFAULT_CAPACITY = 10;

    /**
     * 初始化时共享的空数据的数组.
     */
    private static final Object[] EMPTY_ELEMENTDATA = {};

    /**
     * ArrayList的数据实际都是通过此数组进行操作，通过程序控制对数组进行动态扩容
     */
    private transient Object[] elementData;

    /**
     * 数组包含元素的个数
     * @serial
     */
    private int size;
```

### 3.**构造方法定义**
```
    /**
     * 构造一个空list，但指定了初始化容量
     */
    public ArrayList(int initialCapacity) {
        super();
        if (initialCapacity < 0)
            throw new IllegalArgumentException("Illegal Capacity: "+
                                               initialCapacity);
        this.elementData = new Object[initialCapacity];
    }

    /**
     * 构造一个空list，初始化容量为 DEFAULT_CAPACITY=10
     * 利用此构造方法，第一次add操作就要进行grow操作
     */
    public ArrayList() {
        super();
        this.elementData = EMPTY_ELEMENTDATA;
    }

    /**
     * Constructs a list containing the elements of the specified
     * collection, in the order they are returned by the collection's
     * iterator.
     *
     * @param c the collection whose elements are to be placed into this list
     * @throws NullPointerException if the specified collection is null
     */
    public ArrayList(Collection<? extends E> c) {
        elementData = c.toArray();
        size = elementData.length;
        // c.toArray might (incorrectly) not return Object[] (see 6260652)
        if (elementData.getClass() != Object[].class)
            elementData = Arrays.copyOf(elementData, size, Object[].class);
    }

```
### 4.**容量扩充**

### 5.**几个方法介绍**

### 6.**时间复杂度**

方法size、isEmpty、get、set、iterator和listIterator时间复杂度是常量时间（O(1)）,因为它们都是直接操作size、elementData而不用进行循环操作。 

The add operation runs in amortized constant time这个不知道怎么翻译，在stackoverflow.com找到一篇不错的解答。在执行add操作时普通情况下将消耗常量时间O(1)。但是当数组已满时要进行扩容，这时就要消费O(n)的时间复杂度了。

其它操作总体上来说将在线性时间内完成。

### **7.unsynchronized**

ArrayList不是线程安全的，如果要多线程访问要通过程序进行外部保证，当然你也可以通过下面的办法进行同步，通过源码可以看到实际上就是SynchronizedList装饰了原始的List操作，在操作之前都要通过synchronized (mutex)进行同步处理。

List list = Collections.synchronizedList(new ArrayList(...));

### 8.**fail-fast**


参考：

[Constant Amortized Time](http://stackoverflow.com/questions/200384/constant-amortized-time/)
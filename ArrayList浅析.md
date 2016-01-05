### 1.**ArrayList是什么**

ArrayList是一个动态数组的实现，利用它可以灵活对Array进行增加、删除而不用手动进行扩容。它实现了List接口，它是基于数组实现的，本质上就是数组的加强版本。

```java
public class ArrayList<E> extends AbstractList<E> 
  implements List<E>, RandomAccess, Cloneable, Serializable
```

### 2.**变量定义**
```java
    /** 默认的初始化容量*/
    private static final int DEFAULT_CAPACITY = 10;

    /** 初始化时共享的空数据的数组. */
    private static final Object[] EMPTY_ELEMENTDATA = {};

    /** ArrayList的数据实际都是通过此数组进行操作，通过程序控制对数组进行动态扩容。
        transient 代表序列化时此变量不进行序列化*/
    private transient Object[] elementData;

    /** 数组包含元素的个数*/
    private int size;
```

### 3.**构造方法定义**
```java
    /** 构造一个空list，但指定了初始化容量 */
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

每一次add相关操作，都要确保数组长度够用，不够用则进行扩容。

```java
     public boolean add(E e) {
        ensureCapacityInternal(size + 1);  // Increments modCount!!
        elementData[size++] = e; //将新元素添加到尾部，并对size自增
        return true;
    }

    private void ensureCapacityInternal(int minCapacity) {
        if (elementData == EMPTY_ELEMENTDATA) {//如果是空数组，则扩充到DEFAULT_CAPACITY长度
            minCapacity = Math.max(DEFAULT_CAPACITY, minCapacity);
        }

        ensureExplicitCapacity(minCapacity);
    }

    private void ensureExplicitCapacity(int minCapacity) {
        modCount++;

        //最小容量比当前数组长度还长则要进行扩容
        if (minCapacity - elementData.length > 0)
            grow(minCapacity);
    }

    //扩容的最终实现
    private void grow(int minCapacity) {
        // overflow-conscious code
        int oldCapacity = elementData.length;
        //设置新数组的容量扩展为原来数组的1.5倍
        int newCapacity = oldCapacity + (oldCapacity >> 1);

        //重新判断扩容后的newCapacity够不够，够了就直接使用newCapacity创建新数组
        if (newCapacity - minCapacity < 0)
            newCapacity = minCapacity;
        
        //检查是否到达MAX_ARRAY_SIZE，防止发生 OutOfMemoryError
        if (newCapacity - MAX_ARRAY_SIZE > 0)
            newCapacity = hugeCapacity(minCapacity);
        
        //将原来数组的值copy新数组中去， ArrayList的引用指向新数组
        elementData = Arrays.copyOf(elementData, newCapacity);
    }
```
### 5.**几个方法介绍**

```java
    public void add(int index, E element) {
        //检查是否越界 if (index > size || index < 0) 
         //throw new IndexOutOfBoundsException(outOfBoundsMsg(index));
        rangeCheckForAdd(index);
        //检查容量是否够用，并选择是否扩容
        ensureCapacityInternal(size + 1); 
        //数组复制，将index位置留空，供增加新元素使用
        System.arraycopy(elementData, index, elementData, index + 1,
                         size - index);
        //新元素放置到index处
        elementData[index] = element;
        size++;
    }

    public E remove(int index) {
        //检查是否越界 if (index >= size) 
        //throw new IndexOutOfBoundsException(outOfBoundsMsg(index));
        rangeCheck(index);
        //被修改数量，用在fail-fast使用
        modCount++;
        E oldValue = elementData(index);

        int numMoved = size - index - 1;
        if (numMoved > 0){
            //移动数组，将原有index位置元素挤出去
            System.arraycopy(elementData, index+1, elementData, index,
                             numMoved);
       }
        //list长度size自减，并且将值设置为null以便进行GC，
        //否则其值将一直引用已删除的对象不能释放
        elementData[--size] = null; 
        return oldValue;
    }
```
所有add、remove操作都是范围检查、数组复制，数组复制直接或者间接的调用native方法，这个性能要比for循环快的多，平时开发时也可以应用此方法。 写了一个测试类简单的测试System.arraycopy和普通的数组复制间的差距，在本机跑基本在7倍以上的差距。

public static native void arraycopy(Object src,  int  srcPos,
                                        Object dest, int destPos,
                                        int length);


### 6.**时间复杂度**

方法size、isEmpty、get、set、iterator和listIterator时间复杂度是常量时间（O(1)）,因为它们都是直接操作size、elementData而不用进行循环操作。 

The add operation runs in amortized constant time这个不知道怎么翻译，在stackoverflow.com找到一篇不错的解答。在执行add操作时普通情况下将消耗常量时间O(1)。但是当数组已满时要进行扩容，这时就要消费O(n)的时间复杂度了。

其它操作总体上来说将在线性时间内完成。

### **7.unsynchronized**

ArrayList不是线程安全的，如果要多线程访问要通过程序进行外部保证，当然你也可以通过下面的办法进行同步，通过源码可以看到实际上就是SynchronizedList装饰了原始的List操作，在操作之前都要通过synchronized (mutex)进行同步处理。

List list = Collections.synchronizedList(new ArrayList(...));

另外在concurrent包中有一个CopyOnWriteArrayList类，是ArrayList 的一个线程安全的变体，其中所有可变操作（add、set等）都是通过对底层数组进行一次新的复制来实现的。读不加锁写加锁，适用于读远大于写的操作，比如配置信息，基本上不会变。

### 8.**fail-fast**

ArrayList类中返回的迭代器是fail-fast的，如果list的迭代器在创建后结构再被修改，就会抛出ConcurrentModificationException。
迭代器的快速失败行为无法得到保证，因为一般来说，不可能对是否出现不同步并发修改做出任何硬性保证。快速失败迭代器会尽最大努力抛出 ConcurrentModificationException。因此，迭代器的快速失败行为应该仅用于检测 bug。

“快速失败”也就是fail-fast，它是Java集合的一种错误检测机制。当多个线程对集合进行结构上的改变的操作时，有可能会产生fail-fast机制。
```java
   private class Itr implements Iterator<E> {
        int cursor;       // index of next element to return
        int lastRet = -1; // index of last element returned; -1 if no such

        //**expectedModCount 创建迭代器时当时的被修改的数量值，这个值在迭代过程中不会变 ①** 
        int expectedModCount = modCount;

        public boolean hasNext() {
            return cursor != size;
        }

        public E next() {
             //**检查在迭代过程中是否有变动 ②** 
            checkForComodification();
            //省略......
        }

        public void remove() {
            // **检查在迭代过程中是否有变动 ②** 
            checkForComodification();

            try {
                ArrayList.this.remove(lastRet);
                cursor = lastRet;
                lastRet = -1;
                expectedModCount = modCount;
            } catch (IndexOutOfBoundsException ex) {
                throw new ConcurrentModificationException();
            }
        }

        final void checkForComodification() {
            // 如果在迭代过程中modCount有变动则抛出ConcurrentModificationException ③ 
            if (modCount != expectedModCount)
                throw new ConcurrentModificationException();
        }
    }
```

ArrayList的fail-fast机制是通过expectedModCount、modCount这两个变量实现的，expectedModCount是迭代器的内部变量不会变，初始化成modCount，而modCount是实例变量是可变化的，所有的add、remove及扩容操作都对此值进行递增，所以如果在迭代器创建之后再进行add等操作就会造成modCount != expectedModCount，从而发生ConcurrentModificationException。怎么感觉有点CAS的意思。

那如果要在迭代过程中进行remove、add操作怎么办呢，是可以的，只是要调用迭代器的相关操作。看一下Itr.remove方法，直接调用实例的remove方法：ArrayList.this.remove(lastRet)，此时modCount值是变动的，但是在执行完删除后，又进行了一次赋值expectedModCount = modCount，这样就把问题给规避掉了。



参考：

[SystemArrayCopy 和 普通的数组复制间的差距的代码验证](https://github.com/iranran/tech-articles/blob/master/src/main/java/com/tech/learning/basic/SystemArrayCopyVsCommonArrayCopy.java)

[Fail Fast 处测试用例](https://github.com/iranran/tech-articles/blob/master/src/main/java/com/tech/learning/basic/ConcurrentModificationExceptionTest.java)

[Constant Amortized Time](http://stackoverflow.com/questions/200384/constant-amortized-time/)

[聊聊并发-Java中的Copy-On-Write容器](http://ifeve.com/java-copy-on-write/)
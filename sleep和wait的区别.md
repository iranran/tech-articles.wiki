面试中常被问到的题目，现在用代码实现说明一下,区别主要有以下几点：

### 1. 持有者
sleep是Thread的静态变量，sleep的作用是让线程休眠指定的时间，在时间到达后继续执行本线程后续操作。

而wait是Object的方法，所以任何对象都可以调用wait方法。调用wait方法后调用者的线程将挂起，直到其他线程调用同一个对象的notify或者notifyAll方法才会继续执行本线程后续操作。wait属于两个线程间的交互。

### 2. 同步锁是否释放
sleep会一直持有同步锁，继续占用CPU资源。

而wait会释放掉同步锁，使得其他线程可以使用同步控制块或者方法。想想也是如果不释放同步锁那么谁来notify它呢。

### 3.与synchronized搭配使用
wait，notify和notifyAll只能在同步控制方法或者同步控制块里面使用，否则报告java.lang.IllegalMonitorStateException异常。

而sleep可以在任何地方执行。

### 4.网上错误观点
 sleep必须捕获异常

 public static native void sleep(long millis) throws InterruptedException;

 而wait不需要捕获异常，这个是不对的

 public final native void wait(long timeout) throws InterruptedException;

 notify、notifyAll倒是不用捕获异常的

code:https://github.com/iranran/tech-articles/blob/master/src/main/java/com/tech/learning/thread/SleepAndWaitExample.java
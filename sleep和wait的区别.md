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

其实最简单的办法就是读源代码的注释就ok了

wait说明：
```
Causes the current thread to wait until either another thread invokes the java.lang.Object.notify() method or the 

java.lang.Object.notifyAll() method for this object, or a specified amount of time has elapsed. 

The current thread must own this object's monitor. 

This method causes the current thread (call it T) to place itself in the wait set for this object and then to relinquish 

any and all synchronization claims on this object. Thread T becomes disabled for thread scheduling purposes and lies 

dormant until one of four things happens: 

Some other thread invokes the notify method for this object and thread T happens to be arbitrarily chosen as the thread to 

be awakened. 

Some other thread invokes the notifyAll method for this object. 

Some other thread interrupts thread T. 

The specified amount of real time has elapsed, more or less. If timeout is zero, however, then real time is not taken into

 consideration and the thread simply waits until notified. 

The thread T is then removed from the wait set for this object and re-enabled for thread scheduling. It then competes in 

the usual manner with other threads for the right to synchronize on the object; once it has gained control of the object, 

all its synchronization claims on the object are restored to the status quo ante - that is, to the situation as of the 

time that the wait method was invoked. Thread T then returns from the invocation of the wait method. Thus, on return from 

the wait method, the synchronization state of the object and of thread T is exactly as it was when the wait method was 

invoked. 

A thread can also wake up without being notified, interrupted, or timing out, a so-called spurious wakeup. While this will 

rarely occur in practice, applications must guard against it by testing for the condition that should have caused the 

thread to be awakened, and continuing to wait if the condition is not satisfied. In other words, waits should always occur 

in loops, like this one: 

     synchronized (obj) {
         while (<condition does not hold>)
             obj.wait(timeout);
         ... // Perform action appropriate to condition
     }
 
If the current thread is interrupted by any thread before or while it is waiting, then an InterruptedException is thrown.

 This exception is not thrown until the lock status of this object has been restored as described above. 

Note that the wait method, as it places the current thread into the wait set for this object, unlocks only this object;

 any other objects on which the current thread may be synchronized remain locked while the thread waits. 

This method should only be called by a thread that is the owner of this object's monitor. See the notify method for a 

description of the ways in which a thread can become the owner of a monitor.
```

sleep说明：
```
Causes the currently executing thread to sleep (temporarily cease execution) for the specified number of milliseconds, 

subject to the precision and accuracy of system timers and schedulers. The thread does not lose ownership of any monitors.

public static native void sleep(long millis) throws InterruptedException;
```

上代码：
```java
public class SleepAndWaitExample {

	private final Object DUMMY = new Object();
	
	private final class SleepThread extends Thread{
		public void run(){
			synchronized(DUMMY){
				try {
					System.out.println(Thread.currentThread().getName()+ " SleepThread begin " + new Date());
					Thread.sleep(10000);
					System.out.println(Thread.currentThread().getName()+ " SleepThread end " + new Date());
				} catch (InterruptedException e) {
					e.printStackTrace();
				}
			}
		}
	}
	
	private final class WaitThread extends Thread{
		private final int timeout;
		
		public WaitThread(int timeout){
			this.timeout = timeout;
		}
		
		public void run(){
			synchronized(DUMMY){
				try {
					System.out.println(Thread.currentThread().getName()+ " WaitThread begin " + new Date());
					DUMMY.wait(timeout);
					System.out.println(Thread.currentThread().getName()+ " WaitThread end " + new Date());
				} catch (InterruptedException e) {
					e.printStackTrace();
				}
			}
		}
	}
	
	private final class NotifyThread extends Thread{
		public void run(){
			System.out.println(Thread.currentThread().getName()+ " NotifyThread out synchronized " + new Date());
			synchronized(DUMMY){
				System.out.println(Thread.currentThread().getName()+ " NotifyThread begin " + new Date());
				long t0 = System.currentTimeMillis();
				while(System.currentTimeMillis() - t0 < 5000){//停顿5s
					
				}
				DUMMY.notify();
				DUMMY.notifyAll();
				System.out.println(Thread.currentThread().getName()+ " NotifyThread end " + new Date());
			}
		}
	}
	
	
	public static void main(String[] args) throws InterruptedException {
		SleepAndWaitExample saw = new SleepAndWaitExample();
		
		saw.new WaitThread(0).start();
		Thread.sleep(100);
		saw.new SleepThread().start();//此时sleep占有锁，notify无法进入同步块，直到sleep结束，释放锁
		Thread.sleep(100);
		saw.new NotifyThread().start();
		
		//测试wait(timeout),如果timeout时间到了，则进行后续操作
//		saw.new WaitThread(1000).start();
		
		
		//测试wait(timeout),如果timeout时间到了，则进行后续操作
		//但是前提是WaitThread线程可以获得锁，而此时锁被NotifyThread占用，还是要等NotifyThread结束后才能进行后续操作
//		saw.new WaitThread(1000).start();
//		Thread.sleep(100);
//		saw.new NotifyThread().start();
		
		

	}
```

code:https://github.com/iranran/tech-articles/blob/master/src/main/java/com/tech/learning/thread/SleepAndWaitExample.java
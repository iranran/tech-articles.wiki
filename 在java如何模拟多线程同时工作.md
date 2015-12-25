引子：有一次面试时面试官问在java如何模拟多线程同一个时间点开始工作，当时没想好，多线程时jvm并不保证他们的时序性，问面试官也没说。
今天看到一篇文章中用到CountDownLatch，突然间想到这个问题，这不正好可以实现吗。

常用方法如下：
```java
public CountDownLatch(int count)
public void await() throws InterruptedException
public void countDown()
public boolean await(long timeout, TimeUnit unit)

CountDownLatch类是一个同步计数器,创建对象时要传入计数器的初始值N，每调用一次countDown()方法，

计数器减1,计数器大于0 时，await()方法会阻塞程序继续执行。

可以是N个线程每个线程执行一次countDown()方法，也可以一个线程执行N次countDown()方法，

都能将基激活。另外这个方法是一锤子买卖，不能够重置count值。

```

另外还有一个同步器变量，通过count进行同步控制，这是CountDownLatch实现同步的关键所在，ReentrantLock等其它类也都用它来完成同步，具体原理可参考源代码。
```
private final Sync sync;
private static final class Sync extends AbstractQueuedSynchronizer {}
```


问题较简单直接用代码说明问题了：

```java
public class MutiThreadHappenAtSameTime {

	private static final int THREAD_COUNT = 20;
	
	public MutiThreadHappenAtSameTime(){
		
	}
	
	private final class TheThread extends Thread{
		CountDownLatch cdl;
		public TheThread(CountDownLatch cdl){
			this.cdl = cdl;
		}
		
		public void run(){
			try {
				//这可以进行一些准备操作，然后进行等待，
                                //直到所有线程的启动完成，然后所有线程一起发送请求
				this.cdl.await();
				System.err.println(new Date());
			} catch (Exception e) {
				e.printStackTrace();
			}
		}
	}
	
	
	public static void main(String[] args) throws InterruptedException {
		MutiThreadHappenAtSameTime m = new MutiThreadHappenAtSameTime();
		CountDownLatch cdl = new CountDownLatch(THREAD_COUNT);
		System.out.println(new Date());
		for(int i=0; i<THREAD_COUNT; i++){
			m.new TheThread(cdl).start();
			Thread.sleep(1000);
			cdl.countDown();
		}
	}
}
```

代码：
https://github.com/iranran/tech-articles/blob/master/src/main/java/com/tech/learning/thread/MutiThreadHappenAtSameTime.java

参考文章：
[AbstractQueuedSynchronizer的介绍和原理分析](http://ifeve.com/introduce-abstractqueuedsynchronizer/)

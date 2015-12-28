* **IO分类**

![IO脑图，来源于互联网](http://img.blog.csdn.net/20140814122633546?watermark/2/text/aHR0cDovL2Jsb2cuY3Nkbi5uZXQvYTUxMjU5MjE1MQ==/font/5a6L5L2T/fontsize/400/fill/I0JBQkFCMA==/dissolve/70/gravity/SouthEast)

**简单说明**

* **用法：**输入输出这些类大部分时间都是结合起来使用，设计模式使用的是装饰器，如：

```
FileInputStream fis = new FileInputStream(new File("file.path"));
BufferedReader br = new  BufferedReader(new InputStreamReader(fis));
```

**InputStreamReader、OutputStreamWriter**  

An InputStreamReader or OutputStreamWriter is a bridge from byte streams to character streams。

上面的代码就是将FileInputStream的字节流转成BufferedReader的字符码

* **FileReader、FileWriter**  

FileReader实现代码：

```
public class FileReader extends InputStreamReader {

    public FileReader(String fileName) throws FileNotFoundException {
        super(new FileInputStream(fileName));
    }
    public FileReader(File file) throws FileNotFoundException {
        super(new FileInputStream(file));
    }
    public FileReader(FileDescriptor fd) {
        super(new FileInputStream(fd));
    }
}
```

从源码可以看出FileReader只有构造方法，并没有自己的方法。它只是沿袭了InputStreamReader的能力，可以简化操作。

```
BufferedReader br = new  BufferedReader(new FileReader("file.path"));
```

这段代码与正面的代码实现上是一样的

```
FileInputStream fis = new FileInputStream(new File("file.path"));
BufferedReader br = new  BufferedReader(new InputStreamReader(fis));
```

* **与NIO的差异**

BIO的Stream相当于NIO的Channel，但是Stream是单向的读写是分开的，而Channel读写是一个通道
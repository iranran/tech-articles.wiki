* **IO分类**（借用别人的图片）

![IO脑图，来源于互联网](http://img.blog.csdn.net/20140814122633546?watermark/2/text/aHR0cDovL2Jsb2cuY3Nkbi5uZXQvYTUxMjU5MjE1MQ==/font/5a6L5L2T/fontsize/400/fill/I0JBQkFCMA==/dissolve/70/gravity/SouthEast)

**简单说明**

* **用法：**输入输出这些类大部分时间都是结合起来使用，设计模式使用的是装饰器，如：

```
FileInputStream fis = new FileInputStream(new File("file.path"));
BufferedReader br = new  BufferedReader(new InputStreamReader(fis));

FileOutputStream fos = new FileOutputStream(new File("file.path"));
BufferedWriter bw = new BufferedWriter(new OutputStreamWriter(fos));
```

* **InputStreamReader、OutputStreamWriter**  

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

* **Block Read**
每个Input相关的read方法，都大致如下，其中有一句是说明read是要阻塞的，直到输入可用

```
//This method blocks until some input is available.
public int read(byte b[], int off, int len) throws IOException
```

* **BufferedReader、BufferedWriter**

BufferedReader和BufferedWriter类各拥有8192字符的缓冲区。当BufferedReader从字符输入流中读取时，会先尽量从输入流中读入字符数据并置入缓冲区，而之后若使用read()方法，会先从缓冲区中进行读取。

如果缓冲区数据不足，才会再从输入流中读取数据对缓冲区进行填充，然后再进行读取操作。

使用BufferedWriter时，写入的数据并不会先输出到目的地，而是先存储至缓冲区中。如果缓冲区中的数据满了，才会进行一次写出。

* **字符串在字符流、字节流中的使用**

场景，SAXReader读取xml时提供了多种读取办法，包括read(Reader)、read(InputStream)但是没有直接提供读取xml字符串的方法，可以通过正面方法进行构造：

```
Reader reader = new StringReader(xmlstr);
InputStream is = new ByteArrayInputStream(xmlstr.getBytes("utf-8"));
```

输出流可以参考正面的代码
```
StringWriter sw = new StringWriter();
OutputStream os = new ByteArrayOutputStream();
```

* **与NIO的差异**

BIO的Stream相当于NIO的Channel，但是Stream是单向的读写是分开的，而Channel读写是一个通道


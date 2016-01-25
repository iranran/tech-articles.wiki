 /usr/local/nginx/sbin/nginx -c /usr/local/nginx/conf/nginx.conf 

   检查配置是否正确：/usr/local/nginx/sbin/nginx -t 

   平滑重启：/usr/local/nginx/sbin/nginx -s reload 


Nginx: error while loading shared libraries: libpcre.so.1解决
在有的操作系统上面,安装pcre后,安装的位置为/usr/local/lib/*pcre*
在redhat 64位机器之上有这样的情况.
在redhat 64位机器上, nginx可能读取的pcre文件为/lib64/libpcre.so.1文件.
所以在改用下面的软连接:
Shell代码  
[hadoop@SCLABHADOOP01 ~]$ ln -s /usr/local/lib/libpcre.so.1 /lib64/  


[Nginx安装与使用](http://www.cnblogs.com/jianxie/p/3990377.html)


**[ capture + proxy 实现httpclient ](http://www.tuicool.com/articles/NjAJnum)**
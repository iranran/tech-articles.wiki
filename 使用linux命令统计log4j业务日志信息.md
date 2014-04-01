**需求**

* 统计log4j业务日志中排重后的userid

**文件存储格式**

* 目录格式

     /home/readLogConfig/198-1/2014-03-31/positionDataLog.log.2014-03-31

    其中后面三部分是可变的

* 文件中内容格式

&nbsp;

    779286836       0       F1-0    120.202.47.36   2014-03-31 00:23:42

    361185092       0       Z5      114.96.217.77   2014-03-31 00:28:20

    795358522       0       F1-0    171.92.57.240   2014-03-31 00:43:41

    993922327       0       F1-0    123.79.161.109  2014-03-31 00:43:52


**linux命令**

    cat /home/readLogConfig/*/2014*/positionDataLog.log.* | awk '$1~/^([0-9])+$/{print $1}' |sort|uniq  > userids.txt
    #/home/readLogConfig/*/2014*/positionDataLog.log.* 找到所有目录下的日志文件
    #$1~/^([0-9])+  过滤第一个域只有数字才显示出来
    #{print $1} 统计userid只print $1即可
    #sort|uniq 两个命令结合进行排重，由于uniq排重认为相临的两行是重复的，而对于间隔的不认为是重复的，所以结合sort便可实现真正的排重
    #> userids.txt 最后将内容输出到userids.txt中
Resources：

[8 Linux Commands Every Developer Should Know](http://blog.jayfields.com/2012/08/8-linux-commands-every-developer-should.html)

[How To Use the AWK language to Manipulate Text in Linux](https://www.digitalocean.com/community/articles/how-to-use-the-awk-language-to-manipulate-text-in-linux)

[Common threads: Awk by example, Part 1](https://www.ibm.com/developerworks/library/l-awk1/)
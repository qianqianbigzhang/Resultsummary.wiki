Welcome to the Resultsummary wiki!
ES官网API
https://www.elastic.co/guide/en/elasticsearch/reference/current/index.html
https://www.elastic.co/guide/en/elasticsearch/client/java-api/current/index.html
https://www.elastic.co/guide/en/elasticsearch/reference/2.3/search-request-scroll.html
http://www.sojson.com/blog/85.html
http://blog.csdn.net/molong1208/article/details/50512149


util/hash/MurmurHash3: a fast, high quality hash function.
http://github.com/yonik/java_util
&
位与( & )
http://blog.csdn.net/xiaochunyong/article/details/7748713

0x0FFFFFFF
地址范围、虚拟地址映射为物理地址 以及 分页机制
http://baike.baidu.com/link?url=73hfngRRNdYbdyXgpLS-z6ogERCJKvisKPWokVjVuXrPOA6wfu2krZCxHoalMy-aRxeMlxkrNYgafzNk9QOUla
0x16进制


asm
http://asm.ow2.org/index.html

shell脚本中善于使用相对路径:灵活；
shell调用jar运行jar包；





asm:
idea  bytecode
学习一个新知识，要学会找方法，找方法就是找规律，找捷径；找方法的出发点就是一开始就给自己定位一个高目标；
BytecodeViewer.2.9.8.zip
https://github.com/Konloch/bytecode-viewer/releases


面向字节码写JAVA代码
ASMifier其实也可以认为是一个编译器，把class文件转换成java代码，
这里的java代码并不是反编译后的java代码，而是一段可以生成当前class字节数组的代码，
可能很多人会有以为，class文件到字节数组需要这么麻烦吗？我们直接读取class文件，
然后字节转换成字节数组不就搞定了么，不用这么绕一大圈的么，
关键是有时候字节码并不是存在磁盘上的，需要在内存中动态构建，如果你愿意在内存中写字节码也行。

ClassWriter cw = new ClassWriter( 0 );
FieldVisitor fv;
MethodVisitor mv;
AnnotationVisitor av0;
		
http://yangbolin.cn/2014/07/27/how-to-use-asmifier/


不常用的东西解决不常见的问题
https://yq.aliyun.com/articles/4798


public static ThreadPoolExecutor taskExecutor = new ThreadPoolExecutor(3, 3, 60L, TimeUnit.SECONDS, new ArrayBlockingQueue<Runnable>(1000),
		Executors.defaultThreadFactory(), new ThreadPoolExecutor.CallerRunsPolicy());
在 ThreadPoolExecutor.CallerRunsPolicy 中，线程调用运行该任务的execute 本身。此策略提供简单的反馈控制机制，能够减缓新任务的提交速度。
http://blog.csdn.net/longeremmy/article/details/8231184		
		
		
anylog
http://code.taobao.org/p/anylog/wiki/index/

zip压缩指定目录
zip result.zip a b c
其中，a 和 b和c都是目录；


-javaagent参数

		
		
。

DataX3.0
DataX 是一个异构数据源离线同步工具，致力于实现包括关系型数据库(MySQL、Oracle等)、HDFS、Hive、ODPS、HBase、FTP等各种异构数据源之间稳定高效的数据同步功能。
参考：
http://www.oschina.net/news/76468/datax-3-0		
			


ES中的游标在查询过程中，数据变化时，对游标的影响是什么？这部分数据会通过当前游标（满足当前查询条件）查询出来吗？
不会；
游标原理
参考：
http://lavasoft.blog.51cto.com/62575/13470
缓冲区
因为这个scroll相当于维护了一份当前索引段的快照信息，这个快照信息是你执行这个scroll查询时的快照。在这个查询后的任何新索引进来的数据，都不会在这个快照中查询到
参考：
http://www.cnblogs.com/xing901022/p/5284902.html


解析几何指借助笛卡尔坐标系，由笛卡尔、费马等数学家创立并发展。它是用代数方法研究几何对象之间的关系和性质的一门几何学分支，亦叫做坐标几何。


非堆内存分配 
    JVM使用-XX:PermSize设置非堆内存初始值，默认是物理内存的1/64；由XX:MaxPermSize设置最大非堆内存的大小，默认是物理内存的1/4。
参考：
http://blog.csdn.net/softwave/article/details/6238747


es的插件：bigdesk
看磁盘文件
File system	
参考：
http://blog.csdn.net/laigood/article/details/8193170

并发考虑如下：
1.多线程，限速（停顿），有界堵塞队列+超队列直接调用线程run方法（ThreadPoolExecutor.CallerRunsPolicy），网卡尖刺，
2.注意并发的要点：小数据包（防止网卡打满）+ 占用内存小的小对象，生命周期短的小周期对象（JVM快速释放） + 并发（提升效率） + 多机器；





iftop -i eth0
http://m.blog.csdn.net/article/details?id=50551627


求和公式 西格玛∑
2、∑的用法：
其中i表示下界，n表示上界， k从i开始取数，一直取到n,全部加起来。
∑ i 这样表达也可以，表示对i求和，i是变数

【拉格朗日方程：以用来描述物体的运动】
拉格朗日方程，因约瑟夫·路易斯·拉格朗日而命名，
是拉格朗日力学的主要方程，可以用来描述物体的运动，
特别适用于理论物理的研究。拉格朗日方程的功能相等于牛顿力学中的牛顿第二定律。
https://zhuanlan.zhihu.com/p/19742228


在一元函数中，我们已经知道导数就是函数的变化率。对于二元函数我们同样要研究它的“变化率”。然而，由于自变量多了一个，情况就要复杂的多。
偏导数反映的是函数沿坐标轴正方向的变化率。
x方向的偏导
y方向的偏导
当函数z=f(x,y)在(x0,y0)的两个偏导数f'x(x0,y0)与f'y(x0,y0)都存在时，
相关书籍
相关书籍
我们称f(x,y)在(x0,y0)处可导。如果函数f(x,y)在域D的每一点均可导，那么称函数f(x,y)在域D可导。
此时，对应于域D的每一点(x,y)，必有一个对x(对y)的偏导数，因而在域D确定了一个新的二元函数，
称为f(x,y)对x(对y)的偏导函数。简称偏导数。
参考：百度百科








Intellij IDEA是jetbrain开发的一个IDE，用于Java、Groovy、Scala等的开发
，自称是当前最智能的Java开发环境（The most intelligent IDE for Java platform），
相对于其他开发工具来说，其对于代码检视、上下文理解、cvs/ant/maven/git的支持都比较完善。

IDEA安装Scala如下：
https://plugins.jetbrains.com/plugin/?id=1347


泛型：
http://blog.csdn.net/jinuxwu/article/details/6771121/


idea
格式化import列表Ctrl+Alt+O
参考：
http://blog.csdn.net/dc_726/article/details/42784275


netty3源码分析：
在Pipeline中流转的事件分为两类，Upstream表示对Channel通知底层IO状态，Downstream表示Channel向底层提交IO请求；
底层操作系统在只能对进程虚拟空间的一片连续区域内进行IO操作，而在JVM内部，一个byte[]反应到JVM进程的虚拟空间中很可能不是连续的，
并且GC可以随意地将其移动。因为数组在JVM中是一个对象，而对象是怎样存储的依赖于具体的JVM实现。DirectBuffer是分配在JVM进程虚拟空间
（实际上是native堆）的非堆（JVM Heap）区域的一块连续存储空间，
OS内核可以直接使用它作为底层IO操作的输入输出而不需要额外的内存拷贝动作。此外，DirectBuffer不受GC影响
，不会在高负载情况下受到频繁的GC对应用线程造成的中断影响。但是它相对堆上的对象而言，创建和销毁的代价都远远高于后者。

如果使用Non-direct buffer，则每次IO的过程，都会使用一个被缓存的小的DirectBuffer对象，先将数据拷贝到后者中，
然后再进行实际的IO — 发生了数据拷贝，这正是在网络编程中所要极力避免的。因此，在频繁IO且对性能有要求的场景，
我们可以使用DirectBuffer，并在代码中缓存它以避免创建和销毁的开销。这也是对创建和销毁都非常耗资源的“重型对象”的常见处理方式，
如线程池、数据库连接池等等。

回到Netty，DirectChannelBufferFactory作为DirectBuffer的生产工厂，会在第一次请求Buffer的时候一次性分配一块较大的ByteBufferBackedChannelBuffer（默认1M），
以后每次请求都在它上面slice一块出来返回，当这块“蛋糕”被分完了，则再生产一块“大蛋糕”供使用，这样有效降低了生产DirectBuffer的次数。
相比之下，HeapChannelBufferFactory的实现就没这么多花招了，只是简单地调用ChannelBuffers.buffer或ChannelBuffers.wrappedBuffer工具方法，
最终创建一个HeapChannelBuffer返回。

SubReactor“分派事件 – Handler处理 – 分派下一次事件”这个处理过程也是串行的，只有几个Reactor是并行的，所以在 Netty3 中，
一定不要在 handler 中做耗时或者阻塞的动作，否则 IO 线程会被 block，后续连接得不到响应。会引起阻塞的动作应放在单独的线程中异步去做；

BossExecutor：执行MainReactor的线程池，虽然大部分情况下只有一个Main Reactor，即线程池中只有一个线程（通常称之为Boss Thread），但仍然通过一个线程池进行管理，
这是因为如果同一VM中存在多个Netty服务器端程序，可以把它们的Main Reactor使用的线程都集中起来到一个线程池中进行管理；

http://novoland.github.io/%E7%BD%91%E7%BB%9C/2014/07/26/Netty3%20%E6%BA%90%E7%A0%81%E5%88%86%E6%9E%90.html

写书的人按照规范来写书；不同人读，不同的理解，会有不同的收获；

具体来说，ES节点在录入数据时，如果进程由于软硬件原因崩溃，即使重新启动，一段时间内录入的数据也会丢失无法恢复。所以不适合要求数据100%不丢失的使用场景
参考：
http://www.hansight.com/blog-elasticsearch-data-loss-scenarios.html



当你从一个代码工程中获取不到新知识或者灵感的时候，并且这个工程的架构或者实现非常烂的时候，那么想要维护它，就得重构它，让他按照好的
方向去重构和发展。


 /etc/security/limits.d/90-nproc.conf
 参考：
 http://kumu1988.blog.51cto.com/4075018/1091369
   
  
开源的web框架：jeesite
netty发推送开源：zpush http://hengyunabc.github.io/  

centos运行python脚本文件：
python xxx.py
备注，xxx.py是脚本文件名字；

当我们不懂的时候，或者陌生的时候，这个时候就要问，这个时候拼的不是视野，是理解能力；当我们学会了，那么就少问，这个时候拼的是悟性
 
supervisor
http://www.tuicool.com/articles/Ejm2u2

go

兴趣从最小的小事开始；纠结于搞清楚和解决小事情，乐趣就来了。
沟通和商量以及谈判是权衡的重要法宝，舍得沟通，舍得谈判，你才能不会固守，才会变通；

需求提炼:汉语中的“要”，“不要”，“怎么实现”，这些都可以理解为需求，因为你必须要用代码实现它，就必须关注这些”字眼“

红黑树和哈希表的对比
http://www.voidcn.com/blog/ljlstart/article/p-5956660.html

es支持二级数据

spring 
AnnotationInvocationHandler

Maven是一个强大的Java项目构建工具。当然，你也可以使用其它工具来构建项目，但由于Maven是用Java开发的，因此Maven被更多的用于Java项目中。

fanout的主题，消费者无需关注exchange和routekey
因为fanout无需routkey

java优秀类库：
http://www.jianshu.com/p/ec517bb2fcfa


kafka原理：mq  ,
特性，消息存储到哪里了：内存还是磁盘
性能如何？缺点是什么？应用场景是什么？
kafka重度依赖ZK
参考：
	

协议的理解：
系统之间交互时的通信信息的数据协议：边界处要能适配各种情况，内部进行消化处理各种情况；

-XX:CMSInitiatingOccupancyFraction参数，把值调低。可以先从60%和70%开始(这个值调的越低，触发的GC次数就越多，消耗的CPU时间就越长)

原生页：Native page

没有设计的程序是混乱的；
  
程序本质：就是约定（可以是机器，也可以是下游接口，总之指的是交互的对端）好，使用一些公式（包含公式（可以理解成规律），比如数学公式但不限于此），
把它（程序）用机器可识别的代码实现；


/sbin/iptables -I INPUT -p tcp --dport 80 -j ACCEPT
参考：
http://blog.sina.com.cn/s/blog_3eba8f1c0100tsox.html



linux磁盘分区和硬盘个数怎么看？




















开源项目来源：
kafka:LinkedIn
storm:Twitter

Clojure
Lisp 

btrace
参考：
http://learnworld.iteye.com/blog/1402763


dynomite-netflix-dynamo?utm_campaign
https://github.com/Netflix/dynomite
		

systemtap btrace housemd 三个不同层次的 线上调试工具 都备份下来吧






	
ES集群中客户端有没有必要知道主节点的存在，会怎样？	


es把请求给了谁或者那个节点接收了请求或者说不同的节点类型是不是处理不同的请求，比如分片请求，比如查询请求？








rabbitMQ中的消息怎么清空？





hive如何进行表分区？
http://www.cnblogs.com/ggjucheng/archive/2013/01/03/2843393.html


分布式中间件启动模式
本地、伪分布式、分布式；
zk,hbase,hive,hadoop等；





WeakReference？
个人理解：WeakReference是和GC有关的类；

不过，由于垃圾回收器是一个优先级很低的线程，因此不一定会很快发现那些只具有弱引用的对象
http://www.cnblogs.com/skywang12345/p/3154474.html
http://puretech.iteye.com/blog/2008663


es将广播调整为单播方式；
将一个节点设置一个主分片，一个副本；但是如果一个节点挂了呢会不会有问题？
http://zhaoyanblog.com/archives/745.html


shard 的 allocate 控制
参考：https://github.com/chenryn/ELKstack-guide-cn/blob/master/elasticsearch/principle/shard-allocate.md





linux  foreground background 的理解？


thrift的使用步骤：

http://thrift.apache.org/



了解python如下：
python setup.py install





Supervisor添加开机自启动服务?
参考：http://jschu.blog.51cto.com/5594807/1699581


ES的sql  plugins安装步骤：
1.下载sql
2.将插件放到plugins目录下
3.不用重启，直接访问：http://ip:9200/_plugin/sql/ 
会出现如下错误：
nested: InvalidIndexNameException[[_sql] Invalid index name [_sql], must not start with '_']; ","status":400}
4.重启所有节点就OK了（待验证）





Ext4 文件系统?
parted
举例如下：
parted /dev/vdb1 //进入
(parted) print list //进入后，输入print list





java的回调:
1.把你的方法包装在接口A的方法method1的实现中；
2.然后把接口A传给别人；
3.别人调用A的method1，那么你的方法就被调用到了，这就是回调（不是自己调用）；

事件驱动：
就是指你可以在指定的操作事件做监听，比如操作事件write，我们可以监听它是否写完成；
netty就是一个基于事件的异步框架；


method-chaining
即Builder实现是method-chaining的一种实现形式；


微服务 + 容器 +  集群化 = 强大的计算能力；
比如storm



什么叫shutdownGracefully
graceful shutdown ensures that no tasks are submitted for <i>'the quiet period'</i>
     * (usually a couple seconds) before it shuts itself down.  If a task is submitted during the quiet period,
     * it is guaranteed to be accepted and the quiet period will start over.

linux：sed	 
将文件x中的a替换为b	 
sed -i "s/a/b/g" 文件x路径
将目录d下面有c字符的文件中的a替换为b
sed -i "s/a/b/g" ` grep "c" -lr 目录`

grep的参数r和l含义如下：
  -l, --files-with-matches  print only names of FILEs containing matches
  -r, --recursive           like --directories=recurse
  
  
linux:rdate



 
如何做到心中有数：
把大概，核心的东西了解掌握住，然后把活分下去；



ES：Sliced Scroll类型如何使用？--todo
每个Scroll请求，可以分成多个Slice请求，可以理解为切片，各Slice独立并行，利用Scroll重建或者遍历要快很多倍。
参考： https://www.elastic.co/guide/en/elasticsearch/reference/current/search-request-scroll.html


hbase分页：


hbase和hadoop的关系是什么？
Apache HBase™ is the Hadoop database, a distributed, scalable, big data store.
Just as Bigtable leverages the distributed data storage provided by the Google File System, 
Apache HBase provides Bigtable-like capabilities on top of Hadoop and HDFS.

Hbase依赖hadoop，那么依赖hadoop的什么（除了hdfs）？


hbase端口：
HMaster占用16000(工作进程)和16010(Master的web UI服务端口)
HRegionServer占用16201(工作进程)和16301(Regionserver的web UI服务)
HQuorumPeer是HBase内建zookeeper进程，默认端口2181(即zookeeper的默认配置)。如果是独立的zookeeper，进程名是QuorumPeerxxx，没有第一个字母H。
参考：
http://gold.xitu.io/entry/57981aef79bc44006654bb76


消除陌生感和距离感
消除挫败感：愈挫愈勇，谁都有第一次；


Regex Extractor Interceptor 能提供什么功能？

RECV-Q的了解？

linux的shell正则表达式？怎么查询中括号；

keep-alive?


TIME_WAIT的总结？
临时端口，ack报文





令牌桶算法？


Akka?



Actor模型？






Commons Pipeline:
This project provides a lightweight set of utilities that make it simple to implement parallelized data processing systems. Data objects flowing through the pipeline are processed by a series of independent user-defined components called Stages . A pipeline may have a number of different branches of execution, each of which is a fully qualified Pipeline in its own right.
Stages in the Pipeline
Multithreaded Processing
Event-Based Inter-Stage Communication






maven的scope之system
system

从参与度来说，也provided相同，不过被依赖项不会从maven仓库抓，而是从本地文件系统拿，一定需要配合systemPath属性使用。
参考：
http://blog.csdn.net/kimylrong/article/details/50353161




Apache MINA Project:


Apache Commons Net:

jks:


tftp:



如何快速将list中的数据进行分片，或者什么线性数据结构分片特别快？


linux命令：
${BASH_SOURCE-$0}
-h
-z
-f
shift
参考：
http://blog.csdn.net/zhu_xun/article/details/24796235


java-GC:
http://docs.oracle.com/javase/8/docs/technotes/guides/vm/gctuning/index.html



A记录：通俗来说A记录就是服务器的IP，域名绑定A记录就是告诉DNS，当输入域名的时候给你引导向设置在DNS的A记录所对应的服务器。


仅仅开启ipv4,关闭ipv6:
vi /etc/sysconfig/network
NETWORKING=yes
NETWORKING_IPV6=no







论：Rules of Thumb（经验法则）？




ASCII Table and Description
参考：http://www.asciitable.com/




trade-off：交易，权衡，交易即权衡




thrift:






NFS?怎么配置？





hadoop本地库的编译方法:
参考：http://www.ercoppa.org/posts/how-to-compile-apache-hadoop-on-ubuntu-linux.html




ssh-copy-id?



ethtool eth0          # 查看带宽
这个命令只是针对物理网卡才有效，虚拟网卡无法查看带宽；



怎么查看运行中的JVM的GC策略？











hbase如何手动Merge?
hbase.hregion.max.filesize:如何手动分裂
hbase.hregion.majorcompaction：如何手动合并？
hbase压缩和分裂相关的配置项有哪些？应该怎么配置？

删除表后，DataNode中的文件怎么清除？
1.先删除hbase的表，再用hadoop dfs -rm -r /hbase即可；其中/hbase是hbase在hdfs的根目录；
2.删除zk上面的zookeeper.znode.parent的znode或者重新指向一个新的znode ;
3.调整hbase.rootdir为一个新值；
（注意：do not manage WALs manually via HDFS.）




Compaction和codecs有什么关系？
Compaction和Region Merges有什么关系？
MemStore Flush什么时候触发？





什么情况下，RegionServer会从集群中变成Dead RegionServer?




hbase的配置说明：
http://blog.csdn.net/sole_cc/article/details/38580081


hbase日常操作收集:
http://xstarcd.github.io/wiki/Cloud/hbase_tips.html


无解的时候，细心、耐心、批判性思维是找出问题原因的杀手锏；


rabbitmq 和rocket的对比:
什么语言开发的？
基于内存还是基于文件？
基于什么协议？
推还是拉？
吞吐量？


leveldb？




Bloom Filter？





队列中的poll的理解：轮询，说到轮询就一定要有timeout，这样就顺利成章了。。。



插入有序的Java数据结构有哪些？
LinkedHashMap
ArrayList
queue?








share-nothing design paradigm:无共享设计模式
(RocketMQ的NameServer采用这种模式)




apache的cli包：
commons-cli-1.2.jar




RocketMq是一个很好的学习Java和shell集成的资源；







如何在Shell脚本命令行中传递参数:
http://www.howtoing.com/pass-command-line-arguments-in-shell-script/



RocketMQ中的订阅组和Topic的关系，订阅组和队列的关系，Topic和队列的关系？消费者和订阅组的关系？


如何设置RocketMQ中的Consumer group按照均摊方式消费消息，而不是通过广播方式消费全量数据；




如何判断是否需要RocketMQ的消息顺序性和事务性特性以及如何设置：




RocketMQ是产生是从提出问题开始的，所以提出一个好的问题，是引导能否实现创新的原始推动力：



   
RocketMQ中怎么判断是使用的广播消费还是集群消费？




RemoteBrokerOffsetStore
   


   
   







Kafka的code wiki地址如下（很多demo可供参考）：   
https://cwiki.apache.org/confluence/display/KAFKA/Index   









自动选项Vs默认选项








任何相关和洗事情都需要权衡




文件系统用途特别大，特别是以日志为中心的开源组件：
http://kafka.apache.org/documentation/#majordesignelements 中的4.3 Efficiency分析对于理解零拷贝很有帮助；






nohup
https://www.ibm.com/developerworks/cn/linux/l-cn-nohup/












论过载保护：限流和配额（Quotas）：
Why are quotas necessary?

It is possible for producers and consumers to produce/consume very high volumes of data and 
thus monopolize broker resources, cause network saturation and generally DOS other clients and 
the brokers themselves. Having quotas protects against these issues and is all the more important 
in large multi-tenant clusters where a small set of badly behaved clients can degrade user experience for the well behaved ones.
 In fact, when running Kafka as a service this even makes it possible to enforce API limits according to an agreed upon contract.
参考：http://kafka.apache.org/documentation/#majordesignelements 4.9 Quotas



CRC32 CRC的全称是循环冗余校验。


网络通讯的消息协议定义的思考：
head加上内容：Head为固定长度，head的功能包括检查数据是否正确等等；
Messages consist of a fixed-size header, a variable length opaque key byte array and a variable length opaque value byte array. 
The header contains the following fields:
A CRC32 checksum to detect corruption or truncation.
A format version.
An attributes identifier
A timestamp
参考：http://kafka.apache.org/documentation/#majordesignelements


阻塞和非阻塞：
线程上的阻塞和非阻塞就是指：在当前线程执行的代码无法往后面执行就是阻塞，否则叫非阻塞；


linux如何查看linux是否是装在实体机还是虚机？



了解概念的范围和背景：
notifyAll的理解：
notifyAll这个是针对监听同一个object的wait住线程，
而不是所有线程或者说其他object的其他线程；


多个Kafka集群能用同一个zk机器吗？

apache-camel：从问题中知道的开源组件：
搜索一些解决方案，可以尝试关注搜索apache；


编码开发分为两类：
第一类是创造，第二类是搬砖；

java手册：
http://docs.oracle.com/javase/tutorial/index.html




zookeeper动态添加机器的步骤和影响：
见个人wiki



kafka监控： kafkaoffsetmonitor
#!/bin/bash
java -cp KafkaOffsetMonitor-assembly-0.2.0.jar com.quantifind.kafka.offsetapp.OffsetGetterWeb --zk 10.168.100.223:2181 --port 9000 --refresh 10.seconds --retain 1.days


kafka丢消息吗：
配置参数就可以最大限度保证不丢：
acks=all
retries=4
如下：
properties.put( "acks","all" );
properties.put( "batch.size",16384 );//default
properties.put( "retries",4 );//0 is default


zookeeper 3.5.0支持了ZooKeeper Dynamic Reconfiguration
参考：http://zookeeper.apache.org/doc/trunk/zookeeperReconfig.html


zookeeper的客户端CuratorFrameworker的编码借鉴：
1.Builder模式的使用
2.


zookeeper的服务发现：
Service Discovery 
Service Discovery Server
Curator RPC Proxy


zookeeper的监控工具：Exhibitor
https://github.com/soabase/exhibitor/wiki/Running-Exhibitor


http://blog.csdn.net/hengyunabc/article/details/19006911



没有什么不能改变，而我仅仅需要时间即可；
颠覆：就是从改变开始，改变别人的，也改变自己的；


概念：在解决问题的过程中，为了方便交流，对一个东西统一一个定义，叫做概念；
技术实现：是对概念的实现方法；


机制：
在编程中有很多处用到这个概念的，比如zk中的恢复机制和广播机制；
概念
“机制”一词最早源于希腊文，原指机器的构造和工作原理。对机制的这一本义可以从以下两方面来解读：一是
辞海解释
辞海解释
机器由哪些部分组成和为什么由这些部分组成；二是机器是怎样工作和为什么要这样工作。
把机制的本义引申到不同的领域，就产生了不同的机制。如引申到生物领域，就产生了生物机制；引申到社会领域，就产生了社会机制。

理解机制这个概念，最主要的是要把握2点。一是事物各个部分的存在是机制存在的前提，因为事物有各个部分的存在，就有一个如何协调各个部分之间的关系问题。二是协调各个部分之间的关
车轮与铁轨
车轮与铁轨
系一定是一种具体的运行方式；机制是以一定的运作方式把事物的各个部分联系起来，使它们协调运行而发挥作用的。




算法？：




protobuf使用
1.下载和安装protoc
2.执行protoc.exe生成java代码，命令如下：







总结：把什么值放到类的属性中比较合理以及类中的属性对方法的影响：
一个类的方法定义，有的需要参数，有的不需要参数，
不需要参数的用到当前类的实例的属性，用一次？还是多次？举例：AbstractBootstrap中的initAndRegister和doBind

	
	
	





	
事件对象以及事件对象和observer pattern的关系：




Semaphore：


涉及事件编程不得不说的几个方面：







netty到底是做了什么，为什么需要netty?




netty的ByteBuff和jdk的ByteBuffer:



绑定和连接：即bind和connect各自意味着什么？


有些东西本就是不能分开来讲的：异步和事件驱动



心跳的作用是检测的目的和作用包括：
1.对端是否存活
2.保持连接（比如保持TCP连接为长连接）；



kafka如何关闭指定的Broker:




 TCP    127.0.0.1:8888         127.0.0.1:61650        ESTABLISHED     1224
 TCP    127.0.0.1:61650        127.0.0.1:8888         ESTABLISHED     9164
 上面的情况说明什么，不能说明什么？
 虽然此刻连接是建立的，仅仅表明内核没有显示调用关闭连接的操作；
 这并不能真的表示网络就是“连接的”
 
 
 
 
进入理解误区，如何判断自己进入误区




 
 
 kafka是如何写分区的：是均衡写分区的吗？
 
 
 
 
从旧处，读出新意，否则白读 



生成者消费者需要关注三个重要的点：
1.生产和消费做到同步，
2.另一个更重要的点是有一个临界条件来决定啥时候释放锁（即生产和消费的临界条件，如果不设置，就可以理解为锁释放那一刻就是这个条件
不过有两个而已，一个是生产者释放锁的那一刻，一个是消费者释放锁的那一刻）；
3.临界条件的修改是同步的；

实现“共享对象”同步有很多种方法：
1.Object的monitor概念（即wait和notifyAll）,需要线程都拥有这个这个对象引用；
2.为Object指定一个公用的锁：ReentrantLock，线程竞争这个锁；

多个生成者，多个消费者同上，无论多少生产者和消费者，必须同步和有一个临界条件；




轮训的目的是什么，怎么轮训，轮训和什么相关？


策略：就是知道有哪些情况，穷举这些情况，并作出反应和处理；

实时和延时：实时和延时必须面对一个问题：中间数据怎么存，怎么查；

延时执行的技术：
ScheduledExecutorService



网络编程中：基于ack机制或者非ack机制，怎么保证通信？


如何抽象：
如何抽象会话，如何抽象应用级别的会话和超时；



通过模型或者泛型来描述问题：
为了使分布式应用程序的开发和集成尽可能简单，多数中间件是基于某种模型（或称泛型）来对分布式及其通信进行描述的。
其中一种简单的模型是将任何东西都作为文件来处理；


Git新建本地分支与远程分支关联问题：git branch --set-upstream
参考：http://www.tuicool.com/articles/vQ36Zj



不可绕开的操作系统和系统调用：
在网络编程中，A机器的进程和网络另一端的B机器之间的通信，
缺少不了网络，但是，也绕不开A和B所依赖的底层的操作系统，
平时理解网络编程，必须要把操作系统这一环节考虑进去，才能充分理解一些问题；




类的全路径名称太长，导致maven生成不了no main manifest attribute：
将main入口类的全名称调整短一些；



网络交换，一定要get得技能：抓包
tcpdump -n -v -i em1 port 443



双向链表：


Forked Tomcat Native
http://netty.io/wiki/forked-tomcat-native.html


通过更高层次的抽象，让系统站在更高的层面来支持扩展性；



强调操作系统的内核的重要地位和角色，重视操作系统，多多关注操作系统，
那么理解tcp/ip协议族是非常有帮助的。


彻底删除Kafka中的topic
参考：http://blog.csdn.net/fengzheku/article/details/50585972


读懂一个东西，就是用自己的语言，思想，认识来重新组织，
给别人讲明白；最简单的读懂就是能说的更多，更深，而不是一句话等；


tcp层数据叫数据段（字节流）
ip层数据叫报文；
数据链路层叫帧（比特流）


Beta，目前普遍认为是“测试”的意思。广义上对测试有着三个传统的称呼：Alpha（α）、Beta（β）和Gamma（γ），
用来标识测试的阶段与范围。Alpha 指的是内测，即现在说的 CB，即开发团队内部测试的版本或者有限用户的体验测试版本。
Beta 指的是公测，即针对所有用户公开的测试版本。而做过一些修改，成为正式发布的候选版本时（现在叫做 RC - Release Candidate），叫做 Gamma。


KafkaOffsetMonitor监控（）
参考：http://www.itdadao.com/articles/c15a1035360p0.html


参考： 关于kafka producer 分区策略的思考
http://blog.csdn.net/ouyang111222/article/details/51086037


kafka新老版本的一些说明：
http://www.cnblogs.com/huxi2b/p/6223228.html


kafka中的consumer group 中的consumer中的选举依赖什么？zk吗？
kafka中的broker中的分区选举依赖什么？zk吗？


如何查看kafka主从分区的分布？
分区是挂到topic上的，因此使用kafka-topics.sh可以看；


火焰图：
http://colobu.com/2016/08/10/Java-Flame-Graphs/

tcpdump -A  -i eth0 dst host 192.168.219.215
按照-A(ASCII)查看本机向dst为192.168.219.215发送的ip数据报文；


卡顿：线程调度有关；jstack


正向思维：一般性思维
逆向思维：特殊思维，方便思维，捷径思维，局限性思维；


技术实现 + 策略 = 业务(规则)
策略就是实现规则的；

对称加密：采用单钥密码系统的加密方法，同一个密钥可以同时用作信息的加密和解密，这种加密方法称为对称加密，也称为单密钥加密。

LVS：Linux集群项目－－LVS(Linux Virtual Server)
lvs-dr在linux上的配置

linux的同步工具：rsync



linux的select和jvm的select和netty的select
select\ poll\ epoll
linux 5中IO模型



linux5中IO模型，只有信号驱动才是真正的异步IO（因为此时数据是准备就绪，即已经完成，然后内核才通知应用程序来读取的）；


redis集群有几种模式：


流程定义：需要考虑流程的每个节点的先后顺序，有无技术难点，重要节点的HA等；


走外网的对外接口：要抱着做开放平台的思维来设计和实现，必须要考虑限流，调用安全，调用监控，调用授权等等。



Gliffy画图工具



TestCase Junit 4.11


局部无锁化 ，虽然局部无锁是串行执行的，但是大的流程是 并行处理，有时，这种设计比一个任务队列多个线程竞争执行的效率还要高。
例子：netty的IO线程模型和ConcurrentHashMap的Segment



测试驱动开发：优雅的代码都是可测试的，从这角度可以驱动我们编写可测试的代码，这也可以衡量一个代码的好与坏。



Guava：Google Guava官方教程(中文版) | 并发编程网 – ifeve.com
http://ifeve.com/google-guava-cachesexplained/



kafka监控：
https://github.com/uber/chaperone



分治法：分不是分别，而是分解的意思；







概念清洗：由于英文翻译成中文的不贴切，或者一些其他原因，往往望文生义或者阅读翻译后的中文文档会导致一些理解上的困难和困惑。
举例：Reactor翻译成反应堆，理解起来有点费劲，始终难以搞懂这个概念。
实际上，Reactor模式又有别名“Dispatcher”或者“Notifier”，我觉得这两个都更加能表明它的本质。
参考：http://ifeve.com/netty-reactor-4/


多多关注：
http://ifeve.com/




git diff常用选项

git diff命令除了这些基本的形式外还有很多不同的选项，下面列出一些比较常用的：

--M 这个选项会检查重命名
-w 或着 --ignore-all-space 这两个选项在比较的时候会忽略空格
--stat 这个选项会输出比较的统计信息（多少行改变了，多少行增加了，多少行删除了）
--color 这个选项会将不同的差异类型用不同的颜色输出






Netty异步：事件驱动来实现异步

1.把端的一次请求的标识和future按照key-value的格式放到map中；
2.端服务注册一个SimpleChannelInboundHandler,当有读取（读取请求或者读取响应）事件发生时，读取并将结果
（对端会回写请求的标识，通过这个标识，可以标识一个请求-响应）写入到对应的的future中（从步骤1中获取的）；
3.上面的工作完成之后，客户端就可以通过通道（channel）向对端写入数据，写入完成后（上面2中读取完成才是完成）回调下future的状态为完成状态。
备注：netty来保证第三步是在第二步之后执行的，第三步中将Listener回调注册到channel的；




使用this和super带来的便利：
在编程中，在同一个类中的方法之间的调用，如果加上了this或者super关键字，那么
在有层次结构（多层级继承）的代码的阅读中是一目了然地识别
被调用方法所在的类是否和调用者是同一个类或者上一层的父类的。



awaitTermination：等子线程结束的意思





log4j配置注意点：
1.所以当我们调用 Logger logger = LoggerFactory.getLogger(App.class); 的时候，
默认是从 root-logger 那里继承了日志输出配置，而 root-logger 默认的log打印级别是 debug，所以用 logger.info 打印不出日志。
参考：http://www.jianshu.com/p/d1a565f192b9
2.如果不指定loger,那么就走默认的root配置。因此记得要配置如下：（rootLogger是一个appender）
	<root level="info">
		<appender-ref ref="rootLogger" />
	</root>
	
	
进制转换：只有超过进制的最大值，如果需要进制转换，那么此时才需要考虑进制转换：
比如07在16进制中是7，在10进制也是7，因为7<10&7<16，所在7在16进制中和10进制中是一样的值；
比如11在16进制中，要转换成10进制，那么就转换成17了。因为17>16 & 17 > 10


单元测试的方法论：采用模拟解除（复杂的）交互，通过做桩解除（复杂的）依赖，总之，想尽一切方法，使得测试的复杂性简单化，
并且达到（关注的核心逻辑）被测试的目的。

关于单元测试的一点总结：
1.代码中的测试日志必须是debug，只需要将日志级别调整为debug，就可以打开测试日志，在正式环境，可以屏蔽debug级别日志，减少多余日志；
2.




文件插入到hive的总结：
如果表是4列，而文件是5列，那么最后一列不会被插入到hive;



创建线程最佳实践：
1.用Thread来的start来调用Runnable,因此用Thread来包装Runnable;






机房+专线
这里的专线指两类：
一类是一个机房到另外一个机房（两个机房可能属于同一机房，不走外网，也可能是不同机房，那就走外网）的专线（可能是不走，也可能不走外网）
一类是一个机房到外网（机房到外网是一条专线）；



概念理解的局限性会导致概念在应用场景的片面和困惑：
BOss直聘：这个boss不是公司最大的老板的意思，他通指你入职公司的直接上司；
所以，当你理解一个新的场景中的“已经存在好久的概念”时，如果你想彻底理解这个“场景”的这个概念所指
的含义，那么你就得把概念泛化，也或者狭义化。





多条件的生产者和消费者
最常用的生产消费问题是基于一个条件，当然也可以扩展为多个条件，只有多个条件都满足时，再进行生产（或者消费）




用自己能想到的最好的办法去大胆尝试，不要怕失败和错误，进步在于深度思考和深层探索以及深思熟虑过的勇敢尝试；





多线程思维：
开发一个类，如果想要放到多线程环境运行，那么就要时刻思考：
1.单例
2.处理逻辑不应有资源竞争的逻辑（或者处理好资源竞争的问题）


长连接：是针对TCP协议来说的；
因为TCP协议是面向连接的，需要三次握手，内核不关闭，就认为连接是没有断开的，但是一般内核都有一些策略（比如空闲多少时间
关闭连接等）；因此如果做到了不主动关闭连接，并且发送心跳（包），那么连接就是长连接了
对于UDP，就没有长连接之说了，因为它不是面向连接的（不需要创建连接，就可以发送数据）；





Hydra - 京东开源的基于Dubbo的调用分布跟踪系统



如果管理一个技术团队：
1. 统筹全局：每个地方都要了解，每个地方大概工作量都要了解，不要执迷于细节，当真正去落实的时候再去关注；
2.掌握和理解核心业务和技术；
3.战斗在一线的编码，另外，不断读书和学习；




如何画拓扑图，用什么工具？
Gliffy



Rabbitmq的登陆地址：
http://127.0.0.1:15672/



kpi:“关键业绩指标
cpi:CPI是只一般绩效指标，是相对于关键绩效指标KPI来说的，前者基于流程和公司各部门职能，后者基于战略，是影响公司基础管理的一些指标。


spring web注解：
@RequestMapping(value = "startzhibo")
@ResponseBody





idea 启动tomcat:
http://qinghua.github.io/intellij-idea-community-run-tomcat/


linux:日期
$(date -d last-day +%Y-%m-%d) 今天
$(date -d "8 days ago" +%Y-%m-%d)  往前8天；




运维与开发：
从攻这个方面思考，我们还需要做更多，还需要做更好，才能防
无论是服务的运维管理还是代码开发，要学会从攻的方面做好防守；



JSON数据类型是对象(object)——在其它语言中叫做hash、hashmap、dictionary 或者 associative array.





项目评估方法总结：
项目评估应该包括以下几个方面：
1. 有没有技术难点
2.有没有流程上的难点
3.有没有资源的难处；





elasticsearch-http-basic-master:
每个节点都需要配置这个；否则不配置的那个节点，还是可以
无授权就能通过Http访问；
1.在配置文件中配置如下：
http.basic.enabled: true
http.basic.user: "admin"
http.basic.password: "push"
http.basic.ipwhitelist: ["10.168.100.224"]
http.basic.trusted_proxy_chains: []
http.basic.log: false
http.basic.xforward: ""
2.在plugins中创建目录http-basic，并上传elasticsearch-http-basic-1.5.1.jar
3.重启




服务化的几个方面：
1.服务注册与发现
2.客户端调用服务的负载均衡（服务发现或者路由）
3.传输协议以及数据协议（支持几种协议，怎么支持的）
4.服务调用轨迹
5.监控（服务的提供者，消费者健康状态以及资源情况）
6.





学习开源组件的步骤和方法：
1.会安装简单版本；
2.会用简单版本
3.理解原理
4.根据需求，二次开发




codis:





建模(领域模型)：
每个组件都是关注一个领域，比如Elasticsearch关注索引，搜索等，
比如storm关注实时流式计算等；
每个组件都有自己的一套理论（概念）和模型：
比如elasticsearch的建模是：文档
比如storm的建模是：Topologies(拓扑)，Streams，spout，bolt等概念；
比如spring框架中的bean模型（把类当做一个bean来建模）



linux中读取文件用InputStream，写入文件用InputStream
另外，把socket当做文件，那么socket可以获取上面两个流；那么网络两端就可以通信了；
注意：读和写阅读一个数据协议




XML Schema 的作用是定义 XML 文档的合法构建模块，类似 DTD。
在spring框架中，xsd是非常重要的角色，主要负责加载配置，获取bean的组装的信息；




暴露服务：就是让别人能够调用到你，如果是RPC，那么就是通过socket暴露；



javassist：
Javassist是一个开源的分析、编辑和创建Java字节码的类库。是由东京工业大学的数学和计算机科学系的 Shigeru Chiba 
（千叶 滋）所创建的。它已加入了开放源代码JBoss 应用服务器项目,
通过使用Javassist对字节码操作为JBoss实现动态"AOP"框架。
关于java字节码的处理，目前有很多工具，如bcel，asm。不过这些都需要直接跟虚拟机指令打交道。
如果你不想了解虚拟机指令，可以采用javassist。javassist是jboss的一个子项目，其主要的优点，
在于简单，而且快速。直接使用java编码的形式，而不需要了解虚拟机指令，就能动态改变类的结构，或者动态生成类。


java的SPI和javassist




Java 中区分 Api 和 Spi，通俗的讲：Api 和 Spi 都是相对的概念，他们的差别只在语义上，Api 直接被应用开发人员使用，Spi 被框架扩张人员使用




平静得享受变化带来的一切新，新或许不完美，但是新是有趣的，因为你从未接触过；
慢慢接受并改造新，优化新；你才能活得更有趣；
接受新的中的熟悉的，用一切方法把不熟悉的改造为熟悉的；




人类倾向于接收，因此要做得好，就得学会批判，不要拿来主义；




代码构造和优化：
前提：对代码熟悉，如果不熟悉，要努力梳理和熟悉，这个是必须的；





当你觉得你理解一个组件时，那么试着搜一些问题来提问自己，看看自己是不是真的理解（或者记住）？
比如，你用过hbase,那么提问一些问题，你能回答上来，那么就可以说明，你用过，用过不代表理解
如果你能很好的回答问题，那么就表明你理解了；那你就拥有了这方面的经验了；




软件设计：就是流程的设计
进程间流程的设计
进程内部流程的设计
线程间流程的设计
一个类的调用链的流程的设计




阳光一点：
A：与自己相处
1.保持内心微笑；
2.看淡问题
3.享受生命
4.少说话；
5.努力学习
B：与别人相处
6.与人友善
7.换位思考
C：与社会相处
8：懂得理解，学会同情，学会奉献





分布式一致性协议：


学会投入，试着投入，你才能过的幸福和兴奋；你才能尝到付出后收获的味道；



rabbitMQ基本知识点
1.rabbitMq的账号角色：
	administrator、management
	rabbitmqctl  list_users
	Listing users ...
	admin	[management, administrator]
	guest	[administrator]
2.topic类型的exchange必须要有routekey
  fanout不需要有routekey
3.  


 

 
 
消息解决了基于语言独特性的序列化的问题； 




主从(master-slave model):一个主后面有一个备（备只有在主不可用时才启用）；从也可以叫做副本；




少说话，多做事：
有行动才有进步；
去做才是最大的勇气；
投入进去你才能享受一切苦难；





hbase集群扩容方法和出现的现象：
了解hbase的原理请阅读


kafka使用zookeeper和hbase使用zookeeper的不同点：
如果在运行过程中,zookeeper集群挂掉的情况：
kafka仍然可用，但是hbase是不可用的；




Fluent-style
The CuratorFramework uses a Fluent-style interface
参考：http://curator.apache.org/curator-framework/



zookeeper集群配置的时候，是不是所有的ip和端口配置都需要加上？
TODO：



哈希-一致性哈希--slot的理解?




客户端访问hbase,kafka,elasticsearch的流程是什么样子的？有什么相同和不同之处？


hbase，kafka,elsticsearch是否是都有master的角色？
hbase的master叫做HMaster,

分布式：leader和master有什么区别？为什么要有leader和master?
master的产生是管理一个集群的；
leader的产生是引入副本后，多个副本中找出一个提供服务；

elasticsearch概念：节点类型、去中心化、动态选举。


搭建自己的一个技术blog？？？

一些有有用的技术网站：
http://www.innomysql.net/






Gossip协议：流言传输协议





Linux查看进程运行的完整路径方法：
通过ps及top命令查看进程信息时，只能查到相对路径，查不到的进程的详细信息，如绝对路径等。这时，我们需要通过以下的方法来查看进程的详细信息：
Linux在启动一个进程时，系统会在/proc下创建一个以PID命名的文件夹，在该文件夹下会有我们的进程的信息，
其中包括一个名为exe的文件即记录了绝对路径，通过ll或ls –l命令即可查看。
ll /proc/PID



微盘里面好东西挺多的，值得去浏览
http://vdisk.weibo.com/share/hot?cid=35&type=&page=2



NetFlix 
curator（ZooKeeper client wrapper and rich ZooKeeper framework）就是该公司开源的项目；



copy-on-write



组件是开始使用前，性能测试必不可少的，那么一开始的容量怎么评估，
一开始的性能如何：
最简单的开始方法就是：冒烟（尽最大可能）压测；




任何系统都是一个业务领域的实现，因此就算相同的技术，因为业务的不同，也会有独特的使用方式；




/**
     * Do I/O. Reads, writes, connection establishment, etc.
     * @param timeout The amount of time to block if there is nothing to do
     * @throws IOException
     */
    public void poll(long timeout) throws IOException;
	
	
	
rabbitmq的消费为推模式：
rabbitmq会把消息推送给client本地队列，然后本地队列进行读取；


kafka为拉模式；	





推拉的理解：
推拉一定要结合网络IO来说；
推，就是建立连接后（一般可以用订阅来理解），对端（一般都是服务端）会主动把数据推送给对端（网卡缓存或者内核缓存）；
拉：就是建立连接后，对端主动向对端发起请求，即request-response；




代码不要一开始就优化，就多线程处理什么的（也行串行的性能也能满足）
不过，一定要把代码的结构非常方便改造成执行并行的和线程安全的；




超时时间的用途的理解和总结：
超时时间有几个关注点需要重点关注和理解：
超时时间是一个协调时间；
没有到这个时间，会干嘛；
过了这个时间会干嘛；




id_rsa.pub该怎么理解？






理解之后的模仿或者原有基础上的改造是对高效编程学习的最高效的方法；
比如：如果你想学习一个NIO-SErver，那么就可以去githup上面找
一些现成的代码库进行学习，然后理解后，改造它，写一个自己的；




在分布式中，经典的集群模式是：主备(master/slave)
:主提供读写服务，从提供读服务（异步从主同步数据）；
但是在zookeeper中，颠覆了这种模式，zookeeper的集群中的节点的角色是：
leader(读写),follow(读服务，参与过半写策略)，observer(读服务)；




Linux磁盘告警一般处理流程：
df -hl  
du -hl --max-depth=1 ./* 
find /目录   -mtime +2 | grep 关键字  | xargs rm -rf 


 
 
如何实现一个P2P的网络库？
p2p网络库是建立连接后，从数据包（定义一个数据包是请求，还是响应）上可以区分是请求，还是响应；
因此p2p即使客户端，也是服务端的不产生误解的说法是：
除了第一次建立连接，需要一端（此时可以称为客户端）发起请求外，
在连接建立后，后续的对端向对端，就没有客户端和服务端之分了，
因为可以是客户端，也可以是服务端，也可以即使客户端也是服务端，
因此称为对端比较合理；


更高级别的同步原语：
采用zookeeper的严格的顺序特性；


通过面试发现：有的人简历上面写了他没有熟悉的领域，很让面试人不爽：
写简历，写自己熟悉的领域；；；；
如果非要写自己不熟悉的，就要好好复习；





netty实现一个网络库要考虑的方面：
编解码：消息到byte，byte到数据（即定制协议）
SOCKET连接（各种连接状态）管理；
TCP参数设置；
请求/响应处理；
心跳机制（维持长连接/检活）；
异步请求管理：支持异步调用，需要缓存请求，当网络IO有可读数据包时，判断是否是响应的；
支持同步调用：在超时内，监听网卡IO是否有可读数据，超时后，响应失败，上层可以重试等；
半双工：控制一端只能


网络编程为什么能异步来做：
因为网络IO channel支持异步（文件channel是不支持异步IO的）；
网络IO channel为什么支持异步
因为操作系统帮我们缓存了从网络上接收到的数据，而且当我们监听网卡事件后，操作
系统可以提醒我们有数据到了（在应用程序发送请求后，应用程序只需要订阅网卡事件就行，然后可以去做
其他事情，这就是异步）；
因为缓存的存储一定会有限制，那么就需要一个超时来指定一些策略等踢出“过期”的数据（没有处理的或者其他）；

所以两个端交互的异步必须需要两点来保证：
有一个组件可以替我们缓存对端数据；
有一个组件可以通知我们当数据来的时候通知我们（我们得事先订阅他）；








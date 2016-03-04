#Cat简单文档

##1、编译安装

* [CAT安装说明文档](https://github.com/dianping/cat/blob/master/script/Dianping%20CAT%20%E5%AE%89%E8%A3%85%E8%AF%B4%E6%98%8E%E6%96%87%E6%A1%A3.md)
* [CAT配置加载说明](https://github.com/dianping/cat/blob/master/script/Dianping%20CAT%20%E9%85%8D%E7%BD%AE%E5%8A%A0%E8%BD%BD%E8%AF%B4%E6%98%8E.md)

maven请翻墙下载资源包，一定可以下载成功的，请多试几次
编译时请跳过测试用例，参考：

Mvn clean package -Dmaven.test.skip=true

mvn cat:install package -Dmaven.test.skip=true


##2、一些常见问题
* Q:如何进行应用上下文串联？
    * A:请实现Context并调用LogRemoteCallClient和LogRemoteCallServer方法，[C#例子](https://github.com/chinaboard/PureCat/blob/master/PureCat.Demo/Program.cs)
* Q:如何查看Metric报表？
    * A:先设置业务分组，配置-项目分组配置-业务监控，然后就可以在业务大盘中选择业务线查看了
* Q:Cat重启后统计数据丢失？
    * A:Cat每小时数据会先统计在内存中，在下一个小时开始的时候写入MySQL
* Q:Cat有什么坑吗？
    * A:有的，在domain上百日log量数量级达到10E以后
    * 1、集群使用单线程hdfs归档速度会很慢，建议使用多线程实现
    * 2、集群只有一台机器在做Task，建议使用多线程实现
    * 3、MySQL中的report_content非常大，建议使用gzip压缩
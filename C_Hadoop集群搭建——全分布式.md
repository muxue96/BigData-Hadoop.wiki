### 下载地址

```bash
[https://archive.apache.org/dist/hadoop/common/](https://archive.apache.org/dist/hadoop/common/)
（下载hadoop-2.7.7.tar.gz）
```

### 解压Hadoop安装包

```bash
tar -zxvf /root/soft/hadoop安装包 -C /root
```

### 修改文件名

```bash
mv /root/hadoop原文件名 /root/修改后的文件名（这里我是改为hadoop）
```

### 配置环境变量

```bash
vim /etc/profile
添加下面内容
export HADOOP_HOME=hadoop的文件路径
export PATH=$PATH:$HADOOP_HOME/bin:$HADOOP_HOME/sbin
```

### 切换到hadoop的配置文件目录下

```bash
cd /root/hadoop/etc/hadoop
```

### 配置hadoop-env.sh

```bash
vim hadoop-env.sh
#修改内容
export JAVA_HOME=jdk的文件路径（找到这一行更改）
```

### 配置core-site.xml

```bash
vim core-site.xml
#添加下面内容
<configuration>
        <property>
                <name>fs.defaultFS</name>
                <value>hdfs://主机1名:9000</value>
        </property>
        <property>
                <name>hadoop.tmp.dir</name>
                <value>hadoop的文件路径/tmp</value>
        </property>
</configuration>
```

### 配置hdfs-site.xml

```bash
vim hdfs-site.xml
#添加下面内容
<configuration>
        <property>
                <name>dfs.replication</name>
                <value>3</value>
        </property>
</configuration>
```

### 配置mapred-site.xml

```bash
#拷贝mapred-site.xml文件
cp mapred-site.xml.template mapred-site.xml
vim mapred-site.xml
#添加下面内容
<configuration>
        <property>
                <name>mapreduce.framework.name</name>
                <value>yarn</value>
        </property>
</configuration>
```

### 配置yarn-site.xml

```bash
vim yarn-site.xml
#添加下面内容
<configuration>
        <property>
                <name>yarn.nodemanager.aux-services</name>
                <value>mapreduce_shuffle</value>
        </property>
</configuration>
```

### 配置slaves

```bash
vim slaves
#修改内容
把localhost改为
master
slave1
slave2
(master、slave1、slave2分别为主机1名、主机2名、主机3名)
```

### 分发hadoop和环境变量文件

```bash
scp -r /root/hadoop root@slave1:/root
scp -r /root/hadoop root@slave2:/root
scp /etc/profile root@slave1:/etc
scp /etc/profile root@slave2:/etc
```

### 刷新环境变量

```bash
source /etc/profile
(三台机器都要执行)
```

### 初始化Hadoop

```bash
hadoop namenode -format #只在master执行
(看到status 0 就说明成功，如果不成功先检查步骤，再删除元数据文件夹(在3台机分别执行 rm -rf /export/servers/hadoop/tmp)，然后在重新格式化)
```

### 启动hadoop集群

```bash
start-all.sh
(已配环境变量，在任意路径都可以执行)
(如果有问题：先stop-all.sh再检查修改)
```

### 检查进程

```bash
jps（3台都检查一下）

master的进程：NodeManager、NameNode、DataNode、SecondaryNameNode、ResourceManager
slave1的进程：DataNode、NodeManager
slave2的进程：DataNode、NodeManager
```

### 验证hadoop命令可用

```bash
hadoop fs -mkdir /test #在集群上创建目录
hadoop fs -ls -R / #查看目录
```

### 查看WebUI监控页面

```jsx
在浏览器输入：主机IP:50070 #出现图中内容则为成功(点击Datanodes)
```

![Untitled](https://s3-us-west-2.amazonaws.com/secure.notion-static.com/7d7133ad-fc50-4a51-8c62-21aa279a43b3/Untitled.png)

### 关闭hadoop集群

```bash
stop-all.sh
```
# Hadoop集群搭建-全分布式

### 解压Hadoop安装包

```bash
tar -zxvf /root/soft/hadoop安装包 -C /root
```

### 修改文件名

```bash
mv /root/hadoop原文件名 /root/修改后的文件名
```

### 配置环境变量

```bash
vi /etc/profile
添加下面内容
export HADOOP_HOME=hadoop的文件路径
export PATH=$PATH:$HADOOP_HOME/bin:$HADOOP_HOME/sbin
```

### 刷新环境变量

```bash
source /etc/profile
```

### 切换到hadoop的配置文件目录下

```bash
cd /root/hadoop/etc/hadoop
```

### 配置hadoop-env.sh

```bash
vi hadoop-env.sh
export JAVA_HOME=jdk的文件路径（找到这一行更改）
```

### 配置core-site.xml

```bash
vi core-site.xml
添加下面内容
<configuration>
        <property>
                <name>fs.defaultFS</name>
                <value>hdfs://主机名:9000</value>
        </property>
        <property>
                <name>hadoop.tmp.dir</name>
                <value>hadoop的文件路径/tmp</value>
        </property>
</configuration>
```

### 配置hdfs-site.xml

```bash
vi hdfs-site.xml
添加下面内容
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
vi mapred-site.xml
添加下面内容
<configuration>
        <property>
                <name>mapreduce.framework.name</name>
                <value>yarn</value>
        </property>
</configuration>
```

### 配置yarn-site.xml

```bash
vi yarn-site.xml
添加下面内容
<configuration>
        <property>
                <name>yarn.nodemanager.aux-services</name>
                <value>mapreduce_shuffle</value>
        </property>
</configuration>
```

### 配置slaves

```bash
vi slaves
把localhost改为
master #第一台主机名
slave1 #第二主台机名
slave2 #第三台主机名
```

### 分发hadoop和环境变量文件

```bash
scp -r /root/hadoop root@slave1:/root
scp -r /root/hadoop root@slave2:/root
scp /etc/profile root@slave1:/etc
scp /etc/profile root@slave2:/etc
(分发完环境变量文件后要都要刷新环境变量source /etc/profile)
```

### 初始化Hadoop

```bash
hadoop namenode -format #只在master执行
(看到status 0 就说明成功，如果不成功先检查步骤，再删除元数据文件夹(在3台机分别执行 rm -rf /export/servers/hadoop/tmp)，然后在重新格式化)
```

### 启动hadoop集群

```bash
**start-all.sh
(已配环境变量，在任意路径都可以执行)
(如果有问题：先stop-all.sh再检查修改)
```

### 检查进程

```bash
jps（3台都检查一下）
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

![Untitled](Hadoop%E9%9B%86%E7%BE%A4%E6%90%AD%E5%BB%BA-%E5%85%A8%E5%88%86%E5%B8%83%E5%BC%8F%20f6c7f23fb0c949c38b02ab5be728b0b4/Untitled.png)

### 关闭hadoop集群

```bash
stop-all.sh
```
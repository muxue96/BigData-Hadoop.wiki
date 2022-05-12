---

### 下载地址

```bash
https://archive.apache.org/dist/spark/spark-2.1.1/
（下载spark-2.0.0-bin-hadoop2.7.tgz）
注：搭建的时候直接按照Standalone模式搭建就行
```

## Local模式

### 解压Spark安装包

```bash
tar -zxvf /root/soft/spark安装包 -C /root
```

### 修改文件名

```bash
mv /root/spark原文件名 /root/修改后的文件名（这里我是改为spark）
```

### 配置spark-env.sh

```bash
#进入到spark的conf目录下
cd /root/spark/conf
#拷贝配置文件
cp spark-env.sh.template spark-env.sh
#修改配置文件
vi spark-env.sh
添加下面内容
export JAVA_HOME=jdk的安装路径
export SPARK_MASTER_IP=主机名
```

### 启动Spark

```bash
#进入到spark文件下
cd /root/spark
#启动spark
./sbin./start-all.sh
```

### 查看WebUI监控页面

```jsx
在浏览器输入：主机IP：8080 #出现图中内容则为成功
```

![Untitled](https://s3-us-west-2.amazonaws.com/secure.notion-static.com/a0a8545b-9d7c-4358-bb29-4860a44fd11c/Untitled.png)

### 启动spark-shell命令行

```bash
#进入到spark文件下
cd /root/spark 
#启动spark-shell命令行
./bin/spark-shell
```

### 退出spark-shell命令行

```bash
:quit
```

---

## Standalone模式

### 解压Spark安装包

```bash
tar -zxvf /root/soft/spark安装包 -C /root/
```

### 修改文件名

```bash
mv /root/spark原文件名 /root/修改后的文件名（这里我是改为spark）
```

### 配置spark-env.sh

```bash
#进入到spark的conf目录下
cd /root/spark/conf
#拷贝配置文件
cp spark-env.sh.template spark-env.sh
#修改配置文件
添加下面内容
export JAVA_HOME=jdk的安装路径
export SCALA_HOME=scala的安装路径
export HADOOP_HOME=hadoop的安装路径
export SPARK_MASTER_IP=主机名
export HADOOP_CONF_DIR=hadoop的安装路径/etc/hadoop
export SPARK_DIST_CLASSPATH=$(${HADOOP_HOME}/bin/hadoop classpath) #完成spark和hadoop的挂接
```

### 配置slaves

```bash
#拷贝配置文件
cp slaves.template slaves
#修改配置文件
vi slaves
把localhost改为
master #第一台主机名
slave1 #第二台主机名
slave2 #第三台主机名
```

### 配置环境变量

```bash
#修改环境变量文件
vi /etc/profile
添加下面内容
export SPARK_HOME=spark的安装目录
export PATH=$PATH:$SPARK_HOME/bin:$SPARK_HOME/sbin
#刷新环境变量
source /etc/profile
```

### 分发spark文件和环境变量文件

```bash
scp -r /root/spark root@slave1:/root
scp -r /root/spark root@slave2:/root
scp /etc/profile root@slave1:/etc
scp /etc/profile root@slave2:/etc
(分发完环境变量文件后要都要刷新环境变量source /etc/profile)
```

### 启动spark集群

```bash
(启动spark集群之前要先启动hadoop集群:start-all.sh)
#进入带spark下的sbin文件
cd /root/spark/sbin
#在当前目录下启动master和所有slave节点
./start-all.sh 
```

### 查看WebUI监控页面

```jsx
在浏览器输入：主机IP：8080 #出现图中内容则为成功
```

![Untitled](https://s3-us-west-2.amazonaws.com/secure.notion-static.com/08bb3705-3a5c-4734-be1f-113c42eddca9/Untitled.png)

### 进入spark-shell命令行

```bash
spark-shell
```

### 退出spark交互命令行

```bash
:quit
```

### 关闭spark集群

```bash
#切换到spark的sbin目录下
cd /root/spark/sbin
#关闭spark集群
./stop-all.sh
```

---

## Yarn模式

### 解压Spark安装包

```bash
tar -zxvf /root/soft/spark安装包 -C /root
```

### 修改文件名

```bash
mv /root/spark原文件名 /root/修改后的文件名（这里我是改为spark）
```

### 配置spark-env.sh

```bash
#进入到spark的conf目录下
cd /root/spark/conf
#拷贝配置文件
cp spark-env.sh.template spark-env.sh
#修改配置文件
vi spark-env.sh
添加下面内容
export JAVA_HOME=jdk的安装路径
export SCALA_HOME=scala的安装路径
export HADOOP_HOME=hadoop的安装路径
export SPARK_MASTER_IP=主机名
export HADOOP_CONF_DIR=hadoop的安装路径/etc/hadoop
export SPARK_DIST_CLASSPATH=$(${HADOOP_HOME}/bin/hadoop classpath) #完成spark和hadoop的挂接
```

### 配置slaves

```bash
#拷贝配置文件
cp  slaves.template slaves
#修改配置文件
vi slaves
把localhost改为
master #第一台主机名
slave1 #第二台主机名
slave2 #第三台主机名
```

### 配置yarn-site.xml

```bash
#进入到hadoop的etc的hadoop目录下
cd /root/hadoop/etc/hadoop
#修改配置文件
vi yarn-site.xml
添加下面内容
<!--每个任务最多可用内存,单位MB,默认8182MB -->
<property>
				<name>yarn.scheduler.maximum-allocation-mb</name>
        <value>9216</value>
</property>
<!--每个任务最shao可用内存 -->
<property>
        <name>yarn.scheduler.minimum-allocation-mb</name>
        <value>4000</value>
</property>
<property>
        <name>yarn.nodemanager.vmem-pmem-ratio</name>
        <value>4.1</value>
</property>

#下面的不添加也行
<!--是否启动一个线程检查每个任务正使用的物理内存量，如果任务超出分配值，则直接将其杀掉，默认是true -->
<property>
				<name>yarn.nodemanager.pmem-check-enabled</name>
        <value>false</value>
</property>
<!--是否启动一个线程检查每个任务正使用的虚拟内存量，如果任务超出分配值，则直接将其杀掉，默认是true -->
<property>
        <name>yarn.nodemanager.vmem-check-enabled</name>
        <value>false</value>
</property>

```

### 配置环境变量

```bash
#修改环境变量文件
vi /etc/profile 
添加下面内容
export SPARK_HOME=spark的安装目录
export PATH=$PATH:$SPARK_HOME/bin:$SPARK_HOME/sbin
#刷新环境变量
source /etc/profile
```

### 分发yarn-site.xml文件

```bash
scp -r /root/hadoop/etc/hadoop/yarn-site.xml root@slave1:/root/hadoop/etc/hadoop
scp -r /root/hadoop/etc/hadoop/yarn-site.xml root@slave2:/root/hadoop/etc/hadoop
```

### 分发spark文件和环境变量文件

```bash
#分发spark文件和环境变量文件
scp -r /root/spark root@slave1:/root
scp -r /root/spark root@slave2:/root
scp /etc/profile root@slave1:/etc
scp /etc/profile root@slave2:/etc
(分发完环境变量文件后要都要刷新环境变量source /etc/profile)
```

### 启动spark集群

```bash
(启动spark集群之前要先启动hadoop集群:start-all.sh)
#进入带spark下的sbin文件
cd /root/spark/sbin
#在当前目录下启动master和所有slave节点
./start-all.sh
```

### 查看WebUI监控页面

```jsx
在浏览器输入：主机IP:8080 #出现图中内容则为成功
```

![Untitled](https://s3-us-west-2.amazonaws.com/secure.notion-static.com/08bb3705-3a5c-4734-be1f-113c42eddca9/Untitled.png)

### 启动spark交互命令行

```bash
spark-shell
```

### 退出spark交互命令行

```bash
:quit
```

### 关闭spark集群

```bash
#切换到spark的sbin目录下
cd /root/spark/sbin
#关闭集群
./stop-all.sh
```
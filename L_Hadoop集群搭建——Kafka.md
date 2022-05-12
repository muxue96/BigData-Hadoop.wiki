### 下载地址

```bash
[https://kafka.apache.org/downloads](https://kafka.apache.org/downloads)
（下载kafka_2.11-2.0.0.tgz）
```

### 解压Kafka安装包

```bash
tar -zxvf /root/soft/kafka的安装包 -C /root
```

### 修改文件名

```bash
mv /root/kafka原文件名 /root/修改后的文件名（这里我是改为kafka）
```

### 配置环境变量

```bash
vi /etc/profile
添加下面内容
export KAFKA_HOME=/root/kafka
export PATH=$PATH:$KAFKA_HOME/bin
```

### 配置server.properties文件

```bash

#切换到kafka的config目录下
cd /root/kafka/config
#修改配置文件
vi server.properties
#修改内容
broker.id=0#（3台机分别为0 1 2）
log.dirs=/root/kafka/logs
zookeeper.connect=master:2181,slave1:2181,slave2:2181#（这里的master、slave1、slave2分别是主机1名、主机2名、主机3名）
#添加内容
delete.topic.enable=true
host.name=master#（master为主机1名）
```

### 分发server.properties文件和环境变量文件

```bash
scp -r /root/kafka root@slave1:/root/
scp -r /root/kafka root@slave2:/root/
scp /etc/profile root@slave1:/etc
scp /etc/profile root@slave2:/etc
```

### 在主机2和主机3修改broker.id和host.name

```bash
在主机2执行以下操作：
vi /root/kafka/config/server.properties
#修改内容
broker.id=1
host.name=slave1
在主机3执行以下操作：
vi /root/kafka/config/server.properties
#修改内容
broker.id=2
host.name=slave2
```

### 刷新环境变量

```bash
source /etc/profile#三台机器都要执行
```

### 启动kafka

```bash
kafka-server-start.sh /root/kafka/config/server.properties#三台机器都要执行
观察，3台机有相应提示
master: [2022-01-23 22:31:10,114] INFO [KafkaServer id=0] started (kafka.server.KafkaServer)
slave1: [2022-01-23 22:52:58,478] INFO [KafkaServer id=1] started (kafka.server.KafkaServer)
slave2: [2022-01-23 22:52:57,169] INFO [KafkaServer id=2] started (kafka.server.KafkaServer)
```

### 检查进程

```bash
#新打开一个终端
jps
（多了一个kafka进程就是成功了）
```

### 关闭kafka

```bash
#三台机器都新开一个终端
/root/kafka/bin/kafka-server-stop.sh#三台机器都要执行
```
### 下载地址

```bash
[https://downloads.apache.org/zookeeper/](https://downloads.apache.org/zookeeper/)
（下载apache-zookeeper-3.5.9-bin.tar.gz）
```

### 解压zookeeper安装包

```bash
tar -zxvf /root/soft/zookeeper的安装包 -C /root
```

### 修改文件名

```bash
mv /root/zookeeper原文件名 /root/修改后的文件名#（这里我是改为zookeeper）
```

### 配置环境变量

```bash
vi /etc/profile
添加下面内容
export ZK_HOME=/root/zookeeper
export PATH=$PATH:$ZK_HOME/bin
```

### 配置zoo.cfg文件

```bash
#切换到zookeeper的conf目录下
cd /root/zookeeper/conf
#拷贝配置文件
cp zoo_sample.cfg zoo.cfg
#修改配置文件
vi zoo.cfg
#修改内容
dataDir=/root/zookeeper/data
#添加内容
server.1=master:2888:3888
server.2=slave1:2888:3888
server.3=slave2:2888:3888
（这里的master、slave1、slave2分别为主机1名、主机2名、主机3名）
```

### 创建data文件夹

```bash
mkdir /root/zookeeper/data
```

### 分发server.properties文件和环境变量文件

```bash
scp -r /root/zookeeper root@slave1:/root/
scp -r /root/zookeeper root@slave2:/root/
scp /etc/profile root@slave1:/etc
scp /etc/profile root@slave2:/etc
```

### 创建myid文件

```bash
在主机1执行以下操作：
echo 1 > /root/zookeeper/data/myid
在主机2执行以下操作：
echo 2 > /root/zookeeper/data/myid
在主机3执行以下操作：
echo 3 > /root/zookeeper/data/myid
```

### 刷新环境变量

```bash
source /etc/profile#三台机器都要执行
```

### 启动zookeeper

```bash
zkServer.sh start#三台机器都要执行
```
![Untitled](https://user-images.githubusercontent.com/90905777/168122650-e19d5783-8d9d-4d2b-b73e-a91071914589.png)


### 查看zookeeper状态

```bash
zkServer.sh status#三台机器都要执行
（查看到2台机器的状态为follower，一台机的状态为leader则说明成功）
```

![Untitled (1)](https://user-images.githubusercontent.com/90905777/168122743-db3c6bc8-01ae-4216-bcb3-afea69d4b09f.png)

![Untitled (2)](https://user-images.githubusercontent.com/90905777/168122922-442a595b-e51e-4f56-bd70-ceaef3f51091.png)

![Untitled (3)](https://user-images.githubusercontent.com/90905777/168122957-2be4b986-4fae-4e27-be54-c06561cecc73.png)

### 检查进程

```bash
jps
（多了一个QuorumPeerMain进程就是成功了）
```

### 关闭zookeeper

```bash
/root/kafka/bin/zookeeper-server-stop.sh#三台机器都要执行
（尽量把基于zookeeper的进程先关闭再关闭zookeeper）
```
### 下载地址

```bash
[https://archive.apache.org/dist/flink/](https://archive.apache.org/dist/flink/)
（下载flink-1.10.2-bin-scala_2.11.tgz）
```
## Local模式

### 解压flink安装包

```bash
tar -zxvf /root/soft/flink安装包 -C /root
```

### 修改文件名

```bash
mv /root/flink原文件名 /root/修改后的文件名
```

### 配置环境变量

```bash
#修改环境变量文件
vi /etc/profile
添加下面内容
export FLNK_HOME=flink文件路径
export PATH=$FLINK_HOME/bin:$PATH
```

### 刷新环境变量

```bash
source /etc/profile
```

### 修改flink-conf.yaml文件

```jsx
把#rest.port: 8081修改为rest.port: 8082
(如果端口不冲突，就不用改)
```

### 刷新环境变量

```bash
source /etc/profile
```

### 启动flink-shell命令行

```bash
#切换到flink目录下
cd /root/flink
#启动shell命令行
./bin/start-scala-shell.sh local
```

---

## Standalone模式

### 解压flink

```bash
	tar -zxvf /root/soft/flink安装包 -C /root
```

### 修改文件名

```bash
mv /root/flink原文件名 /root/修改后的文件名
```

### 配置环境变量

```bash
#修改环境变量文件
vi /etc/profile
添加下面内容
export FLNK_HOME=flink文件路径
export PATH=$FLINK_HOME/bin:$PATH
```

### 刷新环境变量

```bash
source /etc/profile
```

### 修改flink-conf.yaml文件

```bash
#切换到flink目录下的conf目录
cd /root/flink/conf
#修改配置文件
vi flink-conf.yaml
把#rest.port: 8081修改为rest.port: 8082
(如果端口不冲突，就不用改)

添加下面内容
jobmanager.rpc.address: 主节点主机名
taskmanager.tmp.dirs: flink文件路径/tmp
(冒号后面一定要加空格，不然会报错)
```

### 修改masters

```bash
vi masters
把内容改成下面内容
master:8082
(主机名:端口号 #上面设置的端口号，没改的话默认就是8081)
```

### 修改slaves

```bash
vi slaves
把内容改成下面内容
master #第一台主机名
slave1 #第二台主机名
slave2 #第三台主机名
```

### 创建tmp目录

```bash
#切换到flink目录下
cd /root/flink
#创建tmp目录
mkdir tmp
(在前面配置的flink-conf.yaml时，设置临时数据的保存目录"/root/flink/tmp",但Flink不会自动创建这个目录,因此需要自己创建)
```

### 分发flink文件和环境变量文件

```bash
scp -r /root/flink root@slave1:/root/
scp -r /root/flink root@slave2:/root/
scp /etc/profile root@slave1:/etc/
scp /etc/profile root@slave2:/etc/
(分发完环境变量文件后要都要刷新环境变量source /etc/profile)
```

### 启动flink集群

```bash
#切换到flink目录下
cd /root/flink
#启动flink集群
./bin/start-cluster.sh
```

### 查看WebUI监控页面

```jsx
在浏览器输入：主机IP:8082 #出现图中内容则为成功
如果上面没有改端口的话，默认是8081端口
```

![Untitled](https://user-images.githubusercontent.com/90905777/164878935-5a71f566-a657-4368-9f55-5193cca3d562.png)

### 进入fink-shell命令行

```bash
#切换到bin目录下
/root/flink/bin
#进入fink-shell命令行
./start-scala-shell.sh yarn
#退出fink-shell命令行
:quit
```

### 关闭flink集群

```bash
#切换到flink目录下
cd /root/flink
#关闭flink集群
./bin/stop-cluster.sh
```
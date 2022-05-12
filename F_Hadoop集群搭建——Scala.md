### 下载地址

```bash
https://www.scala-lang.org/download/all.html
（下载scala-2.11.8.tgz）
```

### 解压scala安装包

```bash
tar -zxvf /root/soft/scala的安装包 -C /root
```

### 修改文件名

```bash
mv /root/scala原文件名 /root/修改后的文件名（这里我是改为scala）
```

### 配置环境变量

```bash
vi /etc/profile
添加下面内容
export PATH=$PATH:scala的文件路径/bin
```

### 刷新环境变量

```bash
source /etc/profile
```

### 分发scala文件和环境变量文件

```bash
scp -r /root/scala root@slave1:/root/
scp -r /root/scala root@slave2:/root/
scp /etc/profile root@slave1:/etc
scp /etc/profile root@slave2:/etc
(分发完环境变量文件后要都要刷新环境变量source /etc/profile)
```

### 启动scala

```bash
scala
:quit(退出scala命令行)
```
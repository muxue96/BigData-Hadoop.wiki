---

注：在进行所有的的Hadoop组件安装之前，先在第一台机器上的root目录下创建一个soft文件夹。soft用来存放安装包。

## 配置ip地址

### 修改ifcfg-ens33文件

```bash
vim /etc/sysconfig/network-scripts/ifcfg-ens33
添加下面内容
ONBOOT=yes
BOOTPROTO=static
GATEWAY=网关
IPADDR=IP地址
NETMASK=子网掩码
DNS1=8.8.8.8
(三台机器都要修改)
```

### 重启网络服务

```bash
service network restart
(三台机器都要执行)
```

## 修改主机名

```bash
hostnamectl set-hostname 主机名
(三台机器都要执行)

#刷新主机名
bash或者reboot(重启)
(三台机器都要执行)
```

## ip映射

```bash
vi /etc/hosts
添加下面内容
第一台机器ip地址 主机名
第二台机器ip地址 主机名
第二台机器ip地址 主机名
(三台机器都要修改)
```

## ssh免密

```bash
ssh-keygen -t rsa
ssh-copy-id 第一台机器
ssh-copy-id 第二台机器
ssh-copy-id 第三台机器
(三台机器都要修改)
```

## 关闭防火墙

```bash
systemctl stop firewalld
systemctl disable firewalld #关闭开机重启
(三台机器都要执行)
```

## 时钟同步

```bash
yum install ntpdate
ntpdate cn.pool.ntp.org
```

## 安装jdk

### 检查openjdk

```bash
rpm -qa | grep jdk
(没有就不用管它)
```

### 卸载openjdk

```bash
rpm -e --nodeps openjdk的文件名
(三台机器都要卸载)
```

### 解压jdk安装包

```bash
tar -zxvf /root/soft/jdk安装包 -C /root
```

### 修改文件名

```bash
mv /root/jdk原文件名 /root/修改后的文件名（这里我是改为jdk）
```

### 配置环境变量

```bash
vim /etc/profile
在文件最后添加下面内容
export JAVA_HOME=jdk的文件路径
export PATH=$PATH:$JAVA_HOME/bin
export CLASSPATH=.:$JAVA_HOME/lib/dt.jar:$JAVA_HOME/lib/tools.jar
```

### 分发jdk文件和环境变量文件

```bash
scp -r /root/jdk root@slave1:/root
scp -r /root/jdk root@slave2:/root
scp /etc/profile root@slave1:/etc
scp /etc/profile root@slave2:/etc
```

### 刷新环境变量

```bash
source /etc/profile
(三台机器都要执行)
```

### 查看jdk是否配置完成

```bash
java -version
(显示java的版本信息则成功)
```
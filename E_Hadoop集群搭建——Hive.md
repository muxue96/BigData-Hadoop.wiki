## 安装mysql

### 检查是否有冲突包

```bash
rpm -qa | grep mysql
rpm -qa | grep mariadb
(没有就不用管它，有的话就要卸载)
```

### 卸载冲突包

```bash
rpm -e --nodeps 冲突包
```

### 安装mysql

```bash
cd /root/soft/mysqlsoft/ #切换到安装包目录下
rpm -ivh mysql-community-common-5.7.26-1.el7.x86_64.rpm
rpm -ivh mysql-community-libs-5.7.26-1.el7.x86_64.rpm
rpm -ivh mysql-community-client-5.7.26-1.el7.x86_64.rpm
rpm -ivh mysql-community-server-5.7.26-1.el7.x86_64.rpm --nodeps
注：按顺序安装
```

### 启动mysql服务

```bash
systemctl start mysqld
```

### 查看初始密码

```bash
grep 'temporary password' /var/log/mysqld.log
```

### 启动mysql控制台

```bash
mysql -uroot -p初始密码
```

### 更改密码

```bash
###在mysql控制台执行###
set password =password('新的密码');
(我这里密码是Password123$，尽量设置难一点的密码，不然得改变mysql的策略文件)
```

### 允许远程登录

```bash
#在mysql控制台执行
grant all privileges on *.* to 'root'@'%' identified by 'mysql的密码';
```

### 刷新权限

```bash
#在mysql控制台执行
flush privileges;
```

### 查看mysql的状态

```bash
查看mysql的状态
service mysqld status
```

### 把mysql设置成开机启动

```bash
systemctl enable mysqld.service
```

---

## 安装Hive

### 下载地址

```bash
[https://archive.apache.org/dist/hive/](https://archive.apache.org/dist/hive/)
（下载apache-hive-2.3.4-bin.tar.gz）
```

### 解压hive安装包

```bash
tar -zxvf /root/soft/hive安装包 -C /root/
```

### 修改文件名

```bash
mv /root/hive原文件名 /root/修改后的文件名（这里我是改为hive）
```

### 配置环境变量

```bash
vim /etc/profile
添加下面内容
export HIVE_HOME=hive的文件路径
export PATH=$HIVE_HOME/bin:$PATH
```

### 刷新环境变量

```bash
source /etc/profile
```

### 配置hive-site.xml

```bash
#切换到hive的conf目录下
cd /root/hive/conf
#拷贝hive-site.xml
cp hive-default.xml.template hive-site.xml
#修改配置文件
vim hive-site.xml

(找到name相同的地方把value改)
配置一
<property>
        <name>javax.jdo.option.ConnectionURL</name>
        <value>jdbc:mysql://主节点名:3306/hive_db?createDatabaseIfNotExist=true&amp;useSSL=false</value>
</property>
配置二
<property>
        <name>javax.jdo.option.ConnectionUserName</name>
        <value>用户名</value>
</property>
配置三
<property>
        <name>javax.jdo.option.ConnectionPassword</name>
        <value>mysql的密码</value>
</property>
<!--mysql 驱动-->
配置四
<property>
        <name>javax.jdo.option.ConnectionDriverName</name>
        <value>com.mysql.jdbc.Driver</value>
！如果改成mysql-connector-java8一定要把 com.mysql.jdbc.Driver改成com.mysql.cj.jdbc.Driver
</property>
配置五
<property>
        <name>hive.downloaded.resources.dir</name>
        <value>hive的文件路径/tmp</value>
</property>
配置六
<property>
        <name>hive.exec.local.scratchdir</name>
        <value>hive的文件路径/tmp/${hive.session.id}_resources</value>
</property>
配置七
<property> 
	<name>hive.querylog.location</name> 
	<value>hive的文件路径/tmp</value> 
</property>
配置八
<property> 
	<name>hive.server2.logging.operation.log.location</name> 
	<value>hive的文件路径/tmp/operation_logs</value> 
</property>
```

### 把mysql驱动包放到hive的lib目录下

```bash
#切换到hive的lib目录下
cd /root/hive/lib
rz(导入mysql驱动包)
```

### 配置hive-env.sh

```bash
#切换到hive的conf目录下
cd /root/hive/conf 
#拷贝hive-env.sh
cp hive-env.sh.template hive-env.sh
#修改配置文件
vim hive-env.sh
添加下面内容
export JAVA_HOME=jdk的路径
export HADOOP_HOME=hadoop的路径
export HIVE\_CONF\_DIR=hive的路径/conf
export HIVE\_AUX\_JARS_PATH=hive的路径/lib
```

### 在hive文件夹下创建tmp文件夹

```bash
#切换到hive目录下
cd /root/hive
#创建tmp文件夹
mkdir tmp
```

### 初始化hive

```bash
schematool -initSchema -dbType mysql
(出现“schemaTool completed” 初始化成功)
```

### 启动hive

```bash
hive
```
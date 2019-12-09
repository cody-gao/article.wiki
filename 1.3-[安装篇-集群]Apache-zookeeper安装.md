## 下载源码
* 从[Apache官网](https://www.apache.org/dyn/closer.cgi/zookeeper/)找到最新稳定版本下载（注意3.5.5版本以后一定要下载bin的包，非bin包不提供源码，无法安装），当前是[zookeeper 3.5.5](https://mirrors.tuna.tsinghua.edu.cn/apache/zookeeper/current/apache-zookeeper-3.5.5-bin.tar.gz)

```bash
wget https://mirrors.tuna.tsinghua.edu.cn/apache/zookeeper/current/apache-zookeeper-3.5.5-bin.tar.gz
tar zxvf apache-zookeeper-3.5.5-bin.tar.gz
sudo mv apache-zookeeper-3.5.5-bin /usr/local
ln -s apache-zookeeper-3.5.5-bin zookeeper
```

# 安装-单机部署
## 单机配置
* 依赖：zookeeper是java开发的，所以首先要有java环境，配置JAVA_HOME，这里不展开了，我的java版本是jdk-1.8
* 开始安装，非常简单
```bash
sudo mkdir /data/zookeeper
cd /usr/local/zookeeper/conf && sudo cp zoo_sample.cfg zoo.cfg
```

## 启动
```c
cd /usr/local/zookeeper/bin
sudo ./zkServer.sh start
netstat -an|grep 2181 
#或者直接查看服务状态 sudo ./zkServer.sh status
```
* 查看端口在监听状态，说明服务已经启动了。
`tcp46      0      0  *.2181                 *.*                    LISTEN`

## 测试一下
```bash
./zkCli.sh #进入命令行模式
help #查看支持的命令
```
```c
ZooKeeper -server host:port cmd args
	addauth scheme auth
	close
	config [-c] [-w] [-s]
	connect host:port
	create [-s] [-e] [-c] [-t ttl] path [data] [acl]
	delete [-v version] path
	deleteall path
	delquota [-n|-b] path
	get [-s] [-w] path
	getAcl [-s] path
	history
	listquota path
	ls [-s] [-w] [-R] path
	ls2 path [watch]
	printwatches on|off
	quit
	reconfig [-s] [-v version] [[-file path] | [-members serverID=host:port1:port2;port3[,...]*]] | [-add serverId=host:port1:port2;port3[,...]]* [-remove serverId[,...]*]
	redo cmdno
	removewatches path [-c|-d|-a] [-l]
	rmr path
	set [-s] [-v version] path data
	setAcl [-s] [-v version] [-R] path acl
	setquota -n|-b val path
	stat [-w] path
	sync path
```

```bash
create /my_test 111
get /my_test
```


* 停止服务
```bash
sudo ./zkServer.sh stop
```

# 安装-集群部署
## 集群配置
* 起三个服务组成zk集群，需准备各自的数据目录和配置文件
```bash
sudo mkdir /data/zk01 && echo "1" > /data/zk01/myid
sudo mkdir /data/zk02 && echo "2" > /data/zk01/myid
sudo mkdir /data/zk03 && echo "3" > /data/zk01/myid
cd /usr/local/zookeeper/conf && sudo cp zoo_sample.cfg zk01.cfg
vi zk01.cfg
```
```bash
tickTime=2000
initLimit=10
syncLimit=5
dataDir=/data/zk01
clientPort=2181
server.1=127.0.0.1:6001:6101
server.2=127.0.0.1:6002:6102
server.3=127.0.0.1:6003:6103
```
* 按上面的格式创建zk02（端口2182）、zk03（端口2183）的配置。

## 启动
```c
cd /usr/local/zookeeper/bin
sudo ./zkServer.sh start /usr/local/zookeeper/conf/zk01.cfg
sudo ./zkServer.sh start /usr/local/zookeeper/conf/zk02.cfg
sudo ./zkServer.sh start /usr/local/zookeeper/conf/zk03.cfg
./zkServer.sh status /usr/local/zookeeper/conf/zoo3.cfg #查看集群状态
```

## 测试一下
```bash
sudo zkCli.sh -server 127.0.0.1:2181 #进入zk01
create /my_test_2181 2181 #创建一个结点
sudo zkCli.sh -server 127.0.0.1:2183 #再起一个命令行，进入zk03
get /my_test_2181
```
* 在终端可以看到在zk03上可以看到zk01创建的节点数据，说明集群数据保持同步。

`
[zk: 127.0.0.1:2183(CONNECTED) 0] get /my_test_2181
2181
`
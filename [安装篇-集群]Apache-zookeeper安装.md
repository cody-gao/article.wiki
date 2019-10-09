## 下载源码
* 从[Apache官网](https://www.apache.org/dyn/closer.cgi/zookeeper/)找到最新稳定版本下载（注意3.5.5版本以后一定要下载bin的包，非bin包不提供源码，无法安装），当前是[zookeeper 3.5.5](https://mirrors.tuna.tsinghua.edu.cn/apache/zookeeper/current/apache-zookeeper-3.5.5-bin.tar.gz)

```bash
wget https://mirrors.tuna.tsinghua.edu.cn/apache/zookeeper/current/apache-zookeeper-3.5.5-bin.tar.gz
tar zxvf apache-zookeeper-3.5.5-bin.tar.gz
sudo mv apache-zookeeper-3.5.5-bin /usr/local
ln -s apache-zookeeper-3.5.5-bin zookeeper
```

## 安装-单机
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
sudo ./zkServer.sh status
```

## 安装-集群

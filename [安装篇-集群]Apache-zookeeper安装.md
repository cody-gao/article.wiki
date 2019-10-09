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
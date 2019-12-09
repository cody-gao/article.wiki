## 安装java
* 去apache官网下载 https://www.oracle.com/technetwork/java/javase/downloads/jdk8-downloads-2133151.html
* scp到centos服务器
```bash
scp jdk-8u231-linux-x64.tar.gz root@49.232.166.236:/root
```
* 进入目录后解压安装
```bash
tar zxvf jdk-8u231-linux-x64.tar.gz -C /usr/local/java/
ln -s /usr/local/java/jdk1.8.0_231/bin/java /usr/bin/java #注意这里的版本231
java -version #查看安装是否成功
```
* 添加JAVA_HOM等环境变量, vim /etc/profile
```bash
#my config
export JAVA_HOME=/usr/local/java/jdk1.8.0_231
export JRE_HOME=${JAVA_HOME}/jre
export CLASSPATH=.:${JAVA_HOME}/lib:${JRE_HOME}/lib
export PATH=${JAVA_HOME}/bin:$PATH
```

* 查看是否安装成功
```bash
java -version
```


## 安装tomcat
* 去apache官网下载tomcat,注意选择bin的包：http://mirrors.tuna.tsinghua.edu.cn/apache/tomcat/tomcat-9/v9.0.27/bin/apache-tomcat-9.0.27.tar.gz
```bash
scp apache-tomcat-9.0.27.tar.gz root@49.232.166.236:/root
tar zxvf apache-tomcat-9.0.27.tar.gz -C /usr/local/java/
cd /usr/local/java
ln -s apache-tomcat-9.0.27 tomcat
```
## 配置tomcat
```bash
cd /etc/profile.d/ && vim tomcat.sh

CATALINA_BASE=/usr/local/tomcat
PATH=$CATALINA_BASE/bin:$PATH
export PATH CATALINA_BASE

source tomcat.sh
```
## 启动tomcat
```bash
mkdir -p /usr/local/tomcat/logs
/usr/local/tomcat/bin/startup.sh #保证脚本有权限，若关闭使用shutdown.sh
ps -ef|grep tomcat #查看tomcat是否启动,若不启动查看logs下的日志文件哪里有错误
netstat -anp|grep 8080 #查看tomcat默认8080端口是否存在
http://49.232.166.236:8080/ # 默认目录：/usr/local/tomcat/webapps/ROOT/，打开浏览器查看首页index.jsp
```

# mac下使用包管理器brew安装redis
```bash
brew search redis
brew install redis@4.0
```
* 安装完成，记住下面的安装路径

`redis@4.0 is keg-only, which means it was not symlinked into /usr/local,
because this is an alternate version of another formula.

If you need to have redis@4.0 first in your PATH run:
  echo 'export PATH="/usr/local/opt/redis@4.0/bin:$PATH"' >> ~/.bash_profile


To have launchd start redis@4.0 now and restart at login:
  brew services start redis@4.0
Or, if you don't want/need a background service you can just run:
  /usr/local/opt/redis@4.0/bin/redis-server /usr/local/etc/redis.conf
==> Summary
🍺  /usr/local/Cellar/redis@4.0/4.0.14: 13 files, 2.8MB`


# 配置redis
### 配置环境变量
```bash
echo 'export PATH="/usr/local/opt/redis@4.0/bin:$PATH"' >> ~/.bash_profile
```
* 在终端输入 echo $PATH|grep redis 看是否生效

### 以守护进程方式启动
修改 redis.conf中daemonize为yes

### 启动
* 默认运行在本机 6379端口，执行后查看启动是否成功 
```bash
redis-server /usr/local/etc/redis.conf
redis-cli ping #查看是否ping通
ps aux|grep redis #或者查看进程
```


### 使用命令行测试
```bash
redis-cli
```

### 卸载命令
```bash
brew uninstall redis rm ~/Library/LaunchAgents/homebrew.mxcl.redis.plist
```
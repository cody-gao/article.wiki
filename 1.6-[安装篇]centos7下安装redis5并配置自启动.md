## 安装redis 5
* 跳过...

## 配置redis自启动
* 1、自启动脚本

```bash
vim /etc/init.d/redis  #编写脚本 (输入下面的代码)

# chkconfig: 2345 10 90
# description: Start and Stop redis

PATH=/usr/local/bin:/sbin:/usr/bin:/bin

REDISPORT=6379 #实际环境而定
EXEC=/usr/local/redis/redis-server #实际环境而定
REDIS_CLI=/usr/local/redis/redis-cli #实际环境而定

PIDFILE=/var/run/redis_6379.pid
CONF="/usr/local/redis/redis.conf" #实际环境而定

case "$1" in
        start)
                if [ -f $PIDFILE ]
                then
                        echo "$PIDFILE exists, process is already running or crashed."
                else
                        echo "Starting Redis server..."
                        $EXEC $CONF
                fi
                if [ "$?"="0" ]
                then
                        echo "Redis is running..."
                fi
                ;;
        stop)
                if [ ! -f $PIDFILE ]
                then
                        echo "$PIDFILE exists, process is not running."
                else
                        PID=$(cat $PIDFILE)
                        echo "Stopping..."
                        $REDIS_CLI -p $REDISPORT SHUTDOWN
                        while [ -x $PIDFILE ]
                        do
                                echo "Waiting for Redis to shutdown..."
                                sleep 1
                        done
                        echo "Redis stopped"
                fi
                ;;
        restart|force-reload)
                ${0} stop
                ${0} start
                ;;
        *)
                echo "Usage: /etc/init.d/redis {start|stop|restart|force-reload}" >&2
                exit 1
esac
```

* 2、配置开机启动
```bash
chmod 755 /etc/init.d/redis #设置文件redis的权限，让Linux可以执行
chkconfig redis on    #开启服务自启动
chkconfig --list      #查看所有注册的脚本文件
service redis start   #启动
service redis stop    #关闭redis
```

* 3、检测是否成功
```bash
reboot  #重启--如果是centos6.5学过来的，init 0与init 6一样在centos7适用
ps aux|grep redis #查看redis进程是否存在
```
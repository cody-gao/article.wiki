### 使用git下载phpredis扩展

* 创建个用于存储常用文件包的目录
```bash
cd /usr/local/var/ && mkdir /usr/local/var/package_cody && cd /usr/local/var/package_cody
``` 
* 由于brew中不支持php-redis扩展安装，这里采用源码安装

* 查找phpredis 扩展版本，我们这里使用4.0.14版本 https://github.com/phpredis/phpredis/archive/4.0.1.tar.gz 并下载
```bash
wget https://github.com/phpredis/phpredis/archive/4.0.1.tar.gz
```

```bash
cd phpredis
sudo phpize #生成configure文件
whereis php-config #查找php-config的位置
./configure --with-php-config=/usr/bin/php-config
```

```bash
make && make install 
```
* 提示：Installing shared extensions:     /usr/local/Cellar/php/7.3.9_1/pecl/20180731/, 注意这里的目录要和php.ini中的一致，否则会有版本不兼容问题`
```bash
cd /usr/local/Cellar/php/7.3.9_1/pecl/20180731/ && ls
```
* 通过phpinfo()查看php安装路径`
```bash
php -r "echo phpinfo();"|grep exten --col
```

* 可以看到：extension_dir => /usr/local/lib/php/pecl/20180731 => /usr/local/lib/php/pecl/20180731,这里和上面的扩展安装目录一致，通过软链建立的链接，下面可以看到redis.so，说明安装成功
```bash
ls -al /usr/local/lib/php/pecl/20180731
```

* 修改php.ini加入扩展
```bash
vi /usr/local/etc/php/7.3/php.ini
extension=redis.so
```

### 重启php-fpm
```bash
kill -USR2 $(ps -ax | grep php-fpm|awk '{print $1}')
php -m|grep redis
```

### 遇到的问题及解决办法

* make && make install  出现以下出错，说明版本不对，我下载的redis版本是4.0.14

* ./common.h:12:10: fatal error: 'zend_smart_str.h' file not found 

* 若出现无法生成so文件，cp时提示错误则是因为mac的安全限制，运行下面命令若状态是enable则是打开了安全限制
```bash
csrutil status
```

* 进入mac的安全模式，重启电脑并按住command+r` ,进入终端，输入下面命令并重启
```bash
csrutil disable
```

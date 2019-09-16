### 使用git下载phpredis扩展

* 创建个用于存储常用文件包的目录
```bash
cd /usr/local/var/ && mkdir /usr/local/var/package_cody && cd /usr/local/var/package_cody
``` 
* 由于brew中不支持php-redis扩展安装，这里采用源码安装

* 查找phpredis 扩展版本，我们这里使用4.0.14版本 http://pecl.php.net/package-stats.php ,找到redis的4.0.1版本
http://pecl.php.net/get/redis-4.0.1.tgz 并下载
或者使用git仓库下载 https://github.com/phpredis/phpredis/releases

```bash
wget http://pecl.php.net/get/redis-4.0.1.tgz
```

```bash
cd phpredis
sudo phpize #生成configure文件
whereis php-config #查找php-config的位置
./configure --with-php-config=/usr/local/php/bin/php-config
```

```bash
make && make install 
```
`提示：Installing shared extensions:     /usr/lib/php/extensions/no-debug-non-zts-20131226/`


### 遇到的问题及解决办法

* make && make install  出现以下出错，说明版本不对，我下载的redis版本是4.0.14

`./common.h:12:10: fatal error: 'zend_smart_str.h' file not found`

* 若出现无法生成so文件，cp时提示错误则是因为mac的安全限制，运行下面命令若状态是enable则是打开了安全限制
```bash
csrutil status

```
* 进入mac的安全模式，重启电脑并按住command+r` ,进入终端，输入下面命令并重启
```bash
csrutil disable
```

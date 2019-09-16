### 使用git下载phpredis扩展

* 创建个用于存储常用文件包的目录
```bash
cd /usr/local/var/ && mkdir /usr/local/var/package_cody && cd /usr/local/var/package_cody
``` 
* 由于brew中不支持php-redis扩展安装，这里采用源码安装
```bash
git clone git@github.com:phpredis/phpredis.git
```

* 通过git拉渠道phpredis二进制安装包后，下面开始安装
```bash
cd phpredis
phpize #生成configure文件
whereis php-config #查找php-config的位置
./configure --with-php-config=/usr/local/php/bin/php-config
```

```bash
make && make install
```
* 出现以下出错，说明版本不对，我下载的redis版本是4.0.14

`./common.h:12:10: fatal error: 'zend_smart_str.h' file not found`
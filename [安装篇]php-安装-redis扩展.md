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
```
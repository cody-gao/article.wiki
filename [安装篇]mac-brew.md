# brew 安装
* brew的安装，参考官网：http://brew.sh/ ，一个命令就搞定：
```bash
/usr/bin/ruby -e "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/master/install)"
```

# brew php相关
* 安装好brew之后，先安装php7。安装php7之前，要先更新一下brew的源并加入一些第三方的库：

```bash
brew update

brew tap homebrew/dupes

brew tap homebrew/versions

brew tap homebrew/homebrew-php
```

# homebrew/php:和php关联的formulae https://github.com/Homebrew/homebrew-php
* denji/nginx: nginx modules 的tap https://github.com/denji/homebrew-nginx
* InstantClientTap/instantclient: Oracle客户端实例的tap https://github.com/InstantClientTap/homebrew-instantclient 
* petere/postgresql: 允许同时安装多个PostgreSQL版本的tap https://github.com/petere/homebrew-postgresql
* dunn/emacs: Emacs package的tap https://github.com/dunn/homebrew-emacs
* sidaf/pentest: 渗透测试工具的tap https://github.com/sidaf/homebrew-pentest
* osrf/simulation: 机器仿真的tap https://github.com/osrf/homebrew-simulation
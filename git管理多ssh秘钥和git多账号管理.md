最近建了自己个人的github账号，同时还有本公司的和其他公司github账号，发现对于多账号这块设置很容易出错，现在分享给大家。

# 先来了解一些基本概念
## `git账号`是什么，对应的即用户名+邮箱?
* 我的个人账号 codygao 25013xxxx@qq.com
* 我的学习账号 java09xxxxxx java09xxxxxx@java09xxxxxx
* 我的公司账号 gaoxxx gaoxxx@xxx.com

## `git的地址`是什么，可以是本地ip，也可以是域名？
* 我的个人git地址 github.com
* 我的学习空间git地址 gitlab.kaikeba.com
* 我的公司git地址 git.xxx.com

##ssh(Secure Shell)是什么,一个功能是提供客户端和服务端的安全认证，这里指通过公钥、私钥的方式来交互，流程如下
** 客户端生成某git地址的公钥和私钥
** 把公钥保存到git地址上
** 客户端通过本地私钥和服务端建立安全连接，保持通信
** 通过git命令拉取远程服务器分支到本地

## 开始操作吧,这里讲一个连接学习地址的列子，多账号操作重复下面步骤即可。
* 创建公钥和私钥：
* `ssh-keygen -t rsa -C "java09xxxx@java09xxxx"`

* 注意这里要起个**单独的名字id_rsa_java09**，否则会覆盖id_rsa之前的配置： 
* Enter file in which to save the key (/Users/didi/.ssh/id_rsa):

* 之后一路回车就好了，进去后可以看到 id_rsa_java09的私钥和id_rsa_java09.pub的公钥，**利用ssh-add添加私钥**，下一步copy公钥内容并粘贴到gitlab.kaikeba.com中
* `cd /Users/didi/.ssh/ && ls`
* `cat id_rsa_java09.pub` ，
* `ssh-add id_rsa_java09`

* 在**服务端个人中心中添加公钥**，打开gitlab.kaikeba.com，右键右上角的个人头像，进入 setting,选择页面左边SSH keys进入后，Add an SSH key中添加公钥，名字用默认的就好

* 创建项目目录，通过git命令拉取项目
* `mkdir kkbproject/ && cd kkbproject`
* `git init`
* 可以看到生成**.git目录**，里面存着本项目的一些本地配置，比如**config文件**, Reinitialized existing Git repository in /Users/didi/Desktop/kkbproject/.git/
* 添加本地git账号，及用户名和邮箱
* git `config --local user.name "java09xxxxxx`
* `git config --local user.email "java09xxxxxx"`
* 查看本地配置是否添加成功，如果没有也可以手动添加，记得source一下
* `cat .git/config`

`[core]`
	`repositoryformatversion = 0`
	`filemode = true`
	`bare = false`
	`logallrefupdates = true`
	`ignorecase = true`
	`precomposeunicode = true`
	`[user]`
	`name = java09xxxxxx`
	`email = java09xxxxxx`

* 然后回到客户端测试下ssh是否建立成功。
* `ssh -T git@gitlab.kaikeba.com`
* 成功后会看到 Welcome to GitLab, @java09! 

* 最后就可以拉取远程分支了，比如我的是
* `git clone git@gitlab.kaikeba.com:java/java09/java09.git`

## 结束，你学会了吗
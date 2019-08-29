最近建了自己个人的github账号，同时还有本公司的和其他公司github账号，发现对于多账号这块设置很容易出错，现在分享给大家。

# 先来了解一些基本概念
## `git账号`是什么，对应的即用户名+邮箱?
* 我的个人账号 codygao 25013xxxx@qq.com
* 我的学习账号 java09xxxxxx java09xxxxxx@java09xxxxxx
* 我的公司账号 gaoxxx gaoxxx@xxx.com

## `git的地址`是什么，可以是本地ip，也可以是域名？
* 我的个人git地址 github.com
* 我的学习空间git地址 gitlab.kaikeba.com
 我的公司git地址 git.xxx.com

##ssh(Secure Shell)是什么,一个功能是提供客户端和服务端的安全认证，这里指通过公钥、私钥的方式来交互，流程如下
** 客户端生成某git地址的公钥和私钥
** 把公钥保存到git地址上
** 客户端通过本地私钥和服务端建立安全连接，保持通信
** 通过git命令拉取远程服务器分支到本地

#开始操作吧,这里讲如何通过我的学习账号连接学习地址，并拉取某个分支代码
* 创建公钥和私钥：
ssh-keygen -t rsa -C "java09xxxx@java09xxxx"
* 注意这里要起个单独的名字id_rsa_java09，否则会覆盖id_rsa之前的配置： 
Enter file in which to save the key (/Users/didi/.ssh/id_rsa):
* 之后一路回车就好了 cd /Users/didi/.ssh/ && ls 进去后可以看到 id_rsa_java09的私钥和id_rsa_java09.pub的公钥
cat id_rsa_java09.pub  ，下一步copy公钥内容并粘贴到gitlab.kaikeba.com中
*在服务端个人中心中添加公钥
打开gitlab.kaikeba.com，右键右上角的个人头像，进入 setting,选择页面左边SSH keys进入后，Add an SSH key中添加公钥，名字用默认的就好。
*
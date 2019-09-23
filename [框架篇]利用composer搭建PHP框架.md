## 下载第三方类包
* 准备工作：下载安装composer，创建好自己的项目目录，比如myframework
* 先认识下一个php的package仓库[packagist](https://packagist.org/packages/guzzlehttp/guzzle)，丰富的开源库，类似于java中的jar包的使用方式，通过composer包管理器来管理。
* 或者从github上搜索 php router, https://github.com/search?q=php+router&type=Repositories.
* 我们选择macaw的router组件,开始安装，更改composer.json
```php
require: {
    "noahbuscher/macaw": "dev-master"
}
```
`composer提示生成如下文件,使用过composer的应该知道：composer.json	composer.lock	vendor`

## 创建入口文件
* 在myframework中新建入口文件 public/index.php，其中public文件夹为对外暴露的文件（在nginx上可以访问的目录），编写index.php:
```php
//自动加载composer下的组件
require "../vendor/autoload.php";

require "../config/routes.php";
```
* 路由的核心功能就是请求分发，把http请求分发到对应的controller和action处理，use macaw router组件的用法，参考：https://packagist.org/packages/noahbuscher/macaw

* route.php中配置路由关系
```php
use \NoahBuscher\Macaw\Macaw;

Macaw::get('/', 'HomeController@index'); //home控制器

//路由分发
Macaw::dispatch();
```

* 在app/controllers下新建HomeController.php控制器（同目录下可以有个base控制器，做为所有控制器的基类）
```php
class HomeController extends BaseController
{
    public function __construct()
    {
    }

    public function index()
    {
        echo "home index";
    }
}
```
* 配置composer.json,使controllers文件和models文件可以自动加载,这里使用classmap方式

```json
{
    "require": {
        "noahbuscher/macaw": "dev-master"
    },
    "autoload": {
        "classmap": [
            "app/controllers",
            "app/models"
        ]
    }
}
```
* 配置完要刷新一下才能生效(执行后会刷新vender/composer/autoload_classmap.php中的namespace映射关系)，运行 
```bash
composer dump-autoload
```

## 创建nginx虚拟主机
打开nginx配置文件，添加一个虚拟主机,端口使用8081
```nginx
    server {
	listen 8081;
        server_name  localhost;
        location / {
            root /usr/local/var/www/hppro/myframework/public;
            index index.html index.htm index.php;
        }

        location ~ \.php$ {
	    root /usr/local/var/www/phppro/myframework/public;
            fastcgi_pass   127.0.0.1:9999;
            fastcgi_index  index.php;
	    fastcgi_param  SCRIPT_FILENAME  $document_root$fastcgi_script_name;
            include        fastcgi_params;
        }
    }
```
* 重启nginx
```bash
nginx -t #测试nginx是否配置正确
nginx -s reload #重启nginx
```

* 最后，查看入口文件是否可以正常访问 http://localhost:8081/ ，可以看到
`home index`。

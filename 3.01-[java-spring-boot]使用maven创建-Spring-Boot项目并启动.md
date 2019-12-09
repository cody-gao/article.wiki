## 方式一：maven创建Spring Boot项目
* 使用IDEA编辑器，选择New/Project,选择Maven方式创建，jdk版本选择安装的1.8.
### 项目版本定义
填入GroupId、ArtifactId、Version
```xml
    <groupId>com.cody</groupId>
    <artifactId>spring-test</artifactId>
    <version>1.0-SNAPSHOT</version>
```

### 项目简介和打包方式
* 打开pom.xml
```xml
 <name>springboot</name>
  <description>springboot</description>
  <packaging>war</packaging>
```

### 引入父配置文件
```xml
    <parent>
        <groupId>org.springframework.boot</groupId>
        <artifactId>spring-boot-starter-parent</artifactId>
        <version>2.0.4.RELEASE</version>
    </parent>
```

### 引入web相关的依赖加包
```xml
    <dependencies>
        <dependency>
        <groupId>org.springframework.boot</groupId>
        <artifactId>spring-boot-starter-web</artifactId>
        </dependency>
    </dependencies>
```
### 到此为止，一个web项目的启动配置就创建好了。

## maven下载依赖
```bash
mvn compile #执行（第一次执行会下载各种插件、依赖包慢点）生成的target文件
mvn test

mvn clean #可将根目录下生成的target文件移除 
mvn install # 生成target文件
```

## 创建项目
### 创建启动入口容器
```java
package com.codygao;

import org.springframework.boot.SpringApplication;
import org.springframework.boot.autoconfigure.SpringBootApplication;

@SpringBootApplication
public class SpringBootApplicationMain {
    public static void main(String[] args) {
        SpringApplication.run(SpringBootApplicationMain.class,args);
    }
}
```

### 创建demo控制器
```java
package com.codygao.controller;

import org.springframework.stereotype.Controller;
import org.springframework.web.bind.annotation.ResponseBody;

@Controller
@ResponseBody
public class HelloController {
    public String hello(){
        return "helloController hello method";
    }
}
```

## 方式二：IDEA中使用Spring Initializr自动创建项目
* 打开IDEA，选择New Project,选择 `Spring Initializr`,下一步填入基本配置信息
* 选择 Web，Spring Web, 完成创建（注：这里可以通过界面选择各种组件库，真是太方便了）。
* 查看bom.xml会自动生成web、test和build信息。
```xml
    <dependencies>
        <dependency>
            <groupId>org.springframework.boot</groupId>
            <artifactId>spring-boot-starter-web</artifactId>
        </dependency>

        <dependency>
            <groupId>org.springframework.boot</groupId>
            <artifactId>spring-boot-starter-test</artifactId>
            <scope>test</scope>
            <exclusions>
                <exclusion>
                    <groupId>org.junit.vintage</groupId>
                    <artifactId>junit-vintage-engine</artifactId>
                </exclusion>
            </exclusions>
        </dependency>
    </dependencies>

    <build>
        <plugins>
            <plugin>
                <groupId>org.springframework.boot</groupId>
                <artifactId>spring-boot-maven-plugin</artifactId>
            </plugin>
        </plugins>
    </build>
```

## 方式三：从maven网站创建
* 1、访问http://start.spring.io/
* 2、选择构建工具Maven Project、Spring Boot版本2.1.1以及一些工程基本信息

## 启动
### 方式一 编辑器启动
* 在编辑器中，右键启动文件，比如我的启动文件是 SpringBootApplicationMain，点击`Run`

### 方式二 命令启动
```bash
mvn install
mvn spring-boot:run
```

### 方式三 java命令jar文件启动
```bash
mvn install #首先回到项目文件夹中把这个项目编译一下
cd target #编译完成后切换到target目录，发现多了一个jar后缀的文件
java -jar xxx-SNAPSHOT.jar #启动jar包
```

## 完整代码
* https://github.com/cody-gao/SpringBootStudy
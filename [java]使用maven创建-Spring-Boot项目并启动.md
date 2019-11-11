## maven创建Spring Boot项目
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

## 启动
### 方式一 编辑器启动
* 在编辑器中，右键启动文件，比如我的启动文件是 SpringBootApplicationMain，点击`Run`

### 方式二 命令启动
```bash
mvn spring-boot:run
```

### 方式三 java命令jar文件启动
```bash
mvn install #首先回到项目文件夹中把这个项目编译一下
cd target #编译完成后切换到target目录，发现多了一个jar后缀的文件
java -jar girl-0.0.1-SNAPSHOT.jar #启动jar包
```

## 对tomcat相关定义

### 打包
* <scope>provided</scope>指定只在编译和测试的时候使用tomcat，打包的时候不打进去，主要用于打war包时使用
```xml
        <dependency>
            <groupId>org.springframework.boot</groupId>
            <artifactId>spring-boot-starter-tomcat</artifactId>
        <scope>provided</scope>           
        </dependency>
```

### 引入jsp相关的支持jar包
```xml
<!-- servlet依赖. -->
        <dependency>
              <groupId>javax.servlet</groupId>
              <artifactId>javax.servlet-api</artifactId>              
        </dependency>
<!-- jstl库的支持.-->
        <dependency>
               <groupId>javax.servlet</groupId>
               <artifactId>jstl</artifactId>
        </dependency>
<!-- tomcat的支持.-->
        <dependency>
               <groupId>org.apache.tomcat.embed</groupId>
               <artifactId>tomcat-embed-jasper</artifactId>
               
        </dependency>
```

### 数据库相关依赖
```xml
       <!-- mysql-->
        <dependency>
            <groupId>mysql</groupId>
            <artifactId>mysql-connector-java</artifactId>
            <version>5.1.21</version>
        </dependency>
 
        <!-- jpa-->
        <dependency>
            <groupId>org.springframework.boot</groupId>
            <artifactId>spring-boot-starter-data-jpa</artifactId>
        </dependency>
```

### 开启热部署功能
```xml
<dependency>
            <groupId>org.springframework.boot</groupId>
            <artifactId>spring-boot-devtools</artifactId>
            <optional>true</optional> <!-- 这个需要为 true 热部署才有效 -->
 </dependency>
```

### 指定java版本
```xml
    <properties>
        <java.version>1.8</java.version>
    </properties>
```

### 指定构建方法
```xml
 <build>
        <plugins>
            <plugin>
                <groupId>org.springframework.boot</groupId>
                <artifactId>spring-boot-maven-plugin</artifactId>
            </plugin>
        </plugins>
 </build>
```
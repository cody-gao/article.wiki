## spring boot使用maven集成MyBatis。
* 上一篇我们为spring boot创建了启动容器和入口控制器，可以接收外部请求，接下来我们集成数据层。

### 环境参数
* 开发工具：IDEA
* 基础工具：Maven+JDK8
* 所用技术：SpringBoot+Mybatis
* 数据库：MySQL
* SpringBoot版本：2.1.0

### 创建database和数据表user

```sql
CREATE TABLE `user` (
  `id` int(13) NOT NULL AUTO_INCREMENT COMMENT '主键',
  `name` varchar(33) DEFAULT NULL COMMENT '姓名',
  `age` int(3) DEFAULT NULL COMMENT '年龄',
  `money` double DEFAULT NULL COMMENT '账户余额',
  PRIMARY KEY (`id`)
) ENGINE=InnoDB AUTO_INCREMENT=5 DEFAULT CHARSET=utf8
```
### 引入mybatis、mysql-connector依赖
```xml
        <dependency>
            <groupId>org.mybatis.spring.boot</groupId>
            <artifactId>mybatis-spring-boot-starter</artifactId>
            <version>1.3.2</version>
        </dependency>
        <dependency>
            <groupId>mysql</groupId>
            <artifactId>mysql-connector-java</artifactId>
            <scope>runtime</scope>
        </dependency>
        <dependency>
```

### 配置 application.properties中，数据库连接配置
```yaml
# 数据源配置
spring.datasource.url=jdbc:mysql://127.0.0.1:3306/springbootdb?useUnicode=true&characterEncoding=utf8&useSSL=false&serverTimezone=GMT%2B8
spring.datasource.username=xxxx
spring.datasource.password=xxxxxxx
spring.datasource.driver-class-name=com.mysql.cj.jdbc.Driver
```

## 创建`bean`、`service`、`dao`目录
* 和package com.codygao.controller 的同级目录，分别对应数据对象层，数据层接口，数据持久化层，实现了一个ORM。

* User Bean
```java
@Data #lombok的注解,自动实现getter、setter、tostring等
public class User {

    private int id;

    @NotEmpty(message = "name不能为空")
    private String name;

    private int age;

    private double money;
}
```

## 注解方式

* User Service
```java
@Service #服务层注解
public class UserService {
    @Autowired #自动装配，注入Dao层
    private UserDao userDao;

    public void insertUser(String name, Integer age, double money) {
        userDao.insertUser(name, age, money);
    }
}
```

* User Dao
```java
@Mapper #dao层注解：配置和bean层的映射
public interface UserDao {
    /**
     * 查询所有用户信息
     */
    @Select("SELECT * FROM user")
    List<User> findAllUser();

    @Insert("INSERT INTO user(name, age,money) VALUES(#{name}, #{age}, #{money})")
    void insertUser(@Param("name") String name, @Param("age") Integer age, @Param("money") Double money);
}
```

### 控制层
* 创建一个控制层，来测试mybatis是否正常工作。
```java
@RestController
@RequestMapping("/user")
public class UserController {

    @Autowired #自动注入业务层service
    private UserService userService;

    @RequestMapping(value = "/selectAllUser")
    public List<User> selectAllUser(@RequestParam("name") String name, @RequestParam("age") Integer age,
                                    @RequestParam("money") double money) {

        userService.insertUser(name, age, money);
        return userService.selectAllUser();
    }
}
```

### 测试
* http://localhost:8088/user/selectAllUser?name=cody&age=100&money=99.0

## xml配置方式
* 注解方式适合简单sql，xml方式适合连表查询等复杂方式
* 创建mapper的xml配置
* 在resources资源文件夹下创建`mapper`文件夹，然后创建UserMapper.xml
```xml
<?xml version="1.0" encoding="UTF-8"?>
<!DOCTYPE mapper PUBLIC "-//mybatis.org//DTD Mapper 3.0//EN"
        "http://mybatis.org/dtd/mybatis-3-mapper.dtd">

<mapper namespace="com.codygao.dao.UserDao">
    <select id="findUserByName" parameterType="String" resultType="com.codygao.bean.User">
        SELECT * FROM user WHERE name = #{name} LIMIT 1
    </select>
</mapper>
```

* UserDao中添加接口
```
    /**
     * 通过名字查询用户信息
     */
    User findUserByName(String name);
```

* 配置文件application.properties添加mapper文件的位置
```yaml
#mybatis配置
mybatis.mapper-locations=classpath:mapper/*.xml
```

## 完整代码
* https://github.com/cody-gao/SpringBootStudy
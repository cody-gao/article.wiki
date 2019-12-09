## 使用模板thymeleaf
### 依赖配置
1. bom.xml载入模板依赖
```xml
        <dependency>
            <groupId>org.springframework.boot</groupId>
            <artifactId>spring-boot-starter-thymeleaf</artifactId>
        </dependency>
```

2. 配置文件配置 application.properties
```yml
spring.thymeleaf.cache=false
spring.thymeleaf.prefix=classpath:/templates/
spring.thymeleaf.suffix=.html
spring.thymeleaf.mode=HTML5
spring.thymeleaf.encoding=UTF-8

```

3. 控制器载入Model
```java
@Controller
public class HelloController {
    @RequestMapping("hello")
    public String hello(Model model){
        model.addAttribute("userName","codygao");
        model.addAttribute("phone","13269661111");
        return "user";
    }
}
```

4. resources目录创建`templates`文件夹，并创建对应的user.html
```html
<!DOCTYPE HTML>
<html xmlns:th="http://www.thymeleaf.org">
<head>
    <title>SpringBoot模版渲染</title>
    <meta http-equiv="Content-Type" content="text/html;charset=UTF-8"/>
</head>
<body>
<p th:text="${userName}"/>
<p th:text="${phone}"/>
</body>
</html>
```

5. 访问
http://localhost:8088/hello

## 完整代码
* https://github.com/cody-gao/SpringBootStudy
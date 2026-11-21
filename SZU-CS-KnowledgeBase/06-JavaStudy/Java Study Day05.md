

# Spring 与 SpringBoot 详解

## 一、Spring 是什么

**Spring** 是一个开源的 Java 企业级应用开发框架，2003 年由 Rod Johnson 发布，核心思想是 **IoC（控制反转）** 和 **AOP（面向切面编程）**。

### 核心模块

```
Spring Framework
├── Core Container    → BeanFactory, ApplicationContext（IoC 容器）
├── AOP               → 面向切面编程，事务、日志等
├── Data Access       → JDBC、事务管理、ORM 整合
├── Web               → Spring MVC、WebFlux
├── Test              → Spring TestContext
└── Messaging         → 消息支持
```

### Spring 的痛点

1. **配置繁琐**：XML 配置文件满天飞（早期）或大量 Java Config
2. **依赖管理麻烦**：版本冲突、手动引入一堆依赖
3. **部署复杂**：需要单独的 Tomcat/Jetty 容器，打 war 包部署
4. **入门门槛高**：新手配置一个 Spring MVC 项目可能要半天

## 二、SpringBoot 是什么

**SpringBoot** 是 Spring 家族的子项目（2014 年发布），可以理解为 **Spring 的脚手架 + 自动配置工具**，目的是**简化 Spring 应用的初始搭建和开发过程**。

> 一句话：**SpringBoot 不是取代 Spring，而是基于 Spring 之上的"约定优于配置"封装。**

### 核心特性（四大神器）

| 特性 | 说明 |
|------|------|
| **起步依赖 Starter** | 一个依赖搞定一整套相关 jar，如 `spring-boot-starter-web` |
| **自动配置 Auto-Configuration** | 根据类路径下的 jar 自动配置 Bean |
| **内嵌服务器** | 内置 Tomcat/Jetty/Undertow，打成 jar 直接运行 |
| **Actuator 生产级监控** | 开箱即用的健康检查、指标监控 |

## 三、核心区别对比

| 对比维度 | Spring | SpringBoot |
|---------|--------|------------|
| **定位** | 基础框架 | 脚手架（基于 Spring） |
| **配置方式** | XML / Java Config，手动配置 | 约定优于配置，自动配置 |
| **依赖管理** | 手动引入，易冲突 | Starter 自动管理版本 |
| **应用服务器** | 外部 Tomcat，打 war 包 | 内嵌 Tomcat，打 jar 包 |
| **启动方式** | 部署到容器后启动 | `main` 方法直接启动 |
| **项目结构** | 自由 | 约定的标准结构 |
| **入门难度** | 高（配置多） | 低（开箱即用） |
| **微服务支持** | 需自行整合 | 配合 Spring Cloud 原生支持 |

## 四、代码对比直观感受

### Spring MVC 项目（XML 配置时代）

```xml
<!-- web.xml：配置 DispatcherServlet -->
<servlet>
    <servlet-name>dispatcher</servlet-name>
    <servlet-class>org.springframework.web.servlet.DispatcherServlet</servlet-class>
    <init-param>
        <param-name>contextConfigLocation</param-name>
        <param-value>/WEB-INF/spring-mvc.xml</param-value>
    </init-param>
    <load-on-startup>1</load-on-startup>
</servlet>

<!-- spring-mvc.xml：扫描包、视图解析器、注解驱动... -->
<context:component-scan base-package="com.example"/>
<mvc:annotation-driven/>
<bean class="org.springframework.web.servlet.view.InternalResourceViewResolver">
    <property name="prefix" value="/WEB-INF/views/"/>
    <property name="suffix" value=".jsp"/>
</bean>
```

还需要：Maven 手动引入一堆依赖、配置 Tomcat、打 war 包部署……

### SpringBoot 项目

```java
// 一个类搞定一切
@SpringBootApplication
public class Application {
    public static void main(String[] args) {
        SpringApplication.run(Application.class, args);
    }
}

@RestController
public class HelloController {
    @GetMapping("/hello")
    public String hello() {
        return "Hello World";
    }
}
```

```xml
<!-- pom.xml：一个 starter 搞定 web 全套依赖 -->
<dependency>
    <groupId>org.springframework.boot</groupId>
    <artifactId>spring-boot-starter-web</artifactId>
</dependency>
```

运行 `main` 方法 → 内嵌 Tomcat 启动 → 浏览器访问 `localhost:8080/hello` ✅

## 五、关系图解

```
┌─────────────────────────────────────────┐
│            SpringBoot 应用              │
│  ┌───────────────────────────────────┐  │
│  │  SpringBoot（自动配置 + Starter）  │  │
│  │  ┌─────────────────────────────┐  │  │
│  │  │   Spring Framework（核心）   │  │  │
│  │  │   IoC / AOP / MVC / JDBC... │  │  │
│  │  └─────────────────────────────┘  │  │
│  └───────────────────────────────────┘  │
└─────────────────────────────────────────┘
```

**类比理解**：
- **Spring** = 引擎、底盘、变速箱（核心零件）
- **SpringBoot** = 整车（零件已组装好，拧钥匙就能开）

## 六、SpringBoot 自动配置原理（面试高频）

```java
@SpringBootApplication  // 包含 @EnableAutoConfiguration
↓
@Import(AutoConfigurationImportSelector.class)
↓
加载 META-INF/spring/org.springframework.boot.autoconfigure.AutoConfiguration.imports
↓
根据 @Conditional 条件判断，决定哪些配置类生效
↓
例如：类路径有 tomcat-embed-core → 自动配置 TomcatServletWebServerFactory
```

**核心思想**：**"约定优于配置"** + **"条件化装配"**。

## 七、如何选择

| 场景 | 推荐 |
|------|------|
| 新项目（95%+ 情况） | **SpringBoot** |
| 学习 Spring 原理 | 先学 Spring，再用 SpringBoot |
| 维护老项目 | 看项目现状，可能仍是 Spring + XML |
| 微服务架构 | **SpringBoot + Spring Cloud** |
| 需要极致定制化 | Spring（手动控制每个细节） |

## 八、面试金句

> **Spring** 是 Java 企业级开发的基础框架，核心是 IoC 和 AOP，解决组件管理和解耦问题；**SpringBoot** 是基于 Spring 的脚手架，通过**起步依赖、自动配置、内嵌服务器**三大特性，实现"约定优于配置"，大幅降低 Spring 应用的搭建和部署成本。**两者不是替代关系，SpringBoot 是 Spring 的封装和增强。**

---


# 第一部分：为什么需要SpringBoot？（理论课）

## 1. 回顾Day4

昨天我们写：

```
ApplicationContext context =
        new AnnotationConfigApplicationContext(
                "com.study"
        );
```

然后：

```
UserService service =
        context.getBean(UserService.class);
```

流程：

```
启动Spring容器

↓

扫描@Component

↓

创建Bean

↓

@Autowired注入

↓

使用对象
```

---

但是问题来了：

如果这是一个真实网站：

用户访问：

```
www.xxx.com/user
```

谁调用：

```
service.register();
```

？

---

以前：

我们只能：

```
main(){

    service.register();

}
```

程序自己调用。

但是网站不是这样。

用户不可能运行你的main方法。

---

所以需要：

# Web服务器

例如：

Tomcat。

它负责：

监听网络请求。

流程：

```
用户浏览器

输入：

http://localhost:8080/hello


↓

Tomcat收到请求


↓

找到对应Java代码


↓

执行方法


↓

返回结果
```

---

# 2. Spring和SpringBoot区别

## Spring

核心：

IOC

DI

解决：

> 对象怎么管理

例如：

```
@Service
public class UserService{

}
```

---

## SpringBoot

解决：

> 怎么快速创建一个完整Web项目

它帮我们：

- 自动配置Spring
- 启动Tomcat
- 管理依赖
- 创建项目结构

---

所以：

关系：

```
Spring

负责：

对象管理


SpringBoot

负责：

快速构建Spring应用

+

Web环境
```

# SpringBoot启动流程（重点）

现在整体流程：

你运行：

```
main()
```

↓

执行：

```
SpringApplication.run()
```

↓

第一步：

创建Spring容器

↓

第二步：

读取配置

↓

第三步：

执行自动配置

↓

第四步：

扫描Bean

↓

第五步：

启动Tomcat

↓

第六步：

等待HTTP请求

---

画成图：

```
main()

 ↓

SpringApplication.run()

 ↓

创建ApplicationContext

 ↓

@ComponentScan

 ↓

创建Bean

 ↓

@Autowired注入

 ↓

启动Tomcat

 ↓

监听8080端口

 ↓

等待请求
```

## 1. SpringBoot启动

```
SpringApplication.run()
```

作用：

启动：

```
Spring容器
+
Tomcat服务器
+
自动配置
```

---

## 2. Bean扫描

通过：

```
@ComponentScan
```

扫描：

```
@Component
@Service
@Controller
@Repository
```

---

## 3. IOC验证

你刚刚完成：

```
@Service
public class UserService {

}
```

然后：

```
UserService service =
        context.getBean(UserService.class);
```

成功获取对象。

证明：

流程：

```
启动SpringBoot

↓

扫描@Service

↓

创建UserService Bean

↓

放入Spring容器

↓

getBean获取

↓

调用方法
```

```
Web后端程序

浏览器
 ↓
HTTP请求
 ↓
Tomcat
 ↓
SpringBoot
 ↓
Controller方法
 ↓
返回响应
```

# 一、为什么需要接收参数？

现在我们的接口：

```
@GetMapping("/hello")
public String hello(){

    return "hello springboot";

}
```

没有输入。

无论用户访问：

```
localhost:8080/hello
```

返回：

```
hello springboot
```

---

但是实际项目：

例如登录：

用户输入：

```
username=Tom
password=123456
```

后端必须接收：

```
String username

String password
```

然后：

```
Controller

↓

Service

↓

DAO

↓

数据库验证
```

---

所以：

Controller需要学习：

1. 路径参数
2. 请求参数
3. 请求体

---

# 二、HTTP请求基础

一个请求：

例如：

```
GET /user/1001
```

拆开：

## 请求方法

GET

表示：

查询。

---

## URL路径

```
/user/1001
```

表示：

访问哪个资源。

---

后端：

需要建立映射：

```
/user/1001

↓

Java方法
```

---

# 三、@PathVariable（路径参数）

场景：

查询用户。

例如：

请求：

```
GET /user/1001
```

其中：

1001

就是用户id。

---

创建：

```
@GetMapping("/user/{id}")
public String getUser(){

}
```

这里：

```
{id}
```

表示：

动态参数。

---

完整代码：

```
@GetMapping("/user/{id}")
public String getUser(
        @PathVariable Integer id
){

    return "用户id:" + id;

}
```

---

逐步分析：

请求：

```
localhost:8080/user/1001
```

Spring看到：

```
@GetMapping("/user/{id}")
```

匹配成功。

然后：

把：

```
1001
```

赋值给：

```
@PathVariable Integer id
```

最终：

执行：

```
return "用户id:" + id;
```

返回：

```
用户id:1001
```

# JSON对象返回（企业接口标准）

这是非常重要的一节。

因为真实后端项目：

**几乎不会返回字符串。**

不会：

```
用户id:1001
```

而是：

```
{
    "id":1001,
    "username":"Tom",
    "age":20
}
```

---

# 一、为什么需要JSON？

假设前端页面：

显示用户信息：

```
姓名：
年龄：
密码：
```

如果后端返回：

```
Tom 20 123456
```

前端无法准确知道：

哪个是名字？

哪个是年龄？

---

所以需要结构化数据：

JSON。

---

# 二、什么是JSON？

JSON：

JavaScript Object Notation

一种数据交换格式。

简单理解：

> 前后端通信使用的数据格式。

---

例如Java对象：

```
User user = new User();
```

里面：

```
id
username
age
```

转换成JSON：

```
{
    "id":1001,
    "username":"Tom",
    "age":20
}
```

---

# 三、SpringBoot为什么可以自动转换？

重点来了。

你的Controller：

```
@GetMapping("/user")
public User getUser(){

    User user = new User();

    return user;

}
```

返回：

Java对象。

但是浏览器收到：

JSON。

为什么？

因为：

SpringBoot里面有：

## Jackson

流程：

```
Java对象

↓

Jackson

↓

JSON字符串

↓

HTTP响应

↓

浏览器
```

---

# 项目结构整理

现在你的项目可能：

类似：

```
com.study.usersystem

├── UserSystemApplication

├── controller

│     └── HelloController

├── service

│     └── UserService

└── entity

      └── User
```

这个结构已经接近企业。

但是我们进一步规范：

---

目标：

```
com.study.usersystem

├── UserSystemApplication.java


├── controller
│
│    └── UserController.java


├── service
│
│    └── UserService.java


├── entity
│
│    └── User.java


├── dao
│
│    └── UserDao.java


└── config

     └── WebConfig.java
```

---

解释：

## controller

负责：

接收请求。

例如：

```
@GetMapping("/users")
```

---

## service

负责：

业务逻辑。

例如：

```
注册用户

判断用户名是否存在
```

---

## entity

实体对象。

对应数据库表。

例如：

数据库：

```
user表
```

对应：

```
User.java
```

---

## dao

数据库访问。

以后：

MyBatis-Plus写这里。

---

## config

配置。

例如：

- 跨域
- Redis
- JWT


## 1. SpringBoot项目启动

核心：

```
SpringApplication.run()
```

作用：

启动：

```
Spring IOC容器
        +
内置Tomcat
        +
自动配置
```

---

## 2. SpringBoot启动原理

理解：

```
@SpringBootApplication
```

包含：

### @ComponentScan

负责扫描：

```
@Component
@Service
@RestController
@Repository
```

创建Bean。

---

### @EnableAutoConfiguration

自动配置：

例如：

加入：

```
spring-boot-starter-webmvc
```

SpringBoot自动：

```
配置Spring MVC

启动Tomcat

配置JSON转换
```

---

### @SpringBootConfiguration

表示：

当前类是Spring配置入口。

---

# 二、IOC再次强化

你完成：

```
@Service
public class UserService {

}
```

然后：

```
context.getBean(UserService.class)
```

成功获取。

现在你应该形成这个思维：

以后看到：

```
@Service
```

马上想到：

```
Spring创建对象

↓

放入IOC容器

↓

其他地方可以注入使用
```

---

# 三、Controller开发

掌握：

```
@RestController
```

作用：

声明：

这是控制层。

---

接口：

```
@GetMapping("/hello")
```

建立：

```
HTTP请求

↓

Java方法
```

---

# 四、参数接收

掌握：

## 路径参数

```
@GetMapping("/user/{id}")

@PathVariable
```

例如：

```
/user/1001
```

---

## 查询参数

```
@RequestParam
```

例如：

```
/user?id=1001
```

---

# 五、JSON返回

这是今天非常重要的能力。

以前：

```
return "Tom";
```

现在：

```
return new User();
```

SpringBoot自动：

```
Java对象

↓

Jackson

↓

JSON

↓

浏览器
```

---

# 六、工程结构意识

现在你的项目已经符合：

经典三层架构：

```
Controller

负责接收请求


Service

负责业务逻辑


DAO

负责数据库


Entity

负责数据模型
```

这套结构会贯穿：

## 短链接项目

例如：

```
LinkController

LinkService

LinkMapper

Link
```

## AI知识库项目

例如：

```
DocumentController

DocumentService

DocumentRepository

Document
```
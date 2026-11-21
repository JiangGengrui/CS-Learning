# Day 6：MyBatis-Plus + MySQL 用户查询

## 一、今日目标与实际进度

今天把之前学到的 MySQL、DAO/ORM、Spring IOC、三层架构和 Spring Boot Web 接起来，完成按用户 ID 从 MySQL 查询用户并通过 HTTP 返回 JSON 的链路。

**已完成并验证：** 请求 `GET http://localhost:8081/users/1001` 能经过 Controller、Service、Mapper 查询数据库并返回用户对象。当前项目使用 `user-system-v1`，运行端口为 `8081`。

**本篇只记录已经做过的查询功能。** 注册、登录、增删改查全套、密码安全处理和未找到用户时的 HTTP 404 仍属于待完善事项。

## 二、查询链路总览

```text
浏览器 / HTTP 客户端
  GET /users/1001
        ↓
UserController.getUserById(1001)
        ↓
UserService.getUserById(1001)
        ↓
UserMapper.selectById(1001)
        ↓
MyBatis-Plus 根据实体映射生成查询 SQL
        ↓
MySQL 的 user 表
        ↓
结果映射为 User → Spring 将对象序列化为 JSON
```

每层职责清晰：Controller 处理 HTTP 输入/输出；Service 承接业务调用；Mapper 负责数据访问；MyBatis-Plus 根据 Mapper 方法和实体映射生成并执行 SQL。Mapper 是接口，由 MyBatis-Plus/MyBatis 在运行时提供实现，不需要手写这条简单按主键查询的 SQL。

## 三、实体类 User 与表映射

项目中的 `User` 对应数据库 `user` 表，包含 `id`、`username`、`password`、`age` 字段。主键使用 `Long`，年龄使用 `Integer`。

```java
@TableName("user")
public class User {
    @TableId(value = "id", type = IdType.INPUT)
    private Long id;

    private String username;
    private String password;
    private Integer age;
    // 构造方法、getter/setter 等
}
```

- `@TableName("user")` 指定实体对应的表名。
- `@TableId(value = "id", type = IdType.INPUT)` 指定主键字段及当前输入式 ID 策略；当前实现不会由 MyBatis-Plus 自动生成主键。
- 其余字段依赖 MyBatis-Plus 的常规字段映射规则映射到表列。

> 实体包含 `password` 字段是数据库映射需要，不代表该字段应返回给客户端。当前 Controller 直接返回 `User`，所以若数据库记录包含密码值，默认 JSON 序列化可能将其带出；需在后续改进中处理。

## 四、UserMapper：数据访问接口

```java
@Mapper
public interface UserMapper extends BaseMapper<User> {
}
```

继承 `BaseMapper<User>` 后即可使用 MyBatis-Plus 提供的通用方法，例如 `selectById`。本次按主键查询不需要在 Mapper 中再声明一条自定义 SQL。

启动类同时配置了 Mapper 包扫描：

```java
@SpringBootApplication
@MapperScan("com.study.usersystem.mapper")
public class UserSystemApplication { ... }
```

`@Mapper` 标注接口，`@MapperScan` 扫描 Mapper 所在包；两者让框架发现并注册数据访问组件。

## 五、Service：封装查询调用

```java
@Service
public class UserService {
    private UserMapper userMapper;

    public UserService(UserMapper userMapper) {
        this.userMapper = userMapper;
    }

    public User getUserById(Long id) {
        return userMapper.selectById(id);
    }
}
```

Spring 通过构造方法注入 `UserMapper`。Service 暂时只转发查询，是当前练习阶段的最小实现；之后可在此处加入业务规则、校验和事务边界。

## 六、Controller：接收路径参数并返回对象

```java
@RestController
public class UserController {
    private final UserService userService;

    public UserController(UserService userService) {
        this.userService = userService;
    }

    @GetMapping("/users/{id}")
    public User getUserById(@PathVariable Long id) {
        return userService.getUserById(id);
    }
}
```

`@PathVariable` 将 URL 中的 `1001` 绑定到 `Long id`。`@RestController` 让返回的 Java 对象由 Spring Web 转成 JSON 响应，而不是作为视图名称。

## 七、MySQL 与依赖配置

项目在 Maven 中使用 MySQL Connector/J 和兼容 Spring Boot 4 的 MyBatis-Plus starter：

```xml
<dependency>
    <groupId>com.mysql</groupId>
    <artifactId>mysql-connector-j</artifactId>
</dependency>
<dependency>
    <groupId>com.baomidou</groupId>
    <artifactId>mybatis-plus-spring-boot4-starter</artifactId>
    <version>3.5.18</version>
</dependency>
```

数据源配置在 `application.properties`，当前连接本机 `java_study` 数据库，端口为 `8081`。数据库用户名、密码通过 `DB_USERNAME`、`DB_PASSWORD` 环境变量注入，而不是直接写入配置文件。

```properties
spring.datasource.url=jdbc:mysql://localhost:3306/java_study?useUnicode=true&characterEncoding=UTF-8&serverTimezone=Asia/Shanghai
spring.datasource.username=${DB_USERNAME}
spring.datasource.password=${DB_PASSWORD}
spring.datasource.driver-class-name=com.mysql.cj.jdbc.Driver
server.port=8081
```

实际运行还依赖本机 MySQL 服务、对应数据库/表和有效的环境变量。配置文件本身不包含凭据值。

## 八、实际成功的请求示例

本次验证成功的接口请求：

```http
GET http://localhost:8081/users/1001
```

`1001` 进入 `getUserById(Long id)`，Mapper 调用 `selectById(1001)` 按主键查询。成功时响应为 `User` 对象的 JSON，字段结构受当前实体与 Jackson 序列化影响，形态如下：

```json
{
  "id": 1001,
  "username": "<数据库中的用户名>",
  "password": "<当前实现可能序列化出的密码字段，勿用于生产响应>",
  "age": "<数据库中的年龄>"
}
```

上面的字段和值说明是响应结构示意，不将占位符或年龄当作此次数据库返回的实测值；本地源码/笔记中没有保存这次响应的完整原文。已确认的实际结果是该 GET 请求成功完成并取回 ID 为 `1001` 的用户。对外演示时应先移除密码字段。

## 九、问题记录与解决

### 9.1 MyBatis-Plus 与 Spring Boot 版本兼容

集成时遇到过依赖版本/Starter 兼容问题。解决方向是让 MyBatis-Plus Starter 与项目采用的 Spring Boot 主版本相匹配；当前项目配置为 Spring Boot `4.1.0` 搭配 `mybatis-plus-spring-boot4-starter:3.5.18`。依赖版本应成组检查，不要只看某个单独 artifact 是否能下载。

### 9.2 重复路由映射

开发过程中出现过重复路由问题。Spring MVC 中，同一 HTTP 方法和路径不能由多个 Controller handler 同时处理；启动时会因映射冲突而失败。整理/调整重复映射后，应用可以启动并通过 `/users/{id}` 访问查询接口。当前源码中 `/users/{id}` 只有一个 handler；已有 `/user` 查询参数接口和 `/hello` 路由是不同路径，不与其重复。

## 十、分层设计与数据访问边界

将 HTTP、业务调用和数据库访问分层，便于分别维护：Controller 不直接拼 SQL，Service 不负责 HTTP 路由，Mapper 专注数据访问。Mapper 接口通过参数调用 MyBatis-Plus，框架按映射规则生成并执行 SQL。

这种分层让数据访问代码集中、调用边界更清楚，有助于控制哪些数据操作可以被业务层调用；但“使用 Mapper 接口”本身并不自动保证数据库安全。还应使用参数化查询、最小权限数据库账号、输入校验，并避免在响应中暴露密码等敏感信息。

## 十一、完成情况与待办

### 已完成

- Spring Boot 项目连接 MySQL（本机 `java_study` 数据库配置）。
- 使用 MyBatis-Plus Starter 与 MySQL JDBC 驱动。
- 建立 `User` 实体到 `user` 表的映射。
- 使用继承 `BaseMapper<User>` 的 `UserMapper`。
- 完成 `UserService` 到 `UserMapper.selectById` 的查询调用。
- 完成 `GET /users/{id}` Controller 路由，并成功请求 `/users/1001`。
- 处理集成时遇到的依赖兼容与重复路由问题。

### 待完善

- **密码不应直接返回**：新增响应 DTO（例如 `UserResponse`），仅包含允许公开的字段；不要把数据库实体直接作为公开 API 响应。
- **用户不存在时返回 404**：当前 `selectById` 找不到记录会返回 `null`，Controller 目前直接返回该值；需显式处理空值并返回 `404 Not Found`。笔记中不把“返回 null”误写成已经实现的 404。
- Service 依赖字段可改为 `private final UserMapper userMapper`，与构造器注入保持一致。
- 增加请求校验、统一错误响应，并评估是否需要分页/其他查询。

## 十二、后续学习任务

1. 创建用户响应 DTO，验证 JSON 不再暴露 `password`。
2. 处理 ID 不存在的场景并验证 HTTP 状态码为 404。
3. 学习 MyBatis-Plus 常用条件查询与分页。
4. 在明确需求后再扩展新增、修改、删除接口；目前这些功能尚未完成。

## 十三、今日小结

今天完成了从 HTTP 路径参数到数据库主键查询、再到 JSON 响应的完整后端调用链。MyBatis-Plus 的 `BaseMapper` 减少了基础 CRUD 的重复实现；分层使 Web 接口和数据访问的职责分开。接下来优先完善响应数据安全和未找到用户时的 HTTP 语义。



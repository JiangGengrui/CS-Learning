---
title: Java Study Day03 - JDBC 深入与 DAO 封装
course: Java 学习
chapter: Day03
tags:
  - Java
  - JDBC
  - PreparedStatement
  - SQL注入
  - DAO
  - ORM
  - MySQL
created: 2026-07-29
---

> **核心定位**：本章深入 JDBC 的核心对象（Connection、ResultSet），重点掌握 PreparedStatement 防止 SQL 注入的原理；引入 DAO 分层思想与 ORM 映射，将数据库操作从 Main 方法中解耦，为后续 SpringBoot + MyBatis 打基础。

---

## 一、知识点回顾：JDBC 核心概念

### 1.1 JDBC 的角色

JDBC 本身不是直接通信的组件，而是一套**接口规范**：

```
Java 程序
  ↓
JDBC API（规范）
  ↓
MySQL JDBC Driver（实现）
  ↓
MySQL 数据库
```

| 组件 | 职责 |
|:---|:---|
| **JDBC** | Java 官方定义的数据库访问接口规范 |
| **Driver** | 数据库厂商提供的具体实现（如 `mysql-connector-j.jar`） |

```java
// 实际调用链：JDBC 接口 → MySQL 驱动 → MySQL 数据库
Connection conn = DriverManager.getConnection(url, username, password);
```

> JDBC 是一套数据库访问规范，通过数据库驱动实现 Java 程序与具体数据库之间的通信。

### 1.2 Connection 对象

Connection 代表 Java 程序与数据库之间的**一次会话连接**，负责：

- 创建 SQL 执行对象：`connection.createStatement()`
- 开启事务：`connection.setAutoCommit(false)`
- 提交事务：`connection.commit()`
- 回滚事务：`connection.rollback()`

**驱动加载流程**：

```
加载驱动 → DriverManager → Connection
```

```java
// 以前：手动加载驱动
Class.forName("com.mysql.cj.jdbc.Driver");

// 现在（JDBC 4+）：自动加载，直接获取连接
Connection conn = DriverManager.getConnection(url, username, password);
```

### 1.3 ResultSet 与游标

ResultSet **不是数组**，而是一个**游标（Cursor）**，初始指向第一条记录之前的位置。

```
数据库返回：
  id   username   age
  1001 Tom        20
  1002 Jack       25

ResultSet 初始位置：
  ↓（游标在这）
  1001 Tom 20
  1002 Jack 25

调用 next() 后：
  1001 Tom 20
  ↓（游标移到第一行）
  1002 Jack 25

再次调用 next()：
  1001 Tom 20
  1002 Jack 25
  ↓（游标移到第二行）

再次调用 next()：返回 false，循环结束
```

```java
while (rs.next()) {           // 循环移动游标
    int id = rs.getInt("id");
    String name = rs.getString("username");
    int age = rs.getInt("age");
    System.out.println(id + " " + name + " " + age);
}
```

---

## 二、PreparedStatement（重点）

### 2.1 为什么不用 Statement

`Statement` 通过字符串拼接构造 SQL，当涉及用户输入时会产生 **SQL 注入**漏洞：

```java
// 看似正常的拼接
String name = "Tom";
String sql = "select * from user where username='" + name + "'";
// 结果：select * from user where username='Tom'  ← 正常

// 恶意输入
String name = "Tom' OR '1'='1";
String sql = "select * from user where username='" + name + "'";
// 结果：select * from user where username='Tom' OR '1'='1'
//                                          ↑ 数据被当成了代码执行
// → 返回所有用户数据！
```

### 2.2 PreparedStatement 解决方案

核心思想：**SQL 结构和数据分离**。

```java
// 1. 先定义 SQL 模板（用 ? 占位）
String sql = "select * from user where username = ?";

// 2. 创建 PreparedStatement，预编译 SQL 结构
PreparedStatement ps = conn.prepareStatement(sql);

// 3. 单独设置参数（第一个 ? 的值）
ps.setString(1, "Tom");

// 4. 执行
ResultSet rs = ps.executeQuery();
```

即使传入恶意字符串，数据库也只把它当作**一个普通的数据值**：

```java
ps.setString(1, "Tom' OR '1'='1");
// 数据库执行：select * from user where username = 'Tom\' OR \'1\'=\'1'
// → 去查找用户名为 "Tom' OR '1'='1" 的记录（大概率找不到）
// → 绝不会拆开解析成 OR 逻辑
```

### 2.3 拼接 vs PreparedStatement 对比

| 特性 | 字符串拼接 | PreparedStatement |
|:---|:---|:---|
| **用户输入** | 直接嵌入 SQL 字符串 | 作为独立的参数值传递 |
| **单引号 `'`** | 会闭合字符串，改变 SQL 结构 | 当作普通字符处理，会被转义 |
| **`OR` 关键字** | 被解析为 SQL 逻辑运算符 | 被当作用户名的一部分 |
| **安全性** | ❌ 有 SQL 注入风险 | ✅ 防止 SQL 注入 |

> **形象理解**：PreparedStatement 告诉数据库"这是一个完整的字符串值，别拆开解析"。

### 2.4 三个核心方法

| 操作 | 方法 | 说明 |
|:---|:---|:---|
| **创建** | `conn.prepareStatement(sql)` | 预编译 SQL 模板 |
| **设置参数** | `setString(i, v)` / `setInt(i, v)` / `setDouble(i, v)` | 第 i 个 `?` 的值 |
| **执行查询** | `executeQuery()` | 返回 ResultSet（SELECT） |
| **执行增删改** | `executeUpdate()` | 返回受影响行数（INSERT/UPDATE/DELETE） |

---

## 三、DAO 层与 ORM 思想

### 3.1 什么是 DAO

DAO（Data Access Object，数据访问对象），专门负责 Java 对象与数据库之间的转换操作。

**重构前**（业务逻辑和数据库操作混在一起）：

```
Main 方法 → JDBC 代码 → MySQL
```

**重构后**（分层解耦）：

```
Main → UserDao → JDBC → MySQL
```

### 3.2 ORM 思想

ORM（Object Relational Mapping，对象关系映射），核心是数据库表与 Java 类的对应关系：

| 数据库 | Java |
|:---|:---|
| 表（`user`） | 类（`User`） |
| 字段（`id`、`username`） | 属性（`id`、`username`） |
| 一行记录 | 一个对象实例 |

```
数据库 user 表：           Java User 对象：
| id  | username | age |   User {
| 1001| Tom      | 20  |     id = 1001,
                            username = "Tom",
                            age = 20
                          }
```

> 企业开发中，Service 层拿到的是 `List<User>`，而不是 `ResultSet`。

### 3.3 项目结构

```
src
└── day03
    ├── entity
    │   └── User.java          ← 实体类（对应数据库表）
    ├── utils
    │   └── DBUtil.java         ← 数据库工具类（获取连接、关闭资源）
    ├── dao
    │   └── UserDao.java        ← 数据访问对象（CRUD 方法）
    └── test
        └── Main.java           ← 测试入口
```

### 3.4 User 实体类

```java
package day03.entity;

public class User {
    private int id;
    private String username;
    private String password;
    private int age;

    // 无参构造
    public User() {}

    // 全参构造
    public User(int id, String username, String password, int age) {
        this.id = id;
        this.username = username;
        this.password = password;
        this.age = age;
    }

    // getter / setter
    public int getId() { return id; }
    public void setId(int id) { this.id = id; }

    public String getUsername() { return username; }
    public void setUsername(String username) { this.username = username; }

    public String getPassword() { return password; }
    public void setPassword(String password) { this.password = password; }

    public int getAge() { return age; }
    public void setAge(int age) { this.age = age; }

    @Override
    public String toString() {
        return "User{" +
                "id=" + id +
                ", username='" + username + '\'' +
                ", password='" + password + '\'' +
                ", age=" + age +
                '}';
    }
}
```

### 3.5 DAO 的意义与后续演进

DAO 的目标是把 `findAll()`、`add()`、`update()`、`delete()` 等数据库操作封装到 `UserDao` 中，Main 方法只负责调用，不关心 JDBC 细节。

**当前阶段的局限**：

```java
// 每个方法都需要手动关闭连接，代码重复
public List<User> findAll() {
    // ...
    connection.close();   // 重复
}

public void add(User user) {
    // ...
    connection.close();   // 重复
}
```

**后续演进**（SpringBoot 阶段）：

| 现阶段（手写 JDBC） | 后续（SpringBoot + MyBatis） |
|:---|:---|
| 手动获取/关闭 Connection | 连接池自动管理 |
| 手写 SQL + PreparedStatement | MyBatis 自动映射 |
| 每个 DAO 重复 close 代码 | 框架自动管理资源 |

> 现在先理解 DAO 分层的思想，后续框架会解决这些重复问题。

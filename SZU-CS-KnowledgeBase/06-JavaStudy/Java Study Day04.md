---
title: Java Study Day04 - Maven 工程化与 Spring IOC
course: Java 学习
chapter: Day04
tags:
  - Java
  - Maven
  - Spring
  - IOC
  - DI
  - Bean
  - 三层架构
created: 2026-07-28
---

> **核心定位**：本章完成从"手写 JDBC"到"企业工程化"的跨越——用 Maven 管理依赖与构建，用 Spring IOC + DI 解耦对象创建，建立 Controller → Service → DAO 三层架构，为后续 SpringBoot 打基础。

---

## 一、Maven：工程化基础

### 1.1 为什么需要 Maven

Day3 的 JDBC 项目需要 MySQL 驱动，但 `mysql-connector-j` 不是 Java 自带的。以前的做法：

```
下载 jar 包 → 复制到项目 → 配置 classpath
```

当项目依赖几十个 jar（MySQL、Spring、Redis、MyBatis、Lombok...）时，手动管理不可行。

> **Maven 是 Java 项目的构建和依赖管理工具**，帮你管理依赖、编译、测试、打包、发布。

### 1.2 Maven 核心概念

**项目结构标准化**：

```
项目
├── src
│   ├── main
│   │   └── java        ← 源码
│   └── test
│       └── java        ← 测试代码
└── pom.xml             ← Maven 配置文件
```

> 以后 SpringBoot 项目都是这个结构。

### 1.3 pom.xml

`pom.xml` 位于项目根目录，是 Maven 的核心配置文件。三个核心标签：

| 标签 | 含义 | 示例 |
|:---|:---|:---|
| `<groupId>` | 组织名称 | `com.example` |
| `<artifactId>` | 项目名称 | `spring-study` |
| `<version>` | 版本号 | `1.0-SNAPSHOT`（开发版本） |

```xml
<project>
    <groupId>com.example</groupId>
    <artifactId>spring-study</artifactId>
    <version>1.0-SNAPSHOT</version>
</project>
```

### 1.4 dependency（依赖）

依赖 = 项目需要别人提供的功能。例如 MySQL 驱动：

```xml
<dependency>
    <groupId>com.mysql</groupId>
    <artifactId>mysql-connector-j</artifactId>
    <version>8.x.x</version>
</dependency>
```

Maven 自动完成：下载 jar → 放入本地仓库 → 项目可以使用。

### 1.5 本地仓库

Maven 下载的 jar 包存放位置（Windows）：

```
C:\Users\你的用户名\.m2\repository
```

里面按组织名分目录存放（mysql、spring、mybatis...），所有 Java 项目共享。

### 1.6 Maven 生命周期

```
clean → compile → test → package → install
```

| 阶段 | 作用 |
|:---|:---|
| **clean** | 删除 `target` 目录，清理旧编译文件 |
| **compile** | 编译 `.java` → `.class` |
| **test** | 运行测试代码 |
| **package** | 打包为 `.jar`（SpringBoot 最终产物） |
| **install** | 安装到本地仓库，供其他项目使用 |

---

## 二、Spring：IOC 与 DI

### 2.1 为什么需要 Spring

回顾 Day3 的代码：

```java
UserDao dao = new UserDao();
dao.findAll();
```

项目变大后，依赖关系变复杂：

```
UserController → 需要 UserService
UserService    → 需要 UserDao
UserDao        → 需要 DBUtil
```

每个类自己 `new` 依赖对象，导致两个问题：

| 问题 | 说明 |
|:---|:---|
| **对象创建混乱** | 每个类自己创建依赖，重复且无统一管理 |
| **耦合严重** | `UserService` 写死 `new UserDao()`，想换实现需改大量代码 |

### 2.2 Spring 核心思想：IOC

> **Spring 负责创建和管理对象，你只需要使用。**

这个思想叫 **IOC（Inversion of Control，控制反转）**。

**普通 Java**（你控制对象）：

```
你的代码 → 创建对象 → 使用对象
```

**Spring**（Spring 控制对象）：

```
Spring 容器 → 创建对象 → 交给你的代码使用
```

| 对比 | 普通 Java | Spring |
|:---|:---|:---|
| **谁创建对象** | 程序员 `new` | Spring 容器 |
| **谁管理生命周期** | 程序员 | Spring |
| **耦合度** | 高（写死） | 低（解耦） |

### 2.3 什么是 Bean

> **Bean = 被 Spring 管理的对象。**

```java
// 普通对象
public class UserService { }

// 加上注解 → 变成 Spring Bean
@Service
public class UserService { }
```

Spring 对 Bean 做三件事：**创建对象 → 保存对象 → 提供对象**。

### 2.4 Spring 容器

Spring 容器可以理解为一个**大 Map**：

```
Map<String, Object>

"userService" → UserService 对象
"userDao"     → UserDao 对象
```

你的代码需要 UserService 时，Spring 从容器中取出来给你。

### 2.5 DI（依赖注入）

| 概念 | 解决什么问题 |
|:---|:---|
| **IOC** | 谁创建对象（Spring 创建） |
| **DI** | 对象怎么给你（Spring 自动注入） |

**以前**（自己创建依赖）：

```java
public class UserService {
    UserDao dao = new UserDao();   // 写死，耦合
}
```

**Spring**（自动注入）：

```java
@Service
public class UserService {
    @Autowired
    private UserDao dao;           // Spring 自动注入
}
```

> **`@Component` / `@Service` 不是创建对象的方法，而是告诉 Spring"这个类需要被 Spring 管理"。**

| 注解 | 用途 |
|:---|:---|
| `@Component` | 通用组件 |
| `@Service` | 业务层组件（语义更明确） |
| `@Autowired` | 自动注入依赖 |

**Spring 启动流程**：

```
Spring 启动
  ↓
扫描 com.study
  ↓
发现 @Component / @Service
  ↓
创建 UserDao Bean、UserService Bean
  ↓
@Autowired 自动注入
  ↓
getBean 获取 UserService
  ↓
调用业务方法 → UserDao 执行
```

---

## 三、三层架构（重点）

### 3.1 标准企业后端结构

```
Controller → Service → DAO → Database
```

| 层级 | 职责 | 对应注解 |
|:---|:---|:---|
| **Controller** | 接收用户请求，调用 Service | `@RestController` |
| **Service** | 业务逻辑（校验、处理、调用 DAO） | `@Service` |
| **DAO** | 数据库操作（CRUD） | `@Mapper`（MyBatis）/ `@Component` |

### 3.2 各层职责详解

**Controller**：接收请求

```
用户访问 /register
  ↓
Controller 收到 username、password
  ↓
交给 Service 处理
```

**Service**：业务逻辑

```
注册流程：
  检查用户名是否重复
    ↓
  密码加密
    ↓
  调用 DAO 存入数据库
```

**DAO**：数据访问

```
insert user / select user / update / delete
```

### 3.3 项目结构

```
com.study
├── controller
│   └── UserController
├── service
│   └── UserService
├── dao
│   └── UserDao
└── Main
```

---

## 四、今日总结

### 4.1 Maven 部分

| 知识点 | 掌握内容 |
|:---|:---|
| **Maven 作用** | jar 包管理、项目构建、项目标准化 |
| **项目结构** | `src/main/java` + `src/test/java` + `pom.xml` |
| **依赖管理** | `<dependency>` 声明外部功能，Maven 自动下载 |
| **生命周期** | clean → compile → test → package → install |

### 4.2 Spring IOC 部分

| 知识点 | 掌握内容 |
|:---|:---|
| **没有 Spring** | 程序员 `new` 对象，耦合严重 |
| **有 Spring** | `context.getBean()` 从容器获取对象 |
| **IOC 核心** | 对象控制权从程序员 → Spring |
| **Bean** | `@Component` / `@Service` 标记的类，由 Spring 管理 |
| **DI** | `@Autowired` 自动注入依赖，无需 `new` |

### 4.3 三层架构部分

```
Controller（@RestController）→ 接收请求
Service（@Service）          → 业务逻辑
DAO（@Mapper）               → 数据库操作
```

### 4.4 能力变化

| 阶段 | 能力 |
|:---|:---|
| **Day1** | `class Student { }` — 学习对象 |
| **Day3** | Java → JDBC → MySQL — 接触后端 |
| **Day4** | Controller → Service → DAO → Database — 企业项目结构 |

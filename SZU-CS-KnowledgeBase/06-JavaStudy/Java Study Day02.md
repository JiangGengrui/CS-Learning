---
title: Java Study Day02 - 集合深入与数据库基础
course: Java 学习
chapter: Day02
tags:
  - Java
  - ArrayList
  - LinkedList
  - HashMap
  - 泛型
  - Iterator
  - Stream
  - Lambda
  - MySQL
  - JDBC
created: 2026-07-28
---

> **核心定位**：本章深入 ArrayList/LinkedList 底层原理，重点掌握 HashMap 实现机制；学习泛型、Iterator、Stream 与 Lambda 表达式；最后建立数据库基础（MySQL、SQL、JDBC），打通 Java 与数据库交互的链路。

## 一、ArrayList 与 LinkedList 回顾

### 1.1 ArrayList：动态数组

底层维护 Object[] elementData，查询快、增删慢。

```java
// 扩容公式：1.5 倍
int newCapacity = oldCapacity + (oldCapacity >> 1);
```

| 操作 | 时间复杂度 | 原理 |
|:---|:---|:---|
| get(index) | **O(1)** | 数组下标直接访问 |
| add(e) 尾部 | **O(1)** | 放入 elementData[size++] |
| add(index, e) 中间 | **O(n)** | System.arraycopy 后移 |
| remove(index) | **O(n)** | System.arraycopy 前移 |

**初始化容量有意义**：预知 100 万条数据时，直接 `new ArrayList<>(1000000)` 可减少多次扩容。

### 1.2 LinkedList：双向链表

底层维护 Node<E>（含 prev、item、next），增删快、查询慢。

| 操作 | 时间复杂度 | 原理 |
|:---|:---|:---|
| add(e) 尾部 | **O(1)** | 改指针，不移动元素 |
| add(index, e) | **O(n)** 查找 + **O(1)** 插入 | node(index) 折半查找 + 改指针 |
| get(index) | **O(n)** | 折半遍历（前半段从头，后半段从尾） |

### 1.3 对比与选型

| 特性 | ArrayList | LinkedList |
|:---|:---|:---|
| **底层结构** | 动态数组 | 双向链表 |
| **查询** | O(1) | O(n) |
| **中间增删** | O(n) 移动元素 | O(n) 查找 + O(1) 改指针 |
| **内存** | 较小（连续数组） | 较大（每个节点多两个指针） |

> **实际开发 ArrayList 用得更多**，因为大多数场景查询多于增删，且尾部 add 也是 O(1)。

## 二、HashMap 深入（重点）

### 2.1 为什么需要 HashMap

后端开发中大量使用键值映射，例如 Spring MVC 的 `@RequestParam`、`@RequestBody` 底层都依赖这种思想。HashMap 提供通过 key 快速查找 value 的能力：

```java
Map<Integer, User> users = new HashMap<>();
// 1001 -> User(Tom)
// 1002 -> User(Jack)
```

### 2.2 HashMap 为什么快（哈希函数）

HashMap 的核心是**哈希函数**。key 经过 `hash()` 计算后直接定位到数组中的某个位置（桶），不需要逐个遍历：

```
key: 1001
  ↓ hash()
  ↓ 计算位置
  ↓ 找到桶（如 index=3）
```

类似数组通过下标直接访问元素，因此正常情况下查询速度极快。

### 2.3 底层结构（数组+链表+红黑树）

Java 8 中 HashMap 的底层结构为：

```
HashMap
  └── table 数组（桶数组）
        ├── 位置 5: Node -> Node -> Node（链表）
        ├── 位置 8: TreeNode（红黑树）
        └── 其他位置: null
```

- **数组**：`Node<K,V>[] table`，存储数据的主体
- **链表**：解决哈希冲突，同一桶内的多个元素以链表形式串联
- **红黑树**：当链表长度 ≥ 8 且数组长度 ≥ 64 时，链表转为红黑树，提升查询效率

### 2.4 Hash 冲突与解决方案

**哈希冲突**：两个不同的 key 经过哈希计算后得到相同的数组位置。例如 `put("Tom", 20)` 和 `put("Jack", 21)` 可能都定位到 `table[5]`。

| 场景 | 结构 | 查询复杂度 |
|:---|:---|:---|
| 少量冲突 | 链表 | O(n) |
| 大量冲突 | 红黑树 | O(log n) |

Java 8 之前只用链表；Java 8 引入红黑树优化极端情况。

### 2.5 查询过程（面试重点）

执行 `User user = map.get(1001)` 时的完整流程：

1. **计算哈希**：对 key `1001` 计算 hash 值
2. **定位桶**：通过 `(n - 1) & hash` 找到数组中的对应位置 `table[index]`
3. **比较 key**：在桶内遍历（链表或红黑树），用 `key.equals()` 找到完全匹配的节点
4. **返回 value**

```
get(key)
  ↓ hash(key)
  ↓ 找到桶
  ↓ equals 比较 key
  ↓ 返回 value
```

### 2.6 时间复杂度分析

| 场景 | 时间复杂度 | 说明 |
|:---|:---|:---|
| 理想情况（无冲突） | **O(1)** | 一次哈希直接定位 |
| 一般情况（链表短） | **O(1)** ~ **O(n)** | 取决于链表长度 |
| 极端情况（Java 8 前） | **O(n)** | 大量冲突形成长链表 |
| 极端情况（Java 8+） | **O(log n)** | 链表转为红黑树 |

### 2.7 equals 与 hashCode（重点）

HashMap 判断 key 是否相同，**不是用 `==`**，而是用：

```
hashCode() + equals()
```

- `hashCode()`：快速定位到桶
- `equals()`：在桶内精确比较两个 key 是否相等

**必须同时重写**：如果只重写 `equals` 不重写 `hashCode`，会导致逻辑上相等的对象被散列到不同桶中，从而 `get()` 返回 null。

### 2.8 自定义对象作为 key

自定义对象（如 `User`）作为 HashMap 的 key 时，必须重写 `hashCode()` 和 `equals()`：

```java
public class User {
    private int id;
    private String name;

    @Override
    public int hashCode() {
        return Objects.hash(id, name);
    }

    @Override
    public boolean equals(Object obj) {
        if (this == obj) return true;
        if (obj == null || getClass() != obj.getClass()) return false;
        User user = (User) obj;
        return id == user.id && Objects.equals(name, user.name);
    }
}
```

否则两个内容相同但地址不同的对象会被视为不同的 key。

### 2.9 练习代码

```java
package day2;

import java.util.HashMap;
import java.util.Map;

public class HashMapTest {
    public static void main(String[] args) {
        Map<Integer, String> users = new HashMap<>();
        users.put(1001, "Tom");
        users.put(1002, "Jack");
        users.put(1003, "Alice");

        System.out.println(users.get(1002));

        for (Integer id : users.keySet()) {
            System.out.println(id + " " + users.get(id));
        }
    }
}
```

输出：

```
Jack
1001 Tom
1002 Jack
1003 Alice
```

> HashMap 遍历顺序**不保证**与插入顺序一致。

## 三、泛型深入

### 3.1 泛型本质

泛型的本质是**把类型作为参数传入**，让类、接口、方法可以适用于多种数据类型，同时在编译期进行类型检查。

```java
// 普通方法：只能接收 String
public void print(String s) { }

// 泛型方法：可以接收任何类型
public <T> void print(T t) { }
```

### 3.2 自定义泛型类

```java
package day2;

public class Box<T> {
    private T value;

    public void setValue(T value) {
        this.value = value;
    }

    public T getValue() {
        return value;
    }
}
```

`<T>` 表示类型未知，等使用时再决定。

### 3.3 使用泛型类

```java
package day2;

public class GenericDemo {
    public static void main(String[] args) {
        Box<String> box1 = new Box<>();
        box1.setValue("Java");
        String s = box1.getValue();
        System.out.println(s);

        Box<Integer> box2 = new Box<>();
        box2.setValue(100);
        int num = box2.getValue();
        System.out.println(num);
    }
}
```

输出：

```
Java
100
```

### 3.4 为什么需要泛型

没有泛型时，只能使用 `Object` 存储数据，取出时必须强制转换。使用泛型后，编译器自动知道类型，无需转换且类型安全。

```java
// 无泛型：需要强转，容易出错
Object obj = "Java";
String s = (String) obj;

// 有泛型：直接得到 String，无需强转
Box<String> box = new Box<>();
String s = box.getValue();
```

### 3.5 泛型方法

```java
public class GenericMethod {
    public static <T> void print(T value) {
        System.out.println(value);
    }
}
```

调用：

```java
GenericMethod.print("Java");
GenericMethod.print(123);
GenericMethod.print(3.14);
```

同一个方法支持不同类型参数。

## 四、Iterator 迭代器

### 4.1 为什么需要 Iterator

不同集合（ArrayList、LinkedList、HashSet 等）底层实现不同，但 Iterator 提供了**统一的遍历方式**，无需关心内部结构：

```java
Iterator<Student> iterator = students.iterator();
while (iterator.hasNext()) {
    Student s = iterator.next();
    System.out.println(s.getName());
}
```

### 4.2 Iterator 使用

```java
package day2;

import day1.Student;
import java.util.ArrayList;
import java.util.Iterator;
import java.util.List;

public class IteratorTest {
    public static void main(String[] args) {
        List<Student> list = new ArrayList<>();
        list.add(new Student("Tom", 20));
        list.add(new Student("Jack", 21));

        Iterator<Student> iterator = list.iterator();
        while (iterator.hasNext()) {
            Student s = iterator.next();
            System.out.println(s.getName());
        }
    }
}
```

### 4.3 为什么不能直接 remove（ConcurrentModificationException）

在增强 for 循环（for-each）中直接调用集合的 `add/remove` 会抛出 `ConcurrentModificationException`：

```java
// 错误示例
for (Student s : list) {
    if (s.getAge() < 20) {
        list.remove(s);  // 抛出 ConcurrentModificationException
    }
}
```

**底层原理**：集合内部维护 `modCount`（修改计数器），每次结构性修改（add/remove）都会 +1。迭代器创建时记录 `expectedModCount`，每次 `next()` 前检查两者是否一致，不一致则抛异常。

### 4.4 解决方案汇总

| 方案 | 适用场景 | 代码示例 |
|:---|:---|:---|
| **迭代器 remove** | 单线程，最推荐 | `it.remove();` |
| **倒序 for 循环** | 单线程 List | `for (int i = list.size() - 1; i >= 0; i--)` |
| **removeIf** | Java 8+，最简洁 | `list.removeIf(s -> s.getAge() < 20);` |
| **CopyOnWriteArrayList** | 多线程并发 | `List<String> list = new CopyOnWriteArrayList<>();` |

**正序删除导致错位的原因**：ArrayList 删除元素后，后续元素整体前移一位，导致循环索引跳过下一个元素。倒序删除则不会影响已遍历的前面的元素。

```java
// 推荐：迭代器删除
Iterator<Student> it = list.iterator();
while (it.hasNext()) {
    Student s = it.next();
    if (s.getAge() < 20) {
        it.remove();
    }
}

// 推荐：Java 8 removeIf
list.removeIf(s -> s.getAge() < 20);
```

> **核心记忆**：永远不要在 for-each 遍历集合时直接调用集合的 add/remove 方法。

## 五、Stream 与 Lambda 初识

### 5.1 Stream 简介

Java 8 引入 Stream API，用于对集合进行**函数式处理**，简化代码：

```java
// 以前
for (Student s : list) {
    if (s.getAge() > 20) {
        System.out.println(s);
    }
}

// Stream
list.stream()
    .filter(s -> s.getAge() > 20)
    .forEach(System.out::println);
```

处理流程：集合 → `stream()` → 中间操作（filter/map）→ 终止操作（forEach/collect）。

### 5.2 Lambda 表达式

Lambda 是简洁的匿名函数写法：

```java
// 完整写法
(Student s) -> { return s.getAge() > 20; }

// 简写
s -> s.getAge() > 20
```

把一个小函数直接作为参数传入方法。

### 5.3 常用操作（filter、map、collect）

**filter 过滤**：

```java
list.stream()
    .filter(s -> s.getAge() > 20)
    .forEach(System.out::println);
```

**map 转换**：

```java
list.stream()
    .map(Student::getName)
    .forEach(System.out::println);
```

**collect 收集**：

```java
List<String> names = list.stream()
    .map(Student::getName)
    .collect(Collectors.toList());
```

## 六、数据库基础

### 6.1 为什么需要数据库

后端核心流程：用户请求 → Java 程序 → 数据库 → 返回结果。例如登录时，需要查询 MySQL 验证账号密码。

相比文件存储（如 `user.txt`），数据库解决了以下问题：

1. **查找慢**：文件需要逐行扫描，数据库有索引机制
2. **数据容易混乱**：数据库提供事务和约束保证一致性
3. **多人访问困难**：数据库支持并发控制和锁机制
4. **安全性差**：数据库有权限管理和备份恢复

### 6.2 MySQL 核心概念

记住四个层级：

| 概念 | 说明 | 类比 |
|:---|:---|:---|
| **Database（数据库）** | 存储数据的容器，如 `java_study` | 一个文件夹 |
| **Table（表）** | 数据的结构化呈现，如 `user` | Excel 工作表 |
| **Row（行）** | 一条完整的数据记录，如 `1 Tom 20` | Excel 的一行 |
| **Column（列）** | 数据的某个字段，如 `id`、`name` | Excel 的一列 |

层级关系：`Database` → `Table` → `Row` → `Column`。

### 6.3 SQL 是什么

SQL（Structured Query Language）是操作数据库的标准语言：

```sql
-- 查询
SELECT * FROM user;

-- 增加
INSERT INTO user VALUES (...);

-- 修改
UPDATE user SET age = 21 WHERE id = 1;

-- 删除
DELETE FROM user WHERE id = 1;
```

### 6.4 表结构详解（DESC）

使用 `DESC user;` 查看表结构：

```sql
+----------+-------------+------+-----+---------+-------+
| Field    | Type        | Null | Key | Default | Extra |
+----------+-------------+------+-----+---------+-------+
| id       | int         | NO   | PRI | NULL    |       |
| username | varchar(50) | YES  |     | NULL    |       |
| password | varchar(50) | YES  |     | NULL    |       |
| age      | int         | YES  |     | NULL    |       |
+----------+-------------+------+-----+---------+-------+
```

各列含义：

- **Field**：字段名，对应 Java 类的成员变量
- **Type**：数据类型
- **Null**：是否允许为空（`NO` / `YES`）
- **Key**：索引信息（`PRI` 表示主键）
- **Default**：默认值
- **Extra**：额外信息（如 `auto_increment`）

### 6.5 数据类型（int/varchar）

| MySQL 类型 | 说明 | Java 对应 |
|:---|:---|:---|
| `INT` | 整数 | `int` / `Integer` |
| `VARCHAR(n)` | 可变长度字符串，最多 n 个字符 | `String` |
| `CHAR(n)` | 固定长度字符串，不足补空格 | `String` |

**varchar vs char**：`VARCHAR(50)` 只占用实际存储长度的空间，适合用户名、密码等长度不固定的场景；`CHAR(50)` 固定占用 50 个字符空间，存储 `"Tom"` 时后面补 47 个空格，浪费空间。实际开发中，用户名、密码等通常使用 `VARCHAR`。

### 6.6 约束（Primary Key/Null/Default/Auto Increment/Not Null）

| 约束 | 说明 | 示例 |
|:---|:---|:---|
| **PRIMARY KEY** | 主键，唯一标识一条记录，不能重复、不能为 null | `id INT PRIMARY KEY` |
| **NOT NULL** | 不能为空 | `username VARCHAR(50) NOT NULL` |
| **NULL** | 允许为空（默认） | `age INT` |
| **DEFAULT** | 默认值 | `age INT DEFAULT 18` |
| **AUTO_INCREMENT** | 自动增长，常用于主键 | `id INT AUTO_INCREMENT` |

主键特点：**唯一**（不能重复，如不能有两个 `id=1001`）和**非空**（不能为 `NULL`）。

### 6.7 CRUD

CRUD 是数据库四个基本操作的缩写：

| 字母 | 英文 | SQL | 中文 | 对应 Java |
|:---|:---|:---|:---|:---|
| **C** | Create | `INSERT` | 新增 | `add()` / `save()` |
| **R** | Read | `SELECT` | 查询 | `get()` / `find()` |
| **U** | Update | `UPDATE` | 修改 | `update()` |
| **D** | Delete | `DELETE` | 删除 | `delete()` / `remove()` |

```sql
-- C: 新增
INSERT INTO user (id, username, password, age)
VALUES (1, 'admin', '123456', 25);

-- R: 查询
SELECT * FROM user;                    -- 查全部
SELECT * FROM user WHERE id = 1;       -- 按条件查

-- U: 修改
UPDATE user SET age = 26 WHERE id = 1;

-- D: 删除
DELETE FROM user WHERE id = 1;
```

### 6.8 Java 与数据库的对应关系

这是后端框架（如 MyBatis）的核心映射逻辑：

| Java | MySQL |
|:---|:---|
| 类（`User`） | 表（`user`） |
| 属性（`id`、`username`） | 字段（`id`、`username`） |
| 对象（`User` 实例） | 一行数据（记录） |

```java
public class User {
    private int id;           // <-> id INT
    private String username;  // <-> username VARCHAR(50)
    private String password;  // <-> password VARCHAR(50)
    private int age;          // <-> age INT
}
```

### 6.9 更接近真实项目的建表语句

```sql
CREATE TABLE user (
    id       INT PRIMARY KEY AUTO_INCREMENT,
    username VARCHAR(50) NOT NULL,
    password VARCHAR(50) NOT NULL,
    age      INT
);
```

- `AUTO_INCREMENT`：id 自动递增（1, 2, 3...），无需手动插入
- `NOT NULL`：用户名和密码必须填写

## 七、JDBC 入门

### 7.1 JDBC 是什么

JDBC（Java Database Connectivity）是 Java 官方提供的一套操作数据库的 API，是 Java 程序与数据库之间的桥梁：

```
Java 代码 → JDBC → MySQL 驱动 → MySQL 数据库
```

### 7.2 为什么需要 MySQL 驱动

Java 本身不知道如何与 MySQL 通信，需要 MySQL 驱动作为翻译层。类似电脑没有网卡驱动就无法联网，Java 没有 MySQL 驱动就无法连接数据库。

Maven 依赖中添加：

```xml
<dependency>
    <groupId>mysql</groupId>
    <artifactId>mysql-connector-java</artifactId>
    <version>8.0.x</version>
</dependency>
```

### 7.3 JDBC 核心对象（Connection/Statement/ResultSet）

| 对象 | 作用 | 类比 |
|:---|:---|:---|
| **Connection** | 建立 Java 与数据库的连接 | 网络连接 |
| **Statement** | 发送并执行 SQL 语句 | 快递员 |
| **ResultSet** | 保存查询返回的结果集 | 快递包裹 |

ResultSet 读取数据：

```java
rs.getInt("id");           // 获取整型
rs.getString("username");  // 获取字符串
rs.getInt("age");          // 获取整型
```

### 7.4 JDBC 完整流程

固定六步模板：

1. 注册驱动（Class.forName）
2. 获取连接（DriverManager.getConnection）
3. 创建 Statement 对象
4. 执行 SQL
5. 处理结果（ResultSet）
6. 关闭资源

```java
// 1. 注册驱动
Class.forName("com.mysql.cj.jdbc.Driver");

// 2. 获取连接
Connection conn = DriverManager.getConnection(url, username, password);

// 3. 创建 Statement
Statement stmt = conn.createStatement();

// 4. 执行 SQL
ResultSet rs = stmt.executeQuery("SELECT * FROM user");

// 5. 处理结果
while (rs.next()) {
    int id = rs.getInt("id");
    String name = rs.getString("username");
    int age = rs.getInt("age");
    System.out.println(id + " " + name + " " + age);
}

// 6. 关闭资源
rs.close();
stmt.close();
conn.close();
```

### 7.5 URL 拆解

```
jdbc:mysql://localhost:3306/java_study
```

| 部分 | 含义 |
|:---|:---|
| `jdbc` | 使用 JDBC 协议 |
| `mysql` | 数据库类型为 MySQL |
| `localhost` | 数据库服务器地址（本机） |
| `3306` | MySQL 默认端口 |
| `java_study` | 要连接的数据库名称 |

完整含义：连接本机 3306 端口的 MySQL 中的 `java_study` 数据库。

> 如果表名是关键字（如 `user`），SQL 中需加反引号：`` SELECT * FROM `user` ``。

### 7.6 代码示例

完整项目结构：

```
JavaStudy01
└── src
    └── day2
        ├── HashMapTest.java
        ├── IteratorTest.java
        ├── StreamTest.java
        └── JdbcTest.java
```

`JdbcTest.java`：

```java
package day2;

import java.sql.*;

public class JdbcTest {
    public static void main(String[] args) {
        String url = "jdbc:mysql://localhost:3306/java_study";
        String username = "root";
        String password = "your_password";

        try {
            // 1. 注册驱动
            Class.forName("com.mysql.cj.jdbc.Driver");

            // 2. 获取连接
            Connection conn = DriverManager.getConnection(url, username, password);

            // 3. 创建 Statement
            Statement stmt = conn.createStatement();

            // 4. 执行查询
            String sql = "SELECT * FROM `user`";
            ResultSet rs = stmt.executeQuery(sql);

            // 5. 处理结果：数据库一行 -> User 对象
            while (rs.next()) {
                int id = rs.getInt("id");
                String name = rs.getString("username");
                int age = rs.getInt("age");
                System.out.println(id + " " + name + " " + age);
            }

            // 6. 关闭资源
            rs.close();
            stmt.close();
            conn.close();
        } catch (ClassNotFoundException | SQLException e) {
            e.printStackTrace();
        }
    }
}
```

运行后输出类似：

```
1001 Tom 20
1002 Jack 25
```

> 这已经是后端开发的核心雏形：数据库数据 → Java 对象 → 返回给前端。

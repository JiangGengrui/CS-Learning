---
title: Java Study Day01 - Maven 与 Java 面向对象基础
course: Java 学习
chapter: Day01
tags:
  - Java
  - Maven
  - 面向对象
  - 封装
  - 继承
  - 多态
  - ArrayList
  - HashMap
created: 2026-07-27
---

# Day01 - Maven 与 Java 面向对象基础

> **核心定位**：本章从 Maven 构建工具入手，梳理 Java 程序基本结构、封装、继承、多态、ArrayList 与 HashMap 集合等核心知识点，建立面向对象编程的基础框架。

---

## 一、Maven 核心概念

### 1.1 什么是 Maven

**Maven** 是一个 Java 项目构建和依赖管理工具，基于 XML 配置文件（`pom.xml`）来管理项目的构建、依赖、报告和文档，遵循 **"约定优于配置"** 的理念。

> **一句话理解**：Maven 让开发者只需要声明"我要什么"而不是"怎么做到"，大大简化了项目的构建和依赖管理流程。

### 1.2 主要功能

Maven 的核心功能主要分为以下 5 个方面：

| 功能 | 说明 |
|:---|:---|
| **依赖管理** | 自动从中央仓库下载和管理项目所需要的第三方库（JAR）包 |
| **项目构建** | 提供标准化的构建生命周期（compile、test、package、install、deploy） |
| **模块化** | 支持多模块项目，方便大型项目的拆分与管理 |
| **插件体系** | 丰富的插件生态，可拓展代码检查、打包、部署等功能 |
| **统一的项目结构** | 强制标准的目录结构，降低团队协作的理解成本 |

### 1.3 核心术语

- **POM（Project Object Model）**：项目对象模型，Maven 的核心。`pom.xml` 文件描述了项目的坐标、依赖、插件等信息
- **坐标**：三元组唯一标识一个构件（groupId + artifactId + version）
- **生命周期**：每个生命周期包含多个阶段（phase）
- **仓库**：本地仓库和远程仓库

### 1.4 同类工具对比

| 特性 | Maven | Gradle | Ant |
|:---|:---|:---|:---|
| 构建脚本 | XML（`pom.xml`） | Groovy/Kotlin DSL | XML（`build.xml`） |
| 依赖管理 | 内置，声明式 | 内置，声明式 | 需手动（或配合 Ivy） |
| 灵活性 | 较低，约定优于配置 | 高，灵活可定制 | 极高，过程式 |
| 性能 | 中等 | 快（增量构建 + 缓存） | 较慢 |

---

## 二、Maven 安装与配置

### 2.1 第一步：下载 Maven

访问下载页面：<https://maven.apache.org/download.cgi>

选择 **Binary zip archive** 版本，例如：

```
apache-maven-3.9.x-bin.zip
```

> **注意**：不要下载 `Source zip archive` 版本。

### 2.2 第二步：解压

建议解压到无空格、无中文的路径下，例如 `D:\Environment\apache-maven-3.9.11`。

> **注意**：不要放到 `C:\Program Files` 等需要权限的目录，避免权限问题。

解压后的目录结构：

```
D:\
 └── Environment
      └── apache-maven-3.9.11
           ├── bin
           ├── conf
           └── lib
```

### 2.3 第三步：配置环境变量

1. 打开 Windows 搜索，输入 **环境变量**，选择 **编辑系统环境变量**
2. 在弹出的窗口中点击 **环境变量** 按钮

**新建系统变量：**

| 变量名 | 变量值 |
|:---|:---|
| `MAVEN_HOME` | `D:\Environment\apache-maven-3.9.11` |

**编辑 Path 变量：** 在 `Path` 中新增一条：

```
%MAVEN_HOME%\bin
```

保存所有设置。

### 2.4 第四步：验证安装

> **重要**：需要关闭并重新打开终端，旧 PowerShell 不会自动刷新环境变量。

在新的终端中输入：

```bash
mvn -version
```

成功输出类似：

```
Apache Maven 3.9.x
Java version: 21.0.8
```

### 2.5 第五步：配置 IDEA 中的 Maven

打开 IDEA，进入配置：`File → Settings → Build Tools → Maven`

**配置项：**

| 配置项 | 推荐值 |
|:---|:---|
| **Maven home path** | `D:\Environment\apache-maven-3.9.11` |
| **JDK** | `21`（或项目所需版本） |

---

## 三、Java 程序基本结构

### 3.1 class 关键字

`class` 用于定义一个类。例如：

```java
class Student {

}
```

表示创建一个叫 `Student` 的类型，类似 C++：

```cpp
class Student {

};
```

### 3.2 main 方法

```java
public static void main(String[] args)
```

是 Java 程序入口。JVM 启动后找到 `main()` 开始执行，类似 C++ 的：

```cpp
int main() {

}
```

一个最简单的 Java 程序：

```java
public class Main {

}
```

---

## 四、封装

### 4.1 封装的概念

> **对象自己的数据，应该由对象自己管理。** 这就是封装。

### 4.2 private 关键字

修改 `Student` 类，将属性设为 `private`：

```java
public class Student {
    private String name;
    private int age;

    public void study() {
        System.out.println(name + "正在学习");
    }
}
```

此时在 `Main` 中直接访问：

```java
student.age = 20;   // ❌ 报错：age has private access
```

原因：`private int age;` 表示**只有 Student 类内部可以访问**。

### 4.3 this 关键字

看下面的 setter：

```java
public void setName(String name) {
    this.name = name;
}
```

这里存在两个 `name`：

| 位置 | 代码 | 含义 |
|:---|:---|:---|
| 左边 | `this.name` | 当前对象的属性（成员变量） |
| 右边 | `name` | 方法参数（来自外部传入） |

所以 `this.name = name;` 的意思是：**把传入的 name 赋值给当前对象的 name 属性**。

类似直接写 `student.name = "Tom";`，但是通过方法可以加入控制逻辑。

### 4.4 getter/setter 方法

- **setter**：用于修改对象属性，可加入数据检查、权限控制、业务逻辑
- **getter**：用于读取对象属性

```java
student.setAge(20);   // 修改
student.getAge();     // 读取
```

> **总结**：getter 负责获取数据，setter 负责修改数据，同时可以控制数据访问。

### 4.5 是否需要写 setter？

#### ✅ 建议写 setter 的情况

**1. 属性需要在对象创建后被修改**

```java
public class Animal {
    private String name;

    public void setName(String name) {
        this.name = name;
    }
}
```

子类可以继承并使用：

```java
public class Dog extends Animal {
    public void rename(String newName) {
        setName(newName);
    }
}
```

**2. 遵循 JavaBean 规范**

如果类需要被框架（如 Spring、Hibernate、MyBatis）操作，框架依赖 setter 来**反射注入值**，此时必须写。

**3. 子类需要修改父类属性**

子类通过 `super.xxx()` 或直接调用父类 public/protected 的 setter 来修改继承的字段。

#### ❌ 不需要写 setter 的情况

**1. 不可变类（Immutable）**

属性在构造后不允许修改（如 `String`、`Integer`），用 `final` 修饰字段：

```java
public final class ImmutablePoint {
    private final int x;
    private final int y;

    public ImmutablePoint(int x, int y) {
        this.x = x;
        this.y = y;
    }

    // 只有 getter，没有 setter
    public int getX() { return x; }
    public int getY() { return y; }
}
```

**2. 属性由构造器强制初始化，不应随意更改**

```java
public class User {
    private final String id;     // 身份证号，创建后不可变
    private String password;     // 密码可以改

    public User(String id, String password) {
        this.id = id;
        this.password = password;
    }

    // 没有 setId()，但有 setPassword()
    public void setPassword(String password) {
        this.password = password;
    }
}
```

**3. 通过业务方法操作而非直接暴露 setter**

更好的封装方式是用**业务方法**代替 setter，保证数据一致性：

```java
public class BankAccount {
    private double balance;

    // ❌ 不提供 setBalance()，而是用 deposit/withdraw 方法
    public void deposit(double amount) {
        if (amount > 0) {
            this.balance += amount;
        }
    }

    public void withdraw(double amount) {
        if (amount > 0 && amount <= balance) {
            this.balance -= amount;
        }
    }
}
```

#### 📌 总结建议

| 场景 | 是否写 setter |
|:---|:---|
| 框架需要反射注入（Spring/MyBatis） | ✅ 必须写 |
| 属性创建后允许修改 | ✅ 写 |
| 属性创建后不允许修改 | ❌ 不写，用 `final` 修饰字段 |
| 需要校验逻辑 | 用业务方法替代 setter |
| 纯父类，属性由子类管理 | 视需求而定 |

> **最佳实践**：默认写 getter，setter 根据业务需求决定是否暴露。对于敏感字段（如密码、金额），优先用**带校验的业务方法**替代直接的 setter。

### 4.6 对象创建过程（重要）

这一句代码：

```java
Student student = new Student("Tom", 20);
```

执行过程分为两步：

**第一步：JVM 创建对象，初始化默认值**

```
Student 对象
  name = null
  age = 0
```

**第二步：调用构造方法，执行赋值**

```java
Student("Tom", 20)
// 执行：
this.name = "Tom";
this.age = 20;
```

**最终对象状态：**

```
Student 对象
  name = "Tom"
  age = 20
```

---

## 五、继承（Inheritance）

### 5.1 为什么需要继承？

假设有 `Animal`、`Dog`、`Cat` 三个类，都需要"名字"属性和"吃东西"方法。如果每个类都单独写：

```java
class Dog {
    String name;
    void eat() { }
}
```

重复代码很多。因此需要**抽取公共部分**到父类。

### 5.2 创建父类 Animal

```java
public class Animal {
    private String name;

    public Animal(String name) {
        this.name = name;
    }

    public String getName() {
        return name;
    }

    public void eat() {
        System.out.println(name + "正在吃东西");
    }
}
```

现在 `Animal` 拥有 `name` 和 `eat()`。

### 5.3 创建子类 Dog（extends）

```java
public class Dog extends Animal {

    public Dog(String name) {
        super(name);
    }

    public void bark() {
        System.out.println("汪汪叫");
    }
}
```

**`extends` 表示继承**：`public class Dog extends Animal` 意思是 Dog 拥有 Animal 的属性和方法。现在 Dog 拥有：

```
Dog
  + Animal
    name
    eat()
```

### 5.4 super 关键字（重点）

```java
super(name);
```

作用：**调用父类构造方法**。

执行 `Dog dog = new Dog("旺财");` 的过程：

1. 创建 Dog 对象
2. 调用 `super(name)` → 进入 `Animal(String name)`
3. 执行 `this.name = name;`

最终对象状态：

```
Dog 对象
  name = "旺财"
```

### 5.5 测试继承

```java
public class Main {
    public static void main(String[] args) {
        Dog dog = new Dog("旺财");
        System.out.println(dog.getName());
        dog.eat();
        dog.bark();
    }
}
```

输出：

```
旺财
旺财正在吃东西
汪汪叫
```

### 5.6 方法重写（Override）

如果狗吃东西的行为不同，可以在子类中重新定义父类方法：

```java
public class Dog extends Animal {

    public Dog(String name) {
        super(name);
    }

    @Override
    public void eat() {
        System.out.println(getName() + "吃狗粮");
    }
}
```

运行：

```java
Dog dog = new Dog("旺财");
dog.eat();
```

输出：`旺财吃狗粮`

**重写规则：**
- 方法名一样
- 参数一样

---

## 六、多态（Polymorphism）

### 6.1 向上转型

以前写法（左右都是 Dog）：

```java
Dog dog = new Dog("旺财");
```

多态写法（左父右子）：

```java
Animal animal = new Dog("旺财");
```

> 翻译：一个 Animal 类型的变量，指向一个 Dog 对象。

测试：

```java
public class Main {
    public static void main(String[] args) {
        Animal animal = new Dog("旺财");
        animal.eat();
    }
}
```

输出：`旺财吃狗粮`

**原因**：实际对象是 `Dog`，所以调用 Dog 重写的方法。

### 6.2 多态的运行机制

Java 多态遵循一个原则：**"编译看左边，运行看右边"**

```java
Animal a = new Dog();  // 编译时类型：Animal，运行时类型：Dog
```

| 阶段 | 看谁 | 能访问什么 |
|:---|:---|:---|
| **编译时** | 左边 `Animal` | 只能访问 `Animal` 类中声明的方法 |
| **运行时** | 右边 `Dog` | 如果方法被 override，执行 `Dog` 的版本 |

用一张图概括：

```
父类引用  →  只能访问父类中定义的方法
                ↓
        运行时实际对象（子类）
                ↓
        如果方法是 override 的 → 调用子类版本 ✅
        如果方法是子类独有的   → 编译报错 ❌
```

### 6.3 多态的核心限制

#### 场景一：子类独有的方法 → ❌ 编译报错

```java
class Animal {
    public void eat() {
        System.out.println("动物吃东西");
    }
}

class Dog extends Animal {
    public void bark() {       // Dog 独有的方法
        System.out.println("狗叫");
    }
}

// 多态使用
Animal a = new Dog();
a.eat();    // ✅ 可以，Animal 有 eat()
a.bark();   // ❌ 编译报错！Animal 中没有 bark()
```

#### 场景二：子类重写的方法 → ✅ 调用子类版本

```java
class Animal {
    public void speak() {
        System.out.println("动物发声");
    }
}

class Dog extends Animal {
    @Override
    public void speak() {
        System.out.println("汪汪汪");
    }
}

class Cat extends Animal {
    @Override
    public void speak() {
        System.out.println("喵喵喵");
    }
}

// 多态调用
Animal[] animals = {new Dog(), new Cat()};
for (Animal a : animals) {
    a.speak();  // 运行时根据实际类型调用对应版本
}
// 输出：
// 汪汪汪
// 喵喵喵
```

### 6.4 如何访问子类独有的方法？

#### 方法一：强制类型转换（Downcast）

```java
Animal a = new Dog();

if (a instanceof Dog) {      // 先检查类型，安全转换
    Dog d = (Dog) a;
    d.bark();                // ✅ 现在可以调用 Dog 独有方法
}
```

#### 方法二：instanceof 模式匹配（Java 16+）

```java
Animal a = new Dog();

if (a instanceof Dog d) {   // 模式匹配，自动转换
    d.bark();                // ✅ 直接使用
}
```

#### 方法三：在父类中声明方法（推荐）

如果子类方法是通用行为，把它提升到父类中：

```java
abstract class Animal {
    public abstract void speak();  // 抽象方法
}

class Dog extends Animal {
    @Override
    public void speak() {
        System.out.println("汪汪汪");
    }
}

// 现在可以直接调用了
Animal a = new Dog();
a.speak();   // ✅ 可以调用
```

#### 🎯 总结

| 情况 | 能否调用 | 解决方案 |
|:---|:---|:---|
| 子类重写的父类方法 | ✅ 自动调用子类版本 | 直接调用即可 |
| 子类独有的方法 | ❌ 编译报错 | 1️⃣ 强制转换（`instanceof` 检查）<br>2️⃣ 提升为父类方法 |

> **设计建议**：如果一个方法在多个子类中都有意义，应该把它定义在父类（或抽象类/接口）中，这样就能通过多态统一调用。只有确实是某个子类特有的方法，才用类型转换。

### 6.5 多态的企业意义

假设系统有微信支付、支付宝支付、银行卡支付，共同实现 `Payment` 接口：

```java
Payment p;   // 不用管具体是什么
```

这就是 **面向接口编程**，Spring 大量使用这个思想。

---

## 七、ArrayList 集合

### 7.1 数组的局限性

以前用数组：

```java
Student[] students = new Student[10];
```

问题：**长度固定**。100 个人、1000 个人怎么办？

Java 提供 `ArrayList` 解决此问题。

### 7.2 创建 ArrayList

```java
import java.util.ArrayList;

ArrayList<Student> list = new ArrayList<>();
```

意思：创建一个只能存 `Student` 的动态数组。

### 7.3 常用操作

**添加元素：**

```java
Student s1 = new Student("Tom", 20);
Student s2 = new Student("Jack", 21);

list.add(s1);
list.add(s2);
```

此时 list 状态：

```
list
  0 -> Tom
  1 -> Jack
```

**获取元素：**

```java
Student s = list.get(0);   // 得到 Tom
```

### 7.4 遍历 ArrayList

**方法 1：普通 for**

```java
for (int i = 0; i < list.size(); i++) {
    Student s = list.get(i);
    System.out.println(s.getName());
}
```

**方法 2：增强 for（企业常用）**

```java
for (Student s : list) {
    System.out.println(s.getName());
}
```

### 7.5 面向接口编程

企业推荐写法：

```java
List<User> users = new ArrayList<>();
```

而不是：

```java
ArrayList<User> users = new ArrayList<>();
```

原因：**以后可以替换实现**。例如未来想换 `LinkedList`，只需改一处：

```java
List<User> users = new LinkedList<>();
```

下面所有代码都不用动：

```java
users.add();
users.get();
```

> **这就是面向接口编程，提高代码扩展性。**

Spring 大量使用，例如：

```java
UserService service;          // ✅ 推荐
UserServiceImpl service;      // ❌ 不推荐
```

### 7.6 企业优化版本

将：

```java
private ArrayList<Student> students;
```

改成：

```java
import java.util.List;
import java.util.ArrayList;

public class StudentManager {
    private List<Student> students;

    public StudentManager() {
        students = new ArrayList<>();
    }
}
```

更符合企业规范。

---

## 八、知识点小结

### 8.1 为什么 private 存在？

> private 用于实现封装，限制外部直接访问对象内部数据，防止数据被非法修改，提高代码安全性和可维护性。

对比：

```java
// 没有 private：可以直接赋非法值
student.age = -100;

// 有 private：只能通过 setter，内部控制
student.setAge(-100);
// 内部：
if (age >= 0) { ... }
```

### 8.2 this.name 和 name 的区别？

```java
public Student(String name) {
    this.name = name;
}
```

| 位置 | 代码 | 含义 |
|:---|:---|:---|
| 左边 | `this.name` | 当前对象成员变量 |
| 右边 | `name` | 方法参数 |

> 意思：将传入的 name 保存到当前对象的 name 属性中。

### 8.3 构造方法什么时候执行？

> 当使用 new 创建对象时，构造方法自动执行。

执行顺序：

```
new Student()
   ↓
分配对象空间
   ↓
执行构造方法
   ↓
返回对象引用
```

### 8.4 extends 有什么作用？

> extends 表示继承，用于让子类拥有父类的属性和方法，实现代码复用。

```java
class Animal {
    void eat() { }
}

class Dog extends Animal {
    // Dog 自动拥有 eat()，不用重新写
}
```

关系：

```
Animal
  |
  └── Dog
```

### 8.5 super(name) 是什么？

> super 用于调用父类成员，super(name) 表示调用父类的构造方法。

执行流程：

```
Dog 构造方法
   ↓
super(name)
   ↓
Animal 构造方法
   ↓
初始化 name
```

### 8.6 为什么 Animal a = new Dog() 成立？

因为 **子类对象可以赋值给父类引用**，这叫 **向上转型（Upcasting）**。

```
Animal
  ↑
Dog        // Dog 是 Animal 的一种
```

所以下面的写法合法：

```java
Dog dog = new Dog();
Animal animal = dog;
```

但注意：`Animal a = new Dog();` 只能调用 `Animal` 拥有的方法：

```java
a.eat();    // ✅ Animal 有 eat()
a.bark();   // ❌ Animal 没有 bark()，因为引用类型是 Animal
```

### 8.7 ArrayList 相比数组有什么优势？

**数组的缺点：**

1. **长度固定**：10 个位置满了无法自动扩容
2. **插入删除麻烦**

**ArrayList 的优势：**

1. **自动扩容**：继续添加元素会自动扩大容量
2. **提供大量方法**：
   - 添加：`add()`
   - 删除：`remove()`
   - 查询：`get()`

### 8.8 为什么企业使用 List 而不是数组？

这是 **面向接口编程**。推荐：

```java
List<User> users = new ArrayList<>();
```

而不是：

```java
User[] users;
```

或：

```java
ArrayList<User> users = new ArrayList<>();
```

原因：以后可以替换实现，只改一处，其余代码不动。Spring 大量使用此思想。

---

## 九、HashMap 集合（企业高频）

### 9.1 为什么需要 HashMap？

之前用 ArrayList 查找数据，只能根据索引：

```java
students.get(0);   // 根据第几个学生
```

问题：如果要根据**用户 ID、用户名、手机号**查找怎么办？

例如：

```
10001 → 张三
10002 → 李四
10003 → 王五
```

这种 **键 → 值** 的结构，就用 HashMap。

### 9.2 HashMap 基本使用

```java
import java.util.HashMap;

HashMap<Integer, String> map = new HashMap<>();
```

解释：`HashMap<键类型, 值类型>`，这里 key 是 `Integer`，value 是 `String`。

结构示意：

```
key       value
 1    ->   Tom
 2    ->   Jack
```

### 9.3 常用操作

**添加数据：**

```java
map.put(1, "Tom");
map.put(2, "Jack");
```

**根据 key 查询：**

```java
String name = map.get(1);
System.out.println(name);   // 输出：Tom
```

**修改数据：**（key 已存在时，put 会覆盖旧值）

```java
map.put(1, "Mike");   // 原来 1 -> Tom，现在 1 -> Mike
```

**删除数据：**

```java
map.remove(1);   // 删除 1 -> Mike
```

### 9.4 遍历 HashMap（企业常用）

```java
for (Integer key : map.keySet()) {
    String value = map.get(key);
    System.out.println(key + " " + value);
}
```

输出：

```
1 Tom
2 Jack
```

### 9.5 HashMap 底层思想（了解）

HashMap 不是数组，底层大致结构：

```
key → hash 计算 → 桶(bucket) → value
```

例如：

```
用户ID 10001
   ↓
hash 计算
   ↓
位置 5
   ↓
用户对象
```

因此查询速度快，平均时间复杂度为 **O(1)**。
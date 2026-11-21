## 📋 Day01 批改

---

### Q1. private 与 getter/setter

**你的回答：** private关键字的作用是用于封装类中的对象，防止外部类直接访问修改；使用getter和setter，通过类方法来进行访问和修改，可以添加逻辑判断，避免不合理的数据；比如银行金额这个对象，通过setter，可以避免写入金额为负数的非法数据。

**评分：7/10**

**纠正：**

- "封装类中的对象"表述不够准确，应说"封装**类中的成员变量（属性）**"
- 银行金额的例子很好，但建议这样说：**`BankAccount` 类中 `balance` 字段用 `private` 修饰，外部只能通过 `deposit()` / `withdraw()` 方法来操作，方法内部可以校验金额是否合法**

**追问未作答：** 什么情况下不应该写 setter？

**正确答案：**

1. **不可变对象**：属性用 `final` 修饰，创建后不允许修改（如 `String`、`Integer`）
2. **关键字段不应随意更改**：如身份证号 `id`，创建后不应提供 `setId()`
3. **用业务方法替代**：如 `BankAccount` 不提供 `setBalance()`，而是提供 `deposit()` / `withdraw()`

---

### Q2. 构造函数问题

**你的回答：** 构造函数中，缺少this关键字，这里会导致错误。

**评分：6/10**

**纠正：** 你的判断大体正确，但不够完整。这段代码有**两个问题**：

**问题一：** 构造函数中缺少 `this`

Java

```java
public Student(String name, int age) {
    name = name;   // ❌ 参数赋值给参数自己，成员变量还是默认值
    age = age;     // ❌ 同上
}
```

修正：

Java

```java
public Student(String name, int age) {
    this.name = name;   // ✅ this.name 是成员变量，name 是参数
    this.age = age;
}
```

**问题二（你没提到）：** `s.name` 虽然在同一类中可以通过编译，但 `main` 方法中直接访问 `s.name` 违反了封装原则，更好的做法是通过 `getName()` 访问。

---

### Q3. 构造方法执行顺序

**你的回答：** 输出 Parent 构造 → Child 构造。Test类创建Child对象，调用Child构造函数，Child构造函数调用Parent构造函数。

**评分：7/10**

**纠正：** 输出正确，原理描述基本正确，但需要更精确：

> 创建 `Child` 对象时，JVM 会先执行 `Child()` 构造方法，而 `Child()` 的第一行**隐式调用了 `super()`**（即父类无参构造），所以先输出 "Parent 构造"，再输出 "Child 构造"。

**追问回答错误：** 你写的是 `public Child(String name){}`，这**不完整**。

**正确答案：** 如果 `Parent` 只有一个带参构造 `Parent(String name)`，则 `Child` 必须**显式调用 `super(name)`**：

Java

```java
class Parent {
    public Parent(String name) {
        System.out.println("Parent: " + name);
    }
}

class Child extends Parent {
    public Child(String name) {
        super(name);   // 必须显式调用，否则编译报错
        System.out.println("Child 构造");
    }
}
```

**原因：** 父类没有无参构造时，子类无法隐式调用 `super()`，必须手动传参。

---

### Q4. 多态"编译看左边，运行看右边"

**你的回答：** ②不能通过，其他可以通过。上转型对象无法调用子类特有的函数方法。

**评分：5/10**

**纠正：** 你的判断有误，④也是错误的。逐行分析：

|行号|代码|编译？|运行时？|原因|
|---|---|---|---|---|
|①|`a.eat()`|✅ 通过|输出 "狗吃骨头"|Animal 有 eat()，实际对象是 Dog，调用 Dog 的 override 版本|
|②|`a.guard()`|❌ 编译报错|—|Animal 中没有 guard() 方法|
|③|`((Dog) a).guard()`|✅ 通过|输出 "看门"|a 实际是 Dog，向下转型成功|
|④|`((Dog) b).guard()`|✅ 通过编译|❌ **ClassCastException**|b 实际是 Animal 对象，不能强转为 Dog！|

**你错在④：** 你把④也判断为"可以通过"。`b` 是 `new Animal()`，它本质上**不是** Dog，运行时强转会抛出 `ClassCastException`。正确的向下转型需要用 `instanceof` 检查：

Java

```java
if (b instanceof Dog) {
    ((Dog) b).guard();
}
```

---

### Q5. ArrayList 与面向接口编程

**你的回答：** ArrayList本质上是一个动态数组，可以自动扩容，同时在进行插入删除操作时不需要手动变化数组。

**评分：4/10**

**纠正：** 第一问回答尚可，但不够完整。更重要的是**第二问你没有回答**。

**完整答案：**

**① ArrayList 相比数组的优势：**

- **自动扩容**：数组长度固定，ArrayList 满了会自动扩大（1.5倍扩容）
- **提供丰富 API**：`add()`、`remove()`、`get()`、`size()` 等，无需手动管理
- `ArrayList` 插入删除时仍需移动元素，不是"不需要手动变化"，而是**由 `System.arraycopy()` 自动完成元素移动**

**② 为什么用 `List<User>` 而不是 `ArrayList<User>`？**

这是**面向接口编程**的核心思想：

Java

```java
List<User> list = new ArrayList<>();   // ✅ 推荐
ArrayList<User> list = new ArrayList<>(); // ❌ 不推荐
```

好处：如果未来想换成 `LinkedList`，只需改一处：

Java

```java
List<User> list = new LinkedList<>();  // 只改右边
```

下面所有使用 `list.add()`、`list.get()` 的代码都不用动，因为都是 `List` 接口的方法。

---

### Q6. 手写 User 实体类

**你的回答：**

Java

```java
class User{
    private int id;
    private String name;      // ❌
    private String password;
    private int age;
    // getter/setter 省略
    @Override
    public String toString(){
        sout(id + " " + name + " " + age);  // ❌
    }
}
```

**评分：4/10**

**纠正：** 多个问题：

1. **属性名错误**：题目要求 `username`，你写的是 `name`
2. **`sout` 不是合法 Java 语法**，应该是 `System.out.println`
3. **`toString()` 必须 `return` 字符串，不能直接打印**：
4. **缺少构造方法**：题目要求无参构造 + 全参构造
5. **缺少 password 字段显示**

**标准答案：**

Java

```java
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

    // getter/setter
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

---

## 📊 Day01 总评

|题号|得分|主要问题|
|---|---|---|
|Q1|7/10|表述不够精确，追问未答|
|Q2|6/10|遗漏第二个问题|
|Q3|7/10|追问回答不完整|
|Q4|5/10|④判断错误，ClassCastException 是高频考点|
|Q5|4/10|第二问未答，第一问表述不精确|
|Q6|4/10|语法错误、缺少构造方法、toString 写法错误|

**总均分：5.5/10**

---

### 核心薄弱点

1. **向下转型的风险**（Q4-④）：调用 `((Dog) b)` 前必须用 `instanceof` 检查
2. **面向接口编程**（Q5）：能说出 `List` 优于 `ArrayList` 的原因
3. **toString 写法**（Q6）：必须 `return` 字符串，不能直接打印
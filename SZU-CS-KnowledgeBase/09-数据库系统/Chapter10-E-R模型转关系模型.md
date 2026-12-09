---

title: 第10章 数据库设计——E-R 模型转关系模型
course: 数据库系统
tags:
  - 数据库系统
  - Chapter10
  - 数据库设计
  - ER模型
  - 关系模式
  - 逻辑结构设计
---

# 第10章 数据库设计——E-R 模型转关系模型

## 章节定位

数据库设计的**逻辑结构设计**阶段：把概念模型（E-R 图）转换为某个 DBMS 支持的数据模型（关系模型）。本章给出**逐条转换规则**：实体集、联系（1:1 / 1:m / m:n / 多元）、一元联系、多值属性、复合属性、弱实体集、IS_A 层次，最后给出复杂 EER 图的完整转换流程与示例。

**本章负责**：转换总则、按联系类型的转换规则、一元关系转换、多值/复合属性转换、弱实体集转换、IS_A 层次转换、复杂 EER 图转换流程。

---

## 本章知识树

E-R 模型转关系模型

├── 转换总则
│   ├── 实体集 → 关系模式；实体 → 元组
│   ├── 属性 → 属性；码 → 码
│   └── 联系 → 元组或外键 / 独立关系模式
├── 二元联系转换
│   ├── 1:m 与 m:1：并入 m 端（外键）
│   ├── 1:1：并入任一端（强制参与，注意 NULL）
│   └── m:n：独立关系模式（两外键 + 联系属性）
├── 多元联系转换
│   └── 三元及以上 → 独立关系模式
├── 一元联系转换
│   └── 复制影子实体集 → 按二元处理 → 去冗余
├── 特殊结构转换
│   ├── 多值属性 → 独立关系模式 + 外键
│   ├── 复合属性 → 展平 或 独立关系
│   ├── 弱实体集 → 码 = 强实体码 + 部分码；外键
│   └── IS_A 层次 → Method 1（子类存码）或 Method 2（子类存全部属性）
└── 复杂 EER 图转换流程与示例

---

## 核心知识点

### 1. 转换总则

将 E-R 图转换为关系模型：把**实体型、实体的属性、实体型之间的联系**转化为关系模式。

| E-R 概念 | 关系模型 |
|----------|----------|
| Entity（实体） | Tuple（元组） |
| Entity set（实体集） | Relation（关系模式） |
| Attribute（属性） | Attribute（属性） |
| Key（码） | Key（码） |

一句话：**一个实体集转换为一个关系模式，一个实体转换为一个元组，属性转换为属性，码转换为码。**

联系（relationship）的转换有两种去向：

- 转换为一个**独立的关系模式**；或
- 与**一端的关系模式合并**，引用**外键**。

> 怎么选择？根据**联系的类型和度**（1:1、1:m、n:m；二元 / 三元）。

---

### 2. 二元 1:m / m:1 联系转换

以 Professors(SSN, Name, Rank) 与 Students(SSN, Name, GPA) 之间的 `Advise`（1:m）为例，有两种转法。

**方案 A：联系转换为独立关系模式（3 个表）**

```
Professors(SSN, Name, Rank)
Advise(PSSN, SSSN)
Students(SSN, Name, GPA)

Advise 属性 = 与该联系相连的各实体的码 + 联系本身的属性
```

**方案 B：联系与 m 端合并，引入外键（2 个表）**

```
Professors(SSN, Name, Rank)
Students(SSN, Name, GPA, PSSN)     ← PSSN 为外键，引用 Professors.SSN
```

**1:m 转换规则**（x = 1，y = m，或 x = (?, m)、y = (?, 1)）：

> 关系 R 与 **m 端**对应的关系模式合并，在 m 端关系中**加入 1 端关系的码（作为外键）**。

$$E(A, B),\ F(C, D) \;\Longrightarrow\; E(A, B),\ F(C, D, A)$$

- **可以减少系统中的关系个数，一般情况下更倾向于采用这种方法**；
- m:1 与 1:m 完全对称：`work_in`（Employees m:1 Depts）→ `Depts(Name, Location)`、`Employees(SSN, Name, Age, Dept_name)`。

> 直觉：一个部门有多个员工，但一个员工只属于一个部门 —— 把部门码放进员工表，既不多余也不重复。

---

### 3. 二元 1:1 联系转换

**Case 1：双方强制参与**（x = (1,1)、y = (1,1)）

关系 R 与**某一端**实体对应的关系模式合并，加入对应关系的码作为外键：

$$E(A, B),\ F(C, D) \;\Longrightarrow\; E(A, B),\ F(C, D, A) \quad\text{或}\quad E(A, B, C),\ F(C, D)$$

例：`manages`（Managers–Depts，均 (1,1)）：

```
Depts(Name, Location)
Managers(SSN, Name, Age, Dept_name)
   或
Depts(Name, Location, Manager_SSN)
Managers(SSN, Name, Age)
```

**Case 2：双方部分参与**（x = (0,1)、y = (0,1)）：与强制参与同样处理（并入任一端）。

**Case 3：一端强制、一端可选**（x = (0,1)、y = (1,1)）：

> 关系 R **并入强制参与的一端**，引入外键。

例：员工可以不管部门（0,1），但每个部门必须有经理（1,1）：

```
Depts(Name, Location, Manager_SSN)     ← 并入强制端 Depts
Employees(SSN, Name, Age)
```

若反过来并入 Employees，则大多数不管部门的员工在该列上都是 **NULL**，有效性差。

---

### 4. 二元 m:n 联系转换

**规则**：一个 m:n 联系转换为一个**独立的关系模式**，**含两个外键**。

**Case 1：联系没有属性**

$$E(A, B),\ F(C, D),\ R(A, C)$$

**Case 2：联系有属性**（如选课成绩 Grade）

```
Students(SSN, Name, Age)
Courses(Course#, Title)
takes(SSN, Course#, Grade)      ← 两外键 + 联系属性
```

> 为什么 m:n 必须独立成表：多对多无法在任一端放外键（会引入多值/重复）。

---

### 5. 三元及多元联系转换

三个或三个以上实体间的一个多元联系转换为**一个独立的关系模式**：

$$E_1(A, B),\ E_2(C, D),\ E_3(G, H),\ R(A, C, G, Z)$$

- 关系模式的属性 = 各实体的码 + 联系本身的属性 $Z$；
- 各实体的码在 R 中同时充当外键。

---

### 6. 一元联系转换

一元（递归）联系的转换方法：

1. 创建一个**影子实体集**（把一元联系"复制"成二元联系）；
2. 按二元联系的规则转换；
3. 转换后删除一个冗余关系；如果没有冗余关系，则删除**属性较少**的关系。

| 一元联系 | 转换结果 |
|----------|----------|
| `prereq`（Courses m:n，先修课） | `Courses(Course#, Title)`、`Prereq(Course#, Prereq_Course#)` |
| `married_to`（Persons 1:1，(0,1)/(0,1)） | `Persons(SSN, Name, Age, Spouse_SSN)` |
| `mother_of`（Persons 1:m，母亲:孩子） | `Persons(SSN, Name, Age, Mother_SSN)` |

> m:n 的一元联系必须独立成表（Prereq）；1:1 与 1:m 可并入自身（Spouse_SSN / Mother_SSN）。

---

### 7. 多值属性转换

**规则**：给多值属性创建一个**独立的关系模式**；其中实体码 $A$ 作为外键，引用原实体集的码。

$$E(A, B \text{ 含多值属性 } C) \;\Longrightarrow\; E(A, B),\ E\_C(A, C)$$

例：Books 的多值属性 Authors：

```
Books(ISBN, Title, Publisher)
Book_Authors(ISBN, Author)      ← Book_Authors.ISBN 是引用 Books.ISBN 的外键
```

---

### 8. 复合属性转换

复合属性有两种处理：

| 方法 | 做法 | 结果 |
|------|------|------|
| **Method 1** | 使用简单属性，忽略复合层次（展平） | $E(A, D, H, C)$，其中 D、H 是复合属性 A 的子属性 |
| **Method 2** | 把复合属性转换为一个独立的关系 | $E(A, C)$、$E\_B(A, D, H)$ |

例：Employees 的复合属性 Picture（Bitmap, Format, Height, Width）：

```
Method 1: Employees(SSN, Name, Age, Salary, Bitmap, Format, Height, Width)
Method 2: Employees(SSN, Name, Age, Salary)
          Emp_Pic(SSN, Bitmap, Format, Height, Width)
```

> 若复合属性经常被单独查询/更新，用 Method 2；否则展平更简单。

---

### 9. 弱实体集转换

弱实体集 F 依赖于强实体集 E（通过识别关系 R，E 1 : F m）。

**规则**：

- F 转换为关系模式，其**码 = 强实体的码 + F 的部分码**；
- F 的关系模式中包含强实体码作为**外键**。

例：$E(A, B, C)$、弱实体 $F$（部分码 D，属性 G、H）：

$$F(A, D, G, H)$$

- F 的码为 $(A, D)$；
- $F.A$ 是参考 $E.A$ 的外键。

---

### 10. IS_A 层次结构转换

父实体集 $E(A, B, C)$，子实体集 $E_1(A, D, F)$、$E_2(A, G, H)$（A 为继承的码）。

| 方法 | 规则 | 结果 |
|------|------|------|
| **Method 1** | 子类只存**码 + 自有属性**；子类的码是引用父类码的**外键** | $E(A, B, C)$、$E_1(A, D, F)$、$E_2(A, G, H)$ |
| **Method 2** | 子类包含**父类的全部属性**；父类中**只保留不属于任何子类的元组**（若 E 为空则丢弃） | $E(A, B, C)$、$E_1(A, D, F, B, C)$、$E_2(A, G, H, B, C)$ |

**示例**：Persons(SSN, Name, Age) ← Students(GPA) / Faculty(Rank)

```
真实数据：
  stud:  123456789  John  27  GPA=3.5
  facul: 234567891  Bill  43  Rank=Prof.
  staff: 345678912  Mary  37

Method 1: Persons(SSN, Name, Age) + Students(SSN, GPA) + Faculty(SSN, Rank)
Method 2: Persons(SSN, Name, Age) 只存 Mary + Students(SSN, Name, Age, GPA) + Faculty(SSN, Name, Age, Rank)
```

| 对比 | Method 1 | Method 2 |
|------|----------|----------|
| 存储 | 公共属性只存一份 | 公共属性在父表和子表中重复 |
| 查询子类 | 需要连接父表 | 单表即可 |
| 查询全部人员 | 单表 | 需要 UNION |

> Method 2 中"父类包含的元组不属于任何子类"—— 如 Mary 既非学生也非教师，只出现在 Persons 中。

---

### 11. 复杂 EER 图的转换流程

**总规则与顺序**：

1. 一个实体集转换为一个关系模式（**不包含**复合属性和多值属性）；
2. 转换 **IS_A 层次结构，从上往下**；
3. 转换**多值属性**为独立的关系模式；
4. 为每个关系确定**码**；
5. 转换**联系**：
   - 一元、二元 1:1 / 1:m 关系：**合并到一端并添加外键**；
   - 多元（>2）关系：**转换为独立的关系模式**，添加码和外键。

**完整例子**（与第 9 章 EER 图相同）：Cities、Employees（Managers / Programmers 子类、多值属性 Hobbies）、Projects、Languages、work_on（m:n，Hours）、use（三元）。

**Method 1（子类只存码 + 专有属性）**：

```
Employees(Emp#, Name, Age, C_name)
Employee-Hobby(Emp#, Hobby)                 ← 多值属性独立成表
Managers(Emp#, Budget)                      ← 子类：码 + 专有属性
Programmers(Emp#, Years_of_experience)
Cities(C_name, Population)
Projects(Proj#, Name)
Languages(L_name)
Work_on(Emp#, Proj#, Hours)                 ← m:n 联系
Use(Emp#, Proj#, L_name)                    ← 三元联系
```

**Method 2（子类包含父类全部属性）**：

```
Employees(Emp#, Name, Age, C_name)
Employee-Hobby(Emp#, Hobby)

Managers(Manager-Emp#, Name, Age, Budget, C_name)
Manager-Hobby(Manager-Emp#, Hobby)
Programmers(Programmer-Emp#, Name, Age, Years_of_experience, C_name)
Programmer-Hobby(Programmer-Emp#, Hobby)

Cities(C_name, Population)
Projects(Proj#, Name)
Languages(L_name)

Work_on(Emp#, Proj#, Hours)
Manager-Work_on(Manager-Emp#, Proj#, Hours)
Programmer-Work_on(Programmer-Emp#, Proj#, Hours)
Use(Programmer-Emp#, Proj#, L_name)
```

> Method 2 下，父类的联系/多值属性要**沿层次下移到子类**（Work_on、Hobby 均复制到 Manager/Programmer 版本）。

---

### 12. 转换结果示例（多实体场景）

某工厂数据库的 E-R 图转换结果（课件示例）：

| 关系模式 | 来源 |
|----------|------|
| 部门（部门号，部门名，**经理的职工号**，…） | 实体 + 1:1 联系并入部门（强制端） |
| 职工（职工号，**部门号**，职工名，职务，…） | 实体 + 1:m 联系并入 m 端（外键） |
| 产品（产品号，产品名，**产品组长的职工号**，…） | 实体 + 1:1 联系并入产品 |
| 供应商（供应商号，姓名，…） | 实体 |
| 零件（零件号，零件名，…） | 实体 |
| 职工工作（职工号，产品号，工作天数，…） | m:n 联系 + 联系属性 |
| 供应（产品号，供应商号，零件号，供应量） | **三元联系** + 联系属性 |

**速查规律**：外键落在"多"的一端；m:n 与三元联系独立成表；联系属性跟着联系走。

---

## 考前速记版

**总则**：实体集→关系，实体→元组，属性→属性，码→码；联系→独立关系 或 并入一端 + 外键。

**1:m / m:1**：并入 **m 端**加 1 端码作外键（首选，减少表数）。

**1:1**：并入任一端；**强制/可选混合时并入强制端**（否则大量 NULL）。

**m:n**：独立关系模式，两个外键；联系属性一起放入。

**三元及以上**：独立关系模式，各实体码 + 联系属性。

**一元**：复制影子实体集→按二元规则→去冗余（m:n 独立成表；1:1/1:m 并入自身）。

**多值属性**：独立关系模式 + 外键（Book_Authors）。

**复合属性**：Method 1 展平；Method 2 独立关系（Emp_Pic）。

**弱实体**：码 = 强实体码 + 部分码；外键引用强实体。

**IS_A**：Method 1 子类只存码+专有属性（外键回父类）；Method 2 子类含父类全部属性，父类只留"不属于任何子类"的元组。

**复杂 EER 顺序**：实体集（去复合/多值）→ IS_A 自上而下 → 多值属性 → 定码 → 联系（1:1/1:m 合并；多元独立）。

---

> ⭐相关章节
> - [[Chapter9-数据库设计-ER模型|数据库设计——E-R 模型]] - 本章的输入：实体、联系、基数约束、IS_A 层次
> - [[Chapter8-关系数据理论-范式与规范化|范式与规范化]] - 转换后的关系模式仍需规范化检验
> - [[Chapter7-关系数据理论-数据依赖与模式分解|数据依赖与模式分解]] - 用函数依赖分析转换结果
> - [[Chapter2-关系数据库|关系数据库]] - 关系模型、码与外键

---

title: 第8章 关系数据理论——范式与规范化
course: 数据库系统
tags:
  - 数据库系统
  - Chapter8
  - 范式
  - 规范化
  - BCNF
---

# 第8章 关系数据理论——范式与规范化

## 章节定位

本章在第 7 章函数依赖与候选码的基础上，给出 1NF、2NF、3NF、BCNF 的定义与判定方法，说明规范化的步骤，并讨论最小函数依赖集以及基于最小覆盖的 3NF/BCNF 分解方法。

**本章负责**：范式概念与种类、1NF～BCNF 的判定与分解、规范化小结、最小函数依赖集及其应用。

---

## 本章知识树

范式与规范化

├── 范式概念
│   ├── 1NF ⊃ 2NF ⊃ 3NF ⊃ BCNF ⊃ 4NF ⊃ 5NF
│   └── 规范化目的：减少冗余、消除三类异常
├── 1NF：属性原子性
├── 2NF：消除非主属性对码的部分函数依赖
├── 3NF：消除非主属性对码的传递函数依赖
├── BCNF：每个决定因素都包含候选码
├── 规范化步骤与取舍
└── 最小函数依赖集
    ├── 定义与求法
    ├── 分解为 3NF（保持函数依赖）
    └── 分解为 BCNF（保持无损连接）

---

## 核心知识点

### 1. 范式概念

- 范式是符合某一种级别的关系模式的集合。关系数据库中的关系必须满足一定的要求，满足不同程度要求的为不同范式。
- 种类：第一范式（1NF）、第二范式（2NF）、第三范式（3NF）、BC 范式（BCNF）。
- 联系：1NF ⊃ 2NF ⊃ 3NF ⊃ BCNF ⊃ 4NF ⊃ 5NF。某一关系模式 R 为第 n 范式，可简记为 R∈nNF。
- 一个低一级范式的关系模式，通过模式分解（schema decomposition）可以转换为若干个高一级范式的关系模式的集合，这个过程叫规范化（normalization）。

规范化的目的：
- 减少数据冗余（minimal data redundancy）；
- 消除异常：更新异常、插入异常、删除异常。

经验规则：一个表不应属于多个实体类型（a table should not pertain to more than one entity type）。

注意：确定关系属于第几范式，首先要确定函数依赖和候选码。

---

### 2. 第一范式（1NF）

- 数据库表的每一列都是不可分割的基本数据项，即实体中的某个属性不能有多个值或不能有重复的属性。
- 在任何一个关系数据库中，1NF 是对关系模式的基本要求；不满足 1NF 的数据库就不是关系数据库。

如何把非规范化关系转成 1NF：
1. 把重复组展开，让每一个重复项单独成为一条记录，同时调整主码，保证每条记录能被唯一标识；
2. 或把关系分解成两个更小的关系：一个保存原来不重复的部分，另一个保存重复组；分解时原关系的主码要放到两个新关系中，以建立它们之间的联系。

1NF 的核心：消除重复组，让每个属性值保持原子性。

---

### 3. 第二范式（2NF）

定义 6.6：若关系模式 R∈1NF，并且每一个非主属性都完全函数依赖于任何一个候选码，则 R∈2NF。

即 2NF：每个非主属性都完全函数依赖候选码，**无部分函数依赖**。

反例（student-course 表）：

| Sid | Sname | Phone | Course-id | Course-description | Credit-hours | Grade |
|-----|-------|-------|-----------|--------------------|--------------|-------|
| 100 | John | 487 2454 | IS380 | Database Concepts | 3 | A |
| 100 | John | 487 2454 | IS416 | Unix Operating System | 3 | B |
| 200 | Smith | 671 8120 | IS380 | Database Concepts | 3 | B |
| 200 | Smith | 671 8120 | IS416 | Unix Operating System | 3 | B |
| 200 | Smith | 671 8120 | IS420 | Data Net Work | 3 | C |
| 300 | Russell | 871 2356 | IS417 | System Analysis | 3 | A |

候选码为 (Sid, Course-id)。Sname、Phone 只依赖 Sid，Course-description、Credit-hours 只依赖 Course-id，都是部分函数依赖，因此不属于 2NF。

不属于 2NF 会产生：插入异常、删除异常、修改复杂。

解决方法：按非主属性对主属性的依赖关系，用投影分解成三个关系：

- Student(Sid:pk, Sname, Phone)
- Courses(Course-id:pk, Course-description, Credit-hours)
- Student-grade(Sid:pk1:fk:Student, Course-id:pk2:fk:Courses, Grade)

另一个例子（员工培训）：

| EmpID | CourseTitle | DateCompleted | Salary | DeptName | Name |
|-------|-------------|---------------|--------|----------|------|

依赖：
- EmpID, CourseTitle → DateCompleted（依赖整个码）
- EmpID → Name, DeptName, Salary（部分依赖）

因此不属于 2NF。分解为：

- EmpID, Salary, DeptName, Name
- EmpID, CourseTitle, DateCompleted

两张表现在都完全函数依赖于主码。

---

### 4. 第三范式（3NF）

定义 6.7：设关系模式 R<U,F>∈1NF，若 R 中不存在这样的码 X、属性组 Y 及非主属性 Z（Z⊄Y），使得 X→Y、Y→Z 成立且 Y↛X 不成立，则称 R<U,F>∈3NF。

上述定义分两种情况（课件表述）：部分函数依赖、传递函数依赖。

3NF 要求：**2NF + 非主属性对码无传递函数依赖**（no transitive dependencies）。

例：

| Sid | Activity | Fee |
|-----|----------|-----|
| 100 | Swimming | 100 |
| 200 | Tennis | 100 |
| 300 | Golf | 300 |
| 400 | Swimming | 100 |

Sid→Activity，Activity→Fee，于是 Sid→Activity→Fee。该关系属于 2NF，但存在传递函数依赖，不属于 3NF。

分解：从有传递的属性处断开成两个关系：
- STUD_AVT(Sid:pk, Activity)
- AVT_Fee(Activity:pk, Fee)

销售额例：
- CustID→Name、CustID→Salesperson、CustID→Region 都成立（2NF）；
- 但 CustID→Salesperson→Region 是传递依赖（不是 3NF）。

消除方法：分解为 CustID→Salesperson 与 Salesperson→Region 两个关系，两者都满足 3NF。

---

### 5. BC 范式（BCNF）

BCNF（Boyce Codd Normal Form）由 Boyce 和 Codd 提出，比 3NF 更进一步，通常认为是修正的第三范式，有时也称扩充的第三范式。

定义 6.8：设关系模式 R<U,F>∈1NF，若 X→Y 且 Y⊄X 时 X 必含有码，则 R<U,F>∈BCNF。

换言之：在关系模式 R<U,F> 中，**如果每一个决定属性集都包含候选码，则 R∈BCNF**。

BCNF 关系模式的性质：
- 所有非主属性都完全函数依赖于每个候选码；
- 所有主属性都完全函数依赖于每个不包含它的候选码；
- 没有任何属性完全函数依赖于非码的任何一组属性。

若一个关系数据库中所有关系模式都属于 BCNF，那么在函数依赖范畴内已实现模式的彻底分解，达到最高规范化程度，消除了插入异常和删除异常。

#### 例 6.8：STJ(S, T, J)

S 表示学生，T 表示教师，J 表示课程。每一教师只教一门课；每门课有若干教师；某一学生选定某门课就对应一个固定的教师。

由语义得函数依赖：
- (S,J)→T；(S,T)→J；T→J

- 候选码有两个：(S,J)、(S,T)；主属性 S、J、T，没有非主属性。
- 没有任何非主属性对码传递依赖或部分依赖，所以 STJ∈3NF。
- 但 T 也是决定因素，而 T 不包含码，所以 STJ∉BCNF。

分解：ST(S,T) 与 TJ(T,J)，它们都是 BCNF（对应去掉 J / 去掉 S 后的两张表）。

#### 3NF 与 BCNF 的关系

- 3NF 和 BCNF 是在函数依赖条件下对模式分解所能达到的分离程度的测度。
- 若模式中的关系模式都属于 BCNF，则在函数依赖范畴内已实现彻底分离，消除了插入和删除异常。
- 3NF 的"不彻底"性表现在**可能存在主属性对码的部分依赖和传递依赖**。

#### 另一个例子：Supplier

Supplier(supplierNo, productCode, supplierName, quantity)，其中 supplierNo↔supplierName。

- 主码：(supplierNo, productCode) 或 (supplierName, productCode)
- 非主属性：quantity
- 1NF：是
- 2NF：不存在非主属性对候选码的部分依赖
- 3NF：quantity 对码不存在传递函数依赖
- BCNF：否。因为 supplierNo→supplierName，但 supplierNo 不能确定 productCode 和 quantity，不是整个关系的超码。

分解方案：
- (supplierNo, productCode, quantity) + (supplierNo, supplierName)
- 或 (supplierName, productCode, quantity) + (supplierName, supplierNo)

#### 范式判定示例

| 关系 | 函数依赖 / 条件 | 结论 |
|------|------------------|------|
| C(Cno, Cname, Pcno) | — | C∈3NF，C∈BCNF |
| S(Sno, Sname, Sdept, Sage) | 有两个键 Sno、Sname | S∈3NF，S∈BCNF |
| SJP(S, J, P) | (S,J)→P；(J,P)→S，两个候选码 (S,J)、(J,P) | SJP∈3NF，SJP∈BCNF |

---

### 6. 规范化小结

关系模式规范化的基本步骤：

```
1NF
 ↓  消除非主属性对码的部分函数依赖
2NF
 ↓  消除非主属性对码的传递函数依赖
3NF
 ↓  消除主属性对码的部分和传递函数依赖
BCNF
```

补充：消除决定因素非码的非平凡函数依赖，是把 1NF 推向更高范式的总体思路。

不能说规范化程度越高的关系模式就越好：
- 必须对现实世界的实际情况和用户应用需求作进一步分析，确定一个合适的、能够反映现实世界的模式；
- 上面的规范化步骤可以在其中任何一步终止。

各范式的记忆要点：

| 范式 | 一句话要求 |
|------|------------|
| 1NF | 每个属性值原子，无重复组 |
| 2NF | 1NF + 非主属性完全依赖于候选码（无部分依赖）；若码是单属性，则必为 2NF |
| 3NF | 2NF + 非主属性对码无传递依赖；若只有一个非主属性且满足 2NF，则必为 3NF |
| BCNF | 每个决定因素都包含候选码 |

规范化关系中非主属性的依赖口诀：**依赖于码、整个码、而且只依赖于码**。

---

### 7. 最小函数依赖集

定义 6.15：如果函数依赖集 F 满足下列条件，则称 F 为一个极小函数依赖集，亦称最小依赖集或最小覆盖：
1. F 中任一函数依赖的右部仅含有一个属性；
2. F 中不存在这样的函数依赖 X→A，使得 F 与 F−{X→A} 等价；
3. F 中不存在这样的函数依赖 X→A，X 有真子集 Z 使得 F−{X→A}∪{Z→A} 与 F 等价。

含义：
- F 中的函数依赖均不能由 F 中其他函数依赖导出；
- F 中各函数依赖左部均为最小属性集（不存在冗余属性）。

例 6.12：S<U,F>，U={Sno, Sdept, Mname, Cno, Grade}，
F={Sno→Sdept, Sdept→Mname, (Sno,Cno)→Grade} 是最小覆盖。

F′={Sno→Sdept, Sno→Mname, Sdept→Mname, (Sno,Cno)→Grade, (Sno,Sdept)→Sdept} 不是最小覆盖，因为：
- F′−{Sno→Mname} 与 F′ 等价；
- F′−{(Sno,Sdept)→Sdept} 也与 F′ 等价。

#### 求极小依赖集的过程

1. 用分解法则，使 F 中任一函数依赖的右部仅含一个属性；
2. 去掉多余的函数依赖：从第一个 X→Y 开始，将其从 F 中去掉，在剩下的依赖中求 X 的闭包 X⁺，看 X⁺ 是否包含 Y；若是则去掉 X→Y，否则保留。依次做下去，直到找不到冗余依赖；
3. 去掉各依赖左部多余的属性：逐一检查左部非单属性的依赖。例如 XY→A，若要判 Y 多余，则以 X→A 代替 XY→A 是否等价？若 A∈X⁺，则 Y 是多余属性，可以去掉。

例 6.13：F={A→B, B→A, B→C, A→C, C→A}，最小依赖集 Fm1={A→B, B→C, C→A}。

#### 基于最小函数依赖集分解成 3NF（保持函数依赖）

1. 求最小函数依赖集；
2. F 中未出现的属性单独一个表 {U0, F0}；
3. 根据最小函数依赖集中的关系分解，每个关系分解为一个表；
4. 若 Ui 包含在 Uj 中，去掉 Ui。

例：U={A,B,C,D,E}，F={AB→C, B→D, D→E, C→B}，分解为 3NF：
R1(A,B,C)、R2(B,D)、R3(D,E)。

若要求同时保持函数依赖和无损连接，需确定码 X 是否已存在于某个表中；如果不在一张表里，则添加一个包含码的表。

#### 基于最小函数依赖集分解成 BCNF（保持无损连接）

1. 先按上页步骤分解为 3NF；
2. 若某个表 Ui 不属于 BCNF（原因是存在 X→A），则把 XA 分解为一个表，Ui−A 的剩余属性组成另一个表。

例：U={A,B,C,D,E}，F={AB→C, B→D, D→E, C→B}，先得 R1(A,B,C)、R2(B,D)、R3(D,E)。
由于 C→B 使 R1 不属于 BCNF，将 R1 分解为 (C,B) 和 (A,C)。

#### 综合例题

参加关系有属性：职工（A）、工程（B）、时数（C）、工资（D）；一个参加记录描述一个职工花费在一个工程上的总时数和他的工资；一个职工可参加多个工程，多个职工可参加同一工程。

R(A,B,C,D)，F={AB→C, AB→D, BC→D}

1. 候选码：AB。
2. 最小覆盖：F={AB→C, BC→D}（AB→D 可由 AB→C、BC→D 推出而删去）。
3. 分解为尽可能高的范式：AB 是超码，但 BC 不是超码，违反 BCNF；按 BC→D 分解得 R2{B,C,D} 和 R1{A,B,C}，均满足 BCNF。

---

## 考前速记版

**范式链**：1NF ⊃ 2NF ⊃ 3NF ⊃ BCNF ⊃ 4NF ⊃ 5NF。

**1NF**：属性原子，无重复组；不满足就不是关系数据库。

**2NF**：1NF + 非主属性对候选码无部分依赖（码为单属性 ⇒ 必 2NF）。

**3NF**：2NF + 非主属性对码无传递依赖（只有一个非主属性且 2NF ⇒ 必 3NF）。

**BCNF**：每个决定因素都含候选码（主属性也不能部分/传递依赖码）。

**STJ 经典例**：(S,J)→T，(S,T)→J，T→J；∈3NF 但 ∉BCNF；分解为 ST(S,T)、TJ(T,J)。

**规范化步骤**：1NF —(消部分依赖)→ 2NF —(消传递依赖)→ 3NF —(消主属性对码的部分/传递依赖)→ BCNF；可在任一步停止。

**最小覆盖**：右部单属性、无冗余依赖、左部无冗余属性；求法=右部分解 → 逐个删依赖看闭包 → 逐个删左部属性。

**3NF 分解**：最小覆盖每条依赖建一表 + 未出现属性单独成表 + 去包含表 + 必要时补码表（无损）。
**BCNF 分解**：从 3NF 出发，对违反 BCNF 的 X→A 拆成 XA 与 Ui−A。

---

> ⭐相关章节
> - [[Chapter7-关系数据理论-数据依赖与模式分解|数据依赖与模式分解]] - 闭包、候选码、无损连接
> - [[Chapter9-数据库设计-ER模型|数据库设计-ER模型]] - 从概念模型到关系模式
> - [[Chapter2-关系数据库|关系数据库]] - 码与完整性

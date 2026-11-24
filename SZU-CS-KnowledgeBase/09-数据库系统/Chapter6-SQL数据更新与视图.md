---

title: 第6章 SQL 数据更新与视图
course: 数据库系统
tags:
  - 数据库系统
  - SQL
  - 数据更新
  - 视图
---

# 第6章 SQL 数据更新与视图

## 章节定位

本章介绍 SQL 的插入、修改、删除三类数据更新语句，以及视图的定义、查询消解、更新限制与作用。视图对应三级模式中的外模式，是逻辑独立性与安全性的重要手段。

**本章负责**：插入数据、修改数据、删除数据、视图。

---

## 本章知识树

SQL 数据更新与视图

├── 数据更新
│   ├── 插入数据（元组 / 子查询结果）
│   ├── 修改数据（UPDATE）
│   └── 删除数据（DELETE）
└── 视图
    ├── 定义视图（CREATE VIEW / DROP VIEW）
    ├── 查询视图（视图消解法及其局限）
    ├── 更新视图（可更新性限制）
    └── 视图的作用

---

## 核心知识点

### 1. 插入数据

两种方式：
- 插入元组；
- 插入子查询结果（可以一次插入多个元组）。

#### 插入元组

```sql
INSERT
INTO <表名> [(<属性列1>[, <属性列2>…])]
VALUES (<常量1> [, <常量2>]…);
```

INTO 子句：
- 指定要插入数据的表名及属性列，属性列的顺序可与表定义中的顺序不一致；
- 没有指定属性列：表示插入一条完整的元组，且属性列与表定义顺序一致；
- 指定部分属性列：插入的元组在其余属性列上取空值。

VALUES 子句：提供的值的个数和类型必须与 INTO 子句匹配。

```sql
-- 例3.69 插入新学生
INSERT INTO Student (Sno, Sname, Ssex, Sdept, Sage)
VALUES ('201215128', '陈冬', '男', 'IS', 18);

-- 例3.71 插入选课记录，Grade 自动赋空值
INSERT INTO SC(Sno, Cno) VALUES ('201215128', '1');
-- 或
INSERT INTO SC VALUES ('201215128', '1', NULL);
```

#### 插入子查询结果

例 3.72 对每一个系求学生平均年龄并存入数据库：

```sql
-- 第一步：建表
CREATE TABLE Dept_age
    (Sdept   CHAR(15),        /* 系名 */
     Avg_age SMALLINT,        /* 学生平均年龄 */
     PRIMARY KEY (Sdept));

-- 第二步：插入数据
INSERT INTO Dept_age(Sdept, Avg_age)
SELECT Sdept, AVG(Sage)
FROM Student
GROUP BY Sdept;
```

---

### 2. 修改数据

```sql
UPDATE <表名>
SET <列名>=<表达式>[, <列名>=<表达式>]…
[WHERE <条件>];
```

功能：修改指定表中满足 WHERE 条件的元组。
- SET 子句：指定修改方式、要修改的列和修改后的取值。
- WHERE 子句：指定要修改的元组；缺省表示修改表中所有元组。

```sql
-- 修改单个记录：将 201215121 的年龄改为 22
UPDATE Student SET Sage=22 WHERE Sno='201215121';

-- 修改多个记录：信息系所有学生年龄加 1
UPDATE Student SET Sage=Sage+1 WHERE Sdept='IS';
```

---

### 3. 删除数据

```sql
DELETE
FROM <表名>
[WHERE <条件>];
```

功能：删除指定表中满足 WHERE 条件的元组。
- WHERE 子句指定要删除的元组；缺省表示删除表中所有元组。

```sql
-- 删除单个记录
DELETE FROM Student WHERE Sno='201215128';
-- 删除 2 号课程的所有选课记录
DELETE FROM SC WHERE Cno='2';
-- 删除所有学生选课记录
DELETE FROM SC;
```

用子查询指定要删除的记录（例 3.78 删除计算机科学系所有学生的选课记录）：

```sql
DELETE FROM SC
WHERE 'CS' = (SELECT Sdept FROM Student WHERE Student.Sno=SC.Sno);
-- 或
DELETE FROM SC
WHERE Sno IN (SELECT Sno FROM Student WHERE Sdept='CS');
```

---

### 4. 视图（View）

#### 视图的特点

- 虚表，是从一个或几个基本表（或视图）导出的表。
- 只存放视图的定义，不存放视图对应的数据。
- 基表中的数据发生变化，从视图中查询出的数据也随之改变。
- 视图对应三级模式体系结构中的外模式。

#### 4.1 定义视图

```sql
CREATE VIEW <视图名> [(<列名>[, <列名>]…)]
AS <子查询>
[WITH CHECK OPTION];
```

要点：
- CREATE VIEW 子句中的列名可以省略，此时视图属性由子查询 SELECT 目标列组成。但下列情况必须明确指定视图所有列名：
  1. 某个目标列是集函数或列表达式；
  2. 多表连接时选出了几个同名列作为视图字段；
  3. 需要在视图中为某个列启用新的更合适的名字。
- 一般而言，子查询中的属性列不允许定义别名，不允许含 ORDER BY 子句和 DISTINCT 短语。
- WITH CHECK OPTION：对视图进行更新操作的数据必须满足视图定义的谓词条件（子查询中的 WHERE 条件）。

DBMS 执行 CREATE VIEW 时只是把视图定义存入数据字典，并不执行其中的 SELECT 语句；查询视图时，DBMS 按视图定义从基本表中查出数据。

```sql
-- 例1 信息系学生的视图（学号、姓名、年龄）
CREATE VIEW IS_Student
AS
SELECT Sno, Sname, Sage FROM Student WHERE Sdept='IS';
```

若一个视图从单个基本表导出，且只是去掉了基本表的某些行和某些列、但保留了码，这类视图称为**行列子集视图**。上例即为行列子集视图。

```sql
-- 例1 续：带 WITH CHECK OPTION，透过视图的更新只涉及信息系学生
CREATE VIEW IS_Student
AS
SELECT * FROM Student WHERE Sdept='IS'
WITH CHECK OPTION;
```

- 插入：不能插入 ('001','张','女',19,'MA')
- 修改：不能将 Sdept 改为 'MA'
- 删除：无影响

```sql
-- 例2 反映学生出生年份的视图（派生列必须显式给出列名）
CREATE VIEW BT_S(Sno, Sname, Sbirth)
AS
SELECT Sno, Sname, 2026-Sage FROM Student;

-- 例3 学号及平均成绩视图
CREATE VIEW S_G(Sno, Gavg)
AS
SELECT Sno, AVG(Grade) FROM SC GROUP BY Sno;

-- 例4 所有女生记录
CREATE VIEW F_S(Sno, Sname, Ssex, Sage, Sdept)
AS SELECT * FROM Student WHERE Ssex='女';
```

例 4 的潜在问题：修改 Student 结构后（如增加一列），Student 表与 F_S 视图的映像关系会被破坏，导致视图不能正确工作。

处理方法：在子查询 SELECT 中明确指出各属性列名称，可避免"增加列"破坏映像关系；但不能解决"修改列名"的问题，因此修改基本表后应采用重建视图的方法。

#### 删除视图

```sql
DROP VIEW <视图名> [CASCADE];
```

- 从数据字典中删除指定视图定义。
- 若视图上还导出了其他视图，使用 CASCADE 级联删除，把该视图和由它导出的所有视图一起删除。
- 删除基表时，由该基表导出的所有视图定义都必须显式地用 DROP VIEW 删除。

例：删除 IS_S1；若 IS_S1 之上建立了 IS_S2，则必须先删除 IS_S2，或用 `DROP VIEW IS_S1 CASCADE;`。

#### 4.2 查询视图

用户角度：查询视图与查询基本表相同。

实现方法——视图消解法（View Resolution）：
1. 进行有效性检查；
2. 转换成等价的对基本表的查询；
3. 执行修正后的查询。

```sql
-- 例3.92 在信息系学生视图中找年龄小于 20 岁的学生
SELECT Sno, Sage FROM IS_Student WHERE Sage < 20;
-- 消解转换后：
SELECT Sno, Sage FROM Student WHERE Sdept='IS' AND Sage < 20;
```

**视图消解法的局限**：有些情况下不能生成正确的查询。

例 3.94 在 S_G 视图中查询平均成绩在 90 分以上的学生学号和平均成绩：

```sql
SELECT * FROM S_G WHERE Gavg >= 90;
```

直接把视图定义替换进去会出错，因为聚集函数不能出现在 WHERE 子句中：

```sql
-- 错误
SELECT Sno, AVG(Grade) FROM SC WHERE AVG(Grade) >= 90 GROUP BY Sno;
-- 正确
SELECT Sno, AVG(Grade) FROM SC GROUP BY Sno HAVING AVG(Grade) >= 90;
```

也可先构建临时表再查询：

```sql
SELECT * FROM (SELECT Sno, AVG(Grade) FROM SC GROUP BY Sno) AS S_G(Sno, Gavg)
WHERE Gavg >= 90;
```

#### 4.3 更新视图

```sql
-- 例3.95 将信息系学生视图中学号 201215122 的姓名改为“刘辰”
UPDATE IS_Student SET Sname='刘辰' WHERE Sno='201215122';
-- 转换后：
UPDATE Student SET Sname='刘辰'
WHERE Sno='201215122' AND Sdept='IS';
```

更新视图的限制：一些视图不可更新，因为对其更新不能唯一地、有意义地转换成对相应基本表的更新。

例：S_G 视图不可更新。

```sql
UPDATE S_G SET Gavg=90 WHERE Sno='201215121';  -- 无法转换成对 SC 的更新
```

关键：视图能不能更新，看能不能明确地映射回底层基本表。

DB2 对视图更新的限制：
- 视图由两个以上基本表导出的，不允许更新；
- 视图字段来自字段表达式或常数，不允许 INSERT 和 UPDATE，但允许 DELETE；
- 视图字段来自集函数，不允许更新；
- 视图定义含 GROUP BY 子句，不允许更新；
- 视图定义含 DISTINCT 短语，不允许更新；
- 视图定义中有嵌套查询，且内层查询 FROM 中涉及的表也是导出该视图的基本表，不允许更新。

#### 4.4 视图的作用

优点：
- 简化用户操作；
- 使用户能以多种角度看待同一数据；
- 对重构数据库提供一定程度的逻辑独立性；
- 对机密数据提供安全保护；
- 适当利用视图可以更清晰地表达查询；
- 节约存储成本。

缺点：
- 每次引用视图时需要处理底层查询，增加一定处理开销；
- 不是所有视图都可以直接更新。

---

## 小结

- SQL 可分为数据定义、数据查询、数据更新、数据控制四大部分。
- SQL 是关系数据库语言的工业标准。大部分 DBMS 产品支持 SQL92，但许多系统只支持 SQL99、SQL2008、SQL2011 的部分特征，至今没有数据库系统能完全支持 SQL99 以上的标准。

| 部分 | 动词 |
|------|------|
| 数据定义 | CREATE、DROP、ALTER |
| 数据查询 | SELECT |
| 数据更新 | INSERT、UPDATE、DELETE |

---

## 考前速记版

**插入**：`INSERT INTO 表[(列)] VALUES(值)`；省略列 = 完整元组；部分列 = 其余取空值；插入子查询结果可批量。

**修改**：`UPDATE 表 SET 列=表达式 [WHERE 条件]`；无 WHERE 改全表。

**删除**：`DELETE FROM 表 [WHERE 条件]`；无 WHERE 删全表；可用子查询定位。

**视图定义**：`CREATE VIEW 名[(列)] AS 子查询 [WITH CHECK OPTION]`；
- 集函数/表达式列、多表同名列、需改名时必须列出列名；
- 子查询不写 ORDER BY、DISTINCT、列别名。

**查询视图**：视图消解法（有效性检查 → 改写成基本表查询 → 执行）；含聚集函数时可能消解失败。

**更新视图**：能唯一映射回基本表才可更新；含集函数、GROUP BY、DISTINCT、多表导出、表达式列的一般不可更新。

**视图作用**：简化操作、多角度、逻辑独立性、安全保护、清晰表达、省存储；代价是查询开销与更新限制。

---

> ⭐相关章节
> - [[Chapter4-SQL数据定义|SQL 数据定义]] - 表与约束
> - [[Chapter5-SQL数据查询|SQL 数据查询]] - SELECT 查询
> - [[Chapter2-关系数据库|关系数据库]] - 外模式与完整性

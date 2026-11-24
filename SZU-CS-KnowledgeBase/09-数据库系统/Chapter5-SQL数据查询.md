---

title: 第5章 SQL 数据查询
course: 数据库系统
tags:
  - 数据库系统
  - SQL
  - 数据查询
  - 嵌套查询
---

# 第5章 SQL 数据查询

## 章节定位

数据查询是 SQL 的核心。本章覆盖单表查询、连接查询、嵌套查询、集合查询，以及查询书写的常见错误与注意事项；每个语法点都对应关系代数中的选择、投影、连接、除等运算。

**本章负责**：SELECT 语句结构、单表查询、连接查询、嵌套查询、集合查询、查询注意事项。

---

## 本章知识树

SQL 数据查询

├── SELECT 语句总结构
├── 单表查询
│   ├── 选择若干列（表达式、别名、函数）
│   ├── 选择若干元组（WHERE 六类条件）
│   ├── ORDER BY
│   ├── 聚集函数
│   └── GROUP BY / HAVING
├── 连接查询
│   ├── 执行过程（嵌套循环、排序合并、索引连接）
│   ├── 等值/非等值连接
│   ├── 自身连接
│   ├── 外连接
│   └── 多表连接
├── 嵌套查询
│   ├── 不相关子查询 / 相关子查询
│   ├── IN、比较运算符
│   ├── ANY / ALL
│   └── EXISTS / NOT EXISTS
├── 集合查询（UNION / INTERSECT / EXCEPT）
└── 查询注意事项（别名、DISTINCT、集函数、GROUP BY、ORDER BY、多表输出、派生表）

---

## 核心知识点

### 0. SELECT 语句总结构

```sql
SELECT [ALL|DISTINCT] <目标列表达式>[, <目标列表达式>] …
FROM <表名或视图名>[, <表名或视图名>] … | (SELECT 语句) [AS] <别名>
[ WHERE <条件表达式> ]
[ GROUP BY <列名1> [ HAVING <条件表达式> ] ]
[ ORDER BY <列名2> [ ASC|DESC ] ];
```

| 子句 | 作用 |
|------|------|
| SELECT | 指定要显示的属性列；ALL 保留所有查询结果，DISTINCT 只保留不重复的结果 |
| FROM | 指定查询对象（基本表或视图）；一个表为单表查询，多个表为连接查询 |
| WHERE | 指定查询条件 |
| GROUP BY | 按指定列的值分组，该属性列值相等的元组为一个组，通常每组作用聚集函数 |
| HAVING | 只有满足指定条件的组才予以输出 |
| ORDER BY | 按指定列值的升序或降序排序 |

示例数据库：
- Student(Sno, Sname, Ssex, Sage, Sdept)
- Course(Cno, Cname, Cpno, Ccredit)
- SC(Sno, Cno, Grade)

---

### 1. 单表查询

#### 1.1 选择表中的若干列

查询指定列（对应投影 π）：

```sql
SELECT Sno, Sname FROM Student;
SELECT Sname, Sno, Sdept FROM Student;
```

查询全部列：

```sql
SELECT Sno, Sname, Ssex, Sage, Sdept FROM Student;
-- 或
SELECT * FROM Student;   /* 将表中的列全部按序输出 */
```

目标列为表达式：SELECT 子句可以是算术表达式、字符串常量、函数、列别名等。

```sql
-- 例3.19 查全体学生的姓名及出生年份
SELECT Sname, 2026-Sage FROM Student;
-- 例3.20 姓名、出生年份、系名小写
SELECT Sname, 'Year of Birth: ', 2014-Sage, LOWER(Sdept) FROM Student;
```

常用函数（课件列出）：

| 类别 | 函数 |
|------|------|
| 字符串 | LOWER、UPPER、SUBSTR(string,start,length)、INSTR、str_to_date、LPAD、RPAD、LTRIM、RTRIM、TRIM、LENGTH |
| 算术 | ABS、MOD、ROUND(numeric,d)、TRUNCATE(numeric,d)、CEIL、FLOOR、SQRT、TO_CHAR、DATE_FORMAT、SIGN |

注意：如果任何变量包含空值，则任何涉及算术的 SQL 语句都将忽略它。

使用列别名改变列标题：

```sql
SELECT Sname NAME, 'Year of Birth:' BIRTH, 2026-Sage BIRTHDAY,
       LOWER(Sdept) DEPARTMENT
FROM Student;
```

#### 1.2 选择表中的若干元组（WHERE）

消除重复行：

```sql
SELECT Sno FROM SC;            -- 等价于 SELECT ALL Sno FROM SC;
SELECT DISTINCT Sno FROM SC;   -- 去掉重复行
```

注意：DISTINCT 的作用范围是**所有目标列**。

```sql
-- 错误：SELECT DISTINCT Cno, DISTINCT Grade FROM SC;
-- 正确：SELECT DISTINCT Cno, Grade FROM SC;
```

关系代数投影会直接去掉重复元组，而 SQL 中必须用 DISTINCT 明确指定。

WHERE 常用查询条件：

| 类别 | 谓词 |
|------|------|
| 比较 | =、>、<、>=、<=、!=、<>、!>、!<；NOT + 上述比较运算符 |
| 确定范围 | BETWEEN AND、NOT BETWEEN AND |
| 确定集合 | IN、NOT IN |
| 字符匹配 | LIKE、NOT LIKE |
| 空值 | IS NULL、IS NOT NULL |
| 多重条件 | AND、OR、NOT |

`SELECT * FROM table WHERE F;` 中 F 是查询条件。

**① 比较大小**

```sql
-- 例3.22 计算机科学系全体学生
SELECT Sname FROM Student WHERE Sdept='CS';
-- 例3.23 20 岁以下
SELECT Sname, Sage FROM Student WHERE Sage < 20;
-- 例3.24 有不及格成绩的学生学号
SELECT DISTINCT Sno FROM SC WHERE Grade < 60;
```

`WHERE Sage < 20` 与 `WHERE NOT Sage >= 20` 查询结果相同。

**② 确定范围**

```sql
-- 例3.25 年龄在 20~23（含端点）
SELECT Sname, Sdept, Sage FROM Student WHERE Sage BETWEEN 20 AND 23;
-- 例3.26 不在 20~23
SELECT Sname, Sdept, Sage FROM Student WHERE Sage NOT BETWEEN 20 AND 23;
```

注意：不能写成 `BETWEEN 23 AND 20`。

**③ 确定集合**

```sql
-- 例3.27 CS、MA、IS 系学生
SELECT Sname, Ssex FROM Student WHERE Sdept IN ('CS','MA','IS');
-- 例3.28 既不是 CS、MA，也不是 IS
SELECT Sname, Ssex FROM Student WHERE Sdept NOT IN ('IS','MA','CS');
```

**④ 字符匹配**

谓词：`[NOT] LIKE '<匹配串>' [ESCAPE '<换码字符>']`

- `%`（百分号）：代表任意长度（长度可以为 0）的字符串。`a%b` 表示以 a 开头、以 b 结尾的任意长度字符串。
- `_`（下横线）：代表任意单个字符。`a_b` 表示以 a 开头、以 b 结尾的长度为 3 的任意字符串。

```sql
-- 例3.30 所有姓刘的学生
SELECT Sname, Sno, Ssex FROM Student WHERE Sname LIKE '刘%';
-- 例3.31 姓“欧阳”且全名为三个汉字
SELECT Sname FROM Student WHERE Sname LIKE '欧阳__';
-- 例3.32 名字中第 2 个字为“阳”
SELECT Sname, Sno FROM Student WHERE Sname LIKE '__阳%';
-- 例3.33 不姓刘
SELECT Sname, Sno, Ssex FROM Student WHERE Sname NOT LIKE '刘%';
-- 例3.34 查询 DB_Design 课程（转义下划线）
SELECT Cno, Ccredit FROM Course WHERE Cname LIKE 'DB\_Design' ESCAPE '\';
-- 例3.35 以 DB_ 开头且倒数第 3 个字符为 i
SELECT * FROM Course WHERE Cname LIKE 'DB\_%i__' ESCAPE '\';
```

`ESCAPE '\'` 表示 `\` 为换码字符。

**⑤ 涉及空值**

谓词：IS NULL 或 IS NOT NULL；“IS”不能用“=”代替。

```sql
-- 例3.36 缺少成绩的学生的学号和课程号
SELECT Sno, Cno FROM SC WHERE Grade IS NULL;
-- 例3.37 有成绩的
SELECT Sno, Cno FROM SC WHERE Grade IS NOT NULL;
```

**⑥ 多重条件**

AND 的优先级高于 OR，可用括号改变优先级。

```sql
-- 例3.38 计算机系 20 岁以下
SELECT Sname FROM Student WHERE Sdept='CS' AND Sage<20;
```

例 3.27 可改写为：

```sql
SELECT Sname, Ssex FROM Student
WHERE Sdept='CS' OR Sdept='MA' OR Sdept='IS';
```

#### 1.3 ORDER BY 子句

- 可按一个或多个属性列排序；ASC 升序（缺省），DESC 降序。
- 对于空值，排序时显示的次序由具体系统实现决定。

```sql
-- 例3.39 选修 3 号课程的成绩降序
SELECT Sno, Grade FROM SC WHERE Cno='3' ORDER BY Grade DESC;
-- 例3.40 按系号升序，同系按年龄降序
SELECT * FROM Student ORDER BY Sdept, Sage DESC;
```

#### 1.4 聚集函数

| 函数 | 作用 |
|------|------|
| COUNT(*) | 统计元组个数 |
| COUNT([DISTINCT|ALL] <列名>) | 统计一列中值的个数 |
| SUM([DISTINCT|ALL] <列名>) | 计算一列值的总和（列必须为数值型） |
| AVG([DISTINCT|ALL] <列名>) | 计算一列值的平均值（列必须为数值型） |
| MAX([DISTINCT|ALL] <列名>) | 求一列中的最大值 |
| MIN([DISTINCT|ALL] <列名>) | 求一列中的最小值 |

DISTINCT：先去掉重复值再聚集；ALL：所有值都参与计算，重复值也算。

```sql
-- 例3.41 学生总人数
SELECT COUNT(*) FROM Student;
-- 例3.42 选修了课程的学生人数
SELECT COUNT(DISTINCT Sno) FROM SC;
-- 例3.43 1 号课程平均成绩
SELECT AVG(Grade) FROM SC WHERE Cno='1';
-- 例3.44 1 号课程最高分
SELECT MAX(Grade) FROM SC WHERE Cno='1';
-- 例3.45 学生 201215012 选修课程总学分
SELECT SUM(Ccredit) FROM SC, Course
WHERE Sno='201215012' AND SC.Cno=Course.Cno;
```

#### 1.5 GROUP BY 子句与 HAVING

- 分组通常与聚集函数联用，分组会细化聚集函数的作用对象。
- 未分组时聚集函数作用于整个查询结果；分组后分别作用于每个组。
- 按指定的一列或多列值分组，值相等的为一组。
- 使用 GROUP BY 后，SELECT 子句的列名列表中**只能出现分组属性和聚集函数**。

```sql
-- 例3.46 各课程号及选课人数
SELECT Cno, COUNT(Sno) FROM SC GROUP BY Cno;
-- 例3.47 选修 3 门以上课程的学生学号
SELECT Sno FROM SC GROUP BY Sno HAVING COUNT(*) > 3;
-- 例3.48 平均成绩 >= 90 的学生学号和平均成绩
SELECT Sno, AVG(Grade) FROM SC GROUP BY Sno HAVING AVG(Grade) >= 90;
```

下面写法是错的：WHERE 子句中不能使用聚集函数作为条件表达式。

```sql
SELECT Sno, AVG(Grade) FROM SC WHERE AVG(Grade)>=90 GROUP BY Sno;  -- 错误
```

HAVING 与 WHERE 的区别：
- 作用对象不同：WHERE 作用于基表或视图，从中选择满足条件的元组；HAVING 作用于组，从中选择满足条件的组。

---

### 2. 连接查询

连接查询同时涉及两个以上的表。连接条件（连接谓词）一般格式：

```
[<表名1>.]<列名1> <比较运算符> [<表名2>.]<列名2>
[<表名1>.]<列名1> BETWEEN [<表名2>.]<列名2> AND [<表名2>.]<列名3>
```

连接字段：连接谓词中的列名；各连接字段类型必须可比，但名字不必相同。

SQL 连接与关系代数对应：

```sql
SELECT * FROM dept inner join emp on dept.DEPTNO = emp.DEPTNO;   -- Join / inner join
SELECT * FROM dept natural join emp;                             -- Natural join
SELECT * FROM dept left  outer join emp on dept.DEPTNO = emp.DEPTNO;
SELECT * FROM dept right outer join emp on dept.DEPTNO = emp.DEPTNO;
```

#### 2.1 等值与非等值连接

```sql
-- 例3.49 每个学生及其选修课程
SELECT Student.*, SC.*
FROM Student, SC
WHERE Student.Sno = SC.Sno;
```

#### 2.2 连接操作的执行过程

| 方法 | 过程 |
|------|------|
| 嵌套循环法（NESTED-LOOP） | 表 1 取第一个元组，从头扫描表 2 找满足连接条件的元组并拼接；表 2 扫描完后再取表 1 第二个元组，重复直到表 1 全部处理完 |
| 排序合并法（SORT-MERGE） | 常用于 = 连接；先按连接属性对两表排序；表 1 第一个元组从头扫描表 2，遇到表 2 中第一条大于连接字段值的元组即停止；表 1 第二个元组从上次中断点继续扫描；重复直到某表处理完 |
| 索引连接（INDEX-JOIN） | 对表 2 按连接字段建索引；对表 1 每个元组，按连接字段值查表 2 索引找满足条件的元组并拼接 |

#### 2.3 自然连接

```sql
-- 例3.50 用自然连接完成例3.49
SELECT Student.Sno, Sname, Ssex, Sage, Sdept, Cno, Grade
FROM Student, SC
WHERE Student.Sno = SC.Sno;
```

```sql
SELECT * FROM emp natural join dept;
```

#### 2.4 选择与连接同时完成

一条 SQL 可同时完成选择和连接，WHERE 子句由连接谓词和选择谓词组成复合条件。

```sql
-- 例3.51 选修 2 号课程且成绩 90 分以上的学生学号和姓名
SELECT Student.Sno, Sname
FROM Student, SC
WHERE Student.Sno = SC.Sno AND SC.Cno='2' AND SC.Grade>90;
```

执行过程：先从 SC 挑选 Cno='2' 且 Grade>90 的元组形成中间关系，再与 Student 中满足连接条件的元组连接。

#### 2.5 自身连接

一个表与其自己连接：需要给表起别名以示区别；所有属性名都是同名属性，必须使用别名前缀。

```sql
-- 例3.52 每一门课的间接先修课（先修课的先修课）
SELECT FIRST.Cno, SECOND.Cpno
FROM Course FIRST, Course SECOND
WHERE FIRST.Cpno = SECOND.Cno;
```

结果（示例数据）：(1,7)、(3,5)、(5,6)。

#### 2.6 外连接

- 普通连接只输出满足连接条件的元组。
- 外连接以指定表为连接主体，将主体表中不满足连接条件的元组一并输出。
  - 左外连接：列出左边关系中所有元组（LEFT OUTER JOIN 或 LEFT JOIN）。
  - 右外连接：列出右边关系中所有元组（RIGHT OUTER JOIN 或 RIGHT JOIN）。

```sql
-- 例3.53 改写例3.49
SELECT Student.Sno, Sname, Ssex, Sage, Sdept, Cno, Grade
FROM Student LEFT OUTER JOIN SC ON (Student.Sno = SC.Sno);
```

结果中王敏、张立没有选课记录，其 Cno、Grade 为 NULL。

#### 2.7 多表连接

```sql
-- 例3.54 每个学生的学号、姓名、选修的课程名及成绩
SELECT Student.Sno, Sname, Cname, Grade
FROM Student, SC, Course
WHERE Student.Sno = SC.Sno AND SC.Cno = Course.Cno;
```

表名可缩写以简化输入：

```sql
-- 选修了数学课程的学生姓名和绩点
select SNAME, GPA
from Students s, SC e, Courses c
where CNAME='Math' and s.SSN=e.SSN and e.CNO=c.CNO;
```

#### 2.8 关系代数表达式的 SQL 改写（例示）

- 例3.55（IN 版本）等价于自身连接：
  `πS1.Sno,S1.Sname,S1.Sdept(σS2.Sname='刘晨' ∧ S1.Sdept=S2.Sdept(S1×S2))`
- 例3.56（IN 版本）等价于三表连接：
  `πSno,Sname(σCname='数据库'(Student ⋈ SC ⋈ Course))`

---

### 3. 嵌套查询

- 一个 SELECT-FROM-WHERE 语句称为一个查询块。
- 将一个查询块嵌套在另一个查询块的 WHERE 子句或 HAVING 短语条件中的查询称为嵌套查询。
- 上层查询块称为外层查询或父查询，下层查询块称为内层查询或子查询。
- SQL 允许多层嵌套；**子查询不能使用 ORDER BY 子句**。
- 层层嵌套反映了 SQL 语言的结构化；有些嵌套查询可用连接运算替代。

按求解方法：

| 类别 | 说明 |
|------|------|
| 不相关子查询 | 子查询条件不依赖于父查询；由里向外逐层处理，子查询先求解，结果用于建立父查询的查找条件 |
| 相关子查询 | 子查询条件依赖父查询；先取外层第一个元组，根据其相关属性值处理内层查询，WHERE 为真则取该元组，再取下一个，直到外层表检查完 |

四类子查询：

| 谓词 | 子查询返回值 |
|------|--------------|
| IN | 一个集合或单值 |
| 比较运算符 | 一个值 |
| ANY / SOME、ALL | 一个集合，与比较运算符一起使用 |
| EXISTS | 只产生逻辑真值 true / false |

#### 3.1 带有 IN 谓词的子查询

例 3.55 查询与"刘晨"在同一个系学习的学生（学号、姓名、系别）。

分步思路：
1. 确定"刘晨"所在系：`SELECT Sdept FROM Student WHERE Sname='刘晨';`
2. 查找该系所有学生。
3. 把 ① 嵌入 ② 的条件：

```sql
SELECT Sno, Sname, Sdept
FROM Student
WHERE Sdept IN
      (SELECT Sdept FROM Student WHERE Sname='刘晨');
```

执行过程：先执行子查询得到结果集（如 {'CS'}），再据结果集执行父查询（`WHERE Sdept IN ('CS')`）。这是不相关子查询，可用自身连接完成：

```sql
SELECT S1.Sno, S1.Sname, S1.Sdept
FROM Student S1, Student S2
WHERE S1.Sdept = S2.Sdept AND S2.Sname='刘晨';
```

例 3.56 查询选修了课程名为"数据库"的学生学号和姓名：

```sql
SELECT Sno, Sname
FROM Student
WHERE Sno IN
      (SELECT Sno
       FROM SC
       WHERE Cno IN
             (SELECT Cno FROM Course WHERE Cname='数据库'));
```

注：是不相关子查询，也可用连接查询完成；通常不相关子查询的效率优于连接查询。

#### 3.2 带有比较运算符的子查询

当能确切知道内层查询返回单值时，可用比较运算符（>、<、=、>=、<=、!=、<>）。

```sql
-- 例3.55 改写：一个学生只可能在一个系学习，可用 = 代替 IN
SELECT Sno, Sname, Sdept
FROM Student
WHERE Sdept = (SELECT Sdept FROM Student WHERE Sname='刘晨');
```

注意：**子查询一定要跟在比较符之后**。下面写法错误：

```sql
WHERE (SELECT Sdept FROM Student WHERE Sname='刘晨') = Sdept;  -- 错误
```

例 3.57 找出每个学生超过他选修课程平均成绩的课程号（相关子查询）：

```sql
SELECT Sno, Cno
FROM SC x
WHERE Grade >= (SELECT AVG(Grade)
                FROM SC y
                WHERE y.Sno = x.Sno);
```

执行过程：从外层取 SC 一个元组 x，把 x.Sno 传给内层求该学生的平均成绩，代入外层条件判断；再取下一个元组。因为每个学生平均成绩不同，内层查询不能一次性求完。结果示例：(201215121,1)、(201215121,3)、(201215122,2)。

#### 3.3 带有 ANY（SOME）或 ALL 谓词的子查询

语义：ANY（SOME）＝某些值；ALL＝所有值；需配合比较运算符。

| 谓词 | 含义 |
|------|------|
| > ANY | 大于子查询结果中的某个值 |
| > ALL | 大于子查询结果中的所有值 |
| < ANY | 小于子查询结果中的某个值 |
| < ALL | 小于子查询结果中的所有值 |
| >= ANY | 大于等于某个值 |
| >= ALL | 大于等于所有值 |
| <= ANY | 小于等于某个值 |
| <= ALL | 小于等于所有值 |
| = ANY | 等于某个值（等价于 IN） |
| = ALL | 等于所有值（意义不大） |
| != 或 <> ANY | 不等于某个值（意义不大） |
| != 或 <> ALL | 不等于任何一个值（等价于 NOT IN） |

- ANY 与 SOME 等价；(= some) ≡ in，(!= some) ≡ not in。
- (!= all) ≡ not in，(= all) ≡ in。

例 3.58 查询非计算机科学系中比计算机科学系任意一个学生年龄小的学生姓名和年龄：

```sql
SELECT Sname, Sage
FROM Student
WHERE Sage < ANY (SELECT Sage FROM Student WHERE Sdept='CS')
  AND Sdept <> 'CS';
```

执行过程：子查询得到 CS 系所有年龄集合（20,19）；父查询找非 CS 系且年龄小于其中某个值的学生。

不用 ANY 的写法（用聚集函数）：

```sql
SELECT Sname, Sage
FROM Student
WHERE Sage < (SELECT MAX(Sage) FROM Student WHERE Sdept='CS')
  AND Sdept <> 'CS';
```

例 3.59 查询非计算机科学系中比计算机科学系所有学生年龄都小的学生姓名及年龄：

```sql
-- 方法一：ALL
SELECT Sname, Sage FROM Student
WHERE Sage < ALL (SELECT Sage FROM Student WHERE Sdept='CS')
  AND Sdept <> 'CS';
-- 方法二：聚集函数
SELECT Sname, Sage FROM Student
WHERE Sage < (SELECT MIN(Sage) FROM Student WHERE Sdept='CS')
  AND Sdept <> 'CS';
```

ANY/ALL 与聚集函数、IN 的等价转换（表 3.7）：

| | = | <> 或 != | < | <= | > | >= |
|---|---|---|---|---|---|---|
| ANY | IN | — | < MAX | <= MAX | > MIN | >= MIN |
| ALL | — | NOT IN | < MIN | <= MIN | > MAX | >= MAX |

#### 3.4 带有 EXISTS 谓词的子查询

- EXISTS 是存在量词 ∃ 在 SQL 中的应用。
- 带 EXISTS 的子查询不返回任何数据，只产生逻辑真值 true 或 false：内层查询结果非空则外层 WHERE 返回真，为空则返回假。
- 由 EXISTS 引出的子查询，目标列表达式通常都用 `*`，因为只返回真假，列名无实际意义。
- NOT EXISTS：内层结果非空则外层返回假，为空则返回真。
- 带 EXISTS / NOT EXISTS 的子查询一般为相关子查询。

例 3.60 查询所有选修了 1 号课程的学生姓名：

```sql
SELECT Sname
FROM Student
WHERE EXISTS
      (SELECT * FROM SC WHERE Sno=Student.Sno AND Cno='1');
```

例 3.61 查询没有选修 1 号课程的学生姓名：

```sql
SELECT Sname
FROM Student
WHERE NOT EXISTS
      (SELECT * FROM SC WHERE Sno=Student.Sno AND Cno='1');
```

不同形式的替换：
- 一些带 EXISTS 或 NOT EXISTS 的子查询不能被其他形式等价替换。
- 所有带 IN、比较运算符、ANY、ALL 的子查询都能用带 EXISTS 的子查询等价替换。

例 3.55 的 EXISTS 版本：

```sql
SELECT Sno, Sname, Sdept
FROM Student S1
WHERE EXISTS
      (SELECT * FROM Student S2
       WHERE S2.Sdept = S1.Sdept AND S2.Sname='刘晨');
```

例 3.62 查询选修了全部课程的学生姓名（双重 NOT EXISTS）：

```sql
SELECT Sname
FROM Student
WHERE NOT EXISTS
      (SELECT * FROM Course
       WHERE NOT EXISTS
             (SELECT * FROM SC
              WHERE Sno=Student.Sno AND Cno=Course.Cno));
```

含义：对每个学生，在 Course 中检查是否存在一门课程该学生没有选；不存在这样的课程，说明他选了全部课程。

例 3.63 查询至少选修了学生 201215122 选修的全部课程的学生号码。

逻辑蕴涵表达：对学号 x 的学生，对所有课程 y，只要 201215122 选了 y，x 也选了 y。
等价转换：选取 x，满足不存在这样的课程 y，201215122 选了 y 而 x 没有选。

```sql
SELECT DISTINCT Sno
FROM SC SCX
WHERE NOT EXISTS
      (SELECT * FROM SC SCY
       WHERE SCY.Sno='201215122' AND
             NOT EXISTS
             (SELECT * FROM SC SCZ
              WHERE SCZ.Sno=SCX.Sno AND SCZ.Cno=SCY.Cno));
```

---

### 4. 集合查询

集合查询将两个 SELECT 查询块用集合操作语句联结起来，种类：并（UNION）、交（INTERSECT）、差（EXCEPT）。

```sql
<查询块> 操作 <查询块>
```

注意：参加集合操作的各查询结果的**列数必须相同，对应项的数据类型也必须相同**。

```sql
select * from A union     select * from B;   -- 并
select * from A intersect select * from B;   -- 交
select * from A except    select * from B;   -- 差
```

注：旧版本的 MySQL 不支持 intersect 和 except。

例 3.64 查询计算机科学系的学生及年龄不大于 19 岁的学生：

```sql
-- 方法一：集合查询
SELECT * FROM Student WHERE Sdept='CS'
UNION
SELECT * FROM Student WHERE Sage<=19;
-- 方法二：单表查询
SELECT * FROM Student WHERE Sdept='CS' OR Sage<=19;
```

注：UNION 自动去掉重复元组，要保留重复用 UNION ALL。

例 3.67 查询既选修了课程 1 又选修了课程 2 的学生：

```sql
-- 方法一：交
SELECT Sno FROM SC WHERE Cno='1'
INTERSECT
SELECT Sno FROM SC WHERE Cno='2';
-- 方法二：嵌套
SELECT Sno FROM SC WHERE Cno='1'
AND Sno IN (SELECT Sno FROM SC WHERE Cno='2');
-- 方法三：自身连接
SELECT SCX.Sno FROM SC SCX, SC SCY
WHERE SCX.Sno=SCY.Sno AND SCX.Cno='1' AND SCY.Cno='2';
```

#### NULL 带来的陷阱（例 3.68）

查询计算机系中年龄不大于 19 岁的学生学号：

```sql
-- 方法一
SELECT Sno FROM Student WHERE Sdept='CS' AND Sage<=19;
-- 方法二（差）
SELECT Sno FROM Student WHERE Sdept='CS' AND Sage IS NOT NULL
EXCEPT
SELECT Sno FROM Student WHERE Sage > 19;
```

若存在一条 (001, CS, NULL) 记录：
- 方法一的结果 {CS 学生 | Sage<=19} 不包含年龄为 NULL 的学生；
- 方法二的结果 {CS 学生} − {Sage>19 的学生} 会保留 001。

原因：在 SQL 中 `NOT (Sage > 19)` 并不等价于 `Sage <= 19`，因为存在 NULL 导致的 UNKNOWN。方法二若不加 `Sage IS NOT NULL`，结果会与单表查询不同。

其他等价写法：INTERSECT 版本、嵌套 IN 版本、NOT EXISTS 版本（不支持 INTERSECT / EXCEPT 时的替代）。

MySQL 版本对照：

| 集合运算 | MySQL 8.0.31+ | 旧版常用替代 |
|----------|----------------|----------------|
| 并 | UNION | UNION |
| 交 | INTERSECT | IN / EXISTS / INNER JOIN |
| 差 | EXCEPT | NOT EXISTS / LEFT JOIN ... IS NULL |

---

### 5. 查询注意事项（七条）

#### 一、别名的使用

1. 列别名：对输出属性列重命名。
2. 表别名：用于自身连接和同一表的相关子查询，区别对同一表的不同引用。
3. 对不相关子查询可以不使用别名。

```sql
-- 例：数据库课程成绩最高的学生学号
SELECT Sno FROM SC
WHERE Grade = (SELECT MAX(Grade) FROM SC
               WHERE Cno = (SELECT Cno FROM Course WHERE Cname='数据库'))
  AND Cno = (SELECT Cno FROM Course WHERE Cname='数据库');
```

#### 二、DISTINCT 的使用

DISTINCT 将多条相同记录作为一条处理。

```sql
SELECT DISTINCT Sno FROM SC WHERE Grade < 60;
SELECT COUNT(DISTINCT Sno) FROM SC WHERE Grade < 60;
```

注：不用 DISTINCT 时，同一个人多门课不及格会按多次计算，不符合题意。

#### 三、集函数的使用

集函数只能用于 SELECT 子句和 HAVING 短语，**绝对不能直接出现在 WHERE 子句中**。

```sql
-- 错误：SELECT * FROM Student WHERE Sage = MAX(Sage);
-- 正确：
SELECT * FROM Student WHERE Sage = (SELECT MAX(Sage) FROM Student);
-- 计算机系年龄最大的学生
SELECT * FROM Student
WHERE Sage = (SELECT MAX(Sage) FROM Student WHERE Sdept='CS')
  AND Sdept='CS';
-- 平均成绩最高的学生学号
SELECT Sno FROM SC GROUP BY Sno
HAVING AVG(Grade) >= ALL (SELECT AVG(Grade) FROM SC GROUP BY Sno);
```

注：集函数没有复合功能，不能写成 `MAX(AVG(Grade))`。

#### 四、GROUP BY 的使用

使用了分组的查询，SELECT 子句中只能出现分组属性和集函数，不能有未在 GROUP BY 出现的属性。

原因：SELECT 是对分组后的结果集输出，参与分组的属性在同组中取值相同，不参与分组的属性可能取不同值，无法输出。

```sql
-- 错误示例
SELECT Sdept, Ssex, COUNT(*) FROM Student GROUP BY Sdept;
```

GROUP BY 可用于子查询：

```sql
-- 平均成绩“优秀”(>=90) 的学生学号和姓名，按学号升序
SELECT Sno, Sname FROM Student
WHERE Sno IN (SELECT Sno FROM SC GROUP BY Sno HAVING AVG(Grade) >= 90)
ORDER BY Sno;
```

#### 五、ORDER BY 的使用

ORDER BY 只用于最外层查询，子查询中不应出现 ORDER BY。

```sql
-- 数据库课程的学生学号和成绩，按成绩由高到低
SELECT Sno, Grade FROM SC
WHERE Cno = (SELECT Cno FROM Course WHERE Cname='数据库')
ORDER BY Grade DESC;
```

集合查询排序：ORDER BY 应写在最后一个查询块之后（如 `ORDER BY Sno` 或 `ORDER BY 1`）。

#### 六、输出多个表的属性

查询输出只能取自最外层查询使用的表；子查询中的属性不能作为最终输出。若输出涉及多个表，最外层只能用连接查询。

```sql
-- 错误：SELECT Sno, Sname, Cno, Grade FROM Student
--       WHERE Sno IN (SELECT Sno FROM SC WHERE Grade>=80);
-- 正确：
SELECT SC.Sno, Sname, Cno, Grade
FROM Student, SC
WHERE Student.Sno = SC.Sno AND Grade >= 80;
```

#### 七、导出关系作为数据源

子查询结果集可像基本关系一样作为查询数据源；此时**必须对子查询命名别名**，否则语法错误。

```sql
-- 全体学生的学号、姓名和平均成绩
SELECT Student.Sno, Sname, avg_grade
FROM Student,
     (SELECT Sno, AVG(Grade) AS avg_grade FROM SC GROUP BY Sno) AS SC_AVG
WHERE Student.Sno = SC_AVG.Sno;
```

考虑学分时用加权平均：

```sql
SELECT Sno, SUM(Grade*Ccredit)/SUM(Ccredit) AS avg_grade
FROM SC, Course
WHERE SC.Cno = Course.Cno
GROUP BY Sno;
```

不用双重 NOT EXISTS 求"至少选修 95002 选修的全部课程"的思路：只关心 95002 选过的课程，在子查询结果集中选课数量等于 95002 的选课数量即可。

```sql
SELECT Sno
FROM (SELECT * FROM SC
      WHERE Cno IN (SELECT Cno FROM SC WHERE Sno='95002')) AS M
GROUP BY Sno
HAVING COUNT(*) = (SELECT COUNT(*) FROM SC WHERE Sno='95002');
```

---

## 考前速记版

**SELECT 结构**：SELECT（DISTINCT）—FROM—WHERE—GROUP BY—HAVING—ORDER BY。

**执行顺序直觉**：FROM → WHERE → GROUP BY → HAVING → SELECT → ORDER BY。

**单表六类条件**：比较、BETWEEN、IN、LIKE（% 与 _，ESCAPE 转义）、IS NULL、AND/OR/NOT（AND 优先）。

**聚集函数 5 个**：COUNT、SUM、AVG、MAX、MIN；DISTINCT 先去重。

**WHERE vs HAVING**：WHERE 选元组（不能用集函数），HAVING 选组。

**连接**：等值/非等值、自身连接（必须用别名）、外连接（左/右保留悬浮元组）、多表连接；执行方式有嵌套循环、排序合并、索引连接。

**嵌套**：不相关（由里向外）/ 相关（逐元组传入）；IN、比较符（返回单值）、ANY/ALL、EXISTS（只返回真假）。

**等价关系**：= ANY ≡ IN；<> ALL ≡ NOT IN；< ANY ≡ < MAX；< ALL ≡ < MIN；> ANY ≡ > MIN；> ALL ≡ > MAX。

**集合查询**：UNION / INTERSECT / EXCEPT，列数与类型须一致；注意 NULL 使 NOT(>19) ≠ <=19。

**七条注意事项**：别名、DISTINCT 范围、集函数不进 WHERE、GROUP BY 后只能输出分组列与集函数、ORDER BY 只在最外层、多表输出必须用连接、派生表必须有别名。

---

> ⭐相关章节
> - [[Chapter3-关系代数|关系代数]] - 查询的代数语义
> - [[Chapter4-SQL数据定义|SQL 数据定义]] - 表结构与约束
> - [[Chapter6-SQL数据更新与视图|SQL 数据更新与视图]]

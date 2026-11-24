---

title: 第4章 SQL 数据定义
course: 数据库系统
tags:
  - 数据库系统
  - SQL
  - 数据定义
  - 索引
---

# 第4章 SQL 数据定义

## 章节定位

SQL 是关系数据库的标准语言。本章介绍 SQL 的总体特点与三级模式对应关系，以及数据定义部分：数据库、模式、基本表、索引的定义、修改与删除。

**本章负责**：SQL 基本介绍、数据定义（库、模式、表、索引、数据字典）。

---

## 本章知识树

SQL 数据定义

├── SQL 基本介绍
│   ├── 标准进展
│   ├── 五大特点
│   ├── 9 个核心动词
│   └── SQL 与三级模式
├── 数据库的定义和删除
├── 模式的定义与删除
├── 基本表的定义、删除与修改
│   ├── CREATE TABLE 与完整性约束
│   ├── 数据类型
│   ├── ALTER TABLE
│   └── DROP TABLE
├── 索引的建立与删除
└── 数据字典

---

## 核心知识点

### 1. SQL 基本介绍

#### 标准进展

| 标准 | 大致页数 | 发布日期 |
|------|----------|----------|
| SQL/86 | — | 1986.10 |
| SQL/89（FIPS 127-1） | 120 页 | 1989 |
| SQL/92 | 622 页 | 1992 |
| SQL99（SQL 3） | 1700 页 | 1999 |
| SQL2003 | 3600 页 | 2003 |
| SQL2008 | 3777 页 | 2006 |
| SQL2011 | — | 2010 |

市场中有超过 100 个 SQL 相关软件（Oracle、Sybase、Ingres、Informix、DB2 等）。**目前没有任何一个数据库系统能够支持 SQL 标准的所有概念和特性。**

#### SQL 的五大特点

1. **综合统一**：集 DDL、DML、DCL 于一体，可独立完成数据库生命周期中的全部活动——定义/修改/删除关系模式、视图，插入数据，建立数据库；查询和更新数据；数据库重构和维护；安全性、完整性控制与事务控制。SQL 还能嵌入高级语言（C、C++、Java）。
2. **高度非过程化**：只需提出"做什么"，不关心"怎么做"，无须了解存取路径；存取路径的选择和操作过程由系统自动完成。
3. **面向集合的操作方式**：操作对象、查找结果可以是元组的集合；一次插入、删除、更新操作的对象可以是元组的集合。
4. **以同一种语法结构提供多种使用方式**：既是独立语言（联机交互），又是嵌入式语言。
5. **语言简洁，易学易用**：完成核心功能只用 9 个动词。

| SQL 功能 | 动词 |
|----------|------|
| 数据查询 | SELECT |
| 数据定义（型） | CREATE、DROP、ALTER |
| 数据操纵（值） | INSERT、DELETE、UPDATE |
| 数据控制（权限） | GRANT、REVOKE |

#### SQL 支持三级模式结构

- 外模式：视图、部分基本表
- 模式：基本表
- 内模式：存储文件、索引

| 对象 | 说明 |
|------|------|
| 基本表 | 本身独立存在的表；SQL 中一个关系对应一个基本表；一个（或多个）基本表对应一个存储文件；一个表可以带若干索引 |
| 存储文件 | 逻辑结构组成了关系数据库的内模式；物理结构对用户隐蔽 |
| 视图 | 从一个或几个基本表导出的表；只存放视图定义而不存放对应数据，是虚表；可在视图上再定义视图 |

---

### 2. 数据库的定义和删除

```sql
CREATE DATABASE <database_name>

DROP DATABASE <database_name>
```

---

### 3. 模式的定义与删除

现代关系数据库管理系统提供层次化的数据库对象命名机制：一个实例中可建立多个数据库，一个数据库中可建立多个模式，一个模式下通常包括多个表、视图和索引等对象。

#### 创建模式

```sql
CREATE SCHEMA [<模式名>] AUTHORIZATION <用户名>
    [<表定义子句> | <视图定义子句> | <授权定义子句>];
```

- `<模式名>`：所要定义的模式名；`<用户名>`：拥有此模式的用户。
- 没有指定模式名时，模式名默认为用户名。
- 定义模式相当于定义了一个命名空间，可在其中进一步定义基本表、视图、索引等对象。

例 3.1：`CREATE SCHEMA "S-T" AUTHORIZATION WANG;`

例 3.2：`CREATE SCHEMA AUTHORIZATION WANG;`（模式名隐含为 WANG）

例 3.3：为用户 ZHANG 创建模式 TEST，并定义表 TAB1：

```sql
CREATE SCHEMA TEST AUTHORIZATION ZHANG
CREATE TABLE TAB1 (COL1 SMALLINT,
                   COL2 INT,
                   COL3 CHAR(20),
                   COL4 NUMERIC(10,3),
                   COL5 DECIMAL(5,2));
```

#### 删除模式

```sql
DROP SCHEMA <模式名> <CASCADE|RESTRICT>
```

- CASCADE（级联）：删除模式的同时把模式中所有数据库对象全部删除。
- RESTRICT（限制）：若模式中定义了下属对象（表、视图等），则拒绝执行；仅当模式中没有任何下属对象时才能执行。

例 3.4：`DROP SCHEMA TEST CASCADE;` 删除模式 TEST，同时表 TAB1 也被删除。

---

### 4. 基本表的定义、删除与修改

#### 定义基本表

```sql
CREATE TABLE <表名>
    (<列名> <数据类型> [<列级完整性约束条件>]
     [,<列名> <数据类型> [<列级完整性约束条件>]] …
     [,<表级完整性约束条件>]);
```

- 列级完整性约束条件：涉及相应属性列的完整性约束。
- 表级完整性约束条件：涉及一个或多个属性列的完整性约束。
- 若完整性约束涉及该表多个属性列，必须定义在表级；否则既可列级也可表级。

常用完整性约束：

| 约束 | 关键字 |
|------|--------|
| 主码约束 | PRIMARY KEY |
| 唯一性约束（不能取相同值但允许多个空值） | UNIQUE |
| 非空值约束 | NOT NULL |
| 参照完整性/外码约束（在参照关系中） | FOREIGN KEY (<列名>) REFERENCES <表名>(<列名>) |

#### 建表实例

例 3.5 建立学生表 Student（学号是主码，姓名取值唯一）：

```sql
CREATE TABLE Student
    (Sno   CHAR(9) PRIMARY KEY,   /* 列级完整性约束条件，Sno 是主码 */
     Sname CHAR(20) UNIQUE,       /* Sname 取唯一值 */
     Ssex  CHAR(2),
     Sage  SMALLINT,
     Sdept CHAR(20));
```

也可写成：

```sql
CREATE TABLE Student
    (Sno   CHAR(5) NOT NULL UNIQUE,
     Sname CHAR(20) UNIQUE,
     Ssex  CHAR(2),
     Sage  INT,
     Sdept CHAR(15),
     PRIMARY KEY (Sno));
```

注：
- 主码为单一属性时，PRIMARY KEY 约束与 NOT NULL + UNIQUE 约束表达能力等价，可任用其一。
- 主码为单一属性时，也可将 PRIMARY KEY 直接置于主码后作为列级约束。

例 3.6 建立课程表 Course（Cpno 是外码，被参照表是 Course，被参照列是 Cno）：

```sql
CREATE TABLE Course
    (Cno      CHAR(4) PRIMARY KEY,
     Cname    CHAR(40),
     Cpno     CHAR(4),
     Ccredit  SMALLINT,
     FOREIGN KEY (Cpno) REFERENCES Course(Cno));
```

例 3.7 建立学生选课表 SC（主码由两个属性构成，必须作为表级完整性定义）：

```sql
CREATE TABLE SC
    (Sno   CHAR(9),
     Cno   CHAR(4),
     Grade SMALLINT,
     PRIMARY KEY (Sno, Cno),
     FOREIGN KEY (Sno) REFERENCES Student(Sno),
     FOREIGN KEY (Cno) REFERENCES Course(Cno));
```

注：
- 主码为多个属性构成的属性组时，主码只能用 `PRIMARY KEY (<主码属性组>)` 作为表级约束；不必在主属性后加 NOT NULL，更不能加 UNIQUE，也不能把 PRIMARY KEY 作为列级约束。
- 定义的关系中有外码时，可用 `FOREIGN KEY (<属性组>) REFERENCES <被参照表名>(<属性组>)` 作为表级约束指定。

#### 其他约束

| 约束 | 作用 | 示例 |
|------|------|------|
| CHECK | 限制列的取值范围 | `SSN NUMBER PRIMARY KEY CHECK (SSN > 0)` |
| DEFAULT | 为列指定默认值 | `DEPTNO NUMBER DEFAULT 00` |

#### 数据类型

SQL 中域的概念用数据类型实现。定义表属性时需指明数据类型及长度，选用依据是取值范围和要做的运算。

| 数据类型 | 含义 |
|----------|------|
| CHAR(n)、CHARACTER(n) | 长度为 n 的定长字符串 |
| VARCHAR(n)、CHARACTER VARYING(n) | 最大长度为 n 的变长字符串 |
| CLOB | 字符串大对象 |
| BLOB | 二进制大对象 |
| INT、INTEGER | 长整数（4 字节） |
| SMALLINT | 短整数（2 字节） |
| BIGINT | 大整数（8 字节） |
| NUMERIC(p,d) | 定点数，p 位数字（不含符号、小数点），小数后 d 位 |
| DECIMAL(p,d)、DEC(p,d) | 同 NUMERIC |
| REAL | 取决于机器精度的单精度浮点数 |
| DOUBLE PRECISION | 取决于机器精度的双精度浮点数 |
| FLOAT(n) | 可选精度浮点数，精度至少 n 位数字 |
| BOOLEAN | 逻辑布尔量 |
| DATE | 日期，YYYY-MM-DD |
| TIME | 时间，HH:MM:SS |
| TIMESTAMP | 时间戳类型 |
| INTERVAL | 时间间隔类型 |

#### 模式与表

每个基本表都属于某一个模式，一个模式包含多个基本表。定义基本表所属模式有三种方法：
1. 在表名中明显给出模式名：`Create table "S-T".Student(......);`
2. 在创建模式语句中同时创建表。
3. 设置所属的模式。

若没有指定模式，系统根据搜索路径确定所属模式：关系数据库管理系统使用模式列表中第一个存在的模式作为对象模式名；若搜索路径中的模式名都不存在则报错。

- 显示当前搜索路径：`SHOW search_path;`
- 搜索路径默认值：`$user, PUBLIC`

例：`SET search_path TO "S-T", PUBLIC;` 之后 `Create table Student(......);` 会建立 S-T.Student。系统发现搜索路径中第一个模式名 S-T，就把该模式作为 Student 所属模式。

#### 修改基本表

```sql
ALTER TABLE <表名>
[ ADD [COLUMN] <新列名> <数据类型> [完整性约束] ]
[ ADD <表级完整性约束> ]
[ DROP [COLUMN] <列名> [CASCADE|RESTRICT] ]
[ DROP CONSTRAINT <完整性约束名> [RESTRICT|CASCADE] ]
[ ALTER COLUMN <列名> <数据类型> ];
```

- ADD 子句：增加新列、新的完整性约束、新的表级完整性约束。
- DROP COLUMN：删除指定列。
- DROP CONSTRAINT：删除指定完整性约束。
- ALTER COLUMN：修改原有列定义，包括列名和数据类型。
- CASCADE：自动删除引用了该列的其他对象；RESTRICT：若该列被其他对象引用，则拒绝删除。

例 3.8：`ALTER TABLE Student ADD S_entrance DATE;`
注：不管表中原来是否已有数据，新增加的列一律为空值。

例 3.10：`ALTER TABLE Course ADD UNIQUE(Cname);`

例：将 Sage 由字符型改为整数：

```sql
ALTER TABLE Student ALTER COLUMN Sage INT;
-- MySQL 采用：
ALTER TABLE Student MODIFY Sage INT;
```

例：从学生表删除性别列：`ALTER TABLE Student DROP Ssex;`

#### 删除基本表

```sql
DROP TABLE <表名> [RESTRICT|CASCADE];
```

缺省为 RESTRICT。

- RESTRICT（限制）：欲删除的基本表不能被其他表的约束（如外码）引用；若存在依赖该表的对象（视图、索引等），则不能删除。
- CASCADE（级联）：删除表时把相关依赖对象一起删除。

例 3.11：`DROP TABLE Student CASCADE;`——基本表定义被删除、数据被删除，表上建立的索引、视图、触发器等一般也将被删除。

---

### 5. 索引的建立与删除

#### 什么是索引

- 一本书的目录就是索引，通过它可以快速定位章节起始页码。
- 数据库中通过建立索引提高查询效率：记录按某字段有序存储可快速找到记录，但无法按每一字段值有序存储；通常对索引表的查找项（Search-key）进行顺序或 Hash 排列，快速定位指定值，再通过指针项找到基本表中取该值的记录。

#### 索引类型与特点

常见索引：顺序文件上的索引、B+ 树索引、散列（hash）索引、位图索引。

- B+ 树索引具有动态平衡的优点。
- HASH 索引具有查找速度快的特点。

管理方式：
- 建立：数据库管理员或表的属主（建表的人）。
- 维护：关系数据库管理系统自动完成。
- 使用：系统自动选择合适的索引作为存取路径，用户不必也不能显式选择。

#### 建立索引

```sql
CREATE [UNIQUE] [CLUSTER] INDEX <索引名>
ON <表名>(<列名>[<次序>][,<列名>[<次序>]]…);
```

- 索引可建立在一列或多列上，列名间用逗号分隔。
- `<次序>`：ASC（升序，缺省）或 DESC（降序）。
- UNIQUE：索引的每一个索引值只对应唯一的数据记录。
- CLUSTER：建立聚簇索引。

例 3.13：

```sql
CREATE UNIQUE INDEX Stusno ON Student(Sno);
CREATE INDEX Stusage ON Student(Sage DESC);
CREATE UNIQUE INDEX Coucno ON Course(Cno);
CREATE UNIQUE INDEX SCno ON SC(Sno ASC, Cno DESC);
```

例 12：在 Student 的 Sname 上建聚簇索引，记录按 Sname 升序存放：

```sql
CREATE CLUSTER INDEX Stusname ON Student(Sname);
```

#### 修改与删除索引

```sql
ALTER INDEX <旧索引名> RENAME TO <新索引名>;
```

例 3.14：`ALTER INDEX SCno RENAME TO SCSno;`（修改的是索引名）

```sql
DROP INDEX <索引名>;
```

例 3.15：`DROP INDEX Stusname;`（系统会从数据字典中删去该索引描述）

注：SQL 标准没有定义索引的修改功能，而采用删除后重新定义索引的方式实现。

---

### 6. 数据字典

- 数据字典是关系数据库管理系统内部的一组系统表，记录数据库中所有定义信息：关系模式定义、视图定义、索引定义、完整性约束定义、各类用户对数据库的操作权限、统计信息等。
- 关系数据库管理系统执行 SQL 数据定义语句时，实际上就是在更新数据字典表中的相应信息。

---

## 考前速记版

**SQL 9 个动词**：SELECT；CREATE / DROP / ALTER；INSERT / DELETE / UPDATE；GRANT / REVOKE。

**模式**：`CREATE SCHEMA 名 AUTHORIZATION 用户`；`DROP SCHEMA 名 CASCADE|RESTRICT`。

**建表三要素**：列名 + 数据类型 + 完整性约束（列级/表级）。

**约束**：PRIMARY KEY（唯一且非空）、UNIQUE（唯一可多空）、NOT NULL、FOREIGN KEY ... REFERENCES（外码）、CHECK、DEFAULT。

**多属性主码**只能写成表级 `PRIMARY KEY (A, B)`。

**ALTER TABLE**：ADD / DROP COLUMN / DROP CONSTRAINT / ALTER COLUMN；ADD 新列一律为空值。

**DROP TABLE**：缺省 RESTRICT，CASCADE 连带删除依赖对象（索引、视图、触发器等）。

**索引**：`CREATE [UNIQUE] [CLUSTER] INDEX ... ON 表(列 [ASC|DESC])`；B+ 树动态平衡，HASH 查找快；由 DBA/属主建、系统自动维护和选用，用户不显式指定。

**数据字典**：DBMS 内部的系统表，存所有定义信息与权限、统计信息。

---

> ⭐相关章节
> - [[Chapter2-关系数据库|关系数据库]] - 三类完整性约束的理论来源
> - [[Chapter5-SQL数据查询|SQL 数据查询]] - SELECT 查询
> - [[Chapter6-SQL数据更新与视图|SQL 数据更新与视图]]

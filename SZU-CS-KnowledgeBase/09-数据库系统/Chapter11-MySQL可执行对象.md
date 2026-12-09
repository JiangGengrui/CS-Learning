---

title: 第11章 MySQL 可执行对象——存储程序、触发器与事件
course: 数据库系统
tags:
  - 数据库系统
  - Chapter11
  - MySQL
  - 存储过程
  - 存储函数
  - 触发器
  - 事件
  - 游标
---

# 第11章 MySQL 可执行对象——存储程序、触发器与事件

## 章节定位

数据库编程实践：把 SQL 逻辑**存放在服务器端**复用。本章覆盖 MySQL 四类**存储程序**（存储过程、存储函数、触发器、事件）、变量的作用域、流程控制语句（IF / CASE / WHILE / REPEAT / LOOP）与**游标**。

> 课件参考课本第 8 章和 5.7 节；前置知识为 [[Chapter6-SQL数据更新与视图|SQL 数据更新与视图]]（视图、完整性）。

**本章负责**：存储程序的分类与优点、存储过程/函数的定义与调用、参数模式、变量与作用域、流程控制、游标、触发器、事件、查看与限制。

---

## 本章知识树

MySQL 可执行对象

├── 存储程序（Stored Programs）
│   ├── 存储过程 Procedures（call 调用，可 in/out/inout）
│   ├── 存储函数 Functions（select 表达式调用，必须 returns，只能 in）
│   ├── 触发器 Triggers（表上事件驱动：insert/update/delete）
│   └── 事件 Events（按时间计划自动执行）
├── 变量
│   ├── 局部变量 declare / set / select ... into
│   ├── 作用域：begin-end 或存储程序结束
│   └── 会话变量 @var（弱类型，跨调用保留）
├── 参数模式
│   └── in（默认）/ out / inout
├── 流程控制
│   ├── IF / ELSEIF / ELSE
│   ├── CASE ... WHEN ... END CASE
│   ├── WHILE / REPEAT
│   └── LOOP + LEAVE（break）/ ITERATE（continue）
├── 游标 Cursor
│   ├── declare cursor for select ...
│   ├── open / fetch into / close
│   └── NOT FOUND handler 结束标志
├── 触发器
│   ├── before | after + insert | update | delete
│   ├── for each row（MySQL 只有行级）
│   ├── OLD / NEW 引用列值
│   └── 限制与错误处理
└── 事件
    └── on schedule at / every ... do ...

---

## 核心知识点

### 1. 存储程序（Stored Programs）

**存放在 MySQL 服务器端、供重复使用的对象**叫做存储程序，分为四种：

| 类型 | 说明 | 类比 |
|------|------|------|
| **存储过程**（Stored procedures） | 不直接返回一个计算结果，但可以完成一般运算或生成结果集返回客户端 | 一条 SQL 像一行 Java 代码，存储过程相当于一个 **Java 方法**，可包含多条 SQL |
| **存储函数**（Stored functions） | 返回一个计算结果，该结果可用于表达式里 | 类似**自定义 MySQL 函数**，需要自己定义 |
| **触发器**（Triggers） | 与数据表关联，当表被 INSERT / DELETE / UPDATE 修改时**自动执行** | 表数据有修改时自动触发，做什么由用户定义 |
| **事件**（Events） | 根据时间表在**预定时刻自动执行** | 设定开始时间点后，每隔指定时间段重复做某些事 |

**存储程序的优点**：

- **重复使用**；
- **运行效率高**；
- 保存在**服务端**，降低客户机与服务器之间的**通信量**；
- 提高数据库**安全性**（可限制存储程序的访问权限）。

---

### 2. 存储过程基础

查询所有员工：

```sql
mysql> delimiter //          -- 将默认语句结束符 ; 替换为 //
mysql> create procedure GetAllEmployees()
       begin
         select * from employees;
       end //
mysql> delimiter ;           -- 恢复 ; 为语句结束符

mysql> call GetAllEmployees();
```

> `DELIMITER` 是 MySQL **命令行客户端**命令，用于设置语句结束符。创建存储过程前把 `;` 改为 `//`，创建后再恢复为 `;`——否则过程体内的分号会提前结束语句。

---

### 3. 变量（Variables）

**声明**：

```sql
declare variable_name datatype [default default_value];
```

```sql
declare total_sale int default 0;
declare x, y int;
```

**赋值**：

```sql
declare total_count int;
set total_count = 10;

declare total_counts int;
select count(*) into total_counts from employees;
```

**作用域**：

- 在存储过程中声明的变量，执行到 `end` 时超出作用域；
- 在 `begin-end` 代码块中声明的变量，执行到该块 `end` 时超出作用域；
- **会话变量**（session variable）以 `@` 开头，是**弱类型**变量，在当前会话结束前一直保留其值。

```sql
mysql> set @x = 1;
mysql> select @x;
```

**局部变量 vs 会话变量**：

```sql
mysql> delimiter //
mysql> create procedure prc_test()
       begin
         declare var2 int default 1;
         set var2 := var2 + 1;
         set @var2 := @var2 + 1;
         select var2, @var2;
       end //
mysql> delimiter ;

mysql> set @var2 = 1;
mysql> call prc_test();   -- 输出 var2=2, @var2=2
mysql> call prc_test();   -- 输出 var2=2, @var2=3
mysql> call prc_test();   -- 输出 var2=2, @var2=4
```

- `var2`（无 `@`）是存储过程内部的**局部变量**：每次调用重新初始化为 1，加 1 后为 2；
- `@var2`（有 `@`）是**会话变量**：值在多次调用之间保留（2 → 3 → 4）。

---

### 4. 存储过程 / 存储函数语法与参数模式

**基本语法**：

```sql
create procedure proc_name ([parameters])  routine_body

create function  func_name ([parameters])
  returns data_type routine_body
```

- 存储函数**必须指定返回类型**（`returns`）；
- 参数定义：`[ in | out | inout ] param_name data_type`；
- `in` 是默认参数模式；
- **存储函数只能使用 `in` 参数**；存储过程可以使用 `in`、`out`、`inout`。

| 参数模式 | 行为 |
|----------|------|
| **IN**（默认） | 调用程序必须为每个 in 参数传递一个实参（例：把系名 'CS' 传给过程，统计该系人数） |
| **OUT** | 值可在存储过程中修改，修改后的值**返回给调用程序** |
| **INOUT** | in 与 out 的组合：调用时传入初始值，过程内可读取并修改，结束后把修改后的值传回 |

**示例 1：IN 参数（直接返回结果集）**

```sql
delimiter //
create procedure GetStudentSizeByDept(in deptname varchar(50))
begin
  select count(*) from Students where dept_name = deptname;
end //
delimiter ;
call GetStudentSizeByDept('CS');
```

**示例 2：OUT 参数**

```sql
delimiter //
create procedure GetStudentSizeByDept1(in deptname varchar(50),
                                        out num_of_students int)
begin
  select count(*) into num_of_students
  from Students where dept_name = deptname;
end //
delimiter ;
call GetStudentSizeByDept1('CS', @num_of_students);
select @num_of_students;
```

> 存储过程本身**没有通过 RETURN 返回单个值的机制**，但可以通过 SELECT 返回结果集，或通过 OUT / INOUT 参数向调用者传递结果。

**示例 3：存储函数**

```sql
delimiter //
create function GetStudentSizeByDept2(in deptname varchar(50))
  returns int
begin
  declare num_of_students int;
  select count(*) into num_of_students
  from Students where dept_name = deptname;
  return (num_of_students);
end //
delimiter ;

select GetStudentSizeByDept2('CS');   -- 函数放在 select 表达式中，不用 call
```

另一种写法：`return (select count(*) from Students where dept_name = deptname);`

**示例 4：INOUT 参数**

```sql
delimiter //
create procedure set_counter(inout count int(4), in increment int(4))
begin
  set count = count + increment;
end //
delimiter ;

set @counter = 1;
call set_counter(@counter, 1);   -- 2
call set_counter(@counter, 1);   -- 3
call set_counter(@counter, 5);   -- 8
```

---

### 5. 流程控制语句

#### 5.1 IF

```sql
IF if_expression THEN commands
 [ELSEIF elseif_expression THEN commands]
 [ELSE commands]
END IF;
```

**示例**：按信用额度给客户分级（PLATINUM ≥ 50000 > GOLD ≥ 10000 > SILVER）：

```sql
delimiter //
create procedure GetCustomerLevel(in p_customerNumber int(11),
                                   out p_customerLevel varchar(10))
begin
  declare creditlim double;
  select creditlimit into creditlim from customers
  where customerNumber = p_customerNumber;

  if creditlim > 50000 then
     set p_customerLevel = 'PLATINUM';
  elseif (creditlim <= 50000 and creditlim >= 10000) then
     set p_customerLevel = 'GOLD';
  elseif creditlim < 10000 then
     set p_customerLevel = 'SILVER';
  end if;
end//
delimiter ;
```

#### 5.2 CASE

```sql
CASE case_expression
  WHEN when_expression_1 THEN commands
  WHEN when_expression_2 THEN commands
  ...
  ELSE commands
END CASE;
```

**示例**：按国家决定发货方式（USA 2 天 / Canada 3 天 / 其它 5 天）。

#### 5.3 循环：WHILE、REPEAT、LOOP

```sql
WHILE 条件表达式 DO
  执行语句
END WHILE;

REPEAT
  执行语句;
UNTIL 条件表达式      -- 此处不加分号
END REPEAT;

[loop_label:] LOOP
  执行语句;
END LOOP [loop_label];
```

- **LEAVE** ≈ break（跳出循环）；
- **ITERATE** ≈ continue（进入下一次迭代）；
- 二者用于构建其它循环控制方式。

**WHILE 示例**（拼接 1,2,3,4,5,）：

```sql
delimiter //
create procedure WhileLoopProc()
begin
  declare x int;  declare str varchar(255);
  set x = 1;  set str = '';
  WHILE x <= 5 DO
    set str = concat(str, x, ',');
    set x = x + 1;
  END WHILE;
  select str;
end //
delimiter ;
call WhileLoopProc();          -- 输出 1,2,3,4,5,
```

REPEAT 版本：把循环体放进 `REPEAT ... UNTIL x > 5 END REPEAT;`。

**LOOP + LEAVE / ITERATE 示例**（输出 2,4,6,8,10）：

```sql
loop_label: LOOP
  IF x > 10 THEN
    LEAVE loop_label;          -- break
  END IF;
  set x = x + 1;
  IF (x mod 2) THEN
    ITERATE loop_label;        -- continue（奇数跳过）
  ELSE
    set str = concat(str, x, ',');
  END IF;
END LOOP;
```

---

### 6. 游标（Cursor）

**问题**：SELECT 返回的是**多条记录的结果集**；若要对每一行单独判断、处理（如把所有邮箱拼接成一个字符串），需要**逐行访问结果**。

**游标**：系统为用户开设的一个数据缓冲区，用于**逐行遍历 SELECT 返回的结果集**。

**MySQL 游标特点**：

- **Read Only 只读**：不能通过游标更新底层数据表中的数据；
- **Non-Scrollable 不可滚动**：只能按结果集顺序**向前**读取，不能向后移动，也不能跳过记录。

**语法**：

```sql
declare cursor_name cursor for select_statement;

declare c1 cursor for
  select cid, cname, city from customers;
```

- **声明游标时不会执行**定义游标的查询语句；
- 游标的声明**必须放在变量声明之后**。

**操作语句**：

| 语句 | 作用 |
|------|------|
| `open cursor_name;` | 执行 open 后，游标对应的 SELECT 才真正执行，形成可读取的结果集 |
| `fetch cursor_name into record_or_variable_list;` | 从游标中取出一行，把各列值放进指定变量 |
| `close cursor_name;` | 关闭游标，释放资源 |

**行为细节**：

- 游标初始位于**第一行之前**；每执行一次 FETCH，游标先**向前移动一行**，再读取当前行；
- 游标关闭后可以重新打开，重新打开时从结果集**第一行**开始；
- 如果确定查询结果最多只有一行，就不需要游标 —— 用 `select ... into ...`；
- 游标充当指针：能遍历所有行，但一次只指向一行。

**NOT FOUND 处理程序**：用于处理下一次 FETCH 找不到记录的情况。

```sql
declare continue handler for not found set finished = 1;
```

> 游标读取结束**不是靠猜测行数**判断，而是通过 NOT FOUND 处理程序设置**结束标志**。

**完整示例**：把所有员工的邮箱拼接成一个字符串。

```sql
delimiter //
create procedure build_email_list (inout email_list varchar(4000))
begin
  declare v_finished int default 0;
  declare v_email varchar(100) default '';

  -- 声明游标，用于读取员工邮箱
  declare email_cursor cursor for select email from employees;
  -- 声明 NOT FOUND 处理程序
  declare continue handler for not found set v_finished = 1;

  open email_cursor;

  get_email: loop
    fetch email_cursor into v_email;

    if v_finished = 1 then
      leave get_email;               -- 退出循环
    end if;

    set email_list = concat(v_email, ';', email_list);
  end loop get_email;

  close email_cursor;
end //
delimiter ;

set @email_list = '';
call build_email_list(@email_list);
select @email_list;    -- a@gmail.com;b@gmail.com;c@gmail.com;
```

---

### 7. 查看存储程序

```sql
-- 查看存储过程/函数的信息
show procedure | function status [where expression];
show procedure status;
show function status where name like '%product%';

-- 查看源代码
show create procedure | function stored_procedure_name;
show create procedure build_email_list;
show create function GetStudentSizeByDept2;
```

`show procedure status` 的输出列包括：数据库名 Db、对象名 Name、类型 Type、定义者 Definer、修改时间 Modified、创建时间 Created、安全类型、注释、字符集等。

---

### 8. 触发器（Trigger）

**定义**：用户定义在关系表上的一类**由事件驱动的特殊过程**。

- 保存在数据库服务器中；
- 任何用户对表的增、删、改操作均由服务器**自动激活**相应触发器；
- 触发器可以实施更复杂的检查和操作，具有更精细、更强大的数据控制能力。

**ECA 模型**：事件（Event）→ 条件（Condition）→ 动作（Action）。

> MySQL 目前**只支持事件（Event）和动作（Action）**两个部分（不支持 WHEN 条件子句；需要在动作里写 IF）。

**创建语法**：

```sql
create trigger trigger_name
  { before | after }
  { insert | update | delete }
  on table_name
  for each row
  <trigger body>

drop trigger [if exists] trigger_name;
```

**触发时机**：

- **before**：在触发语句执行**之前**先执行触发器程序体；
- **after**：在触发语句执行**之后**再执行触发器程序体。

**行级 vs 语句级**：

| 类型 | 规则 | MySQL |
|------|------|-------|
| **行级触发器** | 指定 `for each row`，每影响一行执行一次 | 支持 |
| **语句级触发器** | 不指定 `for each row`，整条语句只执行一次 | **不支持** |

**OLD / NEW 关键字**：

| 触发事件 | 可用引用 |
|----------|----------|
| INSERT | 只能 `NEW.col_name`（不存在旧记录） |
| DELETE | 只能 `OLD.col_name`（不存在新记录） |
| UPDATE | `OLD.col_name`（更新前）、`NEW.col_name`（更新后） |

- **OLD 引用的列值只读**；
- 在 **BEFORE** 触发器中，可以用 `set NEW.col_name = value` 修改即将写入/更新的值；
- 在 **AFTER** 触发器中 `SET NEW...` **不起作用**（行数据修改已完成）。

#### 触发器示例

**例 1：BEFORE INSERT 校正数据**（Percent 限制在 5–80，日期自动填当前）：

```sql
create trigger before_insert_sale
  before insert on Sale for each row
begin
  set new.sale_date = curdate();
  if new.percent < 5 then
    set new.percent = 5;
  elseif new.percent > 80 then
    set new.percent = 80;
  end if;
end //
```

**例 2：AFTER UPDATE 记录日志**（商品价格变化时写 product_log）：

```sql
create trigger update_product_price
  after update on products
  for each row
begin
  if old.price <> new.price then
    insert into product_log values
      (old.pid, user(), current_timestamp, old.price, new.price);
  end if;
end //
```

**例 3：AFTER DELETE 级联删除**（删学生时删其选课记录）：

```sql
create trigger stud_enroll
  after delete on students
  for each row
begin
  delete from enrollments where sid = old.sid;
end //
```

> 触发器程序体只有一条语句时可省略 `begin ... end`。

**例 4：AFTER INSERT 维护一致性**（下订单后减库存）：

```sql
create trigger prod_qoh_on_order
  after insert on orders for each row
begin
  update products
  set quantity = quantity - new.qty
  where pid = new.pid;
end //
```

#### 触发器的限制

触发器中**不能**：

- 修改**正在执行触发该触发器的 INSERT / UPDATE / DELETE 语句所操作的同一张表**；
- 使用直接向客户端返回结果集的 SELECT（需要取结果请用 `SELECT ... INTO` 存到变量）；
- 使用 `SHOW` 命令；
- 使用 `ALTER VIEW` 语句；
- 使用 `RETURN` 语句；
- 使用显式或隐式开启、结束事务的语句（`start transaction`、`commit`、`rollback`）。

#### 触发器错误处理

- **BEFORE 触发器失败** → 不对相应的行执行操作；
- 只要尝试插入或修改某一行，就会激活 BEFORE 触发器，**无论操作最终是否成功**；
- 只有**所有 BEFORE 触发器和对应行操作都成功**后，才执行 AFTER 触发器；
- 无论 BEFORE 还是 AFTER 触发器发生错误，都会导致**触发它的整条语句执行失败**；
- 事务型表：语句失败会**回滚**该语句的所有更改；
- 非事务型表：无法回滚，错误发生前已完成的更改**仍然保留**。

---

### 9. 事件（Events）

**定义**：按预定时间计划**自动执行**的存储程序。

```sql
create event event_name
  on schedule schedule_spec
  do event_body;

-- schedule_spec:
--   at timestamp [+ interval interval_spec]
--   every interval [starts timestamp [+ interval ...]]
--                  [ends timestamp [+ interval ...]]

-- interval_spec: quantity {year | quarter | month | day | hour |
--   minute | week | second | year_month | day_hour | day_minute |
--   day_second | hour_minute | hour_second | minute_second}
```

**示例 1：一次性事件**——3 小时后插入一条会议记录：

```sql
create event my_schedule
on schedule at current_timestamp + interval 3 hours
do insert into MySchedule values ('教职工会议', '2013-11-14 16:30:00', 'G11');
```

**示例 2：周期性事件**——每天删除已过期的活动记录：

```sql
create event my_schedule
on schedule every 1 day
do delete from MySchedule
   where event_time < current_timestamp;
```

> 该事件创建后**立即运行一次**，之后每天执行一次。

---

### 10. 四类存储程序对比

| 维度 | 存储过程 | 存储函数 | 触发器 | 事件 |
|------|----------|----------|--------|------|
| 调用方式 | `call` | 出现在 `select` 表达式 | 表上 DML 自动触发 | 时间计划自动触发 |
| 返回值 | 无 RETURN，可用 OUT/INOUT 或结果集 | **必须 returns** 一个值 | 无 | 无 |
| 参数模式 | in / out / inout | 只有 in | 无参数 | 无参数 |
| 绑定对象 | 数据库 | 数据库 | **表**（before/after × insert/update/delete） | 数据库（时间表） |
| 典型用途 | 封装业务逻辑 | 计算值 | 审计、校验、级联、一致性 | 定时清理/汇总 |

---

## 考前速记版

**四类存储程序**：过程（call，可 out）、函数（returns，select 调用，只能 in）、触发器（表 + DML 自动）、事件（时间计划）。

**DELIMITER**：创建前把 `;` 改为 `//`，创建后恢复。

**变量**：declare 定义局部变量（begin-end 内有效）；`@var` 会话变量，弱类型、跨调用保留；赋值 set / select into。

**流程控制**：IF/ELSEIF；CASE；WHILE…DO…END WHILE；REPEAT…UNTIL…END REPEAT；LOOP + LEAVE（break）/ ITERATE（continue）。

**游标**：declare → open → fetch into → close；只读、不可滚动；NOT FOUND handler 置结束标志；单行结果用 select into 替代。

**触发器语法**：`before|after` + `insert|update|delete` + `on 表` + `for each row`；OLD/NEW 引用列值；OLD 只读；BEFORE 可 set NEW，AFTER 不行；MySQL 只有行级触发器。

**触发器限制**：不改触发表本身、不返回结果集、不用 SHOW/ALTER VIEW/RETURN/事务语句。

**事件**：`on schedule at/ every ... do ...`；创建后立即运行一次，之后按计划执行。

---

> ⭐相关章节
> - [[Chapter5-SQL数据查询|SQL 数据查询]] - 存储程序中的 SELECT / 子查询
> - [[Chapter6-SQL数据更新与视图|SQL 数据更新与视图]] - INSERT/UPDATE/DELETE 与视图（触发器的事件来源）
> - [[Chapter9-数据库设计-ER模型|数据库设计——E-R 模型]] - "数据库编程"在课程脉络中的位置
> - [[Chapter10-E-R模型转关系模型|E-R 模型转关系模型]] - 逻辑结构设计

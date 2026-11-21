## 第7章 链接（Linking）

---

### 第一部分：知识体系框架

```
第7章 链接（Linking）
│
├── 1. 编译过程概述
│   ├── 预处理（Preprocessing）→ .i
│   ├── 编译（Compilation）→ .s
│   ├── 汇编（Assembly）→ .o（可重定位目标文件）
│   └── 链接（Linking）→ 可执行文件
│
├── 2. 目标文件格式（ELF）
│   ├── 可重定位目标文件（Relocatable Object File, .o）
│   ├── 可执行目标文件（Executable Object File）
│   └── 共享目标文件（Shared Object File, .so）
│
├── 3. ELF文件结构
│   ├── ELF头（ELF Header）
│   ├── 节（Sections）
│   │   ├── .text / .rodata / .data / .bss
│   │   ├── .symtab / .strtab
│   │   ├── .rel.text / .rel.data
│   │   └── .debug / .line / .section
│   ├── 链接视图（Linking View）
│   └── 执行视图（Execution View）
│
├── 4. 符号与符号解析
│   ├── 符号表（.symtab）
│   │   ├── 全局符号（Global Symbols）
│   │   ├── 外部符号（External Symbols）
│   │   └── 本地符号（Local Symbols）
│   ├── 符号解析（Symbol Resolution）
│   │   ├── 强符号（Strong Symbols）
│   │   ├── 弱符号（Weak Symbols）
│   │   └── 三条解析规则
│   └── 链接器符号解析规则
│
├── 5. 静态链接（Static Linking）
│   ├── Step 1: 符号解析（Symbol Resolution）
│   └── Step 2: 重定位（Relocation）
│       ├── 合并输入节
│       ├── 确定运行时地址
│       └── 修改符号引用（重定位）
│
├── 6. 重定位（Relocation）
│   ├── 重定位条目（Relocation Entry）
│   ├── 32位：R_386_PC32 / R_386_32
│   ├── 64位：R_x86_64_PC32 / R_x86_64_32
│   ├── PC相对引用算法
│   └── 绝对引用算法
│
├── 7. 动态链接（Dynamic Linking）
│   ├── 静态库（Archive, .a）及其缺点
│   ├── 共享库（Shared Library, .so）
│   ├── 加载时链接（Load-time Linking）
│   ├── 运行时链接（Run-time Linking）
│   │   ├── dlopen() / dlsym() / dlclose()
│   │   └── 应用插件机制
│   └── PIC（Position-Independent Code）
│
├── 8. GOT与PLT
│   ├── GOT（Global Offset Table）
│   ├── PLT（Procedure Linkage Table）
│   ├── 延迟绑定（Lazy Binding）
│   ├── 首次调用流程
│   └── 后续调用流程
│
├── 9. 可执行文件加载
│   ├── ELF可执行文件结构（Segment）
│   ├── 虚拟地址空间布局
│   ├── 加载过程：fork() → execve() → 加载器
│   └── _start → __libc_start_main → main()
│
└── 10. 实践与工具
    ├── ar：创建静态库
    ├── gcc -static / -shared / -fPIC
    ├── ldd：查看共享库依赖
    ├── nm：查看符号表
    ├── objdump -r：查看重定位条目
    ├── objdump -d：反汇编
    └── readelf -h / -S / -l
```

---

### 第二部分：核心知识点详解

---

#### 知识点1：编译过程（从 .c 到可执行文件的全过程）

**定义：**
编译是将高级语言源代码转换为可执行机器代码的过程，由编译驱动程序（compiler driver）协调完成。

**完整过程：**

```
hello.c
  │
  ▼ [cpp] 预处理（Preprocessing）
hello.i          ← 展开宏、处理 #include、条件编译
  │
  ▼ [cc1] 编译（Compilation）
hello.s          ← 生成汇编代码
  │
  ▼ [as]  汇编（Assembly）
hello.o          ← 生成可重定位目标文件（机器码）
  │
  ▼ [ld]  链接（Linking）
hello            ← 生成可执行目标文件
```

**各阶段详解：**

| 阶段 | 工具 | 输入 | 输出 | 主要工作 |
|------|------|------|------|----------|
| 预处理 | cpp (C Preprocessor) | .c | .i | 宏展开、#include插入、条件编译(#ifdef)、删除注释 |
| 编译 | cc1 (C Compiler) | .i | .s | 词法分析、语法分析、语义分析、优化、生成汇编 |
| 汇编 | as (Assembler) | .s | .o | 将汇编指令翻译为机器码，生成ELF目标文件 |
| 链接 | ld (Linker) | .o + 库 | 可执行文件 | 符号解析、重定位、合并节 |

**为什么这样设计：**
- 分阶段设计使得各阶段可以独立优化和替换
- 预处理和编译可以分开调试
- 汇编器不需要理解高级语言
- 链接器独立于编译器，可以链接不同编译器生成的目标文件

**典型例子：**
```bash
# 分步编译
gcc -E hello.c -o hello.i     # 预处理
gcc -S hello.i -o hello.s     # 编译为汇编
gcc -c hello.s -o hello.o     # 汇编为目标文件
gcc -o hello hello.o          # 链接

# 一步完成
gcc -o hello hello.c
```

**考试常见考法：**
- 给出源代码，问预处理后某个宏展开的结果
- 问编译的四个阶段及其对应的工具
- 问每个阶段输入输出的文件后缀名

**易错点：**
- 预处理处理的是以 # 开头的预处理指令，不是所有注释和宏
- .s 文件是汇编代码（文本），.o 文件是机器码（二进制）
- 链接器处理的是 .o 文件，不是 .s 文件

**与其他知识点的联系：**
- 编译过程产生的 .o 文件是链接的输入
- 预处理阶段展开的 #include 决定了链接时需要解析的外部符号

---

#### 知识点2：ELF文件结构（链接视图和执行视图）

**定义：**
ELF（Executable and Linkable Format）是Linux/Unix系统使用的目标文件格式，定义了目标文件中代码、数据、符号等信息的组织方式。

**三种目标文件格式：**

| 类型 | 扩展名 | 说明 |
|------|--------|------|
| 可重定位目标文件 | .o | 编译器/汇编器输出，尚未链接 |
| 可执行目标文件 | 无（默认） | 链接器输出，可直接执行 |
| 共享目标文件 | .so | 动态链接库，运行时加载 |

**ELF文件结构（链接视图 - 可重定位目标文件）：**

```
┌─────────────────────────┐
│      ELF Header         │ ← 16字节魔数、文件类型、机器类型、节头表偏移等
├─────────────────────────┤
│      .text              │ ← 已编译的机器代码
├─────────────────────────┤
│      .rodata            │ ← 只读数据（如printf格式串、switch跳转表）
├─────────────────────────┤
│      .data              │ ← 已初始化的全局/静态变量
├─────────────────────────┤
│      .bss               │ ← 未初始化的全局/静态变量（不占文件空间）
├─────────────────────────┤
│      .symtab            │ ← 符号表（全局符号、外部符号、本地符号）
├─────────────────────────┤
│      .rel.text          │ ← .text节中需要重定位的位置
├─────────────────────────┤
│      .rel.data          │ ← .data节中需要重定位的位置
├─────────────────────────┤
│      .debug             │ ← 调试信息（gcc -g生成）
├─────────────────────────┤
│      .line              │ ← 行号映射（源代码行号→机器码地址）
├─────────────────────────┤
│      .strtab            │ ← 字符串表（符号名、节名等）
├─────────────────────────┤
│      Section Header     │ ← 节头表（描述各节的位置和大小）
│      Table              │
└─────────────────────────┘
```

**ELF头（ELF Header）关键字段：**

| 字段 | 说明 |
|------|------|
| e_ident[16] | 魔数（7f 45 4c 46 = "\x7fELF"），标识ELF文件 |
| e_type | 文件类型：ET_REL(可重定位)、ET_EXEC(可执行)、ET_DYN(共享) |
| e_machine | 机器类型：EM_386、EM_X86_64等 |
| e_entry | 程序入口点虚拟地址（仅可执行文件有意义） |
| e_phoff | 程序头表偏移量（可执行文件使用） |
| e_shoff | 节头表偏移量 |
| e_shnum | 节头表条目数 |
| e_shstrndx | 节名字符串表索引 |

**各节详解：**

| 节名 | 说明 | 特点 |
|------|------|------|
| .text | 已编译程序的机器代码 | 只读，可执行 |
| .rodata | 只读数据 | 如printf格式串、const变量、switch跳转表 |
| .data | 已初始化的全局/静态C变量 | 可读写 |
| .bss | 未初始化或初始化为0的全局/静态C变量 | 不占文件空间，运行时分配内存并清零 |
| .symtab | 符号表 | 记录函数和变量名及其位置 |
| .strtab | 字符串表 | 存储符号名等字符串 |
| .rel.text | .text节的重定位信息 | 列出需要修改的位置和符号 |
| .rel.data | .data节的重定位信息 | 已初始化全局变量的地址引用 |
| .debug | 调试信息 | gcc -g 生成 |
| .line | 源代码行号映射 | gcc -g 生成 |
| .note | 额外信息 | 如编译器版本 |

**链接视图 vs 执行视图：**

```
链接视图（Linking View）- 面向链接器：
┌──────────┐
│ ELF头    │
├──────────┤
│ 节头表   │ ← 在文件开头附近
├──────────┤
│ .text    │
│ .rodata  │ ← 按节（Section）组织
│ .data    │
│ .bss     │
│ ...      │
├──────────┤
│ 节头表   │ ← 在文件末尾
└──────────┘

执行视图（Execution View）- 面向加载器：
┌──────────┐
│ ELF头    │
├──────────┤
│ 程序头表 │ ← 描述段（Segment）
├──────────┤
│ 段1      │
│ 段2      │ ← 按段（Segment）组织
│ ...      │
├──────────┤
│ 段头表   │
└──────────┘
```

- **链接视图**：以节（Section）为单位组织，用于链接器进行符号解析和重定位
- **执行视图**：以段（Segment）为单位组织，用于加载器将文件映射到内存
- 一个段（Segment）可以包含多个节（Section），例如可读可执行段包含 .text 和 .rodata

**为什么这样设计：**
- 节粒度细，便于链接器精确操作
- 段粒度粗，便于操作系统以页为单位映射内存
- 分离链接视图和执行视图使得同一格式同时满足链接和加载需求

**考试常见考法：**
- 给出ELF文件结构图，要求填写各节名称和功能
- 区分链接视图和执行视图
- .bss节为什么不占磁盘空间
- 哪些节在可重定位文件中有但在可执行文件中可能没有

**易错点：**
- .bss 节在目标文件中不占实际空间，只在节头表中记录大小
- .rodata 属于只读段，.data 属于可读写段
- 节（Section）和段（Segment）是不同概念
- ELF头中的魔数是 "\x7fELF"（16字节），不是 "ELF"

**与其他知识点的联系：**
- ELF结构是理解符号表、重定位的基础
- 执行视图的段结构直接关系到程序加载过程
- .rel.text 和 .rel.data 是重定位的核心数据结构

---

#### 知识点3：符号表与符号解析（强/弱符号规则）

**定义：**
- **符号表（Symbol Table, .symtab）**：记录程序中定义和引用的符号（函数名、变量名）及其属性
- **符号解析（Symbol Resolution）**：链接器将每个符号引用（reference）与一个符号定义（definition）关联的过程

**符号表条目结构（简化）：**

```
typedef struct {
    int name;           // 字符串表中的索引（符号名）
    char type:4,        // 数据/函数/节/文件
         binding:4;     // 全局/本地/弱
    void *value;        // 节内偏移或绝对地址
    int size;           // 符号大小（字节数）
} Elf64_Sym;
```

**三类符号：**

| 类型 | 说明 | 例子 |
|------|------|------|
| 全局符号（Global） | 由模块定义、可被其他模块引用 | 非static的全局函数和变量 |
| 外部符号（External） | 由其他模块定义、被当前模块引用 | 在main.c中调用的swap() |
| 本地符号（Local） | 仅在本模块内可见 | static函数和static变量 |

**注意：**
- 本地链接器符号（Local Linker Symbols）不是本地过程变量（Local Procedure Variables）。链接器只关心全局/静态变量，不关心栈上的局部变量
- 带 static 关键字的函数和变量是本地符号，不会出现在 .symtab 的全局区域
- 不带 static 的全局函数和变量是全局符号

**强符号 vs 弱符号：**

| 类型 | 定义 | 例子 |
|------|------|------|
| 强符号（Strong Symbol） | 函数定义、已初始化的全局变量 | `int buf[512] = {0};`、`void swap() {...}` |
| 弱符号（Weak Symbol） | 未初始化的全局变量 | `int buf[512];`（未初始化） |

**三条符号解析规则（重点！）：**

| 规则 | 内容 | 结果 |
|------|------|------|
| 规则1 | 不允许多个强符号同定义 | 链接错误（重复定义） |
| 规则2 | 一个强符号 + 多个弱符号 | 选择强符号（弱符号被覆盖） |
| 规则3 | 多个弱符号 | 选择其中任意一个（通常是第一个遇到的） |

**典型例子：**

```c
/* foo1.c */
int x = 1;          // 强符号
int y = 2;          // 强符号

/* foo2.c */
int x = 3;          // 强符号 → 与foo1.c冲突！规则1：链接错误
int y;              // 弱符号 → 规则2：选择foo1.c的强符号 y=2
int z = 4;          // 强符号
int z;              // 弱符号（同一文件内，强覆盖弱，z=4）

/* foo3.c */
int y;              // 弱符号 → 规则2：选择foo1.c的强符号 y=2
int z;              // 弱符号 → 规则3：选择foo2.c的强符号 z=4（因为foo2.c先被链接）
int w;              // 弱符号 → 规则3：选择foo3.c的 w=0
```

**为什么这样设计：**
- 规则1防止了重复定义导致的歧义
- 规则2允许未初始化变量被初始化变量覆盖，支持"公共块"（common block）机制
- 规则3处理多个未初始化变量的情况（Fortran COMMON块的遗留需求）

**编译器处理未初始化全局变量的策略：**
- 编译器将未初始化全局变量视为"公共符号"（common symbol），放入 .common 块
- 链接时，如果发现同名的强符号，则使用强符号的定义
- 如果只有弱符号，则从 .common 块分配空间
- 可以用 `-fno-common` 选项强制所有未初始化全局变量放入 .bss

**考试常见考法：**
- 给出多个源文件的变量定义，判断链接是否成功，以及最终变量的值
- 区分强符号和弱符号
- static 关键字对符号可见性的影响
- 问为什么链接器不关心局部变量

**易错点：**
- 未初始化的全局变量是弱符号，未初始化的局部变量（自动变量）根本不在符号表中
- 同一文件内，如果既有强符号又有弱符号同名，编译器就会报错（不是链接器）
- 规则3选"任意一个"意味着结果是不确定的，依赖链接顺序
- extern 声明不产生符号定义，只产生符号引用

**与其他知识点的联系：**
- 符号解析是静态链接的第一步
- 符号表是重定位的基础（重定位需要知道符号的地址）
- 强/弱符号规则也适用于动态链接

---

#### 知识点4：静态链接过程（符号解析 + 重定位）

**定义：**
静态链接是将多个可重定位目标文件（.o）和静态库（.a）合并为一个可执行目标文件的过程。

**静态链接的两个步骤：**

```
输入：main.o + swap.o + libc.a
  │
  ├── Step 1: 符号解析（Symbol Resolution）
  │     将每个全局符号引用与一个符号定义关联
  │     例如：main.o中swap()的引用 → swap.o中swap()的定义
  │
  ├── Step 2: 重定位（Relocation）
  │     ├── 2.1 合并相同的节（如所有.text合并为一个.text）
  │     ├── 2.2 确定每个节和每个符号的运行时地址
  │     └── 2.3 修改代码和数据中的符号引用，指向正确地址
  │
  └── 输出：可执行文件
```

**Step 1：符号解析详解：**
- 链接器扫描所有输入文件，构建全局符号表
- 对每个符号引用，在全局符号表中查找对应的定义
- 如果找不到定义 → 报"undefined reference"错误
- 如果找到多个强符号定义 → 报"multiple definition"错误
- 解析完成后，每个符号引用都关联到一个唯一的符号定义

**Step 2：重定位详解：**

**2.1 合并节：**
```
main.o:           swap.o:
┌─────────┐       ┌─────────┐
│ .text   │       │ .text   │
│ main()  │       │ swap()  │
├─────────┤       ├─────────┤
│ .data   │       │ .data   │
│ buf[4]  │       │ bufp0   │
├─────────┤       ├─────────┤
│ .bss    │       │ .bss    │
└─────────┘       └─────────┘
        \               /
         \             /
          \           /
           \         /
            \       /
             \     /
              \   /
         可执行文件：
         ┌─────────────┐
         │ .text       │
         │  main()     │
         │  swap()     │
         ├─────────────┤
         │ .data       │
         │  buf[4]     │
         │  bufp0      │
         ├─────────────┤
         │ .bss        │
         └─────────────┘
```

**2.2 确定运行时地址：**
- 链接器为合并后的每个节分配一个运行时虚拟地址
- 从一个基地址开始（如 0x400000），按节的大小和对齐要求依次分配
- 每个符号获得一个确定的运行时地址

**2.3 修改符号引用：**
- 遍历每个可重定位目标文件的重定位条目
- 根据重定位类型和符号地址，修改代码和数据中的引用

**为什么这样设计：**
- 分两步使得符号解析和地址计算可以分开处理
- 合并节使得最终可执行文件结构清晰
- 重定位使得编译器/汇编器不需要知道最终地址

**典型例子：**
```
编译：gcc -c main.c swap.c
链接：gcc -o prog main.o swap.o
```

**考试常见考法：**
- 描述静态链接的两个步骤
- 给出多个 .o 文件，画出合并后的节布局
- 计算某个符号的运行时地址

**易错点：**
- 静态链接时，链接器只复制被引用的静态库成员（.o），不会复制整个库
- 合并节时需要考虑对齐要求（alignment）
- 重定位不仅修改代码（.text），也修改数据（.data）

**与其他知识点的联系：**
- 符号解析依赖符号表（.symtab）
- 重定位依赖重定位条目（.rel.text / .rel.data）
- 静态链接的输出是可执行文件，进入加载阶段

---

#### 知识点5：重定位算法（PC相对引用和绝对引用的计算）

**定义：**
重定位（Relocation）是链接器在确定所有符号的运行时地址后，修改目标文件中代码和数据的引用，使其指向正确地址的过程。

**重定位条目（Relocation Entry）：**

```
typedef struct {
    long offset;        // 需要重定位的位置在节内的偏移
    long type;          // 重定位类型
    long symbol;        // 被引用的符号在符号表中的索引
    long addend;        // 有符号的加数（某些类型使用）
} Elf64_Rela;
```

**32位系统重定位类型：**

| 类型 | 说明 | 用途 |
|------|------|------|
| R_386_PC32 | PC相对引用（32位） | call指令、jmp指令等 |
| R_386_32 | 绝对引用（32位） | 全局变量地址引用 |

**64位系统重定位类型：**

| 类型 | 说明 | 用途 |
|------|------|------|
| R_x86_64_PC32 | PC相对引用（32位） | call指令等 |
| R_x86_64_32 | 绝对引用（32位） | 全局变量地址引用 |
| R_x86_64_PLT32 | PLT相关PC相对引用 | 调用共享库函数 |

**重定位算法（核心公式）：**

设：
- S = 被引用符号的运行时地址 ADDR(r.symbol)
- A = 重定位位置的当前值（addend，即需要修改的位置中已有的值）
- P = 重定位位置的运行时地址（refaddr）

**PC相对引用（R_386_PC32 / R_x86_64_PC32）：**
```
*refptr = S + A - P
```
含义：引用位置存储的是相对于当前PC的偏移量，运行时通过 PC + 偏移 = 目标地址

**绝对引用（R_386_32 / R_x86_64_32）：**
```
*refptr = S + A
```
含义：引用位置直接存储目标符号的绝对地址

**完整重定位算法伪代码：**
```
foreach section s in relocatable input files:
    foreach relocation entry r in s.rel:
        // 计算符号地址
        refptr = s + r.offset          // 需要修改的位置
        if r.type == R_x86_64_PC32:
            // PC相对引用
            *refptr = (unsigned long)(ADDR(r.symbol) + r.addend - (unsigned long)refptr)
        else if r.type == R_x86_64_32:
            // 绝对引用
            *refptr = (unsigned long)(ADDR(r.symbol) + r.addend)
```

**典型例子（main.c 和 swap.c 链接）：**

```c
/* main.c */
int buf[2] = {1, 2};
int *bufp0 = &buf[0];
extern int *bufp1;

void swap();

int main() {
    swap();
    return 0;
}
```

```c
/* swap.c */
extern int buf[];
extern int *bufp0;
extern int *bufp1;

void swap() {
    int temp;
    temp = buf[0];
    buf[0] = buf[1];
    buf[1] = temp;
    bufp1 = &buf[1];
    bufp0 = &buf[0];
}
```

**重定位前（main.o 反汇编）：**
```
Disassembly of section .text:

00000000 <main>:
  0:   55                      push   %ebp
  ...
  e:   e8 fc ff ff ff          call   5 <main+0x5>    ← swap()调用，当前值为0xfffffffc = -4
 13:   b8 00 00 00 00          mov    $0x0,%eax        ← return 0

Disassembly of section .data:

00000000 <buf>:
  0:   01 00 00 00 02 00 00 00

00000008 <bufp0>:
  8:   00 00 00 00                              ← bufp0初始值，需重定位指向buf
```

**重定位条目（main.o）：**
```
RELOCATION RECORDS FOR [.text]:
OFFSET   TYPE              VALUE
0000000e R_x86_64_PC32    swap-0x00000004    ← PC相对引用

RELOCATION RECORDS FOR [.data]:
OFFSET   TYPE              VALUE
00000008 R_x86_64_32      buf                 ← 绝对引用
```

**链接后（假设 .text 从 0x4004d0 开始，.data 从 0x601030 开始）：**

计算 swap() 调用的重定位：
- swap 符号地址 S = 0x4004e0（假设）
- 重定位位置地址 P = 0x4004de（main函数中 call 指令的位置）
- 原始值 A = 0xfffffffc = -4
- 新值 = S + A - P = 0x4004e0 + (-4) - 0x4004de = 0x4004e0 - 4 - 0x4004de = -2 → 实际上：
  - 更准确：A = -4 是汇编器编码的偏移（call指令的下一条指令地址到引用位置的偏移）
  - 新值 = 0x4004e0 - (0x4004de + 4) = 0x4004e0 - 0x4004e2 = -2 = 0xfffffffe

实际CSAPP中的例子：
- 重定位前：e8 fc ff ff ff（call swap，偏移 = 0xfffffffc = -4）
- 重定位后：e8 09 00 00 00（偏移 = 0x00000009 = 9）

计算 bufp0 的重定位：
- buf 符号地址 S = 0x601030（假设 .data 起始地址）
- 原始值 A = 0x00000000
- 新值 = S + A = 0x601030 + 0 = 0x601030
- 重定位后：54 94 04 08（小端序表示 0x08049454）

**考试常见考法（必考！）：**
- 给出重定位前的机器码和符号地址，计算重定位后的机器码
- 给出重定位条目，判断是PC相对引用还是绝对引用
- 区分 R_x86_64_PC32 和 R_x86_64_32 的计算公式

**易错点：**
- PC相对引用公式中要减去 P（重定位位置的地址），不是减去节起始地址
- 注意字节序（x86是小端序，低字节在前）
- call 指令的偏移是相对于下一条指令的地址（即 PC = 当前指令地址 + 指令长度）
- addend（A）通常是 -4（因为 call 指令长5字节，汇编器用 -4 作为占位值）
- 绝对引用不需要减 P

**与其他知识点的联系：**
- 重定位是静态链接的第二步
- 重定位条目存储在 .rel.text 和 .rel.data 中
- 重定位算法直接修改 .text 和 .data 中的二进制内容

---

#### 知识点6：动态链接（共享库、PIC、GOT/PLT）

**定义：**
动态链接是在程序运行时（而非编译时）将共享库（.so）链接到进程的地址空间的技术。

**静态库（Static Library, .a）的问题：**
- 每个可执行文件都包含库代码的副本 → 浪费磁盘空间和内存
- 库更新时需要重新编译所有使用它的程序
- 创建：`gcc -c foo1.c foo2.c && ar rcs libfoo.a foo1.o foo2.o`

**共享库（Shared Library, .so）的优点：**
- 多个进程可以共享同一份库代码的内存副本
- 库更新不需要重新编译使用它的程序（只需替换 .so 文件）
- 节省磁盘空间和内存

**两种动态链接方式：**

| 方式 | 时机 | API | 说明 |
|------|------|-----|------|
| 加载时链接（Load-time Linking） | 程序加载时 | 自动由ld-linux.so完成 | 最常用的方式 |
| 运行时链接（Run-time Linking） | 程序运行中 | dlopen()/dlsym()/dlclose() | 用于插件系统 |

**加载时动态链接：**
```bash
gcc -o prog main.o -L. -lfoo    # 链接时指定共享库
# 运行时，ld-linux.so 自动加载 libfoo.so 并解析符号
```

**运行时动态链接示例：**
```c
#include <dlfcn.h>
#include <stdio.h>

int main() {
    void *handle = dlopen("./libfoo.so", RTLD_LAZY);  // 打开共享库
    if (!handle) {
        fprintf(stderr, "%s\n", dlerror());
        return 1;
    }

    void (*func)() = dlsym(handle, "foo_func");  // 查找符号
    if (!func) {
        fprintf(stderr, "%s\n", dlerror());
        dlclose(handle);
        return 1;
    }

    func();          // 调用函数
    dlclose(handle); // 关闭共享库
    return 0;
}
```
编译：`gcc -o prog main.c -ldl`

**PIC（Position-Independent Code，位置无关代码）：**

**为什么需要PIC：**
- 共享库可能被加载到不同进程的不同虚拟地址
- 如果共享库代码中有绝对地址引用，加载到不同地址就会出错
- PIC 使得共享库的代码段可以被多个进程共享，即使加载地址不同

**PIC的关键思想：**
- 代码段中不使用绝对地址，所有地址引用都通过相对偏移量计算
- 数据引用通过 GOT（Global Offset Table）间接访问
- 函数调用通过 PLT（Procedure Linkage Table）间接跳转

**GOT（Global Offset Table，全局偏移量表）：**

- 存放在 .got 节中（属于可读写数据段）
- 每个需要引用的全局变量/函数都有一个条目
- 运行时，动态链接器将每个条目填充为正确的地址
- 代码通过 `GOT[n]` 间接访问变量/函数

**PLT（Procedure Linkage Table，过程链接表）：**

- 存放在 .plt 节中（属于可执行代码段）
- 每个被调用的外部库函数都有一个条目
- PLT 条目通过 GOT 间接跳转到目标函数
- 支持延迟绑定（Lazy Binding）

**为什么这样设计：**
- PIC 使得共享库代码段可以在多个进程间共享（节省内存）
- GOT 在数据段中，每个进程有自己的副本，可以存放不同的地址
- PLT 提供了函数调用的间接跳转机制
- 延迟绑定避免了启动时解析所有库函数的开销

**考试常见考法：**
- 解释为什么需要PIC
- 描述GOT和PLT的作用
- 区分加载时链接和运行时链接
- dlopen/dlsym/dlclose的用法

**易错点：**
- PIC 只对共享库是必需的，可执行文件不需要PIC
- GOT 在数据段（可读写），PLT 在代码段（只读可执行）
- 使用共享库时，编译需要 `-fPIC` 选项
- `-ldl` 选项用于链接 dlopen 等函数

**与其他知识点的联系：**
- GOT/PLT 是延迟绑定的基础设施
- PIC 是实现共享库内存共享的关键技术
- 动态链接器 ld-linux.so 本身也是一个共享库

---

#### 知识点7：延迟绑定机制（Lazy Binding）

**定义：**
延迟绑定（Lazy Binding）是一种优化技术，将函数地址的解析推迟到该函数第一次被调用时进行，而非程序启动时一次性解析所有函数。

**为什么需要延迟绑定：**
- 一个程序可能链接很多共享库，包含成千上万个函数
- 大多数函数在程序运行期间可能从未被调用
- 启动时一次性解析所有函数地址会显著增加程序启动时间
- 延迟绑定只在需要时解析，大幅减少启动开销

**GOT/PLT 工作流程（核心重点）：**

**数据结构：**
```
GOT:
  GOT[0]: 地址 of .dynamic segment（动态链接信息）
  GOT[1]: 地址 of link_map（加载器信息）
  GOT[2]: 地址 of _dl_runtime_resolve（动态链接器解析函数）
  GOT[3]: 地址 of printf（初始时指向PLT[1]的下一条指令）
  GOT[4]: 地址 of swap（初始时指向PLT[2]的下一条指令）
  ...

PLT:
  PLT[0]: push GOT[1]; jmp *GOT[2]          ← 特殊条目，调用解析器
  PLT[1]: jmp *GOT[3]; push 0; jmp PLT[0]   ← printf
  PLT[2]: jmp *GOT[4]; push 1; jmp PLT[0]   ← swap
  ...
```

**首次调用流程（以 printf 为例）：**

```
main函数中调用printf:
  call printf
    │
    ▼
PLT[1]: jmp *GOT[3]
    │
    │ GOT[3] 初始指向 PLT[1] 的下一条指令（push 0）
    ▼
  push 0                    ← 压入 printf 的重定位偏移量（ID）
    │
    ▼
  jmp PLT[0]
    │
    ▼
PLT[0]: push GOT[1]         ← 压入 link_map
    │
    ▼
  jmp *GOT[2]               ← 跳转到动态链接器 _dl_runtime_resolve
    │
    ▼
动态链接器解析 printf 的地址
    │
    ▼
修改 GOT[3] = printf 的实际地址
    │
    ▼
跳转到 printf 执行
```

**后续调用流程：**

```
main函数中调用printf:
  call printf
    │
    ▼
PLT[1]: jmp *GOT[3]
    │
    │ GOT[3] 现在指向 printf 的实际地址
    ▼
直接跳转到 printf 执行（无需经过动态链接器）
```

**图示总结：**

```
首次调用：
  代码 → PLT[j] → GOT[j](→PLT[j]+6) → push ID → PLT[0] → push GOT[1] → *GOT[2](解析器) → 解析地址 → 修改GOT[j] → 执行函数

后续调用：
  代码 → PLT[j] → GOT[j](→函数地址) → 直接执行函数
```

**延迟绑定的关键细节：**
- GOT 条目初始值不是0，而是指向对应 PLT 条目的下一条指令（push ID）
- 这形成了一个"回环"：jmp *GOT[j] → push ID → jmp PLT[0] → 解析
- 解析完成后，GOT[j] 被修改为函数的真实地址，后续调用直接跳转
- 每个外部函数有一个唯一的 ID（重定位偏移量），用于标识需要解析哪个函数

**环境变量控制：**
```bash
LD_BIND_NOW=1 ./prog    # 禁用延迟绑定，启动时解析所有函数
LD_BIND_NOT=1 ./prog   # 禁用延迟绑定
LD_DEBUG=bindings ./prog  # 查看绑定过程
```

**考试常见考法（必考！）：**
- 画出首次调用和后续调用的完整流程图
- 解释 GOT 条目初始值为什么指向 PLT 条目的下一条指令
- 解释延迟绑定如何减少启动时间
- 给出 PLT/GOT 的内容，描述调用流程

**易错点：**
- GOT[0]、GOT[1]、GOT[2] 是特殊条目，不是普通函数条目
- GOT 条目初始值不是 NULL，而是指向 PLT 条目中 push 指令的地址
- PLT[0] 是特殊的"解析器桩"（resolver stub），不是普通函数条目
- 延迟绑定只适用于外部共享库函数，不适用于同一模块内的函数

**与其他知识点的联系：**
- 延迟绑定依赖 PIC（GOT 在数据段，每个进程独立）
- PLT 是代码段的一部分，可以被多个进程共享
- 动态链接器 ld-linux.so 负责实际的地址解析

---

#### 知识点8：可执行文件加载

**定义：**
可执行文件加载是操作系统将可执行文件从磁盘读入内存，建立运行环境，并将控制权交给程序入口点的过程。

**ELF可执行文件结构（执行视图）：**

```
┌─────────────────────────────┐
│ ELF Header                   │
├─────────────────────────────┤
│ Program Header Table         │ ← 描述各段的信息
├─────────────────────────────┤
│ .init section                │ ← 初始化代码（如C++构造函数）
├─────────────────────────────┤
│ .text section                │ ← 程序代码
├─────────────────────────────┤
│ .rodata section              │ ← 只读数据
├─────────────────────────────┤
│ Segment 1: 可读可执行段       │ ← 包含 .init, .text, .rodata
│ (权限: r-x)                  │
├─────────────────────────────┤
│ .data section                │ ← 已初始化数据
├─────────────────────────────┤
│ .bss section                 │ ← 未初始化数据
├─────────────────────────────┤
│ Segment 2: 可读可写段         │ ← 包含 .data, .bss
│ (权限: rw-)                  │
├─────────────────────────────┤
│ ...                          │
├─────────────────────────────┤
│ .fini section                │ ← 终结代码（如C++析构函数）
├─────────────────────────────┤
│ Symbol Table / String Table  │
├─────────────────────────────┤
│ Section Header Table         │
└─────────────────────────────┘
```

**程序头表（Program Header Table）条目：**
```
typedef struct {
    uint32_t p_type;     // 段类型（PT_LOAD=1表示可加载段）
    uint32_t p_flags;    // 段权限（R=4, W=2, X=1）
    uint64_t p_offset;   // 段在文件中的偏移
    uint64_t p_vaddr;    // 段的虚拟地址
    uint64_t p_paddr;    // 段的物理地址（通常等于vaddr）
    uint64_t p_filesz;   // 段在文件中的大小
    uint64_t p_memsz;    // 段在内存中的大小（.bss使memsz > filesz）
    ...
} Elf64_Phdr;
```

**注意 .bss 的处理：**
- .bss 在文件中不占空间（filesz = 0）
- 但在内存中需要分配空间（memsz > 0）
- 加载器将 .bss 对应的内存区域清零

**Linux进程虚拟地址空间布局（典型64位）：**

```
0x0000000000000000 ─── 未使用
         ...
0x00400000 ─── .text 段（程序代码）
              .rodata 段（只读数据）
              ...
0x60000000 ─── .data 段（已初始化数据）
              .bss 段（未初始化数据）
              ...
              堆（Heap）→ 向高地址增长
              ...
              共享库映射区（.so）
              ...
              栈（Stack）← 向低地址增长
              ...
0x7fffffffffff ─── 内核空间（不可访问）
```

**加载过程详解：**

```
1. shell 调用 fork()
   │
   ▼
2. 子进程调用 execve("hello")
   │
   ▼
3. 加载器（Loader）工作：
   a. 验证文件是有效的ELF可执行文件（检查魔数）
   b. 读取程序头表，确定需要加载的段
   c. 创建新的内存映像：
      - 使用 mmap() 将可执行文件的段映射到虚拟地址空间
      - 为 .bss 段分配匿名内存并清零
   d. 将栈映射到内存（初始大小由系统决定）
   e. 将参数和环境变量压入栈
   f. 设置PC指向入口点（ELF Header中的e_entry）
   │
   ▼
4. 执行 _start（入口点）
   │
   ▼
5. _start 调用 __libc_start_main()
   │
   ▼
6. __libc_start_main() 工作：
   a. 初始化执行环境
   b. 调用 .init 段中的初始化函数
   c. 调用 main(argc, argv, envp)
   │
   ▼
7. main() 执行
   │
   ▼
8. main() 返回后，__libc_start_main() 调用 exit()
   │
   ▼
9. exit() 调用 .fini 段中的终结函数，然后调用 _exit()
```

**栈的初始布局（execve 设置）：**

```
高地址
┌─────────────────────┐
│ 环境变量字符串       │
├─────────────────────┤
│ 参数字符串           │
├─────────────────────┤
│ (padding)           │
├─────────────────────┤
│ NULL                │ ← envp[] 的终止符
├─────────────────────┤
│ envp[n-1]           │
│ ...                 │
│ envp[0]             │ ← 环境变量指针数组
├─────────────────────┤
│ NULL                │ ← argv[] 的终止符
├─────────────────────┤
│ argv[argc-1]         │
│ ...                 │
│ argv[0]             │ ← 参数指针数组
├─────────────────────┤
│ argc                │ ← 参数个数
├─────────────────────┤
│ (栈帧)              │ ← %rsp 指向此处
└─────────────────────┘
低地址
```

**为什么这样设计：**
- 使用 mmap() 映射文件段比 read() 更高效（按需分页，不用的页不加载）
- .bss 不占文件空间，节省磁盘
- 栈在高地址向下增长，堆在低地址向上增长，有效利用地址空间
- _start → __libc_start_main → main 的调用链为C程序提供了统一的启动环境

**考试常见考法：**
- 描述从 execve 到 main 的完整执行流程
- 画出进程虚拟地址空间布局
- 解释 .bss 的 filesz 和 memsz 的区别
- 画出栈的初始布局

**易错点：**
- 入口点是 _start，不是 main
- __libc_start_main 负责调用 main，不是操作系统直接调用 main
- .bss 的 memsz > filesz，加载器需要额外分配内存并清零
- 共享库的加载地址不是固定的，由动态链接器决定（ASLR）
- 程序头表描述段（Segment），节头表描述节（Section）

**与其他知识点的联系：**
- 加载过程使用了 ELF 执行视图的程序头表
- 动态链接器在加载时被自动加载并执行
- .init 和 .fini 段支持C++的全局构造/析构

---

### 第三部分：图表分析

---

#### 图表1：ELF可重定位目标文件结构图分析

```
┌──────────────────────────────────────────────────┐
│              ELF Header (ELF头)                   │
│  - e_ident: 魔数 7f 45 4c 46                     │
│  - e_type: ET_REL (可重定位)                      │
│  - e_machine: EM_X86_64                           │
│  - e_shoff: 节头表偏移                            │
│  - e_shnum: 节头表条目数                          │
│  - e_shstrndx: 节名字符串表索引                     │
├──────────────────────────────────────────────────┤
│  .text                                            │
│  │ main:                                         │
│  │   push %rbp                                   │
│  │   mov %rsp,%rbp                               │
│  │   call swap    ← 需要重定位                     │
│  │   mov $0x0,%eax                               │
│  │   pop %rbp                                    │
│  │   ret                                         │
├──────────────────────────────────────────────────┤
│  .rodata                                         │
│  │  "%d %d\n"  ← printf格式串                    │
├──────────────────────────────────────────────────┤
│  .data                                           │
│  │  buf:  01 00 00 00 02 00 00 00               │
│  │  bufp0: 00 00 00 00  ← 需要重定位              │
├──────────────────────────────────────────────────┤
│  .bss                                            │
│  │  (空，但记录了大小)                             │
├──────────────────────────────────────────────────┤
│  .symtab (符号表)                                 │
│  │  Num  Value   Type  Bind  Name               │
│  │  0    0000    NOTYPE LOCAL (und)              │
│  │  1    0000    SECTION LOCAL .text             │
│  │  2    0000    SECTION LOCAL .data             │
│  │  3    0000    GLOBAL  GLOBAL buf              │
│  │  4    0008    GLOBAL  GLOBAL bufp0            │
│  │  5    0000    GLOBAL  EXTERN swap             │
│  │  6    0000    GLOBAL  EXTERN bufp1            │
├──────────────────────────────────────────────────┤
│  .strtab (字符串表)                               │
│  │  \0.text\0.data\0buf\0bufp0\0swap\0bufp1\0    │
├──────────────────────────────────────────────────┤
│  .rel.text (代码重定位信息)                        │
│  │  Offset  Type           Symbol                │
│  │  0000000e R_x86_64_PC32 swap-0x4             │
├──────────────────────────────────────────────────┤
│  .rel.data (数据重定位信息)                        │
│  │  Offset  Type           Symbol                │
│  │  00000008 R_x86_64_32   buf                   │
├──────────────────────────────────────────────────┤
│  .debug (调试信息)                                 │
├──────────────────────────────────────────────────┤
│  .line (行号信息)                                  │
├──────────────────────────────────────────────────┤
│  .section (节头表)                                │
│  │  每个条目描述一个节：名称、类型、标志、地址、     │
│  │  偏移、大小、链接、信息、对齐                    │
└──────────────────────────────────────────────────┘
```

**分析要点：**
1. ELF头在最前面，提供文件的元信息
2. .text 和 .data 中包含需要重定位的引用（用 00 00 00 00 或特殊值标记）
3. .symtab 中 EXTERN 标记的符号需要从其他模块解析
4. .rel.text 和 .rel.data 记录了所有需要重定位的位置
5. .strtab 是所有字符串的集中存储，符号表通过索引引用

---

#### 图表2：静态链接过程图分析

```
输入文件：                    链接器(ld)：                  输出文件：
┌───────────┐              ┌──────────────┐           ┌──────────────┐
│  main.o   │              │              │           │              │
│ ┌───────┐ │              │ Step 1:      │           │  可执行文件    │
│ │.text  │ │    ┌─────┐   │ 符号解析      │   ┌─────┐ │ ┌──────────┐ │
│ │ main()│ │───→│     │   │              │   │     │ │ │ ELF头    │ │
│ └───────┘ │    │     │   │ swap引用      │   │     │ │ ├──────────┤ │
│ ┌───────┐ │    │ 符号│   │  → swap定义   │   │ 合并│ │ │ 程序头表  │ │
│ │.data  │ │    │ 表  │   │              │   │ 节  │ │ ├──────────┤ │
│ │buf    │ │    │     │   │ bufp1引用     │   │     │ │ │ .text    │ │
│ │bufp0  │ │    └─────┘   │  → bufp1定义  │   │     │ │ │  main()  │ │
│ └───────┘ │              │              │   │     │ │ │  swap()  │ │
│ ┌───────┐ │              │ Step 2:      │   │     │ │ ├──────────┤ │
│ │.symtab│ │              │ 重定位        │   │     │ │ │ .data    │ │
│ └───────┘ │              │              │   │     │ │ │  buf     │ │
│ ┌───────┐ │              │ 合并.text    │   │     │ │ │  bufp0   │ │
│ │.rel.* │ │              │ 合并.data    │   │     │ │ │  bufp1   │ │
│ └───────┘ │              │ 分配地址      │   │     │ │ ├──────────┤ │
└───────────┘              │ 修改引用      │   │     │ │ │ .bss     │ │
                           │              │   │     │ │ ├──────────┤ │
┌───────────┐              └──────────────┘   └─────┘ │ │ 节头表    │ │
│  swap.o   │                                        │ └──────────┘ │
│ ┌───────┐ │                                        └──────────────┘
│ │.text  │ │
│ │swap() │ │
│ └───────┘ │
│ ┌───────┐ │
│ │.data  │ │
│ │bufp1  │ │
│ └───────┘ │
│ ┌───────┐ │
│ │.symtab│ │
│ └───────┘ │
│ ┌───────┐ │
│ │.rel.* │ │
│ └───────┘ │
└───────────┘
```

**分析要点：**
1. 链接器首先收集所有输入文件的符号表，构建全局符号表
2. 符号解析确保每个引用都有对应的定义
3. 合并节时，同类型的节被合并（所有 .text 合并，所有 .data 合并）
4. 重定位修改代码和数据中的引用，使其指向正确的运行时地址
5. 输出的可执行文件包含程序头表（用于加载）而非节头表（用于链接）

---

#### 图表3：GOT/PLT 工作流程图分析

```
                    PLT 表                          GOT 表
              ┌──────────────┐              ┌──────────────────┐
              │ PLT[0]       │              │ GOT[0]: .dynamic  │
              │  push GOT[1] │              │ GOT[1]: link_map  │
              │  jmp *GOT[2] │────────────→│ GOT[2]: resolver │
              └──────┬───────┘              ├──────────────────┤
                     │                      │ GOT[3]: ──────── │──→ PLT[1]+6
              ┌──────┴───────┐              │ GOT[4]: ──────── │──→ PLT[2]+6
              │ PLT[1]       │              │ GOT[5]: ──────── │──→ PLT[3]+6
              │  jmp *GOT[3] │←─────────────│                  │
              │  push 0      │              │                  │
              │  jmp PLT[0]  │              │                  │
              └──────┬───────┘              └──────────────────┘
                     │
              ┌──────┴───────┐
              │ PLT[2]       │
              │  jmp *GOT[4] │
              │  push 1      │
              │  jmp PLT[0]  │
              └──────────────┘
```

**首次调用 printf 的流程：**

```
main() 中: call printf
    │
    ▼
PLT[1]: jmp *GOT[3]
    │ GOT[3] 初始指向 PLT[1]+6（即 push 0 指令）
    ▼
push 0               ← printf的重定位ID
    │
    ▼
jmp PLT[0]
    │
    ▼
PLT[0]: push GOT[1]  ← link_map
    │
    ▼
jmp *GOT[2]          ← 跳转到动态链接器
    │
    ▼
_dl_runtime_resolve(link_map, reloc_index)
    │
    ▼
查找 printf 在 libc.so 中的地址
    │
    ▼
修改 GOT[3] = &printf（实际地址）
    │
    ▼
跳转到 printf 执行
```

**后续调用 printf 的流程：**

```
main() 中: call printf
    │
    ▼
PLT[1]: jmp *GOT[3]
    │ GOT[3] 现在指向 printf 的实际地址
    ▼
直接跳转到 printf 执行（3条指令完成！）
```

**分析要点：**
1. PLT[0] 是特殊的解析器入口，所有函数的首次调用最终都通过它
2. GOT 条目的初始值形成一个"回环"：jmp *GOT[j] 跳到 push ID，然后跳到 PLT[0]
3. 每个函数有唯一的 ID（reloc_index），用于标识需要解析哪个函数
4. 解析完成后，GOT 条目被修改，后续调用只需 1 条 jmp 指令
5. GOT 在数据段（可修改），PLT 在代码段（可共享）

---

### 第四部分：代码分析

---

#### 代码分析1：main.c / swap.c 静态链接示例

```c
/* main.c */
int buf[2] = {1, 2};       // 已初始化全局数组 → 强符号，.data节
int *bufp0 = &buf[0];      // 已初始化全局指针 → 强符号，.data节
                            // &buf[0] 需要重定位
extern int *bufp1;          // 外部符号引用，需要从swap.o解析

void swap();                // 函数声明（外部符号引用）

int main() {
    swap();                 // 函数调用，需要重定位
    return 0;
}
```

```c
/* swap.c */
extern int buf[];           // 外部符号引用，需要从main.o解析
extern int *bufp0;          // 外部符号引用，需要从main.o解析
extern int *bufp1;          // 外部符号引用，需要从main.o解析
                            // 但swap.c中定义了bufp1 → 等等，需要看是否有定义

void swap() {
    int temp;
    buf[0] = buf[1];
    buf[1] = temp;
    bufp1 = &buf[1];        // bufp1赋值，需要重定位buf的地址
    bufp0 = &buf[0];        // bufp0赋值，需要重定位buf的地址
}
```

**编译和链接过程分析：**

```bash
# 编译为目标文件
gcc -c main.c    # 生成 main.o
gcc -c swap.c    # 生成 swap.o

# 查看main.o的符号表
nm main.o
# 输出：
# 0000000000000000 T buf
# 0000000000000008 T bufp0
#                  U bufp1      ← U表示undefined（外部引用）
#                  U swap       ← U表示undefined（外部引用）

# 查看main.o的重定位条目
objdump -r main.o
# 输出：
# RELOCATION RECORDS FOR [.text]:
# OFFSET           TYPE              VALUE
# 000000000000000e R_X86_64_PC32     swap-0x0000000000000004
#
# RELOCATION RECORDS FOR [.data]:
# OFFSET           TYPE              VALUE
# 0000000000000008 R_X86_64_32       buf

# 查看swap.o的符号表
nm swap.o
# 输出：
#                  U buf
#                  U bufp0
# 0000000000000000 T bufp1
# 0000000000000000 T swap

# 链接
gcc -o prog main.o swap.o
```

**符号解析过程：**
- main.o 引用 swap → swap.o 定义 swap → 解析成功
- main.o 引用 bufp1 → swap.o 定义 bufp1 → 解析成功
- swap.o 引用 buf → main.o 定义 buf → 解析成功
- swap.o 引用 bufp0 → main.o 定义 bufp0 → 解析成功

**重定位过程（main.o）：**
1. .text 中 offset 0x0e 处的 call swap → R_X86_64_PC32 重定位
2. .data 中 offset 0x08 处的 bufp0 初始值 → R_X86_64_32 重定位

**重定位过程（swap.o）：**
1. .text 中对 buf[0]、buf[1] 的访问 → 需要重定位 buf 的地址
2. .text 中对 bufp1、bufp0 的赋值 → 需要重定位 buf 的地址

---

#### 代码分析2：dlopen 运行时动态链接示例

```c
/* num_ops.h - 数学运算接口 */
typedef double (*math_func)(double);

/* libnum.so 中的函数 */
double add(double a, double b);
double sub(double a, double b);
double mul(double a, double b);
double div(double a, double b);
```

```c
/* calc.c - 使用运行时动态链接的计算器 */
#include <stdio.h>
#include <stdlib.h>
#include <dlfcn.h>

int main(int argc, char *argv[]) {
    if (argc != 4) {
        fprintf(stderr, "Usage: %s <op> <num1> <num2>\n", argv[0]);
        exit(1);
    }

    // 打开共享库
    void *handle = dlopen("./libnum.so", RTLD_LAZY);
    if (!handle) {
        fprintf(stderr, "dlopen error: %s\n", dlerror());
        exit(1);
    }

    // 根据操作类型查找函数
    math_func op;
    if (argv[1][0] == '+')
        op = (math_func)dlsym(handle, "add");
    else if (argv[1][0] == '-')
        op = (math_func)dlsym(handle, "sub");
    else if (argv[1][0] == '*')
        op = (math_func)dlsym(handle, "mul");
    else if (argv[1][0] == '/')
        op = (math_func)dlsym(handle, "div");
    else {
        fprintf(stderr, "Unknown operation: %c\n", argv[1][0]);
        dlclose(handle);
        exit(1);
    }

    if (!op) {
        fprintf(stderr, "dlsym error: %s\n", dlerror());
        dlclose(handle);
        exit(1);
    }

    // 调用函数
    double a = atof(argv[2]);
    double b = atof(argv[3]);
    double result = op(a, b);
    printf("Result: %f\n", result);

    // 关闭共享库
    dlclose(handle);
    return 0;
}
```

```bash
# 编译共享库
gcc -shared -fPIC -o libnum.so num_ops.c

# 编译主程序
gcc -o calc calc.c -ldl

# 运行
LD_LIBRARY_PATH=. ./calc + 3.14 2.71
# 输出: Result: 5.850000
```

**代码分析要点：**
1. `dlopen("./libnum.so", RTLD_LAZY)` — 打开共享库，RTLD_LAZY 表示延迟解析符号
2. `dlsym(handle, "add")` — 在共享库中查找名为 "add" 的符号，返回函数指针
3. `dlclose(handle)` — 关闭共享库，减少引用计数
4. 编译时需要 `-ldl` 选项链接 dl 库
5. 运行时可能需要设置 `LD_LIBRARY_PATH` 指定共享库搜索路径

**运行时链接的应用场景：**
- 浏览器插件系统
- 数据库驱动动态加载
- Python/C 扩展模块
- 可热更新的服务端插件

---

### 第五部分：汇编分析

---

#### 汇编分析1：重定位前后的汇编代码变化

**main.o 重定位前的反汇编：**

```x86asm
main.o:     file format elf64-x86-64

Disassembly of section .text:

0000000000000000 <main>:
  0:   55                      push   %rbp
  1:   48 89 e5                mov    %rsp,%rbp
  4:   e8 fc ff ff ff          call   5 <main+0x5>
                                  ^^^^^^^^^^^^^^^^^^^^
                                  call swap
                                  偏移 = 0xfffffffc = -4（占位值）
  9:   b8 00 00 00 00          mov    $0x0,%eax
  e:   5d                      pop    %rbp
  f:   c3                      ret

Disassembly of section .data:

0000000000000000 <buf>:
  0:   01 00 00 00             .long  1
  4:   02 00 00 00             .long  2

0000000000000008 <bufp0>:
  8:   00 00 00 00 00 00 00 00 .quad 0x0000000000000000
                                  ^^^^^^^^^^^^^^^^^^^^^^^^
                                  需要重定位为 buf 的地址
```

**重定位条目：**
```
RELOCATION RECORDS FOR [.text]:
OFFSET           TYPE              VALUE
0000000000000005 R_X86_64_PC32     swap-0x0000000000000004

RELOCATION RECORDS FOR [.data]:
OFFSET           TYPE              VALUE
0000000000000008 R_X86_64_32       buf
```

**注意：** call 指令的偏移量存储位置是从 call 指令的下一个字节开始的。
- call 指令在 offset 0x04，指令长度 5 字节（e8 + 4字节偏移）
- 偏移量存储在 offset 0x05（即 0x04 + 1）
- 重定位条目中 offset = 0x05，但 CSAPP 中使用的是指令的 offset = 0x0e（32位系统）

**链接后（假设地址分配）：**
- .text 段起始地址：0x4004d0
- .data 段起始地址：0x601030
- main 函数地址：0x4004d0
- swap 函数地址：0x4004e0
- buf 地址：0x601030

**计算 call swap 的重定位（R_X86_64_PC32）：**
```
S = ADDR(swap) = 0x4004e0
A = -4 (addend，即 0xfffffffc)
P = ADDR(call指令的下一条指令) = 0x4004d0 + 5 + 1 = 0x4004d6
  （实际上 P 是重定位位置的地址，即存储偏移量的位置）

更精确的计算：
call 指令在 0x4004d4（假设 main 从 0x4004d0 开始，push+mov 占 4+3=7 字节...）

让我们用CSAPP书中的具体数值：
假设：
  .text 起始 = 0x4004d0
  main 在 .text 偏移 0，所以 main 地址 = 0x4004d0
  swap 在 .text 偏移 0x10，所以 swap 地址 = 0x4004e0

  call swap 在 main+0x4 = 0x4004d4
  偏移量存储位置 = 0x4004d5
  P = 0x4004d5

  新偏移 = S + A - P = 0x4004e0 + (-4) - 0x4004d5
         = 0x4004e0 - 4 - 0x4004d5
         = 0x4004dc - 0x4004d5
         = 7
         = 0x00000007

  但 CSAPP 中给出的结果是 0x09... 让我们重新计算。

实际上在CSAPP中（32位系统）：
  .text 起始 = 0x080483c0
  main 地址 = 0x080483c0
  swap 地址 = 0x080483d0（偏移0x10）

  call swap 在 main+0x9 = 0x080483c9
  偏移量存储位置 = 0x080483ca
  P = 0x080483ca

  新偏移 = 0x080483d0 + (-4) - 0x080483ca
         = 0x080483cc - 0x080483ca
         = 2

  hmm，具体数值取决于代码布局。关键是掌握公式。
```

**重定位后的反汇编（示意）：**

```x86asm
00000000004004d0 <main>:
  4004d0:   55                      push   %rbp
  4004d1:   48 89 e5                mov    %rsp,%rbp
  4004d4:   e8 07 00 00 00          call   4004e0 <swap>
                                  ^^^^^^^^^^^^^^^^^^^^
                                  偏移已更新为正确值
  4004d9:   b8 00 00 00 00          mov    $0x0,%eax
  4004de:   5d                      pop    %rbp
  4004df:   c3                      ret

00000000004004e0 <swap>:
  4004e0:   55                      push   %rbp
  ...
```

**计算 bufp0 的重定位（R_X86_64_32）：**
```
S = ADDR(buf) = 0x601030
A = 0 (addend)
P 不需要（绝对引用）

新值 = S + A = 0x601030 + 0 = 0x601030

bufp0 在 .data 中的值变为 0x601030
小端序表示：30 10 60 00 00 00 00 00
```

**重定位前后对比：**

| 位置 | 重定位前 | 重定位后 | 说明 |
|------|----------|----------|------|
| .text offset 0x05 | fc ff ff ff | 07 00 00 00 | call swap 的PC相对偏移 |
| .data offset 0x08 | 00 00 00 00 | 30 10 60 00 | bufp0 指向 buf 的绝对地址 |

---

#### 汇编分析2：PLT/GOT 的汇编代码

**调用共享库函数 printf 的汇编：**

```x86asm
# main 函数中调用 printf
0000000000400530 <main>:
  40530:   48 83 ec 08          sub    $0x8,%rsp
  40534:   be 00 10 60 00       mov    $0x601000,%esi     ← 格式串地址
  40539:   e8 c2 ff ff ff       call   40500 <printf@plt>  ← 调用PLT条目
  4053e:   b8 00 00 00 00       mov    $0x0,%eax
  40543:   48 83 c4 08          add    $0x8,%rsp
  40547:   c3                   ret

# PLT 表
00000000004004f0 <.plt>:
  404f0:   ff 35 12 20 20 00    push   *0x202012(%rip)    ← push GOT[1]
  404f6:   ff 25 14 20 20 00    jmp    *0x202014(%rip)    ← jmp *GOT[2] (resolver)
  404fc:   0f 1f 40 00          nop

0000000000400500 <printf@plt>:
  40500:   ff 25 12 20 20 00    jmp    *0x202012(%rip)    ← jmp *GOT[3]
                                  如果 GOT[3] 未解析，则跳到 40506
  40506:   68 00 00 00 00       push   $0x0               ← push ID=0
  4050b:   e9 e0 ff ff ff       jmp    404f0 <.plt>       ← jmp PLT[0]

0000000000400510 <swap@plt>:
  40510:   ff 25 12 20 20 00    jmp    *0x202012(%rip)    ← jmp *GOT[4]
  40516:   68 01 00 00 00       push   $0x1               ← push ID=1
  4051b:   e9 e0 ff ff ff       jmp    404f0 <.plt>       ← jmp PLT[0]
```

**GOT 表内容（初始状态）：**

| GOT条目 | 初始值 | 含义 |
|---------|--------|------|
| GOT[0] | 0x600e10 | .dynamic 段地址 |
| GOT[1] | 0x7f... | link_map 地址 |
| GOT[2] | 0x7f... | _dl_runtime_resolve 地址 |
| GOT[3] | 0x400506 | → PLT[1]+6 (push $0x0 指令) |
| GOT[4] | 0x400516 | → PLT[2]+6 (push $1 指令) |

**首次调用 printf 时的执行流：**

```
1. main: call 40500 <printf@plt>
2. 40500: jmp *GOT[3]  → GOT[3]=0x400506 → 跳到 40506
3. 40506: push $0x0     → 压入 printf 的重定位ID
4. 4050b: jmp 404f0     → 跳到 PLT[0]
5. 404f0: push *GOT[1]  → 压入 link_map
6. 404f6: jmp *GOT[2]  → 跳到动态链接器
7. 动态链接器解析 printf 地址
8. 修改 GOT[3] = printf 的实际地址
9. 跳转到 printf 执行
```

**后续调用 printf：**

```
1. main: call 40500 <printf@plt>
2. 40500: jmp *GOT[3]  → GOT[3]=printf地址 → 直接跳转
3. printf 执行
```

---

### 第六部分：考试重点预测

**必考知识点（出现概率 > 80%）：**

1. **重定位计算** — 给出重定位前的机器码和地址信息，计算重定位后的值
   - PC相对引用：*refptr = S + A - P
   - 绝对引用：*refptr = S + A

2. **GOT/PLT 工作流程** — 描述首次调用和后续调用的完整流程
   - 首次调用经过 PLT → GOT → push ID → PLT[0] → resolver → 修改GOT → 执行
   - 后续调用直接 PLT → GOT → 执行

3. **强/弱符号规则** — 判断链接是否成功及最终变量值
   - 规则1：多强 → 错误
   - 规则2：一强多弱 → 选强
   - 规则3：多弱 → 选任意

**常考知识点（出现概率 50-80%）：**

4. **ELF文件结构** — 识别各节的功能
5. **编译过程** — 四个阶段及对应工具
6. **静态链接两个步骤** — 符号解析 + 重定位
7. **PIC 的必要性** — 为什么共享库需要位置无关代码
8. **程序加载过程** — execve 到 main 的调用链

**可能考的知识点（出现概率 20-50%）：**

9. **dlopen/dlsym 运行时链接** — 代码填空或功能描述
10. **.bss 的特性** — 不占文件空间，运行时清零
11. **链接视图 vs 执行视图** — 节 vs 段
12. **符号表结构** — 全局/外部/本地符号

**考试题型预测：**
- 选择题：ELF结构、符号类型、编译工具
- 判断题：强/弱符号规则、PIC特性
- 简答题：描述链接过程、GOT/PLT流程
- 综合题：重定位计算（必考）、GOT/PLT分析（必考）

---

### 第七部分：易错点总结

| 序号 | 易错点 | 正确理解 |
|------|--------|----------|
| 1 | .bss 节在目标文件中占空间 | .bss 不占文件空间，只在节头表中记录大小 |
| 2 | 局部变量在符号表中 | 栈上的局部变量不在符号表中，链接器不关心 |
| 3 | 未初始化全局变量是强符号 | 未初始化全局变量是弱符号（编译器放入 .common） |
| 4 | PC相对引用公式：S + A | PC相对引用公式是 S + A - P，要减去P |
| 5 | 绝对引用公式：S + A - P | 绝对引用公式是 S + A，不减P |
| 6 | GOT 在代码段 | GOT 在数据段（可读写），PLT 在代码段（只读可执行） |
| 7 | 延迟绑定在编译时解析 | 延迟绑定在运行时首次调用时解析 |
| 8 | 程序入口点是 main | 入口点是 _start，由 __libc_start_main 调用 main |
| 9 | 静态库复制所有成员 | 链接器只复制被引用的静态库成员 |
| 10 | extern 声明是定义 | extern 只是声明，不产生定义，不分配空间 |
| 11 | 节和段是同一概念 | 节（Section）是链接视图的单位，段（Segment）是执行视图的单位 |
| 12 | PIC 只用于可执行文件 | PIC 主要用于共享库（.so），可执行文件不需要PIC |
| 13 | GOT 初始值为 NULL | GOT 条目初始值指向对应 PLT 条目的 push 指令 |
| 14 | 链接器处理所有变量 | 链接器只处理全局/静态变量，不处理局部自动变量 |
| 15 | 共享库加载地址固定 | 共享库加载地址不固定（ASLR），所以需要PIC |
| 16 | 规则3选第一个弱符号 | 规则3选"任意一个"，结果依赖链接顺序，不确定 |
| 17 | call 指令的偏移是相对于指令开头 | call 的偏移是相对于下一条指令（PC = 指令地址 + 5） |
| 18 | .rodata 可读写 | .rodata 是只读数据，放在只读段中 |

---

### 第八部分：章节总结

**本章核心主线：**

```
源代码(.c) → 预处理(.i) → 编译(.s) → 汇编(.o) → 链接 → 可执行文件
                                                    │
                                              ┌─────┴─────┐
                                              │  静态链接   │
                                              │  符号解析   │
                                              │  重定位     │
                                              └───────────┘
                                                    │
                                              ┌─────┴─────┐
                                              │  动态链接   │
                                              │  共享库(.so)│
                                              │  PIC       │
                                              │  GOT/PLT   │
                                              │  延迟绑定   │
                                              └───────────┘
                                                    │
                                              ┌─────┴─────┐
                                              │  加载执行   │
                                              │  execve    │
                                              │  mmap      │
                                              │  _start    │
                                              │  main()    │
                                              └───────────┘
```

**关键概念回顾：**

1. **编译四阶段**：预处理 → 编译 → 汇编 → 链接
2. **ELF格式**：目标文件的通用格式，包含头、节、符号表、重定位信息
3. **符号解析**：将引用与定义关联，遵循强/弱符号三条规则
4. **重定位**：合并节 + 分配地址 + 修改引用（PC相对 vs 绝对）
5. **动态链接**：共享库 + PIC + GOT/PLT + 延迟绑定
6. **程序加载**：execve → mmap → _start → main

**核心公式：**
- PC相对引用：`*refptr = S + A - P`
- 绝对引用：`*refptr = S + A`

**核心流程：**
- GOT/PLT首次调用：PLT[j] → *GOT[j] → push ID → PLT[0] → push GOT[1] → *GOT[2] → 解析 → 修改GOT[j] → 执行
- GOT/PLT后续调用：PLT[j] → *GOT[j] → 直接执行

---

### 第九部分：模拟考试题

---

#### 一、选择题（10题）

**1.** 以下哪个不是编译过程的阶段？
A. 预处理（Preprocessing）
B. 词法分析（Lexical Analysis）
C. 汇编（Assembly）
D. 链接（Linking）

答案：B。词法分析是编译阶段的子步骤，不是独立的编译过程阶段。编译过程的四个阶段是预处理、编译、汇编、链接。

**2.** ELF文件中，.bss 节的特点是？
A. 存储已初始化的全局变量
B. 存储未初始化的全局变量，不占文件空间
C. 存储只读数据
D. 存储调试信息

答案：B。.bss 存储未初始化或初始化为0的全局/静态变量，在目标文件中不占实际空间。

**3.** 以下哪个是强符号（Strong Symbol）？
A. `int x;`（未初始化全局变量）
B. `static int y;`（静态变量）
C. `int z = 10;`（已初始化全局变量）
D. `extern int w;`（外部声明）

答案：C。已初始化的全局变量和函数定义是强符号。未初始化全局变量是弱符号，extern只是声明不是定义。

**4.** 静态链接的两个步骤依次是？
A. 重定位 → 符号解析
B. 符号解析 → 重定位
C. 编译 → 汇编
D. 预处理 → 编译

答案：B。静态链接先进行符号解析，再进行重定位。

**5.** R_x86_64_PC32 重定位类型的计算公式是？
A. `*refptr = S + A`
B. `*refptr = S + A - P`
C. `*refptr = S - A`
D. `*refptr = S - P`

答案：B。PC相对引用的计算公式是 `*refptr = S + A - P`。

**6.** GOT（Global Offset Table）位于内存的哪个区域？
A. 代码段（只读可执行）
B. 数据段（可读写）
C. 栈
D. 堆

答案：B。GOT 在数据段中，因为需要在运行时被动态链接器修改。

**7.** 延迟绑定（Lazy Binding）的目的是？
A. 减少可执行文件大小
B. 减少程序启动时间
C. 提高函数执行速度
D. 减少内存使用

答案：B。延迟绑定将函数地址解析推迟到首次调用时，减少启动时需要解析的函数数量。

**8.** 程序的入口点是？
A. main()
B. _start
C. __libc_start_main
D. init()

答案：B。程序入口点是 _start，它调用 __libc_start_main，后者再调用 main。

**9.** PIC（Position-Independent Code）主要用于？
A. 静态库
B. 可执行文件
C. 共享库（.so）
D. 目标文件（.o）

答案：C。PIC 主要用于共享库，使得库代码可以被加载到任意地址而无需修改代码段。

**10.** 以下哪个命令用于查看目标文件的重定位条目？
A. `nm`
B. `readelf -h`
C. `objdump -r`
D. `ldd`

答案：C。`objdump -r` 显示重定位条目。nm 显示符号表，readelf -h 显示ELF头，ldd 显示共享库依赖。

---

#### 二、判断题（5题）

**1.** 链接器需要处理C函数中的局部（自动）变量。

答案：错误。局部变量存储在栈上，在运行时分配，链接器只关心全局和静态变量。

**2.** 在多个弱符号同名的情况下，链接器选择其中任意一个，结果是不确定的。

答案：正确。规则3：多个弱符号同名时，链接器选择任意一个，结果取决于链接顺序。

**3.** PLT（Procedure Linkage Table）位于数据段中，因为需要在运行时被修改。

答案：错误。PLT 位于代码段中（只读可执行），GOT 位于数据段中（可读写）。

**4.** .rodata 节中的数据在程序运行时可以被修改。

答案：错误。.rodata 是只读数据节，存储在只读段中，运行时不可修改。

**5.** 静态链接时，链接器会将静态库（.a）中所有目标文件都复制到可执行文件中。

答案：错误。链接器只复制被引用的静态库成员（.o文件），未引用的不会被复制。

---

#### 三、简答题（5题）

**1.** 简述编译的四个阶段，并说明每个阶段的输入和输出。

答案：
（1）预处理：输入 .c 文件，输出 .i 文件。工作包括宏展开、#include 插入、条件编译、删除注释。
（2）编译：输入 .i 文件，输出 .s 文件。将预处理后的C代码翻译为汇编代码。
（3）汇编：输入 .s 文件，输出 .o 文件。将汇编指令翻译为机器码，生成可重定位目标文件。
（4）链接：输入 .o 文件和库文件，输出可执行文件。进行符号解析和重定位。

**2.** 解释强符号和弱符号的区别，并说明链接器的三条解析规则。

答案：
强符号是函数定义或已初始化的全局变量；弱符号是未初始化的全局变量。
三条规则：
（1）不允许多个强符号同名定义 → 链接错误。
（2）一个强符号和多个弱符号同名 → 选择强符号。
（3）多个弱符号同名 → 选择任意一个。

**3.** 为什么共享库需要使用PIC（位置无关代码）？

答案：
因为共享库可能被加载到不同进程的不同虚拟地址（ASLR）。如果不使用PIC，代码中包含绝对地址，加载到不同地址后这些地址就会失效。PIC 通过 GOT 间接引用全局数据，通过 PLT 间接调用函数，使得代码段中的所有引用都是相对偏移，不依赖绝对地址。这样代码段可以被多个进程共享，即使加载地址不同。

**4.** 描述延迟绑定（Lazy Binding）的首次调用和后续调用流程。

答案：
首次调用：代码调用 PLT[j] → jmp *GOT[j]（GOT[j]初始指向PLT[j]的下一条指令）→ push ID → jmp PLT[0] → push GOT[1] → jmp *GOT[2]（动态链接器）→ 解析函数地址 → 修改 GOT[j] 为真实地址 → 跳转执行。
后续调用：代码调用 PLT[j] → jmp *GOT[j]（GOT[j]已是真实地址）→ 直接跳转执行。

**5.** 描述从 shell 执行程序到 main 函数开始执行的完整过程。

答案：
（1）shell 调用 fork() 创建子进程。
（2）子进程调用 execve()，指定可执行文件路径。
（3）加载器验证 ELF 文件，读取程序头表。
（4）使用 mmap() 将可执行文件的段映射到虚拟地址空间。
（5）为 .bss 分配匿名内存并清零。
（6）初始化栈，将参数和环境变量压入栈。
（7）设置 PC 指向 _start（ELF头中的入口点）。
（8）_start 调用 __libc_start_main()。
（9）__libc_start_main() 初始化环境，调用 .init 段的初始化函数。
（10）__libc_start_main() 调用 main(argc, argv, envp)。

---

#### 四、综合题（2题）

---

**综合题1：重定位计算题**

已知以下两个源文件：

```c
/* main.c */
int buf[2] = {1, 2};
int *bufp0 = &buf[0];
extern int *bufp1;
void swap();
int main() {
    swap();
    return 0;
}
```

```c
/* swap.c */
extern int buf[];
extern int *bufp0;
int *bufp1;
void swap() {
    int temp;
    temp = buf[0]; buf[0] = buf[1]; buf[1] = temp;
    bufp1 = &buf[1];
    bufp0 = &buf[0];
}
```

编译后，使用 `objdump -r main.o` 得到以下重定位信息：

```
RELOCATION RECORDS FOR [.text]:
OFFSET           TYPE              VALUE
0000000000000005 R_X86_64_PC32     swap-0x0000000000000004

RELOCATION RECORDS FOR [.data]:
OFFSET           TYPE              VALUE
0000000000000008 R_X86_64_32       buf
```

链接器分配的地址如下：
- .text 段起始地址：0x400500
- .data 段起始地址：0x601020
- main 函数在 .text 段偏移 0，地址为 0x400500
- swap 函数在 .text 段偏移 0x20，地址为 0x400520
- buf 在 .data 段偏移 0，地址为 0x601020
- bufp0 在 .data 段偏移 8，地址为 0x601028

重定位前 main.o 的 .text 段中 offset 0x05 处的值为 0xFFFFFFFC（即 -4）。
重定位前 main.o 的 .data 段中 offset 0x08 处的值为 0x0000000000000000。

**问题：**
（1）计算 .text 段中 offset 0x05 处重定位后的值（用十六进制表示）。
（2）计算 .data 段中 offset 0x08 处重定位后的值（用十六进制表示）。
（3）写出重定位后 call swap 指令的完整机器码（假设 call 指令操作码为 e8）。

**解答：**

（1）这是 R_X86_64_PC32 类型的重定位（PC相对引用）。

公式：`*refptr = S + A - P`

其中：
- S = ADDR(swap) = 0x400520
- A = -4（当前值 0xFFFFFFFC 的有符号值）
- P = 重定位位置的运行时地址 = 0x400500 + 0x05 = 0x400505

计算：
*refptr = 0x400520 + (-4) - 0x400505
        = 0x40051C - 0x400505
        = 0x17

重定位后的值为 0x00000017（32位）。

（2）这是 R_X86_64_32 类型的重定位（绝对引用）。

公式：`*refptr = S + A`

其中：
- S = ADDR(buf) = 0x601020
- A = 0

计算：
*refptr = 0x601020 + 0 = 0x601020

重定位后的值为 0x00601020（32位，注意R_x86_64_32是32位绝对地址）。

（3）call swap 的机器码：
- 操作码：e8
- 偏移量：17 00 00 00（小端序）

完整机器码：e8 17 00 00 00

---

**综合题2：GOT/PLT 分析题**

某程序调用了共享库 libc.so 中的 printf 和 malloc 函数。已知以下信息：

PLT 表：
```
PLT[0]: push *GOT[1]; jmp *GOT[2]
PLT[1]: jmp *GOT[3]; push 0; jmp PLT[0]    ← printf@plt
PLT[2]: jmp *GOT[4]; push 1; jmp PLT[0]    ← malloc@plt
```

GOT 表（初始状态）：
```
GOT[0]: 0x600e10  (.dynamic 段地址)
GOT[1]: 0x7fff1234 (link_map 地址)
GOT[2]: 0x7fff5678 (_dl_runtime_resolve 地址)
GOT[3]: 0x401006   (指向 PLT[1]+6，即 push 0 指令)
GOT[4]: 0x401016   (指向 PLT[2]+6，即 push 1 指令)
```

PLT 条目的地址：
```
PLT[0]: 0x401000
PLT[1]: 0x401005 (printf@plt)
PLT[2]: 0x401015 (malloc@plt)
```

**问题：**
（1）描述程序首次调用 printf 时的完整执行流程（从 main 中的 call 指令开始）。
（2）首次调用 printf 完成后，GOT[3] 的值变为什么？
（3）描述后续调用 printf 时的执行流程。
（4）如果程序从未调用 malloc，GOT[4] 的值会改变吗？为什么？

**解答：**

（1）首次调用 printf 的完整流程：

步骤1：main 函数执行 `call printf@plt`，跳转到 PLT[1]（地址 0x401005）。

步骤2：PLT[1] 执行 `jmp *GOT[3]`。GOT[3] 的值为 0x401006（指向 PLT[1] 中的 push 0 指令），所以跳转到 0x401006。

步骤3：执行 `push 0`，将 printf 的重定位 ID（0）压入栈。

步骤4：执行 `jmp PLT[0]`，跳转到 0x401000。

步骤5：PLT[0] 执行 `push *GOT[1]`，将 link_map（0x7fff1234）压入栈。

步骤6：PLT[0] 执行 `jmp *GOT[2]`，跳转到动态链接器 _dl_runtime_resolve（地址 0x7fff5678）。

步骤7：动态链接器根据 link_map 和重定位 ID（0），查找 printf 在 libc.so 中的实际地址（假设为 0x7ffff0a0）。

步骤8：动态链接器将 GOT[3] 修改为 printf 的实际地址（0x7ffff0a0）。

步骤9：动态链接器跳转到 printf 执行。

（2）首次调用 printf 完成后，GOT[3] 的值变为 printf 在 libc.so 中的实际地址（如 0x7ffff0a0）。

（3）后续调用 printf 的流程：

步骤1：main 函数执行 `call printf@plt`，跳转到 PLT[1]（地址 0x401005）。

步骤2：PLT[1] 执行 `jmp *GOT[3]`。此时 GOT[3] 已是 printf 的实际地址（0x7ffff0a0），直接跳转到 printf。

步骤3：printf 执行。

后续调用只需经过 PLT 和 GOT 一次间接跳转，无需经过动态链接器。

（4）不会改变。因为延迟绑定（Lazy Binding）只在函数首次被调用时才解析其地址。如果 malloc 从未被调用，动态链接器就不会解析它的地址，GOT[4] 始终保持初始值 0x401016（指向 PLT[2]+6 的 push 1 指令）。

---

### 第十部分：考前速记版

```
【编译四阶段】
.c → [cpp预处理] → .i → [cc1编译] → .s → [as汇编] → .o → [ld链接] → 可执行文件

【目标文件三格式】
可重定位(.o) | 可执行 | 共享(.so)

【ELF核心节】
.text=代码  .data=已初始化数据  .bss=未初始化数据(不占文件)
.rodata=只读数据  .symtab=符号表  .strtab=字符串表
.rel.text/.rel.data=重定位信息

【符号三类】
全局(非static定义) | 外部(extern引用) | 本地(static)

【强/弱符号】
强=函数定义+已初始化全局变量 | 弱=未初始化全局变量
规则1: 多强→错误 | 规则2: 一强多弱→选强 | 规则3: 多弱→选任意

【静态链接两步】
Step1 符号解析: 引用↔定义关联
Step2 重定位: 合并节→分配地址→修改引用

【重定位公式】★★★
PC相对: *refptr = S + A - P
绝对:   *refptr = S + A
(S=符号地址, A=当前值, P=重定位位置地址)

【动态链接】
共享库(.so) | PIC(位置无关代码) | GOT(数据段) | PLT(代码段)

【延迟绑定流程】★★★
首次: PLT[j]→*GOT[j]→push ID→PLT[0]→push GOT[1]→*GOT[2](resolver)→解析→改GOT[j]→执行
后续: PLT[j]→*GOT[j]→直接执行

【程序加载】
fork→execve→mmap段→.bss清零→设栈→PC=_start→__libc_start_main→main

【常用命令】
gcc -c: 编译为目标文件 | gcc -shared -fPIC: 编译共享库
ar rcs: 创建静态库 | objdump -r: 查看重定位 | objdump -d: 反汇编
readelf -h: ELF头 | readelf -S: 节头 | readelf -l: 程序头
nm: 符号表 | ldd: 共享库依赖

【关键区别】
节(Section) vs 段(Segment): 节用于链接，段用于加载
链接视图 vs 执行视图: 节组织 vs 段组织
GOT(数据段,可改) vs PLT(代码段,可共享)
编译时链接 vs 加载时链接 vs 运行时链接(dlopen)
```

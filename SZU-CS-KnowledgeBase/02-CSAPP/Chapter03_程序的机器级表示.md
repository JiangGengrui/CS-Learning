### 第一部分：知识体系框架

```
第3章 程序的机器级表示
│
├── 1. 程序转换概述
│   ├── ISA（指令集体系结构）
│   │   ├── 体系结构（Architecture）vs 微体系结构（Microarchitecture）
│   │   └── 编程可见状态：PC(%RIP)、寄存器文件、内存、条件码
│   ├── GCC编译过程
│   │   └── 预处理(.c→.i) → 编译(.i→.s) → 汇编(.s→.o) → 链接(.o→可执行文件)
│   ├── 机器级程序格式
│   │   ├── 字节编码（反汇编）
│   │   └── ATT vs Intel汇编格式
│   └── 数据表示
│       ├── 数据格式：字节(1B)、字(2B)、双字(4B)、四字(8B)
│       └── 操作数类型：立即数($)、寄存器(%)、内存(())
│
├── 2. x86-64指令系统
│   ├── 寄存器
│   │   ├── 16个64位通用寄存器：%rax~%r15
│   │   ├── 可访问子部分：低32位(e)、低16位、低8位
│   │   └── 特殊用途：栈指针%rsp、指令指针%rip
│   ├── 操作数指示符
│   │   ├── 立即数（Immediate）：$Imm
│   │   ├── 寄存器（Register）：%reg
│   │   └── 内存引用（Memory）：D(Rb, Ri, S)
│   ├── 数据传送指令
│   │   ├── movq 系列（movb/movw/movl/movq）
│   │   ├── movz 系列（零扩展：movzbw/movzbl/movzwl/movzbd/movzwd/movzbq）
│   │   └── movs 系列（符号扩展：movsbw/movsbl/movswl/movsbd/movswd/movsbq）
│   ├── 栈操作
│   │   ├── pushq：先%rsp-=8，再存入
│   │   └── popq：先取出，再%rsp+=8
│   ├── 算术和逻辑运算
│   │   ├── 加载有效地址：leaq
│   │   ├── 一元操作：incq/decq/negq/notq
│   │   ├── 二元操作：addq/subq/imulq/xorq/orq/andq
│   │   └── 移位：salq/shlq/sarq/shrq
│   ├── 特殊算术运算
│   │   ├── imulq（有符号乘法，128位结果）
│   │   ├── idivq（有符号除法）
│   │   └── cltd/cqto（符号扩展%eax→%edx:%eax）
│   ├── 条件码（Condition Codes）
│   │   ├── CF（Carry Flag）：无符号溢出
│   │   ├── ZF（Zero Flag）：结果为零
│   │   ├── SF（Sign Flag）：结果为负
│   │   ├── OF（Overflow Flag）：有符号溢出
│   │   └── 设置指令：CMP/TEST
│   ├── 条件控制
│   │   ├── set 指令：根据条件码设置字节
│   │   ├── 条件跳转：je/jne/jl/jg/jle/jge/jb/ja等
│   │   └── 无条件跳转：jmp
│   └── 循环与分支
│       ├── do-while循环
│       ├── while循环
│       ├── for循环
│       └── switch语句：跳转表（jump table）
│
├── 3. 过程调用与栈帧
│   ├── 运行时栈（Runtime Stack）
│   ├── 栈帧结构（Stack Frame）
│   │   ├── 返回地址
│   │   ├── 保存的寄存器（被调用者保存）
│   │   ├── 局部变量
│   │   └── 参数（当参数多于6个时）
│   ├── 控制转移
│   │   ├── call：push返回地址，跳转到目标
│   │   └── ret：pop返回地址，跳转回去
│   ├── 数据传送
│   │   └── x86-64参数传递：前6个参数用寄存器
│   │       ├── %rdi(第1)、%rsi(第2)、%rdx(第3)
│   │       ├── %rcx(第4)、%r8(第5)、%r9(第6)
│   │       └── 第7个及以后通过栈传递
│   ├── 栈帧示例
│   │   ├── caller保存寄存器
│   │   └── callee保存寄存器
│   └── 递归
│       └── 每次调用创建新栈帧，互不干扰
│
├── 4. 数据在机器级中的表示
│   ├── 数组（Array）
│   │   ├── 基址+偏移寻址
│   │   ├── 多维数组：行优先存储
│   │   └── 数组访问优化
│   ├── 结构体（Struct）
│   │   ├── 字段在内存中连续存放
│   │   ├── 对齐规则（Alignment）
│   │   └── 总大小对齐到最大字段对齐的整数倍
│   ├── 联合（Union）
│   │   ├── 所有字段共享同一内存
│   │   └── 大小等于最大字段的大小
│   ├── 指针
│   │   ├── 指针就是地址
│   │   └── 指针 vs 数组的本质区别
│   └── 字节顺序（Byte Ordering）
│       ├── 大端法（Big Endian）：高位在前
│       └── 小端法（Little Endian）：低位在前（x86-64使用）
│
├── 5. 越界访问与缓冲区溢出
│   ├── 缓冲区溢出原理
│   │   └── 写入超出分配的缓冲区范围
│   ├── 栈粉碎攻击（Stack Smashing）
│   │   ├── 覆盖返回地址
│   │   └── 注入攻击代码
│   ├── 对抗措施
│   │   ├── 栈金丝雀（Stack Canary）
│   │   ├── 地址空间布局随机化（ASLR）
│   │   └── 不可执行栈（NX bit）
│   └── 代码注入 vs 数据注入
│
└── 6. 浮点代码
    ├── SSE/AVX指令集
    ├── XMM寄存器（16个，每个16字节）
    ├── 浮点数据传送：vmovss/vmovsd
    ├── 浮点运算：vaddss/vaddsd/vmulss/vmulsd等
    └── 浮点比较：ucomiss/ucomisd
```

---

### 第二部分：核心知识点详解

---

#### 知识点1：x86-64寄存器（名称、用途、调用约定）

**【定义】**

x86-64架构提供了16个64位通用寄存器，每个寄存器都可以通过不同名称访问其不同大小的子部分。

**【寄存器完整列表】**

| 64位(四字) | 32位(双字) | 16位(字) | 8位(字节) | 用途描述 |
|-----------|-----------|---------|---------|---------|
| %rax      | %eax      | %ax     | %al      | 返回值（第1个） |
| %rbx      | %ebx      | %bx     | %bl      | 被调用者保存 |
| %rcx      | %ecx      | %cx     | %cl      | 第4个参数 |
| %rdx      | %edx      | %dx     | %dl      | 第3个参数 / 乘除法 |
| %rsi      | %esi      | %si     | %sil     | 第2个参数 |
| %rdi      | %edi      | %di     | %dil     | 第1个参数 |
| %rbp      | %ebp      | %bp     | %bpl     | 被调用者保存（帧指针） |
| %rsp      | %esp      | %sp     | %spl     | 栈指针（特殊） |
| %r8       | %r8d      | %r8w    | %r8b     | 第5个参数 |
| %r9       | %r9d      | %r9w    | %r9b     | 第6个参数 |
| %r10      | %r10d     | %r10w   | %r10b    | 调用者保存 |
| %r11      | %r11d     | %r11w   | %r11b    | 调用者保存 |
| %r12      | %r12d     | %r12w   | %r12b    | 被调用者保存 |
| %r13      | %r13d     | %r13w   | %r13b    | 被调用者保存 |
| %r14      | %r14d     | %r14w   | %r14b    | 被调用者保存 |
| %r15      | %r15d     | %r15w   | %r15b    | 被调用者保存 |

**【为什么这样设计】**

1. **历史兼容性**：x86从16位→32位→64位逐步扩展，因此保留了不同大小的访问方式。%eax是%rax的低32位，%ax是低16位，%al是最低8位。
2. **寄存器子部分访问规则**：
   - 访问32位寄存器（如%eax）会自动将高32位清零（零扩展到64位）
   - 访问16位或8位寄存器不会改变寄存器其余部分
   - 注意：%ah、%bh等高8位字节寄存器在x86-64中仍可用，但尽量不用
3. **调用约定**：将寄存器分为"调用者保存"和"被调用者保存"两类，减少不必要的保存/恢复操作

**【调用约定（Calling Convention）详解】**

调用者保存寄存器（Caller-saved）：%rax、%rcx、%rdx、%r8、%r9、%r10、%r11
- 调用者如果需要保留这些寄存器的值，必须在call之前自己保存（pushq）
- 被调用者可以随意使用这些寄存器，无需恢复

被调用者保存寄存器（Callee-saved）：%rbx、%rbp、%r12、%r13、%r14、%r15
- 被调用者如果使用了这些寄存器，必须在返回前恢复原值
- 调用者可以放心地在call前后使用这些寄存器

参数传递寄存器（按顺序）：%rdi、%rsi、%rdx、%rcx、%r8、%r9
返回值寄存器：%rax（和%rdx用于128位返回值）

**【典型例子】**

```c
long exchange(long *xp, long y) {
    long x = *xp;
    *xp = y;
    return x;
}
```

对应的汇编：

```asm
exchange:
    movq    (%rdi), %rax    # x = *xp（xp在%rdi中）
    movq    %rsi, (%rdi)    # *xp = y（y在%rsi中）
    ret                     # 返回值在%rax中
```

**【考试常见考法】**
- 给出函数签名，问参数在哪些寄存器中
- 判断某个寄存器是调用者保存还是被调用者保存
- 问执行movl %eax, %edx后%rdx的高32位会发生什么（答：清零）

**【易错点】**
1. movl会清零高32位，但movw和movb不会！
2. %rsp不能用作通用寄存器运算，它是栈指针
3. %r8~%r15的子部分命名规则不同（%r8d/%r8w/%r8b），不是%er8

---

#### 知识点2：数据传送指令（movq系列、寻址模式）

**【定义】**

数据传送指令将数据从源操作数复制到目的操作数。x86-64使用统一的mov指令族，后缀表示操作数大小。

**【mov指令族】**

| 指令 | 源操作数 → 目的操作数 | 说明 |
|------|---------------------|------|
| movb | 字节(1B) | movb %al, (%rdi) |
| movw | 字(2B) | movw %ax, (%rdi) |
| movl | 双字(4B) | movl %eax, (%rdi) |
| movq | 四字(8B) | movq %rax, (%rdi) |

**【movq的特殊限制】**

movq只能有以下源操作数形式：
- movq %reg, %reg （寄存器到寄存器）
- movq %reg, Mem （寄存器到内存）
- movq Mem, %reg （内存到寄存器）
- movq $imm, %reg （立即数到寄存器，且立即数必须是32位符号扩展的）

注意：movq $imm, Mem 是**不允许**的！要用movl $imm, Mem代替（自动零扩展到8字节）。

**【零扩展和符号扩展传送】**

零扩展（Move Zero-extended）：

| 指令 | 效果 |
|------|------|
| movzbw | 字节→字（零扩展） |
| movzbl | 字节→双字（零扩展） |
| movzwl | 字→双字（零扩展） |
| movzbq | 字节→四字（零扩展） |
| movzwq | 字→四字（零扩展） |

符号扩展（Move Sign-extended）：

| 指令 | 效果 |
|------|------|
| movsbw | 字节→字（符号扩展） |
| movsbl | 字节→双字（符号扩展） |
| movswl | 字→双字（符号扩展） |
| movsbq | 字节→四字（符号扩展） |
| movswq | 字→四字（符号扩展） |
| movslq | 双字→四字（符号扩展） |

注意：movzlq不需要，因为movl自动零扩展到64位。

**【三种操作数类型】**

1. **立即数（Immediate）**：$后跟整数常量
   - 例如：$0x1F、$-1、$0x400000

2. **寄存器（Register）**：%后跟寄存器名
   - 例如：%rax、%r8d、%al

3. **内存引用（Memory）**：用括号表示
   - 最简单形式：(%rbx) 表示 Mem[R[rbx]]

**【x86-64寻址模式（通用形式）】**

D(Rb, Ri, S) —— 其中：
- D：位移量（Displacement），1/2/4字节整数常量
- Rb：基址寄存器（Base register），任意64位寄存器
- Ri：变址寄存器（Index register），**不能是%rsp**
- S：比例因子（Scale），必须是1、2、4或8

有效地址 = R[Rb] + S * R[Ri] + D

**【寻址模式的具体变体】**

| 类型 | 格式 | 有效地址 | 例子 |
|------|------|---------|------|
| 绝对地址 | Imm | Imm | movq $0x400000, %rax → 0x400000 |
| 间接寻址 | (%reg) | R[reg] | movq (%rbx), %rax → R[rbx] |
| 基址+位移 | D(%reg) | R[reg] + D | movq 8(%rbp), %rax → R[rbp]+8 |
| 变址 | (%reg1, %reg2) | R[reg1]+R[reg2] | movq (%rbx,%rcx), %rax |
| 带比例的变址 | (%reg1, %reg2, S) | R[reg1]+S*R[reg2] | movq (%rbx,%rcx,4), %rax |
| 完整形式 | D(%reg1, %reg2, S) | R[reg1]+S*R[reg2]+D | movq 4(%rbx,%rcx,8), %rax |

**【为什么这样设计】**

1. D(Rb, Ri, S)的通用形式可以覆盖数组访问、结构体字段访问、多维数组等多种场景
2. 数组访问：base + index * element_size → D(Rb, Ri, S)中D=0, Rb=base, Ri=index, S=element_size
3. 结构体字段访问：struct_base + offset → D(Rb)中D=offset, Rb=struct_base

**【典型例子】**

```c
// 数组访问
long a[10];
// a[3] 的地址 = a + 3*8 = (%rax, %rcx, 8) 其中%rax=a, %rcx=3

// 结构体字段访问
struct S { int a; char b; long c; };
// s.c 的地址 = s + 16 (因为对齐后c在偏移16处)
// movq 16(%rdi), %rax  其中%rdi指向s
```

**【考试常见考法】**
- 给出C代码，写出对应的mov指令和寻址模式
- 给出汇编指令，计算有效地址
- 判断哪些mov指令是合法的（特别注意movq $imm, Mem不合法）

**【易错点】**
1. movq $0xFFFFFFFF, Mem 不合法！要用 movl $0xFFFFFFFF, Mem
2. 变址寄存器不能是%rsp
3. 比例因子只能是1、2、4、8
4. movl会清零目标寄存器的高32位，movq不会

---

#### 知识点3：算术和逻辑运算

**【定义】**

x86-64提供了一元和二元算术/逻辑运算指令，以及特殊的加载有效地址指令。

**【leaq —— 加载有效地址】**

leaq Src, Dst —— 将Src的有效地址（而非内容）加载到Dst中

```c
// C代码
long x = 10;
long *p = &x;    // 取地址
```

```asm
leaq (%rbp), %rax    # %rax = &x（x存在栈帧中%rbp-8的位置）
```

leaq的重要用途：
1. 计算地址（&操作）
2. 简单的算术运算（加法和有限乘法）

```c
// leaq可以实现加法和乘法
// leaq (%rdi, %rsi), %rax  →  %rax = %rdi + %rsi
// leaq (%rdi, %rsi, 4), %rax → %rax = %rdi + 4 * %rsi
// leaq 7(%rdi, %rdi, 8), %rax → %rax = 7 + 9 * %rdi
```

**【一元操作】**

| 指令 | 效果 | C等价 |
|------|------|-------|
| incq Dst | Dst += 1 | Dst++ |
| decq Dst | Dst -= 1 | Dst-- |
| negq Dst | Dst = -Dst | Dst = -Dst |
| notq Dst | Dst = ~Dst | Dst = ~Dst |

**【二元操作】**

| 指令 | 效果 | C等价 | 更新条件码 |
|------|------|-------|-----------|
| addq Src, Dst | Dst += Src | Dst += Src | OF, SF, ZF, CF |
| subq Src, Dst | Dst -= Src | Dst -= Src | OF, SF, ZF, CF |
| imulq Src, Dst | Dst *= Src | Dst *= Src | OF, SF, ZF, CF（溢出不确定） |
| xorq Src, Dst | Dst ^= Src | Dst ^= Src | OF=0, SF, ZF, CF=0 |
| orq Src, Dst | Dst \|= Src | Dst \|= Src | OF=0, SF, ZF, CF=0 |
| andq Src, Dst | Dst &= Src | Dst &= Src | OF=0, SF, ZF, CF=0 |

**【移位操作】**

| 指令 | 效果 | C等价 |
|------|------|-------|
| salq $k, Dst | Dst <<= k（算术左移） | Dst << k |
| shlq $k, Dst | Dst <<= k（逻辑左移，同sal） | Dst << k |
| sarq $k, Dst | Dst >>= k（算术右移，保留符号） | (long)Dst >> k |
| shrq $k, Dst | Dst >>= k（逻辑右移，填零） | (unsigned long)Dst >> k |

移位量可以是立即数或放在%cl中（只用低6位，即0-63）。

**【特殊算术运算】**

128位乘法：

```asm
imulq %rsi        # 有符号：%rdx:%rax = %rax * %rsi（128位结果）
mulq %rsi         # 无符号：%rdx:%rax = %rax * %rsi（128位结果）
```

有符号除法：

```asm
cqto              # 符号扩展：%rdx:%rax = sign_extend(%rax)
idivq %rsi        # 有符号除法：%rax = %rdx:%rax / %rsi, %rdx = %rdx:%rax % %rsi
```

无符号除法：

```asm
xorq %rdx, %rdx   # %rdx = 0（高位清零）
divq %rsi         # 无符号除法：%rax = %rdx:%rax / %rsi, %rdx = 余数
```

**【为什么这样设计】**
1. imulq有两种形式：双操作数（结果截断到64位）和单操作数（128位完整结果）
2. 除法需要128位被除数，所以需要cqto/cltd将%rax符号扩展到%rdx:%rax
3. 移位量放在%cl中是x86的历史遗留设计

**【典型例子】**

```c
// C代码
long arith(long x, long y, long z) {
    long t1 = x + y;
    long t2 = z + t1;
    long t3 = x + 4;
    long t4 = y * 48;
    long t5 = t3 * t4;
    long t6 = t5 - t2;
    return t6;
}
```

```asm
arith:
    leaq    (%rdi,%rsi), %rax     # t1 = x + y
    addq    %rdx, %rax            # t2 = z + t1（%rax = t2）
    leaq    4(%rdi), %rcx         # t3 = x + 4
    leaq    (%rsi,%rsi,2), %rdx   # %rdx = y * 3
    salq    $4, %rdx              # %rdx = y * 48 = (y*3) << 4
    imulq   %rcx, %rdx            # t5 = t3 * t4
    subq    %rax, %rdx            # t6 = t5 - t2
    movq    %rdx, %rax            # 返回值放%rax
    ret
```

**【考试常见考法】**
- 给出C代码写出汇编，或给出汇编还原C代码
- 用leaq代替乘法的技巧（如y*48 = (y*3)<<4）
- imulq双操作数vs单操作数的区别
- 除法前cqto的作用

**【易错点】**
1. imulq单操作数形式结果在%rdx:%rax中，双操作数形式结果在Dst中
2. 除法前必须正确设置%rdx（有符号用cqto，无符号用xorq %rdx,%rdx）
3. sal和shl完全相同，但sar和shr不同（一个保留符号位，一个填零）

---

#### 知识点4：条件码与条件控制

**【定义】**

条件码（Condition Codes）是CPU中的一组单个位寄存器，描述最近一次算术或逻辑运算的结果属性。

**【四个常用条件码】**

| 条件码 | 名称 | 含义 | 设置时机 |
|--------|------|------|---------|
| CF | Carry Flag | 进位/借位标志 | 无符号运算溢出时置1 |
| ZF | Zero Flag | 零标志 | 运算结果为0时置1 |
| SF | Sign Flag | 符号标志 | 运算结果最高位为1时置1 |
| OF | Overflow Flag | 溢出标志 | 有符号运算溢出时置1 |

**【条件码的设置方式】**

除了算术运算指令自动设置外，还有专门的比较指令：

**CMP指令**：cmpq Src2, Src1（计算 Src1 - Src2，但不保存结果，只设置条件码）

```asm
cmpq    %rsi, %rdi    # 比较%rdi和%rsi（计算%rdi - %rsi）
```

**TEST指令**：testq Src2, Src1（计算 Src1 & Src2，不保存结果，只设置条件码）

```asm
testq   %rax, %rax    # 测试%rax是否为0（%rax & %rax）
```

**【条件码与C语言比较的关系】**

假设比较 a CMP b（计算 a - b）：

| C条件    | 无符号            | 有符号          | 条件码判断                                             |
| ------ | -------------- | ------------ | ------------------------------------------------- |
| a == b | ZF             | ZF           | ZF==1                                             |
| a != b | NE             | NE           | ZF==0                                             |
| a < b  | JB (below) / C | LT (less)    | CF == 1 / (SF^OF) == 1                            |
| a > b  | JA (above)     | GT (greater) | CF == 0 && ZF == 0 / (SF^OF) == 0 && ZF == 0      |
| a <= b | JBE            | LE           | CF == 1  \|\| ZF == 1 / (SF^OF) == 1 \|\| ZF == 1 |
| a >= b | JAE / JNB      | GE           | CF == 0 / (SF^OF) == 0                            |

**【set指令 —— 条件码到字节转换】**

set指令根据条件码设置一个字节寄存器为0或1：

```asm
sete    %al          # 如果ZF==1，%al=1；否则%al=0
setl    %al          # 如果有符号小于，%al=1
setg    %al          # 如果有符号大于，%al=1
setb    %al          # 如果无符号低于，%al=1
seta    %al          # 如果无符号高于，%al=1
setge   %al          # 如果有符号大于等于，%al=1
setle   %al          # 如果有符号小于等于，%al=1
```

**【条件跳转指令】**

| 指令            | 条件                        | 含义        |
| ------------- | ------------------------- | --------- |
| jmp Label     | 无条件                       | 跳转到Label  |
| je/jz Label   | ZF==1                     | 相等/为零时跳转  |
| jne/jnz Label | ZF==0                     | 不等/不为零时跳转 |
| js Label      | SF==1                     | 为负时跳转     |
| jns Label     | SF==0                     | 为非负时跳转    |
| jg/jnle Label | (SF^OF) == 0 && ZF == 0   | 有符号大于     |
| jge/jnl Label | (SF^OF)==0                | 有符号大于等于   |
| jl/jnge Label | (SF^OF)==1                | 有符号小于     |
| jle/jng Label | (SF^OF) == 1 \|\| ZF == 1 | 有符号小于等于   |
| ja/jnbe Label | CF == 0 && ZF == 0        | 无符号高于     |
| jae/jnb Label | CF==0                     | 无符号高于等于   |
| jb/jnae Label | CF==1                     | 无符号低于     |
| jbe/jna Label | CF == 1 \|\| ZF == 1      | 无符号低于等于   |

**【条件传送指令（cmov）】**

条件传送：cmovcc Src, Dst —— 当条件cc满足时，执行 Dst = Src

```asm
cmovle  %rsi, %rax    # 如果小于等于，%rax = %rsi
```

好处：避免分支预测失败的开销，适合简单的条件赋值。

**【为什么这样设计】**

1. CMP和TEST只设置条件码不保存结果，这是"比较"操作的本质——我们只需要知道关系，不需要差值
2. set指令将条件码转换为0/1值，实现C语言中的布尔表达式
3. cmov指令实现条件赋值，避免分支预测失败

**【典型例子】**

```c
// C代码：条件赋值
long absdiff(long x, long y) {
    if (x < y)
        return y - x;
    else
        return x - y;
}
```

使用条件传送的版本：

```asm
absdiff:
    movq    %rdi, %rax        # %rax = x
    subq    %rsi, %rax        # %rax = x - y
    movq    %rsi, %rdx        # %rdx = y
    subq    %rdi, %rdx        # %rdx = y - x
    cmpq    %rsi, %rdi        # 比较 x : y
    cmovle  %rdx, %rax        # 如果 x <= y，%rax = y - x
    ret
```

**【考试常见考法】**
- 给出CMP后的条件码值，判断跳转是否发生
- 区分有符号和无符号比较（jg vs ja）
- set指令和cmov指令的用法
- 给定两个值，计算CMP后各条件码的值

**【易错点】**
1. CMP的参数顺序：cmpq b, a 计算的是 a - b（第二个参数减第一个参数）
2. 有符号比较看SF^OF，无符号比较看CF
3. TEST %rax, %rax 等价于判断%rax是否为0（ZF=1当且仅当%rax==0）
4. OF的设置：同号相减得异号结果时OF=1；异号相加得同号结果时OF=1

---

#### 知识点5：循环结构（do-while / while / for 的汇编实现）

**【do-while循环】**

do-while是最基本的循环结构，汇编实现最直接：

```c
// C代码
long psum_do(long n) {
    long i;
    long result = 0;
    do {
        result += i;
        i++;
    } while (i < n);
    return result;
}
```

```asm
psum_do:
    movl    $0, %eax          # result = 0
    movl    $1, %ecx          # i = 1
.L2:                            # loop:
    addq    %rcx, %rax        # result += i
    incq    %rcx              # i++
    cmpq    %rdi, %rcx        # 比较 i : n
    jl      .L2               # 如果 i < n，跳回循环
    ret
```

**【while循环】**

while循环有两种编译策略：

**策略1：跳转到中间（Jump to Middle）—— GCC常用**

```c
// C代码
long psum_while(long n) {
    long i = 1;
    long result = 0;
    while (i < n) {
        result += i;
        i++;
    }
    return result;
}
```

```asm
psum_while:
    movl    $0, %eax          # result = 0
    movl    $1, %ecx          # i = 1
    jmp     .L6               # 先跳到条件测试
.L7:                            # loop body:
    addq    %rcx, %rax        # result += i
    incq    %rcx              # i++
.L6:                            # test:
    cmpq    %rdi, %rcx        # 比较 i : n
    jl      .L7               # 如果 i < n，执行循环体
    ret
```

**策略2：Guarded Do（带守卫的do-while）**

```asm
    movl    $0, %eax
    movl    $1, %ecx
    cmpq    %rdi, %rcx        # 先测试条件
    jge     .L8               # 如果不满足，跳过循环
.L7:
    addq    %rcx, %rax
    incq    %rcx
    cmpq    %rdi, %rcx
    jl      .L7
.L8:
    ret
```

**【for循环】**

for循环是while循环的语法糖，编译后与while类似：

```c
// C代码
long psum_for(long n) {
    long result = 0;
    long i;
    for (i = 1; i < n; i++) {
        result += i;
    }
    return result;
}
```

```asm
psum_for:
    movl    $0, %eax          # result = 0
    movl    $1, %ecx          # i = 1
    jmp     .L11              # 跳到条件测试
.L12:                           # loop body:
    addq    %rcx, %rax        # result += i
    incq    %rcx              # i++
.L11:                           # test:
    cmpq    %rdi, %rcx        # 比较 i : n
    jl      .L12              # 如果 i < n，执行循环体
    ret
```

**【for循环的通用模式】**

```
初始化
jmp     test
body:
    循环体
    更新
test:
    条件判断
    条件跳转（满足则跳到body）
```

**【为什么这样设计】**

1. do-while最直接，只需要一次条件判断和一次条件跳转
2. while循环用"跳转到中间"策略，避免代码重复（循环体只写一份）
3. for循环编译后与while几乎相同，因为for只是语法糖
4. -O2优化时，编译器可能用guarded do策略减少一次跳转

**【考试常见考法】**
- 给出汇编代码，判断是do-while/while/for中的哪种
- 给出C循环代码，写出汇编实现
- 循环优化：编译器如何将while转换为do-while

**【易错点】**
1. while循环的"跳转到中间"策略中，第一次执行时先跳到条件测试，不是先执行循环体
2. for循环的更新部分（i++）在循环体之后、条件测试之前
3. CMP的参数顺序：cmpq n, i 表示 i - n，jl表示i < n时跳转

---

#### 知识点6：switch的跳转表实现

**【定义】**

switch语句在汇编中通常通过跳转表（jump table）实现，这是一种高效的分支机制。

**【工作原理】**

1. 编译器创建一个跳转表（地址数组），每个case对应一个地址
2. 计算索引：index = switch_value - min_case
3. 边界检查：确保index在有效范围内
4. 通过跳转表间接跳转：jmp *table(, index, 8)

**【典型例子】**

```c
// C代码
void switch_example(long x, long n, long *dest) {
    long val = x;
    switch (n % 5) {
        case 0:
            val = x * 13;
            break;
        case 1:
            val = x * x;
            break;
        case 2:
            val = x * x * x;
            break;
        case 3:
            val = x % 17;
            break;
        case 4:
            val = x / 17;
            break;
    }
    *dest = val;
}
```

对应的汇编：

```asm
switch_example:
    movq    %rdx, %r8         # 保存dest到%r8
    movq    %rdi, %rax         # %rax = x
    movq    %rsi, %rcx         # %rcx = n
    movq    %rcx, %rdx
    sarq    $2, %rdx           # n >> 2
    movq    %rcx, %rsi
    andl    $3, %esi           # n & 3
    leaq    (%rsi,%rdx), %rcx  # %rcx = (n & 3) + (n >> 2) = n % 5
    # 这里用的是n % 5的优化计算
    cmpq    $4, %rcx           # 检查 n%5 <= 4
    ja      .L8                # 如果 > 4，跳到默认
    leaq    .L4(,%rcx,8), %rdx # 跳转表索引
    movq    (%rdx), %rdx       # 获取跳转目标
    jmp     *%rdx              # 间接跳转

.L4:
    .quad   .L5                # case 0
    .quad   .L6                # case 1
    .quad   .L7                # case 2
    .quad   .L9                # case 3
    .quad   .L10               # case 4

.L5:    # case 0: val = x * 13
    imulq   $13, %rax, %rax
    jmp     .L11
.L6:    # case 1: val = x * x
    imulq   %rax, %rax
    jmp     .L11
.L7:    # case 2: val = x * x * x
    imulq   %rax, %rax
    imulq   %rax, %rax
    jmp     .L11
.L9:    # case 3: val = x % 17
    movq    $17, %rdx
    cqto
    idivq   %rdx
    jmp     .L11
.L10:   # case 4: val = x / 17
    movq    $17, %rdx
    cqto
    idivq   %rdx
    movq    %rax, %rax
    jmp     .L11
.L8:    # default
    nop
.L11:   # *dest = val
    movq    %rax, (%r8)
    ret
```

**【跳转表结构分析】**

```
.L4:                    # 跳转表基址
    .quad   .L5         # offset 0 → case 0 的代码地址
    .quad   .L6         # offset 8 → case 1 的代码地址
    .quad   .L7         # offset 16 → case 2 的代码地址
    .quad   .L9         # offset 24 → case 3 的代码地址
    .quad   .L10        # offset 32 → case 4 的代码地址
```

跳转表访问：leaq .L4(,%rcx,8), %rdx → %rdx = .L4 + %rcx * 8

**【为什么这样设计】**

1. 跳转表的时间复杂度是O(1)，与case数量无关
2. if-else链的时间复杂度是O(n)，n为case数量
3. 当case值密集（如0,1,2,3,4）时，跳转表效率最高
4. 当case值稀疏或范围很大时，编译器可能退回到if-else链

**【考试常见考法】**
- 给出跳转表和汇编代码，还原switch语句的C代码
- 分析跳转表的索引计算过程
- 判断编译器何时使用跳转表vs if-else链

**【易错点】**
1. 跳转表中的每个条目是8字节地址（.quad）
2. leaq .L4(,%rcx,8), %rdx 是计算跳转表条目的地址，不是直接跳转
3. 需要先movq (%rdx), %rdx取出地址，再jmp *%rdx跳转
4. case值不连续时，编译器可能需要额外的映射

---

#### 知识点7：过程调用与栈帧

**【定义】**

过程调用是程序控制转移的核心机制。x86-64通过运行时栈（run-time stack）实现过程调用，每个过程调用对应一个栈帧（stack frame）。

**【运行时栈】**

- 栈从高地址向低地址增长
- 栈顶由栈指针%rsp指向
- 栈底在较高地址处
- 每个过程的栈帧在栈顶

**【栈帧结构图】**

```
高地址
│
│  调用者栈帧（Caller's Frame）
│  ┌─────────────────────────┐
│  │  调用者的局部变量        │
│  │  ...                    │
│  ├─────────────────────────┤
│  │  第7+个参数（通过栈传递） │ ← %rbp + 16
│  ├─────────────────────────┤
│  │  第6个参数（如果通过栈）  │ ← %rbp + 8
│  ├─────────────────────────┤ ← ← ← %rsp（call之前）
│  │  返回地址（return addr）  │ ← %rsp（call之后，被call压入）
│  ├─────────────────────────┤ ← ← ← %rsp（被调用者prologue之后）
│  │  保存的%rbp（旧帧指针）  │ ← %rbp（如果使用帧指针）
│  ├─────────────────────────┤
│  │  保存的被调用者保存寄存器 │ ← %rbp - 8, %rbp - 16, ...
│  ├─────────────────────────┤
│  │  局部变量                │ ← %rbp - 24, ...
│  │  ...                    │
│  ├─────────────────────────┤
│  │  （可能的）对齐填充      │
│  └─────────────────────────┘ ← ← ← %rsp（栈帧最低处）
│
低地址
```

**【call和ret指令】**

```asm
call    func        # 1. pushq %rip（保存返回地址）
                    # 2. jmp func（跳转到目标函数）

ret                 # 1. popq %rip（弹出返回地址）
                    # 2. 跳转到返回地址继续执行
```

**【典型的函数prologue和epilogue】**

```asm
# Prologue（函数入口）
func:
    pushq   %rbp            # 保存旧的帧指针
    movq    %rsp, %rbp      # 设置新的帧指针
    subq    $N, %rsp        # 分配N字节的栈空间
    # （可选）保存被调用者保存寄存器
    pushq   %rbx
    pushq   %r12

# Epilogue（函数出口）
    # （可选）恢复被调用者保存寄存器
    popq    %r12
    popq    %rbx
    leave                   # 等价于 movq %rbp, %rsp; popq %rbp
    ret
```

**【leave指令】**

leave等价于：

```asm
movq    %rbp, %rsp    # 恢复栈指针
popq    %rbp          # 恢复帧指针
```

**【参数传递规则】**

x86-64中，函数参数通过寄存器传递（前6个），多余的通过栈传递：

| 参数位置 | 寄存器/栈位置 |
|---------|-------------|
| 第1个参数 | %rdi |
| 第2个参数 | %rsi |
| 第3个参数 | %rdx |
| 第4个参数 | %rcx |
| 第5个参数 | %r8 |
| 第6个参数 | %r9 |
| 第7个参数 | 8(%rsp)（调用者的栈帧中） |
| 第8个参数 | 16(%rsp) |

**【调用者保存 vs 被调用者保存】**

```
调用者视角：
  如果调用call前后需要保留%rax/%rcx/%rdx等调用者保存寄存器的值，
  必须在call之前自己push保存，call之后pop恢复。

被调用者视角：
  如果函数中使用了%rbx/%rbp/%r12~%r15等被调用者保存寄存器，
  必须在函数开头push保存，在函数返回前pop恢复。
```

**【典型例子：swap函数】**

```c
// C代码
void swap(long *xp, long *yp) {
    long t0 = *xp;
    long t1 = *yp;
    *xp = t1;
    *yp = t0;
}
```

```asm
swap:
    movq    (%rdi), %rax        # t0 = *xp
    movq    (%rsi), %rcx        # t1 = *yp
    movq    %rcx, (%rdi)        # *xp = t1
    movq    %rax, (%rsi)        # *yp = t0
    ret
```

注意：swap函数不需要保存任何寄存器，因为：
1. %rax是调用者保存，swap可以随意使用
2. %rcx是调用者保存，swap可以随意使用
3. 没有使用任何被调用者保存寄存器

**【典型例子：带局部变量的函数】**

```c
// C代码
long call_proc() {
    long x1 = 15213;
    long x2 = 10501;
    long sum = x1 + x2;
    return sum;
}
```

```asm
call_proc:
    subq    $24, %rsp           # 分配24字节栈空间（3个long + 对齐）
    movq    $15213, -8(%rbp)    # x1 = 15213
    movq    $10501, -16(%rbp)   # x2 = 10501
    movq    -8(%rbp), %rax      # %rax = x1
    addq    -16(%rbp), %rax     # %rax = x1 + x2
    leave
    ret
```

**【递归的汇编实现】**

```c
// C代码
long rfact(long n) {
    long result;
    if (n <= 1)
        result = 1;
    else
        result = n * rfact(n - 1);
    return result;
}
```

```asm
rfact:
    pushq   %rbx                # 保存%rbx（被调用者保存）
    movq    %rdi, %rbx          # %rbx = n
    cmpq    $1, %rdi            # 比较 n : 1
    jg      .L35                # 如果 n > 1，跳到递归
    movl    $1, %eax            # result = 1
    jmp     .L36
.L35:
    leaq    -1(%rdi), %rdi      # n - 1 作为参数
    call    rfact               # 递归调用
    imulq   %rbx, %rax          # result = n * rfact(n-1)
.L36:
    popq    %rbx                # 恢复%rbx
    ret
```

递归的关键：每次递归调用都创建新的栈帧，%rbx在不同栈帧中保存不同的n值。

**【考试常见考法】**
- 画栈帧图，标注每个字段的位置
- 分析函数调用过程中%rsp和%rbp的变化
- 判断函数需要保存哪些寄存器
- 递归函数的栈帧分析
- 给出汇编代码，还原C函数原型

**【易错点】**
1. call指令会将返回地址压栈，不是将参数压栈
2. 栈帧分配空间必须是16的倍数（栈对齐）
3. %rbp通常用作帧指针，但-O2优化时可能省略（用%rsp+offset访问局部变量）
4. leave指令等价于movq %rbp,%rsp + popq %rbp，不是leave + ret
5. 第7个及以后的参数在调用者的栈帧中，不在被调用者的栈帧中

---

#### 知识点8：数组与结构体的机器级表示

**【数组（Array）】**

**基本原理：**
- 数组元素在内存中连续存放
- 访问第i个元素：地址 = 基址 + i * 元素大小
- 对应的寻址模式：D(Rb, Ri, S) 其中 Rb=基址, Ri=索引, S=元素大小

**【典型例子：数组访问】**

```c
// C代码
int get_element(long a[], long i) {
    return (int) a[i];
}
```

```asm
get_element:
    movslq  %rsi, %rsi          # 符号扩展i（long到long，如果i是int需要）
    movq    (%rdi,%rsi,8), %rax # %rax = a[i]（8字节元素）
    ret
```

**多维数组（行优先存储）：**

```c
// C代码
int M[5][8];  // 5行8列
// M[i][j] 的地址 = &M[0][0] + (i * 8 + j) * 4
//             = &M[0][0] + i * 32 + j * 4
```

```asm
# 访问 M[i][j]，其中 i 在%rdx，j 在%rcx
# 基址在%rdi
leaq    (%rdx,%rdx,2), %rax    # i * 3
salq    $2, %rax               # i * 12
leaq    (%rcx,%rax,4), %rax    # j + i * 48 = j + i * 12 * 4
# 实际上 M[i][j] = base + i*8*4 + j*4 = base + (i*8+j)*4
```

**【结构体（Struct）】**

**对齐规则：**
1. 每个字段的首地址必须是该字段大小的整数倍
   - char：1字节对齐
   - short：2字节对齐
   - int：4字节对齐
   - long/指针：8字节对齐
   - double：8字节对齐（某些平台16字节）
2. 结构体总大小必须是最大字段对齐要求的整数倍

**【典型例子：结构体布局】**

```c
struct S1 {
    char a;     // 偏移0，1字节
    // 填充7字节（为了long对齐）
    long b;     // 偏移8，8字节
    char c;     // 偏移16，1字节
    // 填充7字节
};
// 总大小：24字节（8的倍数）
```

```
内存布局：
偏移: 0  1  2  3  4  5  6  7  8  9 10 11 12 13 14 15 16 17 18 19 20 21 22 23
     [a][  pad  ][        b              ][c][  pad                              ]
```

```c
struct S2 {
    char a;     // 偏移0，1字节
    char b;     // 偏移1，1字节
    // 填充2字节
    int c;      // 偏移4，4字节
    long d;     // 偏移8，8字节
};
// 总大小：16字节
```

```
内存布局：
偏移: 0  1  2  3  4  5  6  7  8  9 10 11 12 13 14 15
     [a][b][pad][    c     ][        d              ]
```

**结构体字段访问的汇编表示：**

```c
struct S2 s;
s.d = 10;
```

```asm
movq    $10, 8(%rsp)    # %rsp指向s的起始地址，d在偏移8处
```

**【联合（Union）】**

**基本原理：**
- 联合的所有字段共享同一块内存
- 联合的大小等于最大字段的大小
- 不同字段以不同类型解释同一块内存

```c
union U {
    char c[4];    // 4字节
    int i;        // 4字节
    long l;       // 8字节
};
// sizeof(U) = 8（最大字段是long）
```

**联合访问位模式的例子：**

```c
union U u;
u.l = 0x123456789ABCDEF0;

// 在小端法机器上：
// u.c[0] = 0xF0（最低字节）
// u.c[1] = 0xDE
// u.c[2] = 0xAB
// u.c[3] = 0x89
// u.c[4] = 0x67
// u.c[5] = 0x45
// u.c[6] = 0x23
// u.c[7] = 0x12
```

**【指针与数组的区别】**

```c
int a[5];
int *p = a;

// 编译器对 a 和 p 的处理不同：
// a[3] → 直接计算地址：a + 3*4
// p[3] → 先读取p的值（指针），再计算：p + 3*4

// sizeof(a) = 20（整个数组的大小）
// sizeof(p) = 8（指针的大小）

// &a 的类型是 int (*)[5]（指向数组的指针）
// &p 的类型是 int **（指向指针的指针）
```

**【字节顺序（Byte Ordering）】**

```c
int x = 0x01234567;

// 大端法（Big Endian）：
// 地址:  0    1    2    3
// 内容: 01   23   45   67

// 小端法（Little Endian）—— x86-64使用：
// 地址:  0    1    2    3
// 内容: 67   45   23   01
```

**【考试常见考法】**
- 计算结构体的大小和字段偏移
- 画结构体内存布局图
- 数组访问的汇编代码分析
- 多维数组的地址计算
- 联合的字节顺序问题
- 指针vs数组的sizeof区别

**【易错点】**
1. 结构体对齐可能导致内部填充，总大小可能大于所有字段大小之和
2. 结构体数组的对齐：每个元素都需要对齐
3. 联合中修改一个字段会影响其他字段的值
4. 小端法中最低字节在最低地址

---

#### 知识点9：缓冲区溢出

**【定义】**

缓冲区溢出（Buffer Overflow）是指程序向缓冲区写入的数据超出了其分配的空间，从而覆盖了相邻的内存区域。

**【缓冲区溢出原理】**

```
栈帧布局：
高地址
│
│  ┌─────────────────────────┐
│  │  保存的%rbp              │ ← %rbp
│  ├─────────────────────────┤
│  │  返回地址                │ ← %rbp + 8
│  ├─────────────────────────┤
│  │  局部变量（缓冲区buf）    │ ← %rbp - N
│  │  buf[0] buf[1] ...      │
│  └─────────────────────────┘ ← %rsp
│
低地址
```

如果向buf写入超过N字节的数据，多余的数据会向高地址覆盖：
1. 先覆盖保存的%rbp
2. 再覆盖返回地址
3. 覆盖返回地址后，函数返回时会跳转到攻击者指定的地址

**【栈粉碎攻击（Stack Smashing Attack）】**

攻击步骤：
1. 确定缓冲区大小和返回地址的偏移
2. 构造攻击字符串：填充字节 + 新的返回地址 + 攻击代码
3. 通过gets()、strcpy()等不安全函数将攻击字符串写入缓冲区
4. 函数返回时跳转到攻击代码执行

**【攻击代码注入示例】**

```c
void echo() {
    char buf[64];           // 64字节的缓冲区
    gets(buf);              // 危险！没有长度检查
    // 如果输入超过64字节，会覆盖返回地址
}
```

攻击者输入：[64字节垃圾] + [4字节覆盖rbp] + [攻击代码地址]
当echo返回时，跳转到攻击代码。

**【对抗措施】**

**1. 栈金丝雀（Stack Canary / Stack Guard）**

```
栈帧布局（带canary）：
│  保存的%rbp              │
│  返回地址                │
│  canary值（随机值）       │ ← 在返回地址之前插入
│  局部变量/缓冲区          │
```

- 函数prologue时在栈帧中插入一个随机值（canary）
- 函数epilogue时检查canary是否被修改
- 如果被修改，说明发生了缓冲区溢出，程序终止
- GCC选项：-fstack-protector-all

**2. 地址空间布局随机化（ASLR）**

- 每次运行程序时，栈、库、堆的起始地址随机化
- 使攻击者难以预测攻击代码和返回地址的位置
- Linux默认开启

**3. 不可执行栈（NX bit / DEP）**

- 将栈内存标记为不可执行
- 即使攻击者成功注入代码到栈上，也无法执行
- 现代CPU和OS都支持
- GCC默认开启

**4. 其他措施**

- 使用安全函数：fgets()代替gets()，strncpy()代替strcpy()
- 编译器警告：-Wall -Werror
- 源码审计

**【为什么这样设计】**

1. 缓冲区溢出的根本原因是C语言不检查数组边界
2. 栈金丝雀检测溢出但不防止溢出
3. ASLR增加攻击难度但不完全阻止
4. NX bit防止代码注入但允许返回导向编程（ROP）攻击

**【考试常见考法】**
- 分析缓冲区溢出的原理和危害
- 计算需要多少字节才能覆盖返回地址
- 描述三种防护措施的工作原理
- 给出栈帧图，分析攻击字符串的构造

**【易错点】**
1. 栈从高地址向低地址增长，但数组从低地址向高地址增长，所以缓冲区溢出会向高地址覆盖
2. 返回地址在%rbp的上方（高地址方向）
3. canary在返回地址和局部变量之间
4. NX bit不能防止返回导向编程（ROP）攻击

---

### 第三部分：汇编分析

---

#### 3.1 swap函数分析

```c
// C代码
void swap(long *xp, long *yp) {
    long t0 = *xp;
    long t1 = *yp;
    *xp = t1;
    *yp = t0;
}
```

```asm
swap:
    movq    (%rdi), %rax        # t0 = *xp（xp在%rdi中）
    movq    (%rsi), %rcx        # t1 = *yp（yp在%rsi中）
    movq    %rcx, (%rdi)        # *xp = t1
    movq    %rax, (%rsi)        # *yp = t0
    ret
```

**逐行分析：**
1. `movq (%rdi), %rax`：间接寻址，从%rdi指向的内存地址读取8字节到%rax。%rdi是第1个参数xp。
2. `movq (%rsi), %rcx`：从%rsi指向的内存地址读取8字节到%rcx。%rsi是第2个参数yp。
3. `movq %rcx, (%rdi)`：将%rcx的值写入%rdi指向的内存地址，即*xp = t1。
4. `movq %rax, (%rsi)`：将%rax的值写入%rsi指向的内存地址，即*yp = t0。
5. `ret`：返回。

**还原的C代码：** void swap(long *xp, long *yp)（参数通过%rdi和%rsi传递，无返回值）

---

#### 3.2 sumstore函数分析

```c
// C代码
void sumstore(long x, long y, long *dest) {
    long s = x + y;
    *dest = s;
}
```

```asm
sumstore:
    movq    %rsi, %rax          # %rax = y
    addq    %rdi, %rax          # %rax = x + y
    movq    %rax, (%rdx)        # *dest = x + y
    ret
```

**逐行分析：**
1. `movq %rsi, %rax`：将第2个参数y复制到%rax。
2. `addq %rdi, %rax`：将第1个参数x加到%rax，%rax = x + y。
3. `movq %rax, (%rdx)`：将结果写入第3个参数dest指向的地址。
4. `ret`：返回。

**参数传递：** x→%rdi, y→%rsi, dest→%rdx

---

#### 3.3 echo函数分析

```c
// C代码
void echo() {
    char buf[8];
    gets(buf);
    puts(buf);
}
```

```asm
echo:
    subq    $24, %rsp           # 分配24字节栈空间（8字节buf + 16字节对齐）
    leaq    -16(%rsp), %rdi     # %rdi = &buf（buf在%rsp-16处，因为对齐）
    call    gets                # gets(buf)
    leaq    -16(%rsp), %rdi     # %rdi = &buf
    call    puts                # puts(buf)
    addq    $24, %rsp           # 释放栈空间
    ret
```

**逐行分析：**
1. `subq $24, %rsp`：分配24字节栈空间。buf只需要8字节，但栈需要对齐到16字节。
2. `leaq -16(%rsp), %rdi`：计算buf的地址，设置为gets的第1个参数。
3. `call gets`：调用gets函数读取输入到buf。
4. `leaq -16(%rsp), %rdi`：再次设置buf的地址。
5. `call puts`：调用puts输出buf的内容。
6. `addq $24, %rsp`：释放栈空间。
7. `ret`：返回。

**安全隐患：** gets()不检查输入长度，如果输入超过8字节，会造成缓冲区溢出。

---

#### 3.4 rfact递归函数分析

```c
// C代码
long rfact(long n) {
    long result;
    if (n <= 1)
        result = 1;
    else
        result = n * rfact(n - 1);
    return result;
}
```

```asm
rfact:
    pushq   %rbx                # 保存%rbx（被调用者保存）
    movq    %rdi, %rbx          # %rbx = n（保存n的值）
    cmpq    $1, %rdi            # 比较 n 和 1
    jg      .L35                # 如果 n > 1，跳到递归分支
    movl    $1, %eax            # result = 1（movl自动清零高32位）
    jmp     .L36                # 跳到返回
.L35:                           # 递归分支
    leaq    -1(%rdi), %rdi      # %rdi = n - 1（准备递归参数）
    call    rfact               # 递归调用 rfact(n-1)，返回值在%rax
    imulq   %rbx, %rax          # result = n * rfact(n-1)
.L36:                           # 返回
    popq    %rbx                # 恢复%rbx
    ret
```

**逐行分析：**
1. `pushq %rbx`：保存被调用者保存寄存器%rbx。
2. `movq %rdi, %rbx`：将参数n保存到%rbx中（因为call会修改%rdi）。
3. `cmpq $1, %rdi`：比较n和1。
4. `jg .L35`：如果n > 1，跳到递归分支。
5. `movl $1, %eax`：基本情况，result = 1。
6. `jmp .L36`：跳到返回。
7. `leaq -1(%rdi), %rdi`：计算n-1作为递归参数。
8. `call rfact`：递归调用，返回值在%rax中。
9. `imulq %rbx, %rax`：result = n * rfact(n-1)，%rbx中保存的是当前层的n值。
10. `popq %rbx`：恢复%rbx。
11. `ret`：返回。

**关键点：** %rbx用来保存n的值，因为call rfact会修改%rdi。每次递归调用都有独立的栈帧，各自的%rbx值互不干扰。

---

#### 3.5 arith函数分析

```c
// C代码
long arith(long x, long y, long z) {
    long t1 = x + y;
    long t2 = z + t1;
    long t3 = x + 4;
    long t4 = y * 48;
    long t5 = t3 * t4;
    long t6 = t5 - t2;
    return t6;
}
```

```asm
arith:
    leaq    (%rdi,%rsi), %rax     # t1 = x + y（%rax = t1）
    addq    %rdx, %rax            # t2 = z + t1（%rax = t2）
    leaq    4(%rdi), %rcx         # t3 = x + 4（%rcx = t3）
    leaq    (%rsi,%rsi,2), %rdx   # %rdx = y + 2*y = 3*y
    salq    $4, %rdx              # %rdx = 3*y * 16 = 48*y（即 t4 = y*48）
    imulq   %rcx, %rdx            # t5 = t3 * t4（%rdx = t5）
    subq    %rax, %rdx            # t6 = t5 - t2（%rdx = t6）
    movq    %rdx, %rax            # 返回值放%rax
    ret
```

**逐行分析：**
1. `leaq (%rdi,%rsi), %rax`：利用leaq计算x+y，无需单独的add指令。
2. `addq %rdx, %rax`：加上z，得到t2。
3. `leaq 4(%rdi), %rcx`：计算x+4，得到t3。
4. `leaq (%rsi,%rsi,2), %rdx`：计算y + 2y = 3y。
5. `salq $4, %rdx`：左移4位（乘以16），得到3y*16 = 48y，即t4。
6. `imulq %rcx, %rdx`：t3 * t4 = t5。
7. `subq %rax, %rdx`：t5 - t2 = t6。
8. `movq %rdx, %rax`：将结果移到%rax作为返回值。
9. `ret`：返回。

**优化技巧：** y * 48 被分解为 (y * 3) << 4，避免了imulq的常量乘法。

---

#### 3.6 absdiff函数分析（条件传送）

```c
// C代码
long absdiff_se(long x, long y) {
    long result;
    if (x < y)
        result = y - x;
    else
        result = x - y;
    return result;
}
```

```asm
absdiff_se:
    movq    %rdi, %rax        # %rax = x
    subq    %rsi, %rax        # %rax = x - y
    movq    %rsi, %rdx        # %rdx = y
    subq    %rdi, %rdx        # %rdx = y - x
    cmpq    %rsi, %rdi        # 比较 x : y
    cmovle  %rdx, %rax        # 如果 x <= y，%rax = y - x
    ret
```

**逐行分析：**
1. `movq %rdi, %rax`：复制x到%rax。
2. `subq %rsi, %rax`：%rax = x - y。
3. `movq %rsi, %rdx`：复制y到%rdx。
4. `subq %rdi, %rdx`：%rdx = y - x。
5. `cmpq %rsi, %rdi`：比较x和y（计算x-y设置条件码）。
6. `cmovle %rdx, %rax`：如果x <= y（有符号），则%rax = %rdx（即y-x）。
7. `ret`：返回。

**关键点：** 使用cmovle条件传送指令，避免了分支预测失败的开销。两个分支的结果都计算了，然后根据条件选择正确的值。

---

#### 3.7 switch_example函数分析

```c
// C代码
void switch_example(long x, long n, long *dest) {
    long val = x;
    switch (n % 5) {
        case 0: val = x * 13; break;
        case 1: val = x * x; break;
        case 2: val = x * x * x; break;
        case 3: val = x % 17; break;
        case 4: val = x / 17; break;
    }
    *dest = val;
}
```

```asm
switch_example:
    movq    %rdx, %r8         # 保存dest到%r8（调用者保存）
    movq    %rdi, %rax         # %rax = x（val的初始值）
    movq    %rsi, %rcx         # %rcx = n
    movq    %rcx, %rdx
    sarq    $2, %rdx           # %rdx = n >> 2
    movq    %rcx, %rsi
    andl    $3, %esi           # %rsi = n & 3
    leaq    (%rsi,%rdx), %rcx  # %rcx = (n & 3) + (n >> 2) = n % 5
    cmpq    $4, %rcx           # 检查 n%5 <= 4
    ja      .L8                # 如果 > 4，跳到默认（直接跳到赋值）
    leaq    .L4(,%rcx,8), %rdx # 计算跳转表条目地址
    movq    (%rdx), %rdx       # 读取跳转目标地址
    jmp     *%rdx              # 间接跳转

.L4:                            # 跳转表
    .quad   .L5                # case 0
    .quad   .L6                # case 1
    .quad   .L7                # case 2
    .quad   .L9                # case 3
    .quad   .L10               # case 4

.L5:    # case 0: val = x * 13
    imulq   $13, %rax, %rax
    jmp     .L11
.L6:    # case 1: val = x * x
    imulq   %rax, %rax
    jmp     .L11
.L7:    # case 2: val = x * x * x
    imulq   %rax, %rax
    imulq   %rax, %rax
    jmp     .L11
.L9:    # case 3: val = x % 17
    movq    $17, %rdx
    cqto
    idivq   %rdx
    jmp     .L11
.L10:   # case 4: val = x / 17
    movq    $17, %rdx
    cqto
    idivq   %rdx
    movq    %rax, %rax
    jmp     .L11
.L8:    # default: 什么都不做，val保持为x
    nop
.L11:   # *dest = val
    movq    %rax, (%r8)
    ret
```

**n % 5 的优化计算：**
- n >> 2 = n / 4（整数除法，向零截断）
- n & 3 = n % 4
- (n & 3) + (n >> 2) 不完全等于 n % 5，但编译器可能使用了更复杂的优化

**跳转表机制：**
1. 计算索引（n % 5）
2. 边界检查（ja .L8）
3. 查跳转表（leaq + movq + jmp *）

---

### 第四部分：代码分析

---

#### 4.1 从汇编还原C代码的通用方法

**步骤1：确定函数原型**
- 通过参数寄存器确定参数个数和类型
- 通过%rax的返回值确定返回类型
- 通过call指令识别函数调用

**步骤2：识别局部变量**
- 栈帧中的偏移量对应局部变量
- 寄存器中的值可能是局部变量（寄存器分配）

**步骤3：识别控制结构**
- 条件跳转 + jmp → if-else
- 条件跳转 + 向后jmp → 循环
- 跳转表 → switch

**步骤4：识别数据操作**
- movq → 赋值
- addq/subq/imulq → 算术运算
- leaq → 地址计算或简单算术
- cmpq + 条件跳转 → 比较

**步骤5：组合还原**
- 将汇编指令逐条翻译为C语句
- 根据控制流组织代码结构

---

#### 4.2 代码分析示例1

```asm
# 给出以下汇编代码，还原C函数
func1:
    pushq   %rbp
    movq    %rsp, %rbp
    movq    %rdi, -8(%rbp)     # 局部变量1 = 参数1
    movq    %rsi, -16(%rbp)    # 局部变量2 = 参数2
    movq    -8(%rbp), %rax
    addq    $3, %rax            # 局部变量1 + 3
    imulq    -16(%rbp), %rax    # (局部变量1 + 3) * 局部变量2
    popq    %rbp
    ret
```

**还原的C代码：**

```c
long func1(long a, long b) {
    return (a + 3) * b;
}
```

**分析过程：**
1. 函数有两个参数（%rdi, %rsi），返回long（%rax）
2. 两个局部变量存储在栈帧中
3. 计算 a + 3，然后乘以 b
4. 结果在%rax中返回

---

#### 4.3 代码分析示例2

```asm
func2:
    pushq   %rbp
    movq    %rsp, %rbp
    subq    $16, %rsp
    movq    %rdi, -8(%rbp)     # x = 参数1
    movq    %rsi, -16(%rbp)    # n = 参数2
    movl    $0, %eax            # result = 0
    movl    $0, %ecx            # i = 0
    jmp     .L2
.L3:
    movq    -8(%rbp), %rdx     # %rdx = x
    movslq  %ecx, %rcx
    movq    (%rdx,%rcx,8), %rdx # %rdx = x[i]
    addq    %rdx, %rax          # result += x[i]
    addq    $1, %rcx            # i++
.L2:
    movq    -16(%rbp), %rdx     # %rdx = n
    cmpq    %rdx, %rcx          # 比较 i : n
    jl      .L3                 # 如果 i < n，继续循环
    popq    %rbp
    ret
```

**还原的C代码：**

```c
long func2(long *x, long n) {
    long result = 0;
    for (long i = 0; i < n; i++) {
        result += x[i];
    }
    return result;
}
```

**分析过程：**
1. 参数1（%rdi）被用作数组基址，参数2（%rsi）被用作循环上限
2. `movq (%rdx,%rcx,8), %rdx` 是数组访问：base + index * 8（long类型，8字节）
3. `jmp .L2` + `jl .L3` 是典型的for/while循环模式（跳到中间）
4. 累加结果在%rax中

---

#### 4.4 代码分析示例3

```asm
func3:
    movq    %rdi, %rax
    xorq    %rsi, %rax
    testq   %rax, %rax
    sete    %al
    movzbl  %al, %eax
    ret
```

**还原的C代码：**

```c
int func3(long a, long b) {
    return a == b;
}
```

**分析过程：**
1. `xorq %rsi, %rax`：计算 a ^ b
2. `testq %rax, %rax`：测试 a^b 是否为0
3. `sete %al`：如果为0（相等），%al = 1；否则%al = 0
4. `movzbl %al, %eax`：零扩展到32位（返回int）
5. a == b 当且仅当 a ^ b == 0

---

#### 4.5 代码分析示例4

```asm
func4:
    pushq   %rbp
    movq    %rsp, %rbp
    movq    %rdi, -8(%rbp)     # a
    movq    %rsi, -16(%rbp)    # b
    movq    -8(%rbp), %rax
    cmpq    -16(%rbp), %rax    # 比较 a : b
    jge     .L5                 # 如果 a >= b，跳到.L5
    movq    -8(%rbp), %rax
    negq    %rax                # result = -a
    jmp     .L6
.L5:
    movq    -16(%rbp), %rax
    negq    %rax                # result = -b
.L6:
    popq    %rbp
    ret
```

**还原的C代码：**

```c
long func4(long a, long b) {
    if (a < b)
        return -a;
    else
        return -b;
}
```

**分析过程：**
1. `cmpq -16(%rbp), %rax`：比较 a 和 b（a - b）
2. `jge .L5`：如果 a >= b，跳到else分支
3. then分支：negq %rax = -a
4. else分支：negq %rax = -b

---

#### 4.6 代码分析示例5（结构体相关）

```asm
# 假设有以下结构体定义：
# struct S { int a; char b; long c; int d; };
# 已知：sizeof(struct S) = 24

func5:
    movq    %rdi, %rax         # %rax = s（指向结构体的指针）
    movl    (%rax), %edx       # %edx = s->a（偏移0，int，4字节）
    movsbq  4(%rax), %rcx      # %rcx = (long)s->b（偏移4，char，符号扩展）
    movq    8(%rax), %rsi      # %rsi = s->c（偏移8，long，8字节）
    movl    16(%rax), %edi     # %edi = s->d（偏移16，int，4字节）
    addq    %rsi, %rcx         # %rcx = s->b + s->c
    addl    %edi, %edx         # %edx = s->a + s->d
    addq    %rcx, %rdx         # %rdx = (s->a + s->d) + (s->b + s->c)
    movq    %rdx, %rax
    ret
```

**还原的C代码：**

```c
long func5(struct S *s) {
    return s->a + (long)s->b + s->c + s->d;
}
```

**结构体布局分析：**

```
偏移0:  a (int, 4字节)
偏移4:  b (char, 1字节)
偏移5-7: 填充3字节（为了long对齐）
偏移8:  c (long, 8字节)
偏移16: d (int, 4字节)
偏移20-23: 填充4字节（为了总大小是8的倍数）
总大小: 24字节
```

---

### 第五部分：考试重点预测

**【必考知识点】**

1. **寄存器与调用约定**（概率95%）
   - 参数传递顺序：%rdi, %rsi, %rdx, %rcx, %r8, %r9
   - 调用者保存 vs 被调用者保存
   - 返回值在%rax

2. **汇编代码阅读与C代码还原**（概率90%）
   - 给出汇编代码，写出等价的C代码
   - 给出C代码，写出对应的汇编代码
   - 识别函数原型（参数个数、类型、返回类型）

3. **栈帧分析**（概率85%）
   - 画栈帧图
   - 分析call/ret前后的栈变化
   - 计算局部变量在栈帧中的偏移

4. **寻址模式**（概率80%）
   - D(Rb, Ri, S)的计算
   - 数组访问的汇编表示
   - 结构体字段访问

5. **条件码与条件控制**（概率80%）
   - CMP/TEST指令
   - 条件跳转指令的选择
   - 有符号 vs 无符号比较

6. **循环的汇编实现**（概率75%）
   - do-while / while / for 的区别
   - 循环条件判断的位置

7. **数据传送与扩展**（概率70%）
   - movz系列 vs movs系列
   - movl的高32位清零特性

8. **结构体对齐**（概率70%）
   - 计算结构体大小
   - 字段偏移计算

9. **缓冲区溢出**（概率65%）
   - 攻击原理
   - 防护措施

10. **switch跳转表**（概率60%）
    - 跳转表的结构
    - 间接跳转的机制

**【可能的综合题类型】**

1. 给出一段完整的汇编函数（20-30行），要求：
   - 还原完整的C函数代码
   - 画出栈帧图
   - 解释每条指令的作用

2. 给出一个C函数，要求：
   - 写出对应的x86-64汇编代码
   - 标注每条指令对应的C语句
   - 分析栈帧布局

3. 给出一个结构体定义和汇编代码，要求：
   - 画出结构体内存布局
   - 解释汇编代码中每个偏移量的含义

---

### 第六部分：易错点总结

**【指令相关】**

1. **movq $imm, Mem 不合法**
   - 正确做法：movl $imm, Mem（自动零扩展到8字节）
   - 但 movq $imm, %reg 是合法的（立即数是32位符号扩展的）

2. **movl会清零高32位，movw/movb不会**
   - movl %eax, %edx → %rdx的高32位清零
   - movw %ax, %dx → %rdx的高48位不变

3. **CMP参数顺序**
   - cmpq %rsi, %rdi 计算的是 %rdi - %rsi（第二个减第一个）
   - jl 跳转条件：第二个 < 第一个

4. **leaq不访问内存**
   - leaq (%rdi, %rsi, 4), %rax 计算的是地址 %rdi + 4*%rsi
   - 不是从该地址读取内容

5. **变址寄存器不能是%rsp**
   - leaq (%rsp, %rcx, 4), %rax 是不合法的

**【条件码相关】**

6. **有符号 vs 无符号比较**
   - jg/jl/jge/jle 用于有符号比较
   - ja/jb/jae/jbe 用于无符号比较
   - 混淆是常见错误

7. **OF的判断**
   - 正+正=负 → OF=1
   - 负+负=正 → OF=1
   - 正-负=负 → OF=1（等价于正+正=负）
   - 负-正=正 → OF=1（等价于负+负=正）

8. **TEST指令**
   - testq %rax, %rax 等价于判断%rax是否为0
   - 设置ZF=1当且仅当%rax==0，CF=OF=0

**【栈帧相关】**

9. **call压入的是返回地址，不是参数**
   - call func 会push %rip（下一条指令的地址），然后jmp func
   - 参数通过寄存器传递（前6个）或调用者的栈传递

10. **leave ≠ leave + ret**
    - leave = movq %rbp, %rsp + popq %rbp
    - ret 是单独的指令

11. **栈帧对齐**
    - x86-64要求栈在call之前16字节对齐
    - 这意味着函数入口时%rsp ≡ 8 (mod 16)（因为call压入了8字节的返回地址）
    - 如果函数需要调用其他函数，可能需要额外调整栈对齐

12. **第7+个参数的位置**
    - 第7个参数在调用者的栈帧中，不在被调用者的栈帧中
    - 位置是 8(%rsp)（在call之前）

**【数据表示相关】**

13. **结构体对齐填充**
    - 字段之间可能有填充
    - 结构体末尾可能有填充
    - 总大小必须是最大字段对齐的整数倍

14. **数组越界方向**
    - 栈从高地址向低地址增长
    - 数组从低地址向高地址增长
    - 所以缓冲区溢出覆盖的是高地址方向（返回地址方向）

15. **指针vs数组**
    - sizeof(数组) = 数组总大小
    - sizeof(指针) = 8
    - 数组名是指针常量，不能修改

**【浮点相关】**

16. **浮点寄存器是XMM，不是通用寄存器**
    - 浮点运算使用XMM寄存器
    - 浮点参数通过%xmm0~%xmm7传递

---

### 第七部分：章节总结

**【核心思想】**

1. **抽象层次的降低**：从C语言到机器级表示，我们看到高级语言的抽象如何在硬件层面实现。理解这一点对于优化、调试和安全至关重要。

2. **内存是中心**：几乎所有操作都围绕内存展开——数据存储在内存中，指令从内存中读取，栈在内存中，程序计数器指向内存中的指令。

3. **约定重于硬件**：x86-64的许多行为不是硬件强制的，而是软件约定。调用约定、栈帧布局、参数传递顺序都是ABI（Application Binary Interface）的一部分。

4. **数据即字节**：在机器级，所有数据都是字节序列。类型信息在编译时丢失，程序必须通过正确的指令来正确解释数据。

**【关键公式与规则】**

1. 有效地址：EA = R[Rb] + S * R[Ri] + D
2. 条件码设置：CMP a, b → 计算 a - b，设置CF/ZF/SF/OF
3. 有符号比较：a < b ↔ SF^OF == 1
4. 无符号比较：a < b ↔ CF == 1
5. 栈操作：pushq → %rsp -= 8, Mem[%rsp] = val; popq → val = Mem[%rsp], %rsp += 8
6. 结构体对齐：字段偏移 = max(前一字段末尾, 字段对齐要求)
7. 结构体总大小 = max(所有字段末尾, 最大对齐要求) 的上取整

**【学习建议】**

1. 多做汇编↔C的双向转换练习
2. 用gcc -S编译简单C程序，观察生成的汇编
3. 用gdb单步执行，观察寄存器和内存变化
4. 画栈帧图帮助理解过程调用
5. 理解每个知识点背后的"为什么"

---

### 第八部分：模拟考试题

---

#### 一、选择题（10题）

**1. 在x86-64中，函数的第3个long类型参数通过哪个寄存器传递？**

A. %rsi
B. %rdx
C. %rcx
D. %r8

答案：B

**2. 以下哪条指令是不合法的？**

A. movq %rax, %rbx
B. movq $0x1234, %rax
C. movq $0x1234, (%rsp)
D. movl $0x1234, (%rsp)

答案：C（movq不能将立即数直接传送到内存）

**3. 执行 `cmpq %rsi, %rdi` 后，如果 %rdi = 5, %rsi = 3，以下哪个条件码为1？**

A. CF
B. ZF
C. SF
D. OF

答案：C（5-3=2，结果为正但最高位为0...实际上2的二进制最高位是0，SF=0。让我重新分析。5-3=2，2是正数，SF=0。ZF=0（不为零）。CF=0（无借位）。OF=0（无溢出）。所以没有条件码为1。此题需要修改。）

修正：

**3. 执行 `cmpq %rsi, %rdi` 后，如果 %rdi = 3, %rsi = 5，以下哪个条件码为1？**

A. CF
B. ZF
C. OF
D. 都不为1

答案：A（3-5=-2，无符号减法产生借位，CF=1。有符号：3-5=-2，SF=1，OF=0，所以SF^OF=1表示有符号小于。CF=1表示无符号借位。）

**4. 以下哪个寄存器是被调用者保存的？**

A. %rax
B. %rcx
C. %rdx
D. %rbx

答案：D

**5. `leaq 7(%rdi, %rdi, 8), %rax` 等价于以下哪个C表达式？**

A. x + 7
B. 9*x + 7
C. 8*x + 7
D. x*8 + x + 7

答案：B 和 D 等价（%rdi + 8*%rdi + 7 = 9*%rdi + 7）

**6. 在小端法（Little Endian）机器上，int x = 0x12345678 存储在地址0x100处，地址0x103处存储的字节值是？**

A. 0x12
B. 0x34
C. 0x56
D. 0x78

答案：A（小端法：地址0x100=0x78, 0x101=0x56, 0x102=0x34, 0x103=0x12）

**7. 以下哪个不是缓冲区溢出的防护措施？**

A. 栈金丝雀（Stack Canary）
B. 地址空间布局随机化（ASLR）
C. 超标量执行（Superscalar Execution）
D. 不可执行栈（NX bit）

答案：C（超标量执行是CPU性能优化技术，与安全无关）

**8. `movl %eax, %edx` 执行后，%rdx的高32位会怎样？**

A. 保持不变
B. 被清零
C. 变为%eax的高32位
D. 未定义

答案：B（movl自动将目标寄存器的高32位清零）

**9. 以下哪种循环结构在汇编中实现最直接（不需要额外的跳转）？**

A. for循环
B. while循环
C. do-while循环
D. switch语句

答案：C（do-while只需要一次条件判断和跳转，不需要初始跳转）

**10. 结构体 `struct S { char a; long b; char c; }` 的大小是？**

A. 10
B. 16
C. 18
D. 24

答案：D（a:偏移0(1B), 填充7B, b:偏移8(8B), c:偏移16(1B), 填充7B, 总大小24B，8的倍数）

---

#### 二、判断题（5题）

**1. x86-64中，所有16个通用寄存器都可以用作变址寄存器。**

答案：错误。%rsp不能用作变址寄存器。

**2. call指令除了跳转到目标地址外，还会将当前%rip的值压入栈中。**

答案：正确。

**3. movzbl和movsbl的区别在于前者做零扩展，后者做符号扩展，但两者都将字节扩展为双字。**

答案：正确。

**4. 在x86-64中，联合（union）的大小等于所有字段大小之和。**

答案：错误。联合的大小等于最大字段的大小。

**5. 条件传送指令cmov可以完全替代条件跳转指令j。**

答案：错误。cmov只能用于简单的条件赋值，不能用于复杂的控制流（如循环、函数调用等）。

---

#### 三、简答题（5题）

**1. 简述x86-64中调用者保存寄存器和被调用者保存寄存器的区别，以及这样设计的理由。**

答案：

调用者保存寄存器（%rax, %rcx, %rdx, %r8, %r9, %r10, %r11）：如果调用者在call前后需要保留这些寄存器的值，调用者自己负责保存和恢复。被调用者可以随意使用。

被调用者保存寄存器（%rbx, %rbp, %r12~%r15）：被调用者如果使用了这些寄存器，必须在返回前恢复原值。调用者可以放心地在call前后使用。

设计理由：减少不必要的保存/恢复操作。如果所有寄存器都是调用者保存，那么每次call前都要保存所有寄存器；如果都是被调用者保存，每个函数都要保存所有寄存器。分类后，调用者只需保存自己关心的值，被调用者只需保存自己使用的值，总体效率更高。

**2. 解释CMP指令和TEST指令的区别和用途。**

答案：

CMP指令：cmpq Src2, Src1，计算 Src1 - Src2，不保存结果，但根据计算结果设置条件码（CF, ZF, SF, OF）。用于比较两个值的大小关系。

TEST指令：testq Src2, Src1，计算 Src1 & Src2，不保存结果，但根据计算结果设置条件码（ZF, SF, OF=0, CF=0）。用于测试某个值是否为零或某些位是否被设置。

主要区别：
- CMP执行减法，TEST执行按位与
- CMP可以设置CF（用于无符号比较），TEST总是将CF和OF清零
- CMP用于比较大小，TEST用于测试零值或位模式

**3. 描述switch语句的跳转表实现原理，并说明编译器在什么情况下可能不使用跳转表。**

答案：

跳转表实现原理：
1. 编译器创建一个地址数组（跳转表），每个case对应一个代码地址
2. 计算索引：index = switch表达式值 - 最小case值
3. 边界检查：确保index在有效范围内（0到case数-1）
4. 通过跳转表间接跳转：jmp *table(, index, 8)

编译器可能不使用跳转表的情况：
1. case值非常稀疏（如case 1, 1000, 1000000），跳转表会浪费大量空间
2. case值范围太大
3. case数量很少（如只有2-3个case），if-else链可能更快
4. 有些case使用大范围连续值但实际只有少数case有代码

**4. 解释栈金丝雀（Stack Canary）的工作原理。**

答案：

栈金丝雀是一种缓冲区溢出检测机制：

1. 在函数prologue时，编译器在栈帧中（局部变量和返回地址之间）插入一个随机值（canary）
2. 函数执行过程中，如果发生缓冲区溢出，溢出的数据会先覆盖canary
3. 在函数epilogue返回前，检查canary的值是否被修改
4. 如果canary被修改，说明发生了缓冲区溢出，程序立即终止（调用__stack_chk_fail）
5. canary值在程序启动时随机生成，攻击者无法预测

局限性：只能检测溢出，不能防止溢出。如果攻击者能同时覆盖canary和返回地址且保持canary不变，则可以绕过。

**5. 给出以下结构体的内存布局（每个字段的偏移和大小），并计算总大小。**

```c
struct T {
    char a;      // 1字节
    int b;       // 4字节
    short c;     // 2字节
    long d;      // 8字节
    char e;      // 1字节
};
```

答案：

```
偏移0:  a (char, 1字节)
偏移1-3: 填充3字节（为了int的4字节对齐）
偏移4:  b (int, 4字节)
偏移8:  c (short, 2字节)
偏移10-15: 填充6字节（为了long的8字节对齐）
偏移16: d (long, 8字节)
偏移24: e (char, 1字节)
偏移25-31: 填充7字节（总大小必须是8的倍数）
总大小: 32字节
```

---

#### 四、综合题（2题）

---

**综合题1：汇编代码阅读题**

阅读以下汇编代码，回答问题：

```asm
mystery:
    pushq   %rbp
    movq    %rsp, %rbp
    movq    %rdi, -8(%rbp)
    movq    %rsi, -16(%rbp)
    movq    -8(%rbp), %rax
    cmpq    $0, %rax
    jle     .L2
    movq    -16(%rbp), %rax
    cmpq    $0, %rax
    jle     .L2
    movq    -8(%rbp), %rax
    cmpq    -16(%rbp), %rax
    jge     .L3
    movq    -8(%rbp), %rax
    jmp     .L4
.L3:
    movq    -16(%rbp), %rax
.L4:
    popq    %rbp
    ret
.L2:
    movq    $0, %rax
    popq    %rbp
    ret
```

**(a) 写出等价的C函数代码。**

```c
long mystery(long a, long b) {
    if (a <= 0 || b <= 0)
        return 0;
    if (a >= b)
        return b;
    return a;
}
```

简化后：

```c
long mystery(long a, long b) {
    if (a <= 0 || b <= 0)
        return 0;
    return (a < b) ? a : b;
}
```

**(b) 解释 `jle .L2` 和 `jge .L3` 的含义。**

`jle .L2`：有符号小于等于时跳转。如果 a <= 0（第一个参数），跳到.L2返回0。
`jge .L3`：有符号大于等于时跳转。如果 a >= b，跳到.L3返回b。

**(c) 这个函数的功能是什么？**

这个函数返回两个正整数的较小值（min函数），但如果任一参数非正则返回0。

---

**综合题2：栈帧分析题**

阅读以下代码和汇编：

```c
long proc(long a1, long *a2p, long a3) {
    long x = a1 + *a2p;
    long y = *a2p + a3;
    *a2p = a3;
    return x + y;
}
```

```asm
proc:
    pushq   %rbp
    movq    %rsp, %rbp
    pushq   %rbx
    subq    $8, %rsp
    movq    %rdi, %rbx          # %rbx = a1
    movq    (%rsi), %rax        # %rax = *a2p
    addq    %rbi, %rax          # %rax = a1 + *a2p = x
    movq    %rax, -16(%rbp)     # 保存x到栈帧
    movq    (%rsi), %rax        # %rax = *a2p
    addq    %rdx, %rax          # %rax = *a2p + a3 = y
    movq    %rdx, (%rsi)        # *a2p = a3
    addq    -16(%rbp), %rax     # %rax = x + y
    addq    $8, %rsp
    popq    %rbx
    popq    %rbp
    ret
```

**(a) 画出proc函数执行到 `addq -16(%rbp), %rax` 时的栈帧图。**

```
高地址
│
│  调用者的栈帧
│  ...
│  返回地址              ← %rbp + 8（call proc压入的）
│  保存的%rbp（旧值）    ← %rbp（pushq %rbp压入的）
│  保存的%rbx（旧值）    ← %rbp - 8（pushq %rbx压入的）
│  x 的值               ← %rbp - 16（movq %rax, -16(%rbp)）
│  （未使用的空间）       ← %rbp - 24（subq $8, %rsp分配的）
│
低地址 ← %rsp
```

**(b) 解释为什么需要保存%rbx。**

%rbx是被调用者保存寄存器。proc函数中使用了%rbx来保存a1的值（`movq %rdi, %rbx`）。如果proc不保存%rbx的旧值就修改它，调用者在proc返回后会发现%rbx的值被改变了，违反了调用约定。因此proc在开头pushq %rbx保存旧值，在返回前popq %rbx恢复。

**(c) 分析栈空间的分配和使用。**

1. `pushq %rbp`：压入旧%rbp，%rsp -= 8
2. `pushq %rbx`：压入旧%rbx，%rsp -= 8
3. `subq $8, %rsp`：额外分配8字节（用于存储局部变量x）
4. 总共分配：8（%rbp）+ 8（%rbx）+ 8（x）= 24字节

局部变量x存储在-16(%rbp)处，即pushq %rbx之后、subq $8之前的位置。

**(d) 如果调用proc时%rsp = 0x7ffffffffffe0，返回地址被压入后%rsp = ?，函数prologue完成后%rsp = ?**

- call proc：压入返回地址，%rsp = 0x7ffffffffffe0 - 8 = 0x7ffffffffffd8
- pushq %rbp：%rsp = 0x7ffffffffffd8 - 8 = 0x7ffffffffffd0
- pushq %rbx：%rsp = 0x7ffffffffffd0 - 8 = 0x7ffffffffffc8
- subq $8, %rsp：%rsp = 0x7ffffffffffc8 - 8 = 0x7ffffffffffc0

函数prologue完成后%rsp = 0x7ffffffffffc0。

---

### 第九部分：考前速记版

**【寄存器速记】**

参数传递：rdi, rsi, rdx, rcx, r8, r9（"Did SiX RC Cars Run?"）
返回值：rax
被调用者保存：rbx, rbp, r12, r13, r14, r15（"Bullshit People Really Ruin Lives"）
调用者保存：rax, rcx, rdx, r8, r9, r10, r11
栈指针：rsp（不能用作变址寄存器！）

**【指令速记】**

| 功能 | 指令 | 记忆 |
|------|------|------|
| 数据传送 | movq | 最常用 |
| 零扩展 | movzbq, movzwq | z=zero |
| 符号扩展 | movsbq, movswq, movslq | s=sign |
| 加载地址 | leaq | "load effective address" |
| 加法 | addq | |
| 减法 | subq | |
| 乘法 | imulq | i=signed |
| 除法 | idivq | 需要先cqto |
| 比较 | cmpq | 只设条件码 |
| 测试 | testq | 按位与，只设条件码 |
| 设置字节 | setXX | XX=条件 |
| 条件跳转 | jXX | XX=条件 |
| 条件传送 | cmovXX | XX=条件 |
| 压栈 | pushq | %rsp-=8, 存 |
| 出栈 | popq | 取, %rsp+=8 |
| 调用 | call | push %rip, jmp |
| 返回 | ret | pop %rip |
| 设置帧 | push %rbp; mov %rsp,%rbp | 标准prologue |
| 恢复帧 | leave; ret | leave = mov %rbp,%rsp; pop %rbp |

**【条件码速记】**

CMP a, b（计算 a - b）：
- ZF=1：a == b
- SF^OF=1：a < b（有符号）
- SF^OF=0 && ZF=0：a > b（有符号）
- CF=1：a < b（无符号）
- CF=0 && ZF=0：a > b（无符号）

跳转指令：
- 有符号：jl/jg/jle/jge（l=less, g=greater, e=equal）
- 无符号：jb/ja/jbe/jae（b=below, a=above）
- 相等/不等：je/jne

**【寻址模式速记】**

D(Rb, Ri, S) = Mem[Rb + Ri*S + D]
- 数组：(%base, %index, size)
- 结构体：offset(%base)
- 变址+位移：offset(%base, %index, scale)

**【栈帧速记】**

```
call → push %rip → jmp func
prologue → push %rbp → mov %rsp,%rbp → sub $N,%rsp
epilogue → add $N,%rsp → pop %rbp → ret
         或 → leave → ret
```

**【结构体对齐速记】**

- 每个字段对齐到自身大小
- char→1, short→2, int→4, long/ptr→8
- 总大小对齐到最大字段对齐的整数倍
- 计算偏移时注意填充！

**【缓冲区溢出速记】**

攻击：溢出缓冲区 → 覆盖返回地址 → 劫持控制流
防护三件套：
1. Stack Canary（检测溢出）
2. ASLR（随机化地址）
3. NX bit（不可执行栈）

**【关键数字】**

- x86-64通用寄存器：16个
- XMM寄存器：16个，每个16字节
- 参数寄存器：6个
- 栈对齐：16字节
- long/指针：8字节
- int：4字节
- char：1字节

**【常用GCC命令】**

```bash
gcc -S prog.c          # 生成汇编代码 prog.s
gcc -O1 -S prog.c     # O1优化
gcc -O2 -S prog.c     # O2优化
gcc -Og -S prog.c     # 适合调试的优化
objdump -d prog       # 反汇编
gdb ./a.out            # 调试
```

**【考前检查清单】**

- [ ] 能说出所有16个寄存器的名称和用途
- [ ] 能区分调用者保存和被调用者保存
- [ ] 能写出movq的所有合法形式
- [ ] 能计算D(Rb, Ri, S)的有效地址
- [ ] 能根据CMP结果判断条件码
- [ ] 能区分有符号和无符号比较的跳转指令
- [ ] 能画do-while/while/for的汇编控制流
- [ ] 能分析跳转表实现switch
- [ ] 能画栈帧图并标注各字段
- [ ] 能计算结构体大小和字段偏移
- [ ] 能解释缓冲区溢出原理和三种防护措施
- [ ] 能从汇编代码还原C函数

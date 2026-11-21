
**满分：100分**

**考试时间：120分钟**

---

## 一、选择题（每题2分，共20分）

### 1. 【第2章】关于补码表示，以下说法正确的是（ ）

A. 8位补码可以表示0~255  
B. 补码中0有两种表示  
C. 8位补码的范围是-128~127  
D. 补码加法不需要考虑溢出
---

### 2. 【第2章】设x为32位int类型，x = -2147483648，则表达式 x < -x 的结果是（ ）

A. true  
B. false  
C. 未定义行为  
D. 编译错误
---

### 3. 【第2章】IEEE 754单精度浮点数中，若阶码为255且尾数非0，则表示（ ）

A. 正无穷大  
B. 负无穷大  
C. NaN（Not a Number）  
D. 非规格化数
---

### 4. 【第3章】在x86-64架构中，指令 `movq %rax, (%rbx)` 的功能是（ ）

A. 将%rax的值复制到%rbx寄存器  
B. 将%rax的值写入%rbx指向的内存地址  
C. 将%rbx指向的内存值读入%rax  
D. 将%rbx的值写入%rax指向的内存地址
---

### 5. 【第3章】以下哪个x86-64寄存器属于被调用者保存（callee-saved）寄存器？（ ）

A. %rax  
B. %rdi  
C. %rbx  
D. %r10
---

### 6. 【第3章】条件跳转指令 `jg` 和 `ja` 的区别在于（ ）

A. jg用于无符号比较，ja用于有符号比较  
B. jg用于有符号比较，ja用于无符号比较  
C. 两者功能完全相同  
D. jg判断"大于"，ja判断"大于等于"
---

### 7. 【第6章】某Cache共有64个块，每块32字节，采用直接映射方式。则字节地址0x1234映射到的Cache块号是（ ）

A. 0x11  
B. 0x22  
C. 0x09  
D. 0x34
---

### 8. 【第6章】以下关于Cache缺失类型的说法中，正确的是（ ）

A. 增大Cache容量可以减少必然缺失（Compulsory Miss）  
B. 增大相联度可以减少冲突缺失（Conflict Miss）  
C. 使用LRU替换算法可以减少必然缺失  
D. 增大块大小可以减少容量缺失（Capacity Miss）
---

### 9. 【第7章】在链接过程中，关于强符号和弱符号的说法，正确的是（ ）

A. 函数定义是弱符号，未初始化全局变量是强符号  
B. 已初始化全局变量是强符号，未初始化全局变量是弱符号  
C. 所有全局符号都是强符号  
D. 用static修饰的全局变量是弱符号
---

### 10. 【第7章】动态链接中，PLT（Procedure Linkage Table）的主要作用是（ ）

A. 存储全局变量的运行时地址  
B. 实现延迟绑定（Lazy Binding），首次调用时解析函数地址  
C. 存储重定位条目信息  
D. 解析模块间的符号引用
---

## 二、大题

### 第1题（第2章，15分）数据表示与运算

**(1) 将十进制数-75表示为8位补码。（3分）**
---

**(2) 将8位补码11101011转换为十进制有符号数。（3分）**
---

**(3) 将单精度IEEE 754浮点数0xC0A00000转换为十进制数。要求写出完整的解码步骤。（5分）**
---

**(4) 表达式 `(x & (x-1))` 的功能是什么？请用文字描述并用具体数值举例说明。（4分）**
---

### 第2题（第3章，15分）栈帧分析

给定以下C代码和对应的x86-64汇编代码（ATT格式）：

```c
long foo(long a, long b, long c) {
    long x = a + b;
    long y = x - c;
    return y;
}

long bar() {
    long r = foo(1, 2, 3);
    return r + 10;
}
```

```asm
foo:
    pushq   %rbp
    movq    %rsp, %rbp
    movq    %rdi, -8(%rbp)
    movq    %rsi, -16(%rbp)
    movq    %rdx, -24(%rbp)
    movq    -8(%rbp), %rax
    addq    -16(%rbp), %rax
    movq    %rax, -32(%rbp)
    movq    -32(%rbp), %rax
    subq    -24(%rbp), %rax
    movq    %rax, -40(%rbp)
    movq    -40(%rbp), %rax
    popq    %rbp
    ret

bar:
    pushq   %rbp
    movq    %rsp, %rbp
    subq    $16, %rsp
    movl    $3, %edx
    movl    $2, %esi
    movl    $1, %edi
    call    foo
    movq    %rax, -8(%rbp)
    movq    -8(%rbp), %rax
    addq    $10, %rax
    leave
    ret
```

**(1) 画出执行call foo指令后、进入foo函数但尚未执行pushq %rbp时的栈帧状态。要求标出%rsp、%rbp、返回地址、参数的位置和内容。（6分）**
---

**(2) 在foo函数执行完"subq -24(%rbp), %rax"指令后，%rax的值是多少？给出计算过程。（3分）**
---

**(3) bar函数中的leave指令等价于哪两条指令？说明其作用。（3分）**
---

**(4) 若foo函数改为不保存%rbp（即不使用帧指针），栈帧布局会有什么变化？这种优化的优缺点是什么？（3分）**
---

### 第3题（第3章，15分）C与汇编翻译

给定以下C函数：

```c
long array_sum(long *a, long n) {
    long i, sum = 0;
    for (i = 0; i < n; i++) {
        sum += a[i];
    }
    return sum;
}
```

**(1) 写出该函数对应的x86-64汇编代码（ATT格式），假设使用-O1优化级别。要求使用%rdi存放a，%rsi存放n，%rax存放sum，%rdx存放i。标出关键注释。（10分）**
---

**(2) 数组访问a[i]在汇编中对应的寻址方式是什么？若a的首地址为0x1000，每个元素8字节，当i=5时，给出具体的地址计算。（3分）**
---

**(3) 若编译器使用-O2优化级别，可能会使用什么技术来优化循环？简述其原理。（2分）**
---

### 第4题（第3章，10分）数据对齐与结构体

在x86-64/Linux系统下（对齐要求：char=1字节对齐，int=4字节对齐，short=2字节对齐，double=8字节对齐），给定以下结构体：

```c
struct S {
    char c;
    int i;
    short s;
    double d;
};
```

**(1) 画出该结构体的内存布局图，标出每个字段的起始偏移量（offset）和填充字节（padding）的位置。（4分）**
---

**(2) 计算sizeof(struct S)的值，并给出计算过程。（3分）**
---

**(3) 如果将字段顺序重新排列为：char c, short s, int i, double d，计算新的sizeof值。这说明了什么设计原则？（3分）**
---

### 第5题（第6章，15分）Cache分析

某计算机系统的Cache参数如下：
- Cache总容量：256字节
- 块大小（Block Size）：16字节
- 映射方式：直接映射
- 主存按字节编址，地址宽度为16位

**(1) 该Cache共有多少个块？地址的Tag、Index、Offset字段各需要多少位？请给出计算过程。（5分）**
---

**(2) 依次访问以下字节地址序列：0x00, 0x10, 0x20, 0x01, 0x11, 0x21, 0x02, 0x12。请列出每次访问的Hit/Miss情况，并计算命中率。（6分）**
---

**(3) 若将Cache改为2路组相联（容量仍为256字节，块大小仍为16字节），重新计算(2)中访问序列的命中率。说明相联度提高对命中率的影响。（4分）**
---

### 第6题（第7章，10分）链接与重定位

假设有两个源文件main.c和swap.c：

```c
// main.c
extern long swap(long *xp, long *yp);
long buf[2] = {1, 2};

int main() {
    long s = swap(buf, buf+1);
    return 0;
}

// swap.c
long swap(long *xp, long *yp) {
    long t0 = *xp;
    long t1 = *yp;
    *xp = t1;
    *yp = t0;
    return t0 + t1;
}
```

经编译汇编后，main.o的部分反汇编代码如下（地址为相对main.o起始的偏移）：

```
0000000000000000 <main>:
   0:   pushq   %rbp
   1:   movq    %rsp, %rbp
   4:   subq    $16, %rsp
   8:   leaq    8(%rsp), %rdx
   d:   leaq    0x0(%rip), %rsi    # R_X86_64_PC32  buf+8
  13:   leaq    0x0(%rip), %rdi    # R_X86_64_PC32  buf
  19:   callq   19 <main+0x19>     # R_X86_64_PC32  swap
  1e:   movq    %rax, -8(%rbp)
  22:   movl    $0, %eax
  27:   leave
  28:   ret
```

**(1) 说明链接器在处理main.o时需要完成的两个主要步骤。（2分）**
---

**(2) 假设链接后，swap函数的最终地址为0x400520，main函数的起始地址为0x400410。计算callq指令（地址0x19处）重定位后的目标偏移量（即e8后面的4字节值），给出完整计算过程。（5分）**
---

**(3) 简述动态链接相比静态链接的两个主要优点，并说明动态链接中GOT和PLT各自的作用。（3分）**
---

**试卷结束**

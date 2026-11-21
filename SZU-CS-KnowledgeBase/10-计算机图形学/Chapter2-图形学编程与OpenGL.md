# 第 2 章 图形学编程与 OpenGL

> **课件来源**：`CG_ch02.pptx`（54 页）
> **参考教材**：Angel《交互式计算机图形学》第 2 章（Sec. 2.1–2.7）
> **本章定位**：把第 1 章的虚拟照相机模型落地为可运行代码——**现代 OpenGL（3.3 Core）的可编程管线**。

---

## 本章脉络

| 节 | 主题 | 对应教材 |
| --- | --- | --- |
| 1 | 图形编程与图形 API | Sec. 2.1 |
| 2 | OpenGL 编程与着色器语言 | Sec. 2.2–2.3 |
| 3 | OpenGL 的图元与观察 | Sec. 2.4–2.5 |
| 4 | OpenGL 的属性与颜色 | Sec. 2.6 |
| 5 | 初始化与程序结构 | — |
| 6 | 交互方式 | — |

---

## 一、图形编程与图形 API

### 1.1 图形编程的要素

写一个图形程序需要同时决定四件事：

| 要素 | 选项 |
| --- | --- |
| 编程语言 | C/C++ / Java / Python / JavaScript（Web） |
| 运行平台 | Windows / macOS / iOS / Android / 浏览器 |
| 开发工具 | Visual Studio / Qt / Python |
| **图形 API** | OpenGL、Direct3D、GPU 编程 API（着色器、CUDA、OpenCL） |

其中**图形 / 几何数据与算法**是图形学本身的内容：

- 形体（曲面）、位置、空间变换的**数学表达与计算机存储方式**
- 算法：线性代数、微积分、数值计算、空间解析几何

### 1.2 图形系统与图形 API 的关系

```
应用程序
   ↓ 调用 API
图形 API（控制显卡的编程接口：计算资源 + 存储资源）
   ↓
图形系统（GPU + 显存 + 显示设备）
   ↓
图像
```

**API 的职责**：输入显示内容（三维场景 / 模型），输出图像。

### 1.3 图形 API 的发展史（关键节点）

| 年份 | 事件 | 意义 |
| --- | --- | --- |
| 1992 | OpenGL ARB 1.0 | 开放标准确立 |
| 1995 | Direct3D 1.0 | 微软入场 |
| 2004 | OpenGL 2.0 | 引入**顶点 / 片段着色器** |
| 2004 | Direct3D 9.0c | — |
| 2009 | OpenGL 3.1 | **完全基于着色器** |
| 2009 | Direct3D 11.0 | — |
| 2012 | OpenGL 4.1 | 新增**几何着色器** |
| 2015 | HTML5 发布，WebGL 流行 | 浏览器端 3D |

### 1.4 OpenGL vs Direct3D

| 维度 | OpenGL | Direct3D |
| --- | --- | --- |
| 性质 | 跨平台**开放式标准** | Windows **专利 API** |
| 扩展性 | 可扩展机制 | 一致性好 |
| 硬件管理 | 底层实现管理硬件 | 应用程序管理硬件资源 |
| 兼容性 | — | **非向下兼容**（更新快，版本割裂） |
| 主战场 | 专业图形应用、科研、教学 | 计算机游戏 |

### 1.5 OpenGL 3.1 的分水岭意义

这是本课程选择 3.3 Core 的历史原因：

- **完全基于 shader**，没有缺省的 shader
- 每个应用程序**必须**提供 vertex shader + fragment shader
- **取消立即绘制模式（immediate mode）** —— `glBegin/glEnd` 被废弃
- 减少状态变量
- 废弃 OpenGL 2.5 版本新增的多数功能
- **非向后兼容**：早期程序不能确保在 3.1 库下运行

### 1.6 派生版本

| 版本 | 说明 |
| --- | --- |
| **OpenGL ES 1.0** | 简化版 OpenGL 2.1，面向手机 / PDA / 游戏主机 |
| **OpenGL ES 2.0** | 简化版 OpenGL 3.1，Shader based |
| **WebGL** | OpenGL ES 2.0 的 **JavaScript 实现**，用于 3D 网页与网页游戏 |
| **OpenGL 4.1 / 4.2** | 新增 geometry shaders 与 tessellator |

### 1.7 图形 API 的通用使用流程

不论哪个 API，程序骨架永远是同样的五步：

```
初始化系统 → 构建几何表示 → 送入 GPU → 绘制 → 清理
```

课件用 Sierpinski 程序伪代码表达：

```c
function sierpinski() {
    initialize_the_system();
    p = find_initial_point();
    for (some_number_of_points) {
        q = generate_a_point(p);   // 在 CPU 上生成几何
        store_the_point(q);
        p = q;
    }
    send_all_points_to_GPU();      // 上传显存
    display_data_on_GPU();         // 绘制
    cleanup();
}
```

---

## 二、OpenGL 编程与着色器语言

### 2.1 两代 Hello World 的对比

**旧版（OpenGL 2.0，立即模式）** —— 现已废弃，仅作对照：

```c
#include <GL/glut.h>
void mydisplay() {
    glClear(GL_COLOR_BUFFER_BIT);
    glBegin(GL_POLYGON);
        glVertex2d(-0.5, -0.5);
        glVertex2d(-0.5,  0.5);
        glVertex2d( 0.5,  0.5);
        glVertex2d( 0.5, -0.5);
    glEnd();
    glFlush();
}
int main(int argc, char* argv[]) {
    glutInit(&argc, argv);
    glutCreateWindow("简单示例");
    glutDisplayFunc(mydisplay);
    glutMainLoop();
}
```

**要点**：顶点数据夹在 `glBegin/glEnd` 之间逐个提交，每帧重复传输，是性能瓶颈的根源。

### 2.2 新版（OpenGL 3.3 Core + GLFW + GLAD）程序骨架

```cpp
#include "Angel.h"

const int NUM_POINTS = 3;

void init() {
    // 1) 顶点数据
    glm::vec2 vertices[3] = {
        glm::vec2(-0.75, -0.75), glm::vec2(0.0, 0.75), glm::vec2(0.75, -0.75)
    };

    // 2) VAO：记录"如何解读 VBO"
    GLuint vao;
    glGenVertexArrays(1, &vao);
    glBindVertexArray(vao);

    // 3) VBO：把顶点数据放进显存
    GLuint buffer;
    glGenBuffers(1, &buffer);
    glBindBuffer(GL_ARRAY_BUFFER, buffer);
    glBufferData(GL_ARRAY_BUFFER, sizeof(vertices), vertices, GL_STATIC_DRAW);

    // 4) 编译链接着色器
    GLuint program = InitShader("shaders/vshader.glsl", "shaders/fshader.glsl");
    glUseProgram(program);

    // 5) 把着色器变量与 VBO 绑定
    GLuint location = glGetAttribLocation(program, "vPosition");
    glEnableVertexAttribArray(location);
    glVertexAttribPointer(location, 2, GL_FLOAT, GL_FALSE, 0, BUFFER_OFFSET(0));

    glClearColor(1.0, 1.0, 1.0, 1.0);   // 白色背景
}

void display(void) {
    glClear(GL_COLOR_BUFFER_BIT);
    glDrawArrays(GL_TRIANGLES, 0, NUM_POINTS);
    glFlush();
}

int main(int argc, char **argv) {
    glfwInit();                                    // 必须第一个调用
    glfwWindowHint(GLFW_CONTEXT_VERSION_MAJOR, 3);
    glfwWindowHint(GLFW_CONTEXT_VERSION_MINOR, 3);
    glfwWindowHint(GLFW_OPENGL_PROFILE, GLFW_OPENGL_CORE_PROFILE);
#ifdef __APPLE__
    glfwWindowHint(GLFW_OPENGL_FORWARD_COMPAT, GL_TRUE);
#endif

    GLFWwindow* window = glfwCreateWindow(512, 512, "Red Triangle", NULL, NULL);
    if (window == NULL) { glfwTerminate(); return -1; }
    glfwMakeContextCurrent(window);
    glfwSetFramebufferSizeCallback(window, framebuffer_size_callback);

    // 调用任何 OpenGL 函数之前初始化 GLAD
    if (!gladLoadGLLoader((GLADloadproc)glfwGetProcAddress)) return -1;

    init();
    while (!glfwWindowShouldClose(window)) {
        display();
        glfwSwapBuffers(window);   // 交换颜色缓冲
        glfwPollEvents();          // 检查键盘/鼠标事件
    }
    return 0;
}

void framebuffer_size_callback(GLFWwindow* window, int width, int height) {
    glViewport(0, 0, width, height);
}
```

**执行顺序不可调换**：`glfwInit` → 配置 hint → 创建窗口 → `glfwMakeContextCurrent` → `gladLoadGLLoader` → 之后才能调用任何 `gl*` 函数。

### 2.3 VAO 与 VBO —— 最容易被问到的两个对象

| 对象 | 英文 | 本质 | 解决什么问题 |
| --- | --- | --- | --- |
| **VBO** | Vertex Buffer Object | 显存中的**一块数据区**，存放顶点属性（坐标、颜色、法向、纹理坐标） | 避免逐顶点函数调用的巨大传输开销 |
| **VAO** | Vertex Array Object | **状态容器**，记录"这批数据如何解读 + 从哪个 VBO 取" | 避免每次绘制都重复调用一堆绑定函数 |

一句话区分（课件注释的精确表述）：

> VBO 只是**一堆数值**，OpenGL 并不知道每个数值代表什么含义；VAO 定义一种**格式**——"每次只取 VBO 里的 x,y,z"或"每次只取 r,g,b"。渲染时绑定不同 VAO，就能以不同格式解读同一份 VBO。

**关键函数参数**（`glVertexAttribPointer` 六参数，考试高频）：

```c
glVertexAttribPointer(index, size, type, normalized, stride, pointer);
//                    ↑     ↑     ↑      ↑          ↑       ↑
//              属性位置  分量数 数据类型 是否归一化 顶点间偏移 首个分量偏移
```

课件示例 `glVertexAttribPointer(location, 2, GL_FLOAT, GL_FALSE, 0, BUFFER_OFFSET(0))`：位置属性、2 个分量、float、不归一化、无跨距（紧密排列）、从 0 开始。

### 2.4 GLSL 着色器

**着色器（Shader）= GPU 上运行的图元处理小程序**。

| 着色器 | 处理对象 | 阶段 |
| --- | --- | --- |
| **顶点着色器**（vertex shader） | 每个**顶点** | 光栅化之前的顶点几何处理 |
| **片段着色器**（fragment shader） | 每个**片段** | 光栅化产生片段之后，决定像素颜色 |
| 几何着色器（geometry shader） | 图元 | OpenGL 4.1 起，位于两者之间 |

最小示例：

```glsl
// vshader.glsl
#version 330 core
in  vec3 vPosition;
void main() {
    gl_Position = vec4(vPosition, 1.0);
}
```

```glsl
// fshader.glsl
#version 330 core
out vec4 fColor;
void main() {
    fColor = vec4(1.0, 0.0, 0.0, 1.0);   // 纯红
}
```

**数据流**：CPU 顶点数组 → VBO → `vPosition`（顶点着色器输入）→ `gl_Position`（裁剪空间坐标）→ 光栅化 → 片段着色器 → `fColor` → 帧缓存。

`InitShader(vs, fs)` 封装了编译、链接、生命周期管理（`glCreateShader` / `glShaderSource` / `glCompileShader` / `glAttachShader` / `glLinkProgram`）。

### 2.5 OpenGL 的库分层

| 库 | 全称 | 职责 |
| --- | --- | --- |
| **核心库** | OpenGL Core Library（`gl*`） | 图元、变换、属性、状态 |
| **实用库** | GLU（`glu*`） | 高层几何辅助（如 `gluLookAt`、二次曲面） |
| **工具库** | GLUT / **GLFW** | 窗口、输入、事件循环（跨平台窗口抽象） |
| **封装库** | GLEW / **GLAD** | 加载函数指针（运行时动态获取 `gl*` 地址） |

> GLAD 要解决的问题：OpenGL 函数地址由显卡驱动在运行时提供，编译期链接不到，必须通过 `glfwGetProcAddress` 查表。

### 2.6 API 接口函数的六大类

| 类别 | 功能 | 例子 |
| --- | --- | --- |
| **图元函数** | 绘制对象：点、线段、多边形 | `glDrawArrays` |
| **属性函数** | 决定显示方式：颜色、线宽、点大小 | `glColor*`、`glPointSize` |
| **观察函数** | 视图设置 | **没有直接的观察函数**，通过几何变换得到期望视图 |
| **变换函数** | 矩阵变换：观察、建模 | `Translate`、`Rotate*`、`Scale` |
| **输入函数** | 交互式程序开发 | `glfwSetMouseButtonCallback` |
| **控制函数** | 窗口协同 | `glfwCreateWindow` |
| **查询函数** | 信息查询 | `glGetString` |

> 特别注意：**OpenGL 没有"看相机"的函数**，所谓设定相机就是把模型视图矩阵设为相机的逆变换。这是第 3、4 章反复出现的核心思想。

---

## 三、图元与观察

### 3.1 图元的概念

**图元（Primitives）**：显卡处理流水线能够理解的几何与图像数据单元，分两类：

- **几何图元**：点、线段、三角形、多边形及其组合
- **光栅图元**：像素、位图、图像

### 3.2 图元的处理流水线

```
顶点 → 变换 → 投影 → 剪裁 → 光栅化 → 像素操作 → 帧缓冲区
        └──────── 几何处理流水线 ────────┘   └─ 像素流水线 ─┘
```

### 3.3 OpenGL 图元类型

| 类别 | 常量 | 说明 |
| --- | --- | --- |
| 点 | `GL_POINTS` | 每个顶点独立成点 |
| 三角形 | `GL_TRIANGLES` | 每 3 个顶点一个三角形 |
| 三角形带 | `GL_TRIANGLE_STRIP` | 相邻三角形共享一条边，n 个顶点产生 n−2 个三角形 |
| 三角形扇 | `GL_TRIANGLE_FAN` | 所有三角形共享首个顶点 |
| 四边形 | `GL_QUADS` | 每 4 个顶点一个四边形（Core Profile 已弃用） |
| 四边形带 | `GL_QUAD_STRIP` | — |
| 多边形 | `GL_POLYGON` | 任意凸多边形（已弃用） |

**三角形是唯一被硬件原生支持的图元**，所有多边形最终都要三角化。

### 3.4 多边形的三种性质

| 性质 | 定义 | 意义 |
| --- | --- | --- |
| **平面多边形** | 所有顶点共面 | 才能定义唯一法向 |
| **简单多边形** | 边除相邻边外互不相交（无自交） | 内部区域良定义 |
| **凸多边形** | 内部任意两点的连线仍在内部 | 易于填充、易于判断内外 |

课件同时展示"凸多边形"与"非简单多边形"（自交的星形）作为反例。

### 3.5 多边形近似与三角剖分

**多边形近似球面**：用参数方程生成网格顶点，用许多小四边形 / 三角形逼近理想曲面。

$$
x(\theta,\varphi) = \sin\theta\cos\varphi,\quad
y(\theta,\varphi) = \cos\theta\cos\varphi,\quad
z(\theta,\varphi) = \sin\varphi
$$

（$\theta$ 为经度、$\varphi$ 为纬度，单位球。）

**三角剖分（Triangulation）** 的三种用途：

1. **多边形三角剖分**：把任意（非凸、带洞）多边形分解为三角形，解决复杂多边形无法直接光栅化的问题
2. **Delaunay 三角剖分**：给定点集，使所有三角形的最小角最大化（"最优"网格），广泛用于有限元与曲面重建
3. **曲面细分（subdivision）**：把多边形递归剖分为更细的多边形网格，提升细节层次

### 3.6 相机模型

相机模型决定了三件事：

1. 三维空间（场景）的**可见性**
2. 模拟真实镜头的**射影变换效果**（近大远小）
3. 物体在绘制窗口中的**精确位置**

**最常用的相机模型是针孔相机模型（pinhole camera model）**。

### 3.7 OpenGL 中的默认相机

| 属性 | 默认值 |
| --- | --- |
| 位置 | 相机坐标系**原点** |
| 朝向 | 指向 **$z$ 轴负方向** |
| 视景体 | 中心在原点、**边长 2 的立方体**（即 $[-1,1]^3$） |
| 投影 | 正交（点沿 $z$ 轴投影到 $z=0$ 平面） |

默认世界坐标系与相机坐标系重合，所以相机位于原点时**无法观察同样位于原点的模型** —— 必须先把相机退后（沿 $+z$ 平移）或用视图矩阵移开。

**二维观察**：在 $z=0$ 平面上，观察矩形 / 剪裁矩形直接就是视景体的 $xy$ 截面。

---

## 四、属性与颜色

### 4.1 属性的概念

**属性（Attribute）** 是 OpenGL **状态（state）** 的一部分，确定对象的外观：

- 颜色
- 点的大小
- 线段的宽度、虚实模式（stipple）
- 多边形的模式（填充 / 线框 / 点）

**关键性质**：属性不属于对象本身，而是"当前状态"。渲染时才把这些状态**赋给**对象。

### 4.2 可见光

- 可见光是电磁波的一部分，即**人类视觉系统对其有反应**的那一段
- 波长约 **350–780 nm**（纳米，$10^{-9}$ m）
- **波长长 → 红**，**波长短 → 蓝**

> 注意：可见光范围是**生理学定义**而非物理学定义，不同个体略有差异。

### 4.3 RGB 颜色模型

- 颜色的三个分量在**帧缓冲区中分开存储**
- 通过对各分量作代数操作导出结果（可用于混色、亮度调节）
- 取值范围：

| 函数 | 范围 |
| --- | --- |
| `glColor3f` | 0.0（无）～ 1.0（全部） |
| `glColor3ub` | 0 ～ 255 |

**常见 RGB 取值**：黑 (0,0,0)、白 (1,1,1)、红 (1,0,0)、绿 (0,1,0)、蓝 (0,0,1)、青 (0,1,1)、品红 (1,0,1)、黄 (1,1,0)。

### 4.4 索引颜色

- 由一组 RGB 值构成**颜色表（color lookup table / palette）**，"颜色"是表中项的**索引**
- 优点：**需要更少的内存**（索引通常只有 8 位，即 256 色，而真彩色每像素 24 位）
- 现状：**重要性已下降** —— 内存价格下降促使更多颜色被直接使用，现代系统几乎全用真彩色

### 4.5 颜色与状态

`glColor*` 设置的颜色**成为状态的一部分**，后续的构造过程都使用这一颜色，**直至被修改**。

```c
glColor3f(1.0, 0.0, 0.0);  glVertex2f(...);  // 红
glColor3f(0.0, 1.0, 0.0);  glVertex2f(...);  // 绿
```

这产生了**平滑着色（smooth shading / Gouraud shading）**：每个顶点不同颜色，三角形内部由光栅化器**线性插值**，形成渐变。

---

## 五、Sierpinski 镂垫：完整程序结构

### 5.1 二维构造

算法本质是一个**递归细分**：

1. 从一个三角形开始
2. 连接三边中点，**去掉中间的三角形**，留下 3 个小三角形
3. 对每个小三角形重复上述过程

用多边形近似，$k$ 层递归后剩 $3^k$ 个三角形、$3^{k+1}$ 个顶点。

### 5.2 递归代码

```cpp
void divide_triangle(point2 a, point2 b, point2 c, int k) {
    if (k > 0) {
        // 计算三条边的中点
        point2 ab = (a + b) / 2.0;
        point2 ac = (a + c) / 2.0;
        point2 bc = (b + c) / 2.0;
        // 递归三个角上的子三角形（中间那个被丢弃）
        divide_triangle(a, ab, ac, k - 1);
        divide_triangle(c, ac, bc, k - 1);
        divide_triangle(b, bc, ab, k - 1);
    } else {
        triangle(a, b, c);   // 递归到叶子才真正绘制
    }
}
```

> **观察**：这是"用最少的存储表达复杂结构"的范例 —— 顶点不预先生成，而在递归出口实时产生。但若用 `glBegin/glEnd` 立即模式绘制，$k$ 较大时顶点数爆炸（$3^k$），现代做法是把顶点批量写入 VBO 再一次性 `glDrawArrays`。

### 5.3 二维到三维

只需三处修改：

| 修改点 | 二维 | 三维 |
| --- | --- | --- |
| 数据类型 | `typedef GLfloat point2[2]` | `typedef GLfloat point3[3]` |
| 顶点函数 | `glVertex2f` | `glVertex3f` |
| 投影 | — | `glOrtho`（设置三维正交视景体） |

从**四面体**开始迭代：细分四面体的**四个面**。

```cpp
void divide_tetra(point3 a, point3 b, point3 c, point3 d, int m) {
    if (m > 0) {
        point3 mid[6];
        mid[0] = (a + b) / 2.0;  mid[1] = (a + c) / 2.0;  mid[2] = (a + d) / 2.0;
        mid[3] = (b + c) / 2.0;  mid[4] = (c + d) / 2.0;  mid[5] = (b + d) / 2.0;
        // 由 6 个中点构造 4 个子四面体
        divide_tetra(a,      mid[0], mid[1], mid[2], m - 1);
        divide_tetra(mid[0], b,      mid[3], mid[5], m - 1);
        divide_tetra(mid[1], mid[3], c,      mid[4], m - 1);
        divide_tetra(mid[2], mid[5], mid[4], d,      m - 1);   // 课件此处 mid[5] 重复，应为 mid[4]
    } else {
        tetra(a, b, c, d);
    }
}
```

> 四面体有 6 条棱 → 6 个中点；每个子四面体由 1 个原顶点 + 3 个中点构成。

### 5.4 绘制部分的三件事

| 步骤 | 做法 |
| --- | --- |
| 准备数据 | CPU 端生成顶点数组 |
| 送入 GPU | `glGenBuffers` → `glBindBuffer` → `glBufferData` |
| 绘制 | `glDrawArrays(GL_POINTS, 0, NUM_POINTS)` |

### 5.5 API 调用之后：着色器接手

| 阶段 | 着色器 | 工作 |
| --- | --- | --- |
| 光栅化前 | 顶点着色器 | 对**每个顶点**做几何变换，输出 `gl_Position` |
| 光栅化后 | 片段着色器 | 对**每个片段**计算像素颜色（片段由光栅化阶段产生） |

---

## 六、图形编程的交互方式

### 6.1 交互类型

- 响应各类输入设备
- 二维 / 三维**旋转、平移、缩放**
- 拾取（picking）、框选
- 三维控件
- 实时重绘制（real-time redraw）

### 6.2 事件驱动模型

图形程序不是"顺序执行到底"，而是**主循环 + 回调函数**：

```
main() 建立窗口并注册回调 → 进入事件循环 → 事件发生 → 调用对应回调 → 回到循环
```

**鼠标回调**：

```cpp
glfwSetMouseButtonCallback(mainwindow, mouse_button_callback);

void mouse_button_callback(GLFWwindow* window, int button, int action, int mode) {
    if (button == GLFW_MOUSE_BUTTON_LEFT && action == GLFW_PRESS) {
        // 左键按下
    } else if (button == GLFW_MOUSE_BUTTON_RIGHT && action == GLFW_PRESS) {
        // 右键按下
    }
}
```

**键盘回调**：

```cpp
glfwSetKeyCallback(mainwindow, key_callback);

void key_callback(GLFWwindow* window, int key, int scancode, int action, int mode) {
    if (key == GLFW_KEY_ESCAPE && action == GLFW_PRESS) {
        glfwSetWindowShouldClose(window, true);
    } else if (key == GLFW_KEY_A && action == GLFW_PRESS) {
        // ...
    }
}
```

### 6.3 双缓存（double buffering）

| 概念 | 说明 |
| --- | --- |
| 刷新频率 | 60–100 Hz |
| 写数据与刷新 | **异步** |
| **前端缓存** | 正在显示的图像 |
| **后端缓存** | 正在绘制的内容 |
| 申请方式 | **GLFW 默认启用**双缓存 |
| 交换 | `glfwSwapBuffers(window)` |
| 清空 | 每帧 `glClear(GL_COLOR_BUFFER_BIT)` 清后端缓存 |

**必须用双缓存的原因**：若只有单缓存，刷新扫描线读到"正在被改写"的像素，会看到画面撕裂（tearing）。双缓存保证显示的是完整的一帧。

---

## 七、本章要点回顾

1. 现代 OpenGL（3.1+）**完全基于着色器**，必须有 vertex + fragment shader，且**非向后兼容**。
2. 程序五步：初始化 → 构建几何 → 上传 GPU → 绘制 → 清理。
3. **VBO 存数据，VAO 存"如何解读数据"的格式**；`glVertexAttribPointer` 六参数要能默写。
4. 顶点着色器管**每个顶点**，片段着色器管**每个片段**；`gl_Position` 是裁剪空间输出。
5. 库分四层：核心库 / GLU / GLUT·GLFW / GLEW·GLAD。
6. **三角形是硬件原生图元**，多边形必须三角化；凸、简单、平面是三个独立的多边形性质。
7. 属性是**状态**不是对象属性，`glColor*` 的值一直生效到被改写。
8. 颜色两种表示：**RGB 真彩色**（分量独立存储）与**索引颜色**（查表，省内存）。
9. 交互靠**事件驱动 + 回调**；显示必须**双缓存**，每帧交换 + 清屏。
10. OpenGL **没有观察函数** —— 相机是通过变换矩阵"反向"实现的。

---

## 附：实验安排

| 实验 | 内容 |
| --- | --- |
| 实验 1.1 | 环境配置（对应 §2.2 新版 Hello World） |
| 实验 1.2 | 二维简单绘制 |
| 实验 1 | OpenGL 基本绘制：绘制多个简单二维图形，撰写详细实验报告 |

# 第 5 章（下） 光照实现与多边形明暗绘制

> **课件来源**：`CG_ch05_2.pptx`（35 页，其中第 1–6 页为第 5 章（上）回顾，本笔记从第 7 页起）
> **参考教材**：Angel《交互式计算机图形学》第 6 章（光照与明暗）
> **本讲定位**：把 Phong 模型变成可运行的代码（Blinn-Phong 改进 → 法向 → OpenGL 参数 → 着色器实现），再回答"离散的多边形网格如何看起来光滑"（均匀 / Gouraud / Phong 三种着色），最后用递归细分把球面"逼近"光滑，并指出局部模型的局限。

---

## 本讲脉络

| 节 | 主题 | 核心问题 |
| --- | --- | --- |
| 1 | Blinn-Phong 改进 | 如何省掉反射向量的计算？ |
| 2 | 法向计算 | 法向从哪来？错了会怎样？ |
| 3 | OpenGL 光照参数 | 光源与材质如何传进管线？ |
| 4 | 光照模型的实现 | 应用 / 顶点着色器 / 片元着色器三种层次 |
| 5 | 多边形明暗绘制 | 平坦的三角形如何呈现光滑表面？ |
| 6 | 递归细分逼近球面 | 几何上如何进一步提高光滑度？ |
| 7 | 全局光照 | 局部模型差在哪？ |

---

## 一、Blinn-Phong 模型

Phong 模型中，镜面光反射项**计算量较大**：需要为每个顶点计算一个新的**反射向量** $\mathbf{r}$。

**Blinn 的改进**：利用**半角向量**（halfway vector），避免求反射角：

$$\mathbf{h} = \frac{\mathbf{l} + \mathbf{v}}{|\mathbf{l} + \mathbf{v}|}$$

$\mathbf{h}$ 是 $\mathbf{l}$ 和 $\mathbf{v}$ 的**平分单位向量**。当 $\mathbf{l}$、$\mathbf{n}$、$\mathbf{v}$ 在同一平面时：

$$\angle(\mathbf{r}, \mathbf{v}) = 2\,\angle(\mathbf{n}, \mathbf{h})$$

因此可以用 $(\mathbf{n}\cdot\mathbf{h})^{\alpha'}$ 替换 $(\mathbf{r}\cdot\mathbf{v})^{\alpha}$：

$$I_s \approx k_s (\mathbf{n}\cdot\mathbf{h})^{\alpha'} L_s$$

- 计算更高效：**不需要显式构造反射向量**，只多一次向量加法与归一化；
- 可取适当的 $\alpha'$ 以**匹配光斑大小**（$\alpha'$ 与 Phong 的 $\alpha$ 数值上略有差异）。

> 现代 OpenGL 固定管线与大多数实时引擎默认实现的是 **Blinn-Phong**。

---

## 二、法向的计算

法向对光照计算有着重要作用：**如果法向计算有误，会造成许多绘制结果的缺陷**（暗斑、接缝、面片感）。

### 2.1 三角形的法向

给定三角形的三个顶点 $v_0, v_1, v_2$：

$$\mathbf{n} = \frac{(v_1 - v_0) \times (v_2 - v_1)}{|(v_1 - v_0) \times (v_2 - v_1)|}$$

即两条边向量做叉积后归一化。

### 2.2 球面法向

- 球面方程（隐式）：

$$x^{2} + y^{2} + z^{2} = r^{2}$$

- 法向可用**梯度方向**计算：

$$\mathbf{n} = \nabla f = (2x,\, 2y,\, 2z) \quad\Longrightarrow\quad \mathbf{n} = \frac{(x,\, y,\, z)}{r}$$

- 用**参数表示**：

$$p(\theta, \phi) = (r\sin\theta\cos\phi,\ r\cos\theta,\ r\sin\theta\sin\phi)$$

  其法向就是单位化的位置向量（对参数曲面，法向 = $\partial p/\partial\theta \times \partial p/\partial\phi$ 的方向）。

---

## 三、在 OpenGL 中指定光照参数

OpenGL 的**固定图形管线实现 Blinn-Phong 光照模型**；可编程着色器则可以实现多种光照模型。配合光照模型，需指定**光源**与场景中物体的**材质**。

OpenGL 明暗处理四步：

1. **启用明暗处理功能**，并选择模式；
2. **计算或者指定法向量**；
3. **指定光源**；
4. **指定材料属性**。

### 3.1 光源参数

| 参数 | 含义 |
| --- | --- |
| 环境光分量 | 该光源贡献的环境光 |
| 漫反射分量 | 该光源的漫反射颜色 |
| 镜面反射分量 | 该光源的镜面反射颜色 |
| 光源位置或方向 | $w=1$ 为位置（点光源/聚光灯），$w=0$ 为方向（远距离光源） |
| 衰减参数 | 常数 / 线性 / 二次项 $a, b, c$ |

```cpp
color4 light_diffuse  = color4(1.0, 0.0, 0.0, 1.0);
color4 light_ambient  = color4(1.0, 0.0, 0.0, 1.0);
color4 light_specular = color4(1.0, 0.0, 0.0, 1.0);
point4 light_position = vec4(1.0, 2.0, 3.0, 1.0);
float attenuation_constant, attenuation_linear, attenuation_quadratic;
```

### 3.2 材质属性

| 属性 | 含义 |
| --- | --- |
| 环境光反射系数 | $k_a$ |
| 漫反射反射系数 | $k_d$ |
| 镜面反射系数 | $k_s$ |
| 镜面光高光系数 | shininess（$\alpha$） |
| 自发光颜色 | 模拟自身发光 |
| 正面 / 背面材质 | 可分别指定（双面材质） |

```cpp
typedef struct materialStruct {
    color4 ambient;
    color4 diffuse;
    color4 specular;
    color4 emission;
    float shininess;
} materialStruct;

color4 back_ambient, back_diffuse, back_specular;   // 背面材质
```

---

## 四、光照模型的三种实现层次

### 4.1 应用程序实现（CPU）

分别计算**环境光、漫反射光和镜面光**，光照颜色求和。逐顶点在 CPU 上计算，结果作为顶点颜色送入管线：

```cpp
ambient = product(light_ambient, reflect_ambient);              // 环境光光照
vec4 n = normalize(cross(v1-v0, v2-v1));                        // 法向
color4 diffuse = product(light_diffuse, reflect_diffuse)
               * dot(n, normalize(light_position));             // 漫反射光照
float s = dot(half, n);                                         // 半角向量与法向夹角（省略部分步骤）
color4 specular = pow(s, material_shininess)
               * product(light_specular, material_specular);    // 镜面反射光照
color_out = ambient + diffuse + specular;                       // 光照求和
```

> 课件原码中漫反射一项写的是 `product(light_diffuse, reflect_ambient)`，按语义应为**光源漫反射分量 × 材质漫反射系数**（`reflect_diffuse`）。

### 4.2 顶点着色器实现

步骤：**确定合适光照模型 → 送入光照数据 → 在 GPU 上进行光照计算**。

```glsl
void main()
{
    vec4 ambient, diffuse, specular;
    vec4 gl_Position = Projection * ModelView * vPosition;

    vec3 N = normalize(Normal.xyz);                        // 法向
    vec3 L = normalize(LightPosition.xyz -
                       (ModelView * vPosition).xyz);       // 指向光源
    vec3 E = -normalize((ModelView * vPosition).xyz);      // 指向观察者
    vec3 H = normalize(L + E);                             // 半角向量

    float Kd = max(dot(L, N), 0.0);                        // 漫反射因子
    float Ks = pow(max(dot(N, H), 0.0), Shininess);        // 镜面因子

    ambient  = AmbientProduct;
    diffuse  = Kd * DiffuseProduct;
    specular = max(pow(max(dot(N, H), 0.0), Shininess)
               * SpecularProduct, 0.0);
    color = vec4((ambient + diffuse + specular).xyz, 1.0);
}
```

逐行要点：

| 变量 | 作用 |
| --- | --- |
| `N` | 法向（须随模型变换正确变换；非均匀缩放要用逆转置矩阵） |
| `L` | 片元 → 光源方向（在**相机坐标系**中计算） |
| `E` | 片元 → 眼睛方向 |
| `H` | Blinn-Phong 半角向量 |
| `Kd` | $\max(\mathbf{l}\cdot\mathbf{n}, 0)$：背面不产生漫反射 |
| `Ks` | $\max(\mathbf{n}\cdot\mathbf{h}, 0)^{\alpha}$：背面不产生高光 |

> `AmbientProduct` / `DiffuseProduct` / `SpecularProduct` 都是"光源分量 × 材质分量"的**逐通道乘积**，在 CPU 端预先算好再传入。

### 4.3 片元着色器实现

同样的公式放在片元着色器中逐**片元**计算 —— 这就是后面 §5.4 的 **Phong 着色**；放在顶点着色器中逐**顶点**计算 —— 等价于 **Gouraud 着色**（颜色经光栅化插值）。

---

## 五、多边形的明暗绘制

### 5.1 问题：离散多边形如何光滑？

**着色（shading）**：根据光源与材质决定场景中某一曲面点的观测颜色。

曲面用多边形网格**离散表示**，而着色公式是连续的 —— 如何获得连续或光滑的着色效果？三种方案：

| 方案 | 插值对象 | 光照计算位置 |
| --- | --- | --- |
| **均匀着色（flat）** | 不插值 | 每多边形一次 |
| **Gouraud 着色** | 顶点**颜色** | 顶点 |
| **Phong 着色** | 顶点**法向** | 片元 |

### 5.2 均匀着色（flat shading）

在**同一平面多边形**上，法向为常向量。若同时满足：

- 视点在无穷远 → 视点方向是常向量；
- 光源在无穷远 → 入射方向也是常向量；

则**每个多边形只需计算其上一点的颜色，其它点的颜色与它相同** —— 这就是均匀着色。

**缺点**：多边形网格中不同多边形具有不同颜色 → **Mach 带效应**（Mach band effect）：人眼会在亮度突变处**增强边缘感知**，看到本来不存在的"亮带 / 暗带"，网格感很强。

### 5.3 Gouraud 着色

步骤：

1. 网格中每个顶点处有多个多边形相交，每个多边形有自己的法向；
2. 取这几个法向的**平均**，得到该顶点的法向；
3. 用简单光照模型计算**顶点颜色**；
4. 多边形内的点，由光栅化模块对顶点颜色做**线性插值**。

**如何找出与顶点相邻的多边形？** 若程序中只列出各顶点，就没有信息找到相邻多边形；课件给出的数据结构是"**多边形表 + 顶点表**"的双表结构：多边形（面）记录其顶点索引，遍历面表即可收集与该顶点相邻的所有面。

### 5.4 Phong 着色

与 Gouraud 不同：**插值的是法向，而不是颜色**。

1. 求顶点法向（方法与 Gouraud 相同）；
2. 光栅化时**插值得到多边形内部（及边上）每一点的法向**；
3. 基于光照模型**逐点（片元）计算颜色**。

Phong 着色在图形管线中通过**片元着色器**实现。效果：

- 通常能**有效地降低 Mach 带效应**，得到的图形比 Gouraud 更光滑；
- 对应实验 **3.3（Gouraud）/ 3.4（Phong）**。

### 5.5 Gouraud vs Phong 对比

| 项目 | Gouraud | Phong |
| --- | --- | --- |
| 顶点法向 | 相邻面法向平均 | 相邻面法向平均（相同） |
| 光照计算 | 每**顶点**应用一次 Phong 模型 | 每**片元**应用一次 Phong 模型 |
| 插值内容 | 顶点**颜色** | 顶点**法向** |
| 高光表现 | 大三角形内高光可能丢失或变形 | 高光位置准确 |
| 复杂度 | 低 | 所花时间通常是 Gouraud 的 **6–8 倍** |

结论（课件要点）：

- 用多边形网格逼近**大曲率曲面**时逼近效果差：Phong 的结果看起来更光滑，Gouraud 的边界较明显；
- 由于法向计算复杂，Phong 着色（历史上）一般无法实时，目前可用片元着色器实现；
- **两种方法都需要特定数据结构表示网格**，从而能够获取顶点法向。

---

## 六、通过递归细分逼近球面

### 6.1 球面的多边形离散化（迭代细分）

步骤：

1. 从**四面体**开始（顶点落在单位球面上）；
2. 将每个三角形**细分为多个三角形**（通常每个分 4 个，取三边中点）；
3. 将新产生的顶点**移动到球面上**（归一化到单位长度）；
4. 上述步骤迭代 $n$ 次。

```cpp
void tetrahedron(int n)
{
    divide_triangle(v[0], v[1], v[2], n);
    divide_triangle(v[3], v[2], v[1], n);
    divide_triangle(v[0], v[3], v[1], n);
    divide_triangle(v[0], v[2], v[3], n);
}
```

### 6.2 球面的着色与轮廓问题

对细分后的多边形模型应用 Blinn-Phong 模型计算法向并着色。但注意：

> 球面内部平面片的着色光滑程度取决于着色方式（Gouraud / Phong），**但仍能够观察到轮廓边缘（silhouette）**。

原因：轮廓处多边形边界与视线相切，颜色插值再光滑，**几何轮廓仍是折线**。

**解决方案**：在**轮廓边缘附近进一步细分**（自适应细分）—— 把多边形预算花在 silhouette 附近。

---

## 七、全局光照

局部光照模型的局限：

- 使用局部模型时，场景中**每个物体是独立的**；
- 但物体间可能存在**光线遮挡、反射成像**等情况，并产生**阴影** —— 这些现象都具有**全局效应**。

因此局部模型画不出：物体 A 投在 B 上的阴影、镜面中 B 的像、B 反射到 A 的间接光。要正确处理必须用全局光照（光线追踪、辐射度算法），这也呼应了第 5 章（上）开篇的绘制方程。

---

## 八、本讲要点回顾

1. **Blinn-Phong**：用半角向量 $\mathbf{h} = (\mathbf{l}+\mathbf{v})/|\mathbf{l}+\mathbf{v}|$ 的 $(\mathbf{n}\cdot\mathbf{h})^{\alpha}$ 替代 $(\mathbf{r}\cdot\mathbf{v})^{\alpha}$，省掉反射向量的计算。
2. **三角法向**用叉积；**球面法向**可用梯度方向或参数曲面偏导叉积。
3. **OpenGL 光照 = 光源参数（ambient / diffuse / specular / position / attenuation）+ 材质属性（$k_a, k_d, k_s$、shininess、emission、双面）**。
4. 光照可在**应用程序 / 顶点着色器 / 片元着色器**三层实现；顶点着色器 = Gouraud 语义，片元着色器 = Phong 语义。
5. **均匀着色**有 Mach 带；**Gouraud 插颜色**；**Phong 插法向**，更光滑但贵 6–8 倍。
6. **递归细分**：四面体 → 每面细分并将新顶点归一化到球面；轮廓处还需自适应细分。
7. **局部模型的局限**：无阴影、无反射、无间接光 —— 全局效应需全局算法。

---

## 附：本章相关实验

| 实验 | 关联知识点 |
| --- | --- |
| 实验 3.3 | **Gouraud 着色**（顶点颜色插值） |
| 实验 3.4 | **Phong 着色**（法向插值 + 逐片元光照） |

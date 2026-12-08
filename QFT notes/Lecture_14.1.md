---
title: 量子场论导论 Lecture 14.1
date:
tags:
  - 量子场论导论
  - lecture
  - 洛伦兹群表示
  - Clifford代数
  - Weyl旋量
  - Dirac共轭
source: 课堂板书
generate: GPT-6-Astra-High
---

# Lecture 14.1: Lorentz 群生成元、Dirac 与 Weyl 表示及旋量双线性

## 本节内容概览

本节先回顾精确顶点、物理耦合、Landau 极点和量纲嬗变，再从多分量场的 Lorentz 变换引入表示矩阵与生成元。通过共轭变换的无穷小展开，板书证明生成元的变换律，并给出 Lorentz Lie 代数及矢量表示的生成元。随后引入 Clifford 代数、显式的 $\gamma$ 矩阵和 Pauli 矩阵，构造 Dirac 表示，再由其分块结构得到左右 Weyl 表示。最后定义四分量 Dirac 场、Dirac 共轭与旋量双线性，并推导双线性取共轭时的次序反转公式。

## 01. 上次课回顾与场的分量指标

对应图片：01

### 板书整理

![[Picture/14.1/01.jpg]]

板书以 “Last time” 开始，按顺序列出：

01. Exact vertex and physical coupling：精确顶点与物理耦合。
02. Landau pole：Landau 极点。
03. Dimensional transmutation：量纲嬗变。
04. Spinor fields: representations of the Lorentz group：旋量场与 Lorentz 群的表示。

一般场记作

$$
\Phi_A(x),
$$

其中箭头说明：$A$ 遍历所有独立分量（runs over all independent components）。

矢量场的分量指标为

$$
A=\mu\in\{0,\ldots,3\}.
$$

对称张量场记作 $T_{\mu\nu}$，板书将独立分量统一编号为

$$
A=(\mu\nu)\in\{1,\ldots,10\}.
$$

### 解释

这里的 $A$ 是统一的“场分量标签”。对矢量，它对应一个时空指标；对对称二阶张量，它标记十个独立分量。板书中的 $(\mu\nu)\in\{1,\ldots,10\}$ 表示对独立指标对进行编号，并非说每个时空指标取十个值。

## 02. Lorentz 变换、表示矩阵与生成元

对应图片：02、03

### 板书整理

#### 02.1 场的变换与表示的乘法规律（图 02）

![[Picture/14.1/02.jpg]]

在 Lorentz 变换

$$
x^\mu\longmapsto\Lambda^\mu{}_{\nu}x^\nu
$$

下，场变为

$$
\Phi'_A(x)=M_{AB}(\Lambda)\Phi_B(\Lambda^{-1}\cdot x).
$$

矩阵 $\{M_{AB}\}$ 构成一个表示（representation）：给定 $\Lambda_1,\Lambda_2$，有

$$
\boxed{
M_{AB}(\Lambda_1)M_{BC}(\Lambda_2)
=M_{AC}(\Lambda_1\Lambda_2)
}.
$$

板书将此关系的验证标为 **exercise**。

接着写道：“We focus on unitary representations”，并给出

$$
M^{-1}=M^\dagger.
$$

> [!warning]
> **板书检查提醒**
>
> 位置：第 02 张图片的酉性说明，以及第 07 张图片的相应结论。
>
> 板书内容：$M^{-1}=M^\dagger$；第 07 张进一步说满足 Lie 代数的矩阵定义酉表示。
>
> 检查结果：若将这些话用于后面构造的有限维 Dirac、Weyl 场分量表示，则酉性条件不成立。
>
> 说明：第 12、14 张给出的 boost 生成元含 $\pm i\sigma^i/2$，是反厄米矩阵；放入板书的 $e^{i\omega J/2}$ 后，实 boost 参数产生的指数一般不是酉矩阵。满足 Lie 代数并不自动保证酉性，尚需相应厄米条件。这里应区分场分量上的有限维表示与态空间上的酉变换。
>
> 注意：以上为检查提示，未修改原板书内容。

#### 02.2 指数形式与生成元的变换命题（图 03）

![[Picture/14.1/03.jpg]]

承接上图，板书框出

$$
\boxed{
M_{AB}(\Lambda)
=e^{\frac{i}{2}\omega_{\mu\nu}(J^{\mu\nu})_{AB}}
}.
$$

其中：

- $\omega_{\mu\nu}$ 是反对称参数（anti-sym），由 $\Lambda^\mu{}_{\nu}$ 决定。
- 矩阵 $J^{\mu\nu}$ 是 Lorentz 群的生成元（generators）。
- $J^{\mu\nu}$ 与 $\Lambda^\mu{}_{\nu}$ 无关，即是常矩阵。

右侧蓝字补充：

$$
(\Lambda^{-1})^\mu{}_{\nu}=\Lambda_{\nu}{}^\mu.
$$

对无穷小变换（infinitesimal），

$$
\Lambda^\mu{}_{\nu}=\delta^\mu{}_{\nu}+\omega^\mu{}_{\nu},
\qquad
(\Lambda^{-1})^\mu{}_{\nu}=\delta^\mu{}_{\nu}-\omega^\mu{}_{\nu}.
$$

板书随后提出命题（Prop.）：

$$
\boxed{
M^{-1}(\Lambda)J^{\rho\sigma}M(\Lambda)
=\Lambda^\rho{}_{\mu}\Lambda^\sigma{}_{\nu}J^{\mu\nu}
}.
$$

### 解释

场的变换同时改变分量和自变量：$M$ 作用在分量标签上，$\Lambda^{-1}\cdot x$ 出现在场的取值点。生成元把连续变换写成指数形式，下一节通过比较无穷小参数的系数证明其共轭变换规律。

指数式沿用板书把 $AB$ 写在指数内的简记；计算时应理解为先对矩阵 $\frac{i}{2}\omega_{\mu\nu}J^{\mu\nu}$ 取矩阵指数，再取其 $AB$ 分量，而不是对每个矩阵元分别取普通指数。无穷小公式按一阶理解，板书没有显式写出高阶余项。

## 03. 生成元变换律的证明与 Lorentz Lie 代数

对应图片：04、05、06、07

### 板书整理

#### 03.1 利用表示乘法构造共轭变换（图 04）

![[Picture/14.1/04.jpg]]

证明先使用

$$
M(\Lambda^{-1})=M^{-1}(\Lambda),
$$

此式标为 **exercise**。由表示乘法，

$$
M(\Lambda_1\Lambda_2\Lambda_3)
=M(\Lambda_1)M(\Lambda_2)M(\Lambda_3).
$$

取

$$
\Lambda_1=\Lambda^{-1},\qquad
\Lambda_2=\widetilde\Lambda,\qquad
\Lambda_3=\Lambda,
$$

得到

$$
M^{-1}(\Lambda)M(\widetilde\Lambda)M(\Lambda)
=M(\Lambda^{-1}\widetilde\Lambda\Lambda).
$$

再取

$$
\widetilde\Lambda^\mu{}_{\nu}
=\delta^\mu{}_{\nu}+\widetilde\omega^\mu{}_{\nu},
$$

其中 $\widetilde\omega^\mu{}_{\nu}$ 的箭头注释为 **infinitesimal**。展开为

$$
\begin{aligned}
(\Lambda^{-1})^\mu{}_{\nu}
\widetilde\Lambda^\nu{}_{\rho}\Lambda^\rho{}_{\sigma}
&=\Lambda_{\nu}{}^\mu
\left(\delta^\nu{}_{\rho}+\widetilde\omega^\nu{}_{\rho}\right)
\Lambda^\rho{}_{\sigma}\\
&=\Lambda_{\nu}{}^\mu\Lambda^\nu{}_{\sigma}
+\widetilde\omega^\nu{}_{\rho}
\Lambda_{\nu}{}^\mu\Lambda^\rho{}_{\sigma}.
\end{aligned}
$$

#### 03.2 识别新的无穷小参数（图 05）

![[Picture/14.1/05.jpg]]

上一式继续为

$$
=\delta^\mu{}_{\sigma}
+\widetilde\omega_{\nu\rho}\Lambda^{\nu\mu}\Lambda^\rho{}_{\sigma}.
$$

因此，降下指标并重命名求和指标后，板书写成

$$
[\Lambda^{-1}\widetilde\Lambda\Lambda]_{\mu\nu}
=g_{\mu\nu}
+\underbrace{\widetilde\omega_{\rho\sigma}
\Lambda^\rho{}_{\mu}\Lambda^\sigma{}_{\nu}}
_{\displaystyle\equiv\widetilde{\widetilde\omega}_{\mu\nu}}.
$$

黄色括号把第二项定义为双波浪参数 $\widetilde{\widetilde\omega}_{\mu\nu}$。

另一方面，

$$
M(\widetilde\Lambda)
=e^{\frac{i}{2}\widetilde\omega_{\mu\nu}J^{\mu\nu}}
=\mathbf1+\frac{i}{2}\widetilde\omega_{\mu\nu}J^{\mu\nu}.
$$

对共轭后的变换，同样有

$$
\begin{aligned}
M(\Lambda^{-1}\widetilde\Lambda\Lambda)
&=e^{\frac{i}{2}\widetilde{\widetilde\omega}_{\mu\nu}J^{\mu\nu}}\\
&=\mathbf1+\frac{i}{2}\widetilde{\widetilde\omega}_{\mu\nu}J^{\mu\nu}\\
&=\mathbf1+\frac{i}{2}\widetilde\omega_{\rho\sigma}
\Lambda^\rho{}_{\mu}\Lambda^\sigma{}_{\nu}J^{\mu\nu}.
\end{aligned}
$$

#### 03.3 比较系数并写出 Lie 代数（图 06）

![[Picture/14.1/06.jpg]]

代入表示的共轭关系：

$$
M^{-1}(\Lambda)
\left[\mathbf1+\frac{i}{2}\widetilde\omega_{\rho\sigma}J^{\rho\sigma}\right]
M(\Lambda)
=\mathbf1+\frac{i}{2}\widetilde\omega_{\rho\sigma}
\Lambda^\rho{}_{\mu}\Lambda^\sigma{}_{\nu}J^{\mu\nu}.
$$

移项得到

$$
\frac{i}{2}\widetilde\omega_{\rho\sigma}
\left[
M^{-1}(\Lambda)J^{\rho\sigma}M(\Lambda)
-\Lambda^\rho{}_{\mu}\Lambda^\sigma{}_{\nu}J^{\mu\nu}
\right]=0.
$$

板书在 $\widetilde\omega_{\rho\sigma}$ 下标注 **arbitrary**，并在方括号下标注 $=0$ 与勾号，从而完成前述命题的证明。

继续对

$$
\Lambda^\mu{}_{\nu}=\delta^\mu{}_{\nu}+\omega^\mu{}_{\nu}
$$

展开，得到框出的 **Lie algebra**：

$$
\boxed{
\begin{aligned}
[J^{\mu\nu},J^{\rho\sigma}]
=i\bigl\{
&g^{\mu\rho}J^{\nu\sigma}
-g^{\nu\rho}J^{\mu\sigma}\\
&-g^{\mu\sigma}J^{\nu\rho}
+g^{\nu\sigma}J^{\mu\rho}
\bigr\}.
\end{aligned}
}
$$

板书从“对 $\Lambda$ 展开”直接给出上述对易关系，没有写出这一轮展开的中间计算。

#### 03.4 将表示分类转化为代数问题（图 07）

![[Picture/14.1/07.jpg]]

板书依次写道：

01. 等价地，任何满足此 Lie 代数的矩阵 $J^{\mu\nu}$ 定义一个酉表示（unitary representation）。
02. 表示分类的问题因而转化为求解 Lie 代数的问题。
03. 已经知道的一组解是 **tensor representations（张量表示）**。

关于第 01 条中“酉”的限制，见第 02.1 小节的检查提示。

### 解释

这里固定任意 $\Lambda$，只把 $\widetilde\Lambda$ 取为无穷小变换。先在时空矩阵一侧算出参数如何变化，再在表示矩阵一侧比较同一参数的系数，便得到生成元的共轭变换律。

“参数任意”的比较是在反对称指标对上进行的；相应地取 $J^{\rho\sigma}=-J^{\sigma\rho}$。若不作这一约定，反对称参数的收缩只能确定生成元的反对称部分。图 05–06 中的展开等号均保留板书写法，含义是保留无穷小量的一阶。

## 04. 矢量表示的生成元

对应图片：08

### 板书整理

![[Picture/14.1/08.jpg]]

例：矢量场的变换为

$$
V'^\mu(x)=\Lambda^\mu{}_{\nu}V^\nu(\Lambda^{-1}\cdot x).
$$

因此一般表示矩阵在此例中成为

$$
M_{AB}\longrightarrow M^\mu{}_{\nu}=\Lambda^\mu{}_{\nu}.
$$

同时，

$$
\Lambda^\mu{}_{\nu}=\delta^\mu{}_{\nu}+\omega^\mu{}_{\nu},
$$

而表示的指数展开写成

$$
\begin{aligned}
M^\mu{}_{\nu}
&=e^{\frac{i}{2}\omega_{\rho\sigma}(J^{\rho\sigma})^\mu{}_{\nu}}\\
&=\delta^\mu{}_{\nu}
+\frac{i}{2}\omega_{\rho\sigma}(J^{\rho\sigma})^\mu{}_{\nu}.
\end{aligned}
$$

比较一阶项：

$$
\frac{i}{2}\omega_{\rho\sigma}(J^{\rho\sigma})^\mu{}_{\nu}
=\omega^\mu{}_{\nu}.
$$

从而得到

$$
\boxed{
(J^{\rho\sigma})^\mu{}_{\nu}
=-i\left(g^{\rho\mu}\delta^\sigma{}_{\nu}
-g^{\sigma\mu}\delta^\rho{}_{\nu}\right)
}.
$$

最后一步标为 **exercise**。

### 解释

矢量表示中，作用在场分量上的矩阵就是 $\Lambda$ 本身。把两种无穷小展开逐项对应，即可识别各生成元的矩阵元；式中的 $\rho,\sigma$ 标记生成元，$\mu,\nu$ 是该生成元作为矩阵的行列指标。指数仍按第 02.2 小节所述理解为矩阵指数。

## 05. Clifford 代数与旋量生成元的构造

对应图片：09、10、11

### 板书整理

#### 05.1 张量表示之外的旋量表示（图 09）

![[Picture/14.1/09.jpg]]

板书将 “Full set of solutions” 分叉指向

- tensor rep.：张量表示；
- spinor rep.：旋量表示。

随后进入 **Weyl representations**。

考虑四个 $n\times n$ 矩阵 $\{\gamma^\mu\}$，满足

$$
\boxed{
\{\gamma^\mu,\gamma^\nu\}
=-2g^{\mu\nu}\mathbf1_{n\times n}
}.
$$

右侧将此关系称为 **Clifford algebra**，或 **Dirac algebra**。

#### 05.2 最小矩阵维数与显式解（图 10）

![[Picture/14.1/10.jpg]]

记号定义：

$$
\{A,B\}\equiv AB+BA,
$$

称为 **anti-commutator（反对易子）**。

板书说明：可以证明最小的矩阵大小为 $n=4$，然后写出 “the general solution (up to unitary transformations)”：

$$
\gamma^0=
\begin{pmatrix}
0&\mathbf1\\
\mathbf1&0
\end{pmatrix},
\qquad
\gamma^i=
\begin{pmatrix}
0&\sigma^i\\
-\sigma^i&0
\end{pmatrix}.
$$

黄色注释说明各块是 $2\times2$ 矩阵（block matrix），并将 $\sigma^i$ 指为 **Pauli matrix**。板书未展开 $n=4$ 最小性的证明。

> [!warning]
> **板书检查提醒**
>
> 位置：第 10 张图片，“一般解相差酉变换”的说明。
>
> 板书内容：“the general solution (up to unitary transformations)”；随后给出上述 $4\times4$ 矩阵。
>
> 检查结果：仅由第 09 张的 Clifford 反对易关系，不能将所有基底变换限定为酉变换。
>
> 说明：任意可逆矩阵 $T$ 产生的 $T\gamma^\mu T^{-1}$ 都保持该反对易关系，即使 $T$ 不是酉矩阵。若同时要求保留第 11 张给出的厄米性质，并限定在最小不可约表示内，才可作相应的酉等价表述；图 10 尚未明确这些限制。若允许更大的 $n$，还需考虑直和。
>
> 注意：以上为检查提示，未修改原板书内容。

#### 05.3 Pauli 矩阵、厄米性质与生成元（图 11）

![[Picture/14.1/11.jpg]]

回顾三个 Pauli 矩阵：

$$
\sigma^1=\begin{pmatrix}0&1\\1&0\end{pmatrix},
\qquad
\sigma^2=\begin{pmatrix}0&-i\\i&0\end{pmatrix},
\qquad
\sigma^3=\begin{pmatrix}1&0\\0&-1\end{pmatrix}.
$$

接着列出性质：

$$
(\gamma^0)^\dagger=\gamma^0,
\qquad
(\gamma^i)^\dagger=-\gamma^i.
$$

$$
\sigma^i\sigma^j=\delta^{ij}+i\epsilon^{ijk}\sigma^k,
$$

$$
[\sigma^i,\sigma^j]=2i\epsilon^{ijk}\sigma^k,
$$

$$
\{\sigma^i,\sigma^j\}=2\delta^{ij}.
$$

定义

$$
\boxed{
S^{\mu\nu}\equiv\frac{i}{4}[\gamma^\mu,\gamma^\nu]
}.
$$

板书提出命题：$S^{\mu\nu}$ 满足前面的 Lie 代数，并将验证标为 **exercise**。

### 解释

这一构造先规定 $\gamma$ 矩阵的反对易关系，再用它们的对易子构造 Lorentz 生成元。Pauli 公式中的纯数项 $\delta^{ij}$ 沿用板书省略单位矩阵的写法，实际作为 $2\times2$ 单位矩阵的系数使用。

由本节显式矩阵可直接核对 $(\gamma^0)^2=\mathbf1$、$(\gamma^i)^2=-\mathbf1$；因此板书 $\{\gamma^\mu,\gamma^\nu\}=-2g^{\mu\nu}\mathbf1$ 中的负号与 $g^{00}=-1$、$g^{ii}=+1$ 相容。这是对板书内部约定的检查，不将其改成另一种度规号差。

## 06. Dirac 表示的分块、可约性与 Weyl 表示

对应图片：12、13、14（上半部分）

### 板书整理

#### 06.1 四维 Dirac 表示与分块生成元（图 12）

![[Picture/14.1/12.jpg]]

因此 $S^{\mu\nu}$ 定义 Lorentz 群的一个表示，称为 **Dirac representation**。

蓝字说明：

$$
S^{\mu\nu}\ \longrightarrow\ 4\times4\text{ matrix}
\ \longrightarrow\ 4\text{-dimensional rep.}
$$

并标注：此表示与矢量表示不等价（inequivalent to vector rep.）。

随后给出

$$
S^{0i}=-\frac{i}{2}
\begin{pmatrix}
\sigma^i&0\\
0&-\sigma^i
\end{pmatrix},
$$

$$
S^{ij}=\frac12\epsilon^{ijk}
\begin{pmatrix}
\sigma^k&0\\
0&\sigma^k
\end{pmatrix}.
$$

蓝色大括号说明：两式均为 **block diagonal（分块对角）**。

> [!warning]
> **板书检查提醒**
>
> 位置：第 12 张图片，“Lorentz 群的 Dirac 表示”的表述。
>
> 板书内容：$S^{\mu\nu}$ 定义 Lorentz 群的表示，称为 Dirac representation。
>
> 检查结果：Lie 代数层面的构造成立，但若要求它是 Lorentz 群上的单值表示，还需说明全局的双值性。
>
> 说明：由板书 $S^{12}=\frac12\operatorname{diag}(\sigma^3,\sigma^3)$，绕同一轴转过 $2\pi$ 的旋量矩阵为 $e^{i2\pi S^{12}}=-\mathbf1$，而矢量的 $2\pi$ 旋转已回到恒等变换。因此这里应按 Lorentz Lie 代数表示，或相应覆盖群的旋量表示理解；不能直接忽略这一全局区别。
>
> 注意：以上为检查提示，未修改原板书内容。

#### 06.2 可约表示及板书中的粒子解释（图 13）

![[Picture/14.1/13.jpg]]

**Remark：** 给定两个表示 $A,B$，则

$$
\begin{pmatrix}
A&0\\
0&B
\end{pmatrix}
$$

也是一个表示，称为 **reducible representation（可约表示）**。

接着写道：在 QFT 中主要关心 **irreducible representations（不可约表示）**，并用双向箭头连接

$$
\text{irreducible representations}
\ \longleftrightarrow\
\text{elementary particles}.
$$

板书按顺序给出两个例子：

$$
\text{Complex scalar field}
\ \longrightarrow\ \text{reducible}
\ \longrightarrow\ \text{two particles}
\quad(\text{particle}+\text{anti-particle}),
$$

$$
\text{Dirac field}
\ \longrightarrow\ \text{reducible}
\ \longrightarrow\ \text{two particles}.
$$

> [!warning]
> **板书检查提醒**
>
> 位置：第 13 张图片的两个例子，以及第 14 张下方的对应关系。
>
> 板书内容：复标量场、Dirac 场均沿“reducible $\to$ two particles”解释；基本粒子与不可约表示一一对应。
>
> 检查结果：这里需要说明表示作用的空间及所取的群，不能仅由场分量表示的可约性推出粒子与反粒子的区分。
>
> 说明：若把一个复标量看作一维复分量，它的 Lorentz 标量表示本身是一维的；若拆成两个实分量，则得到两个实标量分量。对本页的 Dirac 生成元，第 14 张分出的两块是左、右 Weyl 分量，不能直接认作粒子、反粒子两块。基本粒子的不可约表示分类涉及单粒子态上的时空对称作用，与此处场分量的有限维矩阵表示应作区分。板书未写明这些限定。
>
> 注意：以上为检查提示，未修改原板书内容。

#### 06.3 左右 Weyl 生成元（图 14 上半部分）

![[Picture/14.1/14.jpg]]

于是得到两组 $2\times2$ 矩阵 $S_L^{\mu\nu}$、$S_R^{\mu\nu}$，其中

$$
S_L^{0i}\equiv-\frac{i}{2}\sigma^i=-S_R^{0i},
$$

$$
S_L^{ij}=\frac12\epsilon^{ijk}\sigma^k=S_R^{ij}.
$$

它们也满足 Lie 代数，因而各自定义表示，称为

$$
\text{“Weyl or chiral representations”}
$$

即 Weyl 表示或手征表示。

### 解释

Dirac 生成元的两块都各自封闭，因此四分量表示可以分成两个二分量表示。左右两块对空间旋转的生成元相同，对 boost 的生成元符号相反；这正是图 14 两组公式表达的区别。

## 07. Dirac 场与 Dirac 共轭

对应图片：14（下半部分）、15

### 板书整理

#### 07.1 转入 Dirac 场的讨论（图 14 下半部分）

图 14 已嵌入第 06.3 小节；在 Weyl 表示之后，板书出现新标题：

**Dirac field and Dirac equation**。

下方写出两组对应关系，双向箭头上均标有 “1-1”：

$$
\text{Fields}\ \overset{1\text{-}1}{\longleftrightarrow}\ \text{representations},
$$

$$
\text{Elementary particles}
\ \overset{1\text{-}1}{\longleftrightarrow}\
\text{irreducible representations}.
$$

这里保留板书的概括性表述；相应适用范围见第 06.2 小节检查提示。图 14–17 中尚未写出 Dirac 方程本身。

#### 07.2 四分量旋量与共轭定义（图 15）

![[Picture/14.1/15.jpg]]

板书的逻辑箭头为

$$
\text{Dirac rep.}\ \longrightarrow\ 4\text{-dim}
\ \longrightarrow\ \text{Dirac field must have 4 components}.
$$

右上角同时简记一般的分量变换

$$
\Phi'_A=M_{AB}\Phi_B.
$$

定义旋量场的记号

$$
\boxed{\psi_\alpha(x)},
\qquad \alpha=1,2,3,4.
$$

黄色及白色注释依次说明：

- $\psi_\alpha(x)$ 是 **spinor field**；
- 一般为复的（generally complex）；
- $\alpha$ 是 **spinor index**，不是时空指标（not a spacetime index）；
- 旋量指标通常省略（usually omit）。

**定义：Dirac conjugate（Dirac 共轭）。** 对任意旋量 $\psi$，

$$
\boxed{\bar\psi\equiv\psi^\dagger\gamma^0}.
$$

对任意 $4\times4$ 矩阵 $\Gamma$，

$$
\boxed{\bar\Gamma\equiv\gamma^0\Gamma^\dagger\gamma^0}.
$$

### 解释

四个旋量分量来自 Dirac 表示的维数；其标签 $\alpha$ 的意义不同于矢量的时空指标 $\mu$。Dirac 共轭在厄米共轭后引入 $\gamma^0$，矩阵的相应共轭则在两侧各乘一个 $\gamma^0$，为下一节双线性的共轭计算提供统一记号。

## 08. 旋量双线性及其共轭

对应图片：16、17

### 板书整理

#### 08.1 定义与逐步计算（图 16）

![[Picture/14.1/16.jpg]]

**定义：Spinor bilinear。** 给定两个旋量 $\psi,\chi$ 和一个 $4\times4$ 矩阵 $\Gamma$，则 c-number

$$
\bar\psi\Gamma\chi
$$

称为旋量双线性（spinor bilinear）。板书用

$$
\vec a^{\,T}\cdot M\cdot\vec b
$$

作等价的行向量—矩阵—列向量结构示意。

接着定义并展开：

$$
\begin{aligned}
\overline{\bar\psi\Gamma\chi}
&\equiv(\bar\psi\Gamma\chi)^\dagger\\
&=\chi^\dagger\Gamma^\dagger\bar\psi^\dagger\\
&=\chi^\dagger\gamma^0\gamma^0\Gamma^\dagger\gamma^0\psi.
\end{aligned}
$$

右侧黄色框给出所用性质：

$$
(\gamma^0)^2=\mathbf1,
\qquad
(\gamma^0)^\dagger=\gamma^0.
$$

下方的黄色括号逐项识别：

$$
\bar\psi^\dagger=\gamma^0\psi,
$$

$$
\chi^\dagger\gamma^0=(\gamma^0\chi)^\dagger=\bar\chi,
$$

$$
\gamma^0\Gamma^\dagger\gamma^0=\bar\Gamma.
$$

#### 08.2 框出的结论（图 17）

![[Picture/14.1/17.jpg]]

由此得到

$$
\boxed{
\overline{\bar\psi\Gamma\chi}
=\bar\chi\bar\Gamma\psi
}.
$$

### 解释

厄米共轭使矩阵乘积的次序反转，再用 $(\gamma^0)^2=\mathbf1$ 插入单位矩阵，便能将结果重新写成 Dirac 共轭的形式。结果中两个旋量互换位置，矩阵 $\Gamma$ 则变成 $\bar\Gamma$；板书没有通过交换费米变量来进行这一步，因此没有额外引入交换符号。

图 16 的 c-number 表述适用于此处把 $\psi,\chi$ 当作普通复分量旋量的讨论。若它们是量子场算符，$\bar\psi\Gamma\chi$ 则是算符表达式，不能仅凭旋量指标收缩完毕就称为 c-number；这不影响所示厄米共轭次序的计算。

# 本节知识结构

上次课回顾：精确顶点、物理耦合、Landau 极点、量纲嬗变  
↓  
多分量场 $\Phi_A$ 与 Lorentz 变换矩阵 $M(\Lambda)$  
↓  
表示乘法与生成元 $J^{\mu\nu}$ 的指数形式  
↓  
共轭变换 $\Lambda^{-1}\widetilde\Lambda\Lambda$ 的一阶展开  
↓  
生成元变换律与 Lorentz Lie 代数  
↓  
张量表示的例子：矢量生成元  
↓  
Clifford 代数、$\gamma$ 矩阵及 Pauli 矩阵  
↓  
$S^{\mu\nu}=\frac{i}{4}[\gamma^\mu,\gamma^\nu]$ 与四维 Dirac 表示  
↓  
分块对角、可约表示与左右 Weyl 表示  
↓  
四分量 Dirac 场及 Dirac 共轭  
↓  
旋量双线性与 $\overline{\bar\psi\Gamma\chi}=\bar\chi\bar\Gamma\psi$

# 核心公式清单

本表按板书出现顺序列出主要公式；指数式用矩阵记号表达第 02.2 小节说明的含义，无穷小式按一阶理解。

| 公式 | 含义 |
| --- | --- |
| $\Phi'_A(x)=M_{AB}(\Lambda)\Phi_B(\Lambda^{-1}\cdot x)$ | 多分量场的 Lorentz 变换 |
| $M_{AB}(\Lambda_1)M_{BC}(\Lambda_2)=M_{AC}(\Lambda_1\Lambda_2)$ | 表示乘法 |
| $M^{-1}=M^\dagger$ | 板书引入的酉性条件；有限维旋量表示的限制见第 02.1 小节 |
| $M(\Lambda)=\exp(\frac{i}{2}\omega_{\mu\nu}J^{\mu\nu})$ | 由生成元构造连续变换 |
| $(\Lambda^{-1})^\mu{}_{\nu}=\Lambda_{\nu}{}^\mu$ | Lorentz 矩阵的逆与指标升降 |
| $\Lambda^\mu{}_{\nu}=\delta^\mu{}_{\nu}+\omega^\mu{}_{\nu}$ | 无穷小变换 |
| $M(\Lambda^{-1})=M^{-1}(\Lambda)$ | 逆变换的表示 |
| $M^{-1}(\Lambda)J^{\rho\sigma}M(\Lambda)=\Lambda^\rho{}_{\mu}\Lambda^\sigma{}_{\nu}J^{\mu\nu}$ | 生成元的共轭变换律 |
| $[J^{\mu\nu},J^{\rho\sigma}]=i(g^{\mu\rho}J^{\nu\sigma}-g^{\nu\rho}J^{\mu\sigma}-g^{\mu\sigma}J^{\nu\rho}+g^{\nu\sigma}J^{\mu\rho})$ | Lorentz Lie 代数 |
| $(J^{\rho\sigma})^\mu{}_{\nu}=-i(g^{\rho\mu}\delta^\sigma{}_{\nu}-g^{\sigma\mu}\delta^\rho{}_{\nu})$ | 矢量表示生成元 |
| $\{A,B\}\equiv AB+BA$ | 反对易子 |
| $\{\gamma^\mu,\gamma^\nu\}=-2g^{\mu\nu}\mathbf1$ | 本讲的 Clifford 代数约定 |
| $\gamma^0=\begin{pmatrix}0&\mathbf1\\\mathbf1&0\end{pmatrix},\quad\gamma^i=\begin{pmatrix}0&\sigma^i\\-\sigma^i&0\end{pmatrix}$ | 显式 $4\times4$ 矩阵 |
| $(\gamma^0)^\dagger=\gamma^0,\quad(\gamma^i)^\dagger=-\gamma^i$ | 厄米性质 |
| $\sigma^i\sigma^j=\delta^{ij}+i\epsilon^{ijk}\sigma^k$ | Pauli 矩阵乘法，单位矩阵按板书省略 |
| $[\sigma^i,\sigma^j]=2i\epsilon^{ijk}\sigma^k,\quad\{\sigma^i,\sigma^j\}=2\delta^{ij}$ | Pauli 对易、反对易关系 |
| $S^{\mu\nu}=\frac{i}{4}[\gamma^\mu,\gamma^\nu]$ | 旋量生成元 |
| $S^{0i}=-\frac{i}{2}\operatorname{diag}(\sigma^i,-\sigma^i),\quad S^{ij}=\frac12\epsilon^{ijk}\operatorname{diag}(\sigma^k,\sigma^k)$ | Dirac 生成元的分块形式 |
| $S_L^{0i}=-\frac{i}{2}\sigma^i=-S_R^{0i},\quad S_L^{ij}=\frac12\epsilon^{ijk}\sigma^k=S_R^{ij}$ | 左右 Weyl 生成元 |
| $\bar\psi=\psi^\dagger\gamma^0$ | 旋量的 Dirac 共轭 |
| $\bar\Gamma=\gamma^0\Gamma^\dagger\gamma^0$ | 矩阵的 Dirac 共轭 |
| $(\gamma^0)^2=\mathbf1$ | 双线性共轭计算所用性质 |
| $\overline{\bar\psi\Gamma\chi}=\bar\chi\bar\Gamma\psi$ | 旋量双线性的共轭 |

# 板书完整性与数学检查

## 图片覆盖

共处理 **17 张**图片，按 **01–17** 的数值顺序整理；无缺号、重复编号或未排序图片。所有原图均已在相应内容附近嵌入，图 14 跨越第 06、07 节，只在第 06.3 小节嵌入一次，并在第 07.1 小节说明衔接。

| 图片 | 对应内容 | 笔记位置 |
| --- | --- | --- |
| 01 | 上次课回顾、场分量标签 | 第 01 节 |
| 02–03 | 表示、指数形式、生成元变换命题 | 第 02 节 |
| 04–07 | 共轭变换证明、Lie 代数、表示分类 | 第 03 节 |
| 08 | 矢量表示生成元 | 第 04 节 |
| 09–11 | Clifford 代数、显式矩阵、旋量生成元 | 第 05 节 |
| 12–14 上 | Dirac 分块、可约性、Weyl 表示 | 第 06 节 |
| 14 下–15 | Dirac 场及 Dirac 共轭 | 第 07 节 |
| 16–17 | 旋量双线性及共轭推导 | 第 08 节 |

## 辨认与省略情况

- 未发现需要整体判为不可读的图片，也没有仍需猜测才能转写的关键公式。图 13–14 局部反光，但主体文字和矩阵公式可辨认。
- 图 05 的双波浪参数按原图写为 $\widetilde{\widetilde\omega}$；图 03、08 的指数分量简记原样保留，并单独解释矩阵指数的含义。
- 图 02、04、08、11 标为 exercise 的验证保留为练习；未补写原图没有的证明。图 06 直接给出 Lie 代数的跳步也已注明。
- 图 14 有 “Dirac field and Dirac equation” 标题，但本组图片止于双线性共轭，未出现 Dirac 方程，未从其他材料补入。
- 图片中未见可靠的授课日期，故使用 `date: null`；原始图片保持不变。

## 数学检查结果

01. 生成元变换律的证明、矢量生成元、Pauli 公式、Dirac 生成元分块及双线性共轭的可见计算相互一致，未发现明确的符号或系数计算错误。
02. 第 02、07 张的酉性表述与后续有限维 boost 生成元存在适用范围上的冲突，已在第 02.1 小节标注，保留原文。
03. 第 10 张“一般解相差酉变换”需要最小不可约表示及厄米性质等限定，已在第 05.2 小节标注。
04. 第 12 张将 Lie 代数构造直接称为 Lorentz 群表示，需区分旋量的全局双值性，已在第 06.1 小节标注。
05. 第 13–14 张关于可约性、粒子数及一一对应的概括需要区分场分量与粒子态；已在第 06.2 小节标注。仅给定表示也不能唯一确定场的动力学，因此“场与表示一一对应”应视为本段关于变换类型的示意。
06. 无穷小展开按一阶理解，比较任意参数时需取生成元的反对称部分，见第 03 节解释。图 16 的 c-number 说明适用于普通复分量旋量，量子场算符情形的范围区别已在第 08 节解释。

以上检查属于独立审阅层，未以检查意见替换原板书的定义、公式或结论。

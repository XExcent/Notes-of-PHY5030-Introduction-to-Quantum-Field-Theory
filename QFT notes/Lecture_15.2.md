---
title: 量子场论导论 Lecture 15.2
date: 2026-12-18
tags:
  - 量子场论导论
  - lecture
  - Dirac场
  - 自旋角动量
  - Feynman传播子
  - 量子电动力学
  - 规范固定
source: 课堂板书
generate: GPT-6.3-Astra-XHigh
---

# Lecture 15.2: Dirac 场的自旋与传播子、QED 中的光子传播子

## 本节内容概览

本节从绕 $z$ 轴的无穷小旋转出发，由 Noether 荷得到 Dirac 场的角动量算符，并考察静止单粒子态的自旋。随后计算两种场排列下的真空两点函数，验证 Dirac 场的 Feynman 传播子满足 Green 函数方程，再将它写成时间序乘积的真空期望值。转入量子电动力学后，板书从 Maxwell 方程出发，指出动量空间的算符有零本征向量，并将其与规范不变性联系起来。最后引入规范固定项，逐项验证光子传播子与场方程中算符的乘积，再写出位置空间的结果。

---

# 01. 上次课回顾与绕 $z$ 轴的无穷小旋转

对应图片：

- 01
- 02

## 板书整理

![[Picture/15.2/01.jpg]]

**提醒**　作业今天截止（HW due today）。

**上次课（Last time）**

- Dirac 场的量子化
- 哈密顿量
- $U(1)$ 荷

**自旋（Spin）**

考虑绕 $z$ 轴的旋转。蓝笔指出 $\theta$ 为无穷小量。

$$
\omega_{12}=\theta=-\omega_{21},
\qquad \text{其余分量}=0 .
$$

板书右侧写出变换及其逆变换。

$$
\Lambda^\mu{}_\nu=\delta^\mu{}_\nu+\omega^\mu{}_\nu,
\qquad
(\Lambda^{-1})^\mu{}_\nu=\delta^\mu{}_\nu-\omega^\mu{}_\nu .
$$

右下角蓝笔矩阵的时间行、列以横线和竖线简记。按图中空间分块的位置抄录原板书：

$$
\omega^\mu{}_\nu=
\begin{pmatrix}
0&0&0&0\\
0&\theta&0&0\\
0&0&-\theta&0\\
0&0&0&0
\end{pmatrix}.
$$

旋量的变换矩阵为

$$
\longrightarrow\quad
M(\Lambda)
=\mathbf 1+\frac{i}{2}\omega_{\mu\nu}S^{\mu\nu}
=\mathbf 1+i\theta S^{12}.
$$

> 此处使用了 $\omega_{\mu\nu}$ 与 $S^{\mu\nu}$ 的反对称性。求和中 $12$、$21$ 两项相等，抵消系数中的 $1/2$。

![[Picture/15.2/02.jpg]]

对空间指标定义

$$
S^{ij}\equiv\frac{i}{4}[\gamma^i,\gamma^j]
\overset{\mathrm{def.}}{\equiv}\frac12\epsilon^{ijk}\Sigma^k,
\qquad
\text{特别地}\quad S^{12}=\frac12\Sigma^3 .
$$

旋量场的变换为

$$
\psi'(x)=M(\Lambda)\psi(\Lambda^{-1}\cdot x).
$$

蓝笔先展开场的自变量。

$$
\begin{aligned}
(\Lambda^{-1}\cdot x)^\mu
&=(\Lambda^{-1})^\mu{}_\nu x^\nu
=x^\mu-\omega^\mu{}_\nu x^\nu\\
&=(t,\ x-\theta y,\ y+\theta x,\ z).
\end{aligned}
$$

因此

$$
\begin{aligned}
\psi(\Lambda^{-1}\cdot x)
&=\psi(t,x-\theta y,y+\theta x,z)\\
&=\psi(x)+\theta[x\partial_y-y\partial_x]\psi .
\end{aligned}
$$

再展开乘在场前面的矩阵。

$$
M(\Lambda)=\mathbf 1+\frac{i}{2}\theta\Sigma^3 .
$$

两部分相乘，红笔将 $\theta$ 的系数记作 $\Delta_\theta$。

$$
\psi'(x)=\psi(x)+\theta
\underbrace{\left[x\partial_y-y\partial_x+\frac{i}{2}\Sigma^3\right]\psi(x)}
_{\displaystyle \equiv\,\Delta_\theta}.
$$

> 此处使用了一阶 Taylor 展开。自变量的变化和矩阵的变化各含一个 $\theta$，两者的乘积属于二阶项。

> [!warning]
> **板书检查提醒**
>
> 位置：图 01 右下角蓝笔矩阵，参照图 02 的坐标展开。
>
> 板书内容：空间分块写成 $\operatorname{diag}(\theta,-\theta,0)$，同页给出 $\omega_{12}=\theta=-\omega_{21}$。
>
> 检查结果：疑似笔误。两个非零元在矩阵中落在了对角线上。
>
> 说明：按所给分量，空间分块应为
>
> $$
> \begin{pmatrix}
> 0&\theta&0\\
> -\theta&0&0\\
> 0&0&0
> \end{pmatrix}.
> $$
>
> 用这一分块计算 $\Lambda^{-1}\cdot x$，才会得到图 02 的 $x-\theta y$ 和 $y+\theta x$。
>
> 注意：以上为检查提示，未修改原板书内容。

## 解释

在 $\psi(\Lambda^{-1}\cdot x)$ 中，取值点沿 $x$、$y$ 方向分别移动了 $-\theta y$、$\theta x$，所以出现两个偏导数。$M(\Lambda)$ 直接作用在同一点的旋量分量上，贡献矩阵项。读出 $\Delta_\theta$ 时要把两项都保留。

---

# 02. 旋转的 Noether 荷与静止单粒子态的自旋

对应图片：

- 03
- 04

## 板书整理

![[Picture/15.2/03.jpg]]

**Noether 流**

$$
\begin{aligned}
j_\theta^\mu
&=\frac{\partial\mathcal L}{\partial(\partial_\mu\psi)}\Delta_\theta\\
&=i\bar\psi\gamma^\mu
\left[x\partial_y-y\partial_x+\frac{i}{2}\Sigma^3\right]\psi .
\end{aligned}
$$

**Noether 荷 $\longrightarrow$ 角动量算符**

$$
\begin{aligned}
J^z
&\equiv -Q_\theta=-\int d^3x\,j_\theta^0\\
&=-i\int d^3x\,\bar\psi\gamma^0
\left[x\partial_y-y\partial_x+\frac{i}{2}\Sigma^3\right]\psi\\
&=\int d^3x\,\psi^\dagger
\left[-i(x\partial_y-y\partial_x)+\frac12\Sigma^3\right]\psi .
\end{aligned}
$$

> 此处使用了 $\bar\psi\gamma^0=\psi^\dagger$。括号外的 $-i$ 乘上自旋项中的 $i/2$，得到 $+1/2$。

**对一般旋转（For a general rotation）**

$$
\boxed{
\vec J=\int d^3x\,\psi^\dagger
\left[
\underbrace{\vec x\times(-i\vec\nabla)}_{\text{轨道角动量}}
+\underbrace{\frac12\vec\Sigma}_{\text{自旋角动量}}
\right]\psi
}
$$

红笔把 $-i\vec\nabla$ 与量子力学中的 $\vec P$ 对应。蓝笔从系数 $1/2$ 引出「粒子的自旋」，并注明标量场的自旋项为零。

> [!warning]
> **板书检查提醒**
>
> 位置：图 03 首行的 Noether 流。
>
> 板书内容：$j_\theta^\mu=\dfrac{\partial\mathcal L}{\partial(\partial_\mu\psi)}\Delta_\theta$。
>
> 检查结果：若写一般的四维流，这里省略了拉格朗日密度变化产生的全导数项。它不影响本页的 $J^z$。
>
> 说明：按图 02 的旋转，$(x\partial_y-y\partial_x)\mathcal L=\partial_y(x\mathcal L)-\partial_x(y\mathcal L)$。一般流还含 $-K_\theta^\mu$，其中 $K_\theta^\mu=(0,-y\mathcal L,x\mathcal L,0)$。纯空间旋转给出 $K_\theta^0=0$。若已使用自由 Dirac 方程，则 $\mathcal L=\bar\psi(i\gamma^\mu\partial_\mu-m)\psi=0$，此时整个省略项也为零。
>
> 注意：以上为检查提示，未修改原板书内容。

![[Picture/15.2/04.jpg]]

**考虑单粒子态**

$$
a_{\vec 0}^{s\dagger}\lvert0\rangle
\qquad\text{和}\qquad
b_{\vec 0}^{s\dagger}\lvert0\rangle .
$$

取 $\vec p=0$ 以单独考察自旋部分。板书将下列结果标为练习（exercise）。

$$
\begin{aligned}
J^z a_{\vec 0}^{s\dagger}\lvert0\rangle
&=\pm\frac12 a_{\vec 0}^{s\dagger}\lvert0\rangle,\\
J^z b_{\vec 0}^{s\dagger}\lvert0\rangle
&=\mp\frac12 b_{\vec 0}^{s\dagger}\lvert0\rangle .
\end{aligned}
$$

$\longrightarrow$ 这里的费米子自旋为 $1/2$。按板书的标号，费米子与反费米子的本征值符号相反。

## 解释

对静止模式，空间平面波因子为常数，轨道项中的空间导数给零。两式中的 $\pm$、$\mp$ 要按同一个 $s$ 配对读取。符号相反的是这一标号下的 $J^z$ 投影，粒子和反粒子各自都有 $+1/2$ 和 $-1/2$ 两种投影。

---

# 03. Dirac 场的真空两点函数与 Feynman 传播子

对应图片：

- 05
- 06

## 板书整理

![[Picture/15.2/05.jpg]]

**Dirac 场的 Feynman 传播子（Feynman propagator for the Dirac field）**

先考虑 $\langle0\lvert\psi(x)\bar\psi(y)\rvert0\rangle$。右上角黄笔列出所用的场展开。

$$
\psi(x)=\int\frac{d^3p}{(2\pi)^3}\frac{1}{\sqrt{2\omega_p}}
\sum_s\left[
a_{\vec p}^s u^s(p)e^{ip\cdot x}
+b_{\vec p}^{s\dagger}v^s(p)e^{-ip\cdot x}
\right].
$$

代入两个场，板书保留真空期望值非零的一项。

$$
\begin{aligned}
&\langle0\lvert\psi(x)\bar\psi(y)\rvert0\rangle\\
&=\int\frac{d^3p}{(2\pi)^3}\frac{d^3p'}{(2\pi)^3}
\frac{1}{2\sqrt{\omega_p\omega_{p'}}}
\sum_{s,s'}
\langle0\lvert a_{\vec p}^s a_{\vec p'}^{s'\dagger}\rvert0\rangle\\
&\qquad\qquad\times
u^s(p)\bar u^{s'}(p')\,e^{ip\cdot x}e^{-ip'\cdot y}.
\end{aligned}
$$

黄笔单独计算算符部分。

$$
\begin{aligned}
\langle0\lvert a_{\vec p}^s a_{\vec p'}^{s'\dagger}\rvert0\rangle
&=\langle0\lvert\{a_{\vec p}^s,a_{\vec p'}^{s'\dagger}\}\rvert0\rangle\\
&=(2\pi)^3\delta^{ss'}\delta^3(\vec p-\vec p').
\end{aligned}
$$

> 此处使用了 $a_{\vec p}^s\lvert0\rangle=0$，所以补入反对易子中的另一项在真空期望值内为零。

完成 $\vec p'$ 积分和 $s'$ 求和，得到

$$
\langle0\lvert\psi(x)\bar\psi(y)\rvert0\rangle
=\int\frac{d^3p}{(2\pi)^3}\frac{1}{2\omega_p}
\underbrace{\sum_s u^s(p)\bar u^s(p)}_{\displaystyle =-\not p+m}
\,e^{ip\cdot(x-y)} .
$$

![[Picture/15.2/06.jpg]]

用 $\not p=\gamma^\mu p_\mu$ 表示动量与 $\gamma$ 矩阵的收缩。写出旋量指标，第一种排列给出

$$
\longrightarrow\quad
\langle0\lvert\psi_\alpha(x)\bar\psi_\beta(y)\rvert0\rangle
=-\int\frac{d^3p}{(2\pi)^3}
\frac{(\not p-m)_{\alpha\beta}}{2\omega_p}
e^{ip\cdot(x-y)} .
$$

类似地（Similarly），交换两个场的顺序。原板书为

$$
\langle0\lvert\bar\psi_\beta(y)\psi_\alpha(x)\rvert0\rangle
=-\int\frac{d^3p}{(2\pi)^3}
\frac{(\not p+m)_{\alpha\beta}}{2\omega_p}
e^{ip\cdot(x-y)} .
$$

> [!warning]
> **板书检查提醒**
>
> 位置：图 06 第二行，$\bar\psi_\beta(y)$ 在左的两点函数。
>
> 板书内容：两行的指数因子都写成 $e^{ip\cdot(x-y)}$。
>
> 检查结果：疑似笔误。若两行都用 $p^0=\omega_p$，第二行指数前应多一个负号。
>
> 说明：按图 05 的模式展开，该排列留下 $b_{\vec p}^s b_{\vec p'}^{s'\dagger}$ 项。$\bar\psi(y)$ 给出 $e^{ip\cdot y}$，$\psi(x)$ 给出 $e^{-ip\cdot x}$，合并为
>
> $$
> e^{ip\cdot y}e^{-ip\cdot x}=e^{-ip\cdot(x-y)} .
> $$
>
> 注意：以上为检查提示，未修改原板书内容。

**Feynman 传播子**

$$
\boxed{
S_F(x-y)\equiv i\int\frac{d^4p}{(2\pi)^4}
\frac{\not p-m}{p^2+m^2-i\epsilon}\,e^{ip\cdot(x-y)}
}
$$

板书指出，这是 Dirac 方程的 Green 函数，并在左下角用黄笔定义微分算符的斜线记号。

$$
(i\not\partial-m)\psi=0,
\qquad
\not\partial\equiv\gamma^\mu\partial_\mu .
$$

## 解释

第一种排列中，$\bar\psi(y)$ 先从真空产生粒子，$\psi(x)$ 再将它湮灭。反过来排列时，先作用的 $\psi(x)$ 从真空产生反粒子。图 06 的前两式只对三动量积分，取 $p^0=\omega_p=\sqrt{\vec p^{\,2}+m^2}$。框中的传播子则对四动量积分，$p^0$ 也是积分变量。

---

# 04. 验证 Dirac 场的 Green 函数与时间序表示

对应图片：

- 07
- 08

## 板书整理

![[Picture/15.2/07.jpg]]

**用 Dirac 算符作用在传播子上**

$$
\begin{aligned}
&(i\not\partial_x-m)_{\alpha\beta}(S_F)_{\beta\gamma}(x-y)\\
&=i\int\frac{d^4p}{(2\pi)^4}
\frac{(\not p-m)_{\beta\gamma}}{p^2+m^2-i\epsilon}
(i\not\partial_x-m)_{\alpha\beta}e^{ip\cdot(x-y)} .
\end{aligned}
$$

黄笔标出微分作用的结果。

$$
(i\not\partial_x-m)_{\alpha\beta}e^{ip\cdot(x-y)}
=(-\not p-m)_{\alpha\beta}e^{ip\cdot(x-y)} .
$$

按 $\beta$ 收缩，并把负号提出积分。

$$
\begin{aligned}
&(i\not\partial_x-m)_{\alpha\beta}(S_F)_{\beta\gamma}(x-y)\\
&=-i\int\frac{d^4p}{(2\pi)^4}
\frac{[(\not p+m)(\not p-m)]_{\alpha\gamma}}
{p^2+m^2-i\epsilon}\,e^{ip\cdot(x-y)} .
\end{aligned}
$$

右下角黄笔展开分子，在 $p^\mu p^\nu$ 上标出「对称」（sym）。

$$
\begin{aligned}
(\not p+m)(\not p-m)
&=\not p\not p-m^2\\
&=p^\mu p^\nu\gamma_\mu\gamma_\nu-m^2\\
&=\frac12 p^\mu p^\nu\{\gamma_\mu,\gamma_\nu\}-m^2\\
&=-p^\mu p^\nu g_{\mu\nu}-m^2\\
&=-(p^2+m^2).
\end{aligned}
$$

> 此处使用了 $p^\mu p^\nu$ 对 $\mu,\nu$ 的对称性以及本课的 $\{\gamma_\mu,\gamma_\nu\}=-2g_{\mu\nu}\mathbf 1$。分子最后两行省写了旋量空间的单位矩阵。

回到左侧的积分。板书在等号下标出 $\epsilon=0$。

$$
\begin{aligned}
(i\not\partial_x-m)_{\alpha\beta}(S_F)_{\beta\gamma}(x-y)
&\underset{(\epsilon=0)}{=}
i\int\frac{d^4p}{(2\pi)^4}e^{ip\cdot(x-y)}\delta_{\alpha\gamma}\\
&=i\delta_{\alpha\gamma}\delta^4(x-y).\quad\checkmark
\end{aligned}
$$

> 此处的 $\epsilon=0$ 按 $\epsilon\to0^+$ 的分布极限理解。最后一步使用了四维 $\delta$ 函数的 Fourier 表示。

![[Picture/15.2/08.jpg]]

**做 $p^0$ 积分（Do $p^0$-integral）**

$$
\begin{aligned}
(S_F)_{\alpha\beta}(x-y)
={}&\Theta(x^0-y^0)
\langle0\lvert\psi_\alpha(x)\bar\psi_\beta(y)\rvert0\rangle\\
&-\Theta(y^0-x^0)
\langle0\lvert\bar\psi_\beta(y)\psi_\alpha(x)\rvert0\rangle .
\end{aligned}
$$

> 此处使用了留数定理。$-i\epsilon$ 指定极点的位置，$x^0-y^0$ 的符号决定积分路径在哪个半平面闭合。板书直接给出结果。

**定义（Def.）**　黄笔箭头和两个感叹号特别强调第二项前的负号。

$$
\begin{aligned}
T\{\psi_\alpha(x)\bar\psi_\beta(y)\}
\equiv{}&\Theta(x^0-y^0)\psi_\alpha(x)\bar\psi_\beta(y)\\
&-\Theta(y^0-x^0)\bar\psi_\beta(y)\psi_\alpha(x).
\end{aligned}
$$

因此

$$
\boxed{
(S_F)_{\alpha\beta}(x-y)
=\langle0\lvert T\{\psi_\alpha(x)\bar\psi_\beta(y)\}\rvert0\rangle
}
$$

## 解释

图 07 中的 $\delta_{\alpha\gamma}$ 来自旋量矩阵的乘积，$\delta^4(x-y)$ 来自动量积分。图 08 中的 $\Theta$ 选取较晚的场放在左边。若 $y^0>x^0$，为此要交换一次费米场，因而出现负号。这个负号与图 06 中平面波指数的符号来源不同。

---

# 05. 量子电动力学（QED）与 Maxwell 算符的求逆问题

对应图片：

- 09
- 10

## 板书整理

![[Picture/15.2/09.jpg]]

**量子电动力学（Quantum electrodynamics，QED）**

**光子传播子（Photon propagator）**

寻找 Maxwell 方程的 Green 函数。先写出无源场方程与场强的定义。

$$
\partial_\mu F^{\mu\nu}=0,
\qquad
F_{\mu\nu}\equiv\partial_\mu A_\nu-\partial_\nu A_\mu .
$$

代入得

$$
\longrightarrow\quad
\Box A^\nu-\partial_\mu\partial^\nu A^\mu=0 ,
$$

或写成

$$
\boxed{\left(g^{\mu\nu}\Box-\partial^\mu\partial^\nu\right)A_\mu=0} .
$$

> 此处使用了 $\Box=\partial_\mu\partial^\mu$ 和 $A^\nu=g^{\mu\nu}A_\mu$。

![[Picture/15.2/10.jpg]]

板书先用两式示意 Green 函数与算符求逆的关系。

$$
\text{Green function}\sim(\text{operator})^{-1},
\qquad
G\cdot(\text{operator})\,\psi\sim\delta .
$$

> [!warning]
> **板书检查提醒**
>
> 位置：图 10 右上角的示意式。
>
> 板书内容：$G\cdot(\text{operator})\,\psi\sim\delta$。
>
> 检查结果：若 $\psi$ 是任意场，右端的 $\delta$ 与左端的作用对象不匹配。
>
> 说明：用 $\mathcal O$ 表示待求逆的算符，$G\mathcal O$ 的核与 $\delta$ 成正比。再作用到 $\psi$ 上并对中间变量积分，结果应与 $\psi$ 成正比。
>
> 注意：以上为检查提示，未修改原板书内容。

**在 Fourier 空间中**

$$
A_\mu(x)=\int\frac{d^4p}{(2\pi)^4}
\widetilde A_\mu(p)e^{ip\cdot x}.
$$

因此

$$
\longrightarrow\quad
\underbrace{\left(-g^{\mu\nu}p^2+p^\mu p^\nu\right)}
_{\text{inverse?}}\widetilde A_\mu=0 .
$$

> 此处使用了 $\partial_\mu e^{ip\cdot x}=ip_\mu e^{ip\cdot x}$，故 $\Box$ 给出 $-p^2$。

右侧黄笔列出标量场的例子。

$$
(\Box-m^2)\phi=0
\quad\longrightarrow\quad
(-p^2-m^2)\widetilde\phi=0 .
$$

然而，上面带两个指标的矩阵**不可逆**。$p_\nu$ 是零本征值对应的向量（null eigenvector）。

$$
\begin{aligned}
\left(-g^{\mu\nu}p^2+p^\mu p^\nu\right)p_\nu
&=-p^\mu p^2+p^\mu p^2\\
&=0 .
\end{aligned}
$$

## 解释

标量场的 Fourier 模式前乘着一个数。对电磁势，同一步给出一个矩阵。即使 $p^2\ne0$，这个矩阵作用在 $p_\nu$ 方向上仍给零，因此从方程中无法确定沿该方向的分量。

---

# 06. 规范不变性、Lorenz 规范与拉格朗日乘子

对应图片：

- 11
- 12
- 13

## 板书整理

![[Picture/15.2/11.jpg]]

**问题的根源是规范不变性（gauge invariance）。** $A_\mu$ 中有一部分不由方程确定。

$$
A_\mu(x)\longmapsto A'_\mu(x)
=A_\mu(x)+\partial_\mu\alpha(x).
$$

黄笔标明 $\alpha(x)$ 可以任取（arbitrary）。在此变换下，Maxwell 拉格朗日量

$$
\mathcal L=-\frac14 F^{\mu\nu}F_{\mu\nu}
$$

保持不变。

> 此处使用了混合偏导数可交换。代入 $F_{\mu\nu}$ 时，新增的 $\partial_\mu\partial_\nu\alpha$ 与 $-\partial_\nu\partial_\mu\alpha$ 相消。

![[Picture/15.2/12.jpg]]

**固定规范（fix the gauge）**

为解决求逆问题，可以固定规范。常用的选择为 Lorenz 规范（Lorenz gauge）。

$$
\boxed{\partial_\mu A^\mu=0}
$$

**技巧（Trick）**　在拉格朗日量中引入拉格朗日乘子 $\lambda(x)$，以施加这个规范条件。

![[Picture/15.2/13.jpg]]

板书先把 $\lambda(x)$ 当作一个场，写出

$$
\mathcal L_\xi\equiv
-\frac14F^{\mu\nu}F_{\mu\nu}
-\lambda\left(\partial_\mu A^\mu\right)^2 .
$$

红笔箭头指向平方号，旁注为「conventional. ensures tadpole cancelation」（约定的写法，保证蝌蚪图相消）。

**对 $\lambda$ 的 Euler–Lagrange 方程**

$$
(\partial_\mu A^\mu)^2=0
\quad\longrightarrow\quad
\partial_\mu A^\mu=0 .\quad\checkmark
$$

**对 $A_\mu$ 的 Euler–Lagrange 方程**

$$
\partial_\mu F^{\mu\nu}
+2\partial^\nu\left[\lambda\,\partial_\mu A^\mu\right]=0 .
$$

> 此处对平方项变分得到因子 $2$。此时 $\lambda(x)$ 仍在微分号内。

板书称 $\lambda$ 是人为引入的（“Since $\lambda$ is fake”），继而指定

$$
\boxed{\lambda\equiv\frac{1}{2\xi}=\text{constant}} .
$$

> [!warning]
> **板书检查提醒**
>
> 位置：图 13 从对 $\lambda(x)$ 变分转到指定常数的步骤。
>
> 板书内容：先由 $(\partial_\mu A^\mu)^2=0$ 得到 $\partial_\mu A^\mu=0$，随后取 $\lambda\equiv1/(2\xi)$。
>
> 检查结果：这里改变了 $\lambda$ 在变分中的角色。须区分独立变分的乘子场与预先固定的参数。
>
> 说明：若同时保留两条场方程，$\partial_\mu A^\mu=0$ 会使 $2\partial^\nu[\lambda\,\partial_\mu A^\mu]$ 整项为零。若把 $1/(2\xi)$ 当作给定的系数，则只对 $A_\mu$ 变分，不能再由对 $\lambda$ 变分得到额外约束。红笔所述的蝌蚪图相消也不能仅从这两条方程推出。
>
> 注意：以上为检查提示，未修改原板书内容。

## 解释

图 11 的 $\partial_\mu\alpha(x)$ 在动量空间沿 $p_\mu$ 方向，正是图 10 中被算符消去的方向。图 12 选取电磁势的散度作为规范条件。读图 13 时，关键在于区分何时让 $\lambda$ 随位置变化，何时把它作为固定系数提出微分号。

---

# 07. 光子 Feynman 传播子及其乘积验证

对应图片：

- 14
- 15

## 板书整理

![[Picture/15.2/14.jpg]]

取上页指定的常数，场方程成为

$$
\longrightarrow\quad
\boxed{
\partial_\mu F^{\mu\nu}
+\frac{1}{\xi}\partial^\nu\partial^\mu A_\mu=0
} .
$$

**在 Fourier 空间中**

$$
\left[-g^{\mu\nu}p^2+
\left(1-\frac{1}{\xi}\right)p^\mu p^\nu\right]
\widetilde A_\mu=0 .
$$

> 此处使用了图 10 的 Fourier 变换。新增项给出 $-p^\nu p^\mu\widetilde A_\mu/\xi$，与原有的 $p^\mu p^\nu\widetilde A_\mu$ 合并。

**求逆（Inverse）**　板书框出光子 Feynman 传播子。

$$
\boxed{
\widetilde\Pi_{\mu\nu}\equiv
\frac{-i}{p^2-i\epsilon}
\left[
g_{\mu\nu}-(1-\xi)\frac{p_\mu p_\nu}{p^2}
\right]
}
$$

**证明（Proof）**　先提出要验证的等式。

$$
\widetilde\Pi_{\mu\rho}
\left[-g^{\rho\nu}p^2+
\left(1-\frac{1}{\xi}\right)p^\rho p^\nu\right]
\overset{?}{=}i\delta_\mu{}^\nu .
$$

![[Picture/15.2/15.jpg]]

**实际相乘（Indeed，$\epsilon\to0$）**

把第二个括号中的负号提出，并写成 $1-1/\xi=(\xi-1)/\xi$。上式左端为

$$
\begin{aligned}
&\frac{i}{p^2}
\left[g_{\mu\rho}-(1-\xi)\frac{p_\mu p_\rho}{p^2}\right]
\left[g^{\rho\nu}p^2-\frac{\xi-1}{\xi}\,p^\rho p^\nu\right]\\[5pt]
&=\frac{i}{p^2}
\left[
\delta_\mu{}^\nu p^2
-\left(\frac{\xi-1}{\xi}+1-\xi\right)p_\mu p^\nu
+\frac{(1-\xi)(\xi-1)}{\xi}p_\mu p^\nu
\right]\\[5pt]
&=i\delta_\mu{}^\nu .\quad\checkmark
\end{aligned}
$$

> 此处使用了 $g_{\mu\rho}g^{\rho\nu}=\delta_\mu{}^\nu$ 和 $p_\rho p^\rho=p^2$。第二行中 $\frac{\xi-1}{\xi}+1-\xi=\frac{(1-\xi)(\xi-1)}{\xi}$，所以两项 $p_\mu p^\nu$ 恰好相消。

**在位置空间中（In position space）**

$$
\boxed{
\Pi_{\mu\nu}(x-y)
=\int\frac{d^4p}{(2\pi)^4}
\widetilde\Pi_{\mu\nu}\,e^{ip\cdot(x-y)}
}
$$

## 解释

图 10 中沿 $p_\mu$ 的分量被消去。现在用同一个 $p_\mu$ 收缩图 14 的算符，会得到 $-p^2p^\nu/\xi$。当 $\xi$ 有限且非零、$p^2\ne0$ 时，这个方向也可以求逆。图 15 验证的是带因子 $i$ 的逆，乘积须只剩下 $i\delta_\mu{}^\nu$。代数验算取 $\epsilon\to0$，写传播子时仍保留图 14 的 $-i\epsilon$ 处方。

---

# 本节知识结构

回顾 Dirac 场的量子化、哈密顿量和 $U(1)$ 荷  
↓  
绕 $z$ 轴旋转，分别展开场的自变量与旋量矩阵，读出 $\Delta_\theta$  
↓  
由 Noether 流和 $J^z=-Q_\theta$ 分离轨道角动量与自旋角动量  
↓  
令 $\vec p=0$，考察费米子和反费米子单粒子态的 $J^z$ 投影  
↓  
用模式展开和反对易关系计算真空两点函数，写出 $S_F$  
↓  
用 Dirac 算符验证 Green 函数方程，再做 $p^0$ 积分得到时间序表示  
↓  
在 QED 中将 Maxwell 方程变换到动量空间，找出零本征向量 $p_\nu$  
↓  
由规范不变性解释不可逆性，选取 Lorenz 规范并引入 $\lambda(x)$  
↓  
取 $\lambda=1/(2\xi)$，写出 $\widetilde\Pi_{\mu\nu}$，验证乘积并变换回位置空间

---

# 核心公式清单

| 公式 | 含义 |
| --- | --- |
| $\omega_{12}=\theta=-\omega_{21}$，$\Lambda^\mu{}_\nu=\delta^\mu{}_\nu+\omega^\mu{}_\nu$，$(\Lambda^{-1})^\mu{}_\nu=\delta^\mu{}_\nu-\omega^\mu{}_\nu$ | 绕 $z$ 轴的无穷小旋转及逆变换 |
| $M(\Lambda)=\mathbf 1+\frac{i}{2}\omega_{\mu\nu}S^{\mu\nu}=\mathbf 1+i\theta S^{12}$ | 旋量变换矩阵 |
| $S^{ij}=\frac{i}{4}[\gamma^i,\gamma^j]=\frac12\epsilon^{ijk}\Sigma^k$，$S^{12}=\frac12\Sigma^3$ | 空间旋转生成元 |
| $(\Lambda^{-1}\cdot x)^\mu=(t,x-\theta y,y+\theta x,z)$ | 场的自变量变换，见图 01 的矩阵提醒 |
| $\psi'(x)=M(\Lambda)\psi(\Lambda^{-1}\cdot x)=\psi(x)+\theta\Delta_\theta$，$\Delta_\theta=[x\partial_y-y\partial_x+\frac{i}{2}\Sigma^3]\psi(x)$ | 场变换与一阶系数 |
| $j_\theta^\mu=i\bar\psi\gamma^\mu\Delta_\theta$，$J^z=-Q_\theta=-\int d^3x\,j_\theta^0$ | 图 03 的流与角动量，流的省略项见该图提醒 |
| $J^z=\int d^3x\,\psi^\dagger[-i(x\partial_y-y\partial_x)+\frac12\Sigma^3]\psi$ | 角动量的 $z$ 分量 |
| $\vec J=\int d^3x\,\psi^\dagger[\vec x\times(-i\vec\nabla)+\frac12\vec\Sigma]\psi$ | 一般旋转的轨道项和自旋项 |
| $J^z a_{\vec0}^{s\dagger}\lvert0\rangle=\pm\frac12 a_{\vec0}^{s\dagger}\lvert0\rangle$，$J^z b_{\vec0}^{s\dagger}\lvert0\rangle=\mp\frac12 b_{\vec0}^{s\dagger}\lvert0\rangle$ | 静止单粒子态的自旋投影 |
| $\psi(x)=\int\frac{d^3p}{(2\pi)^3}\frac{1}{\sqrt{2\omega_p}}\sum_s[a_{\vec p}^s u^s(p)e^{ip\cdot x}+b_{\vec p}^{s\dagger}v^s(p)e^{-ip\cdot x}]$ | Dirac 场的模式展开 |
| $\langle0\lvert a_{\vec p}^s a_{\vec p'}^{s'\dagger}\rvert0\rangle=(2\pi)^3\delta^{ss'}\delta^3(\vec p-\vec p')$，$\sum_s u^s(p)\bar u^s(p)=-\not p+m$ | 真空期望值与自旋求和 |
| $\langle0\lvert\psi_\alpha(x)\bar\psi_\beta(y)\rvert0\rangle=-\int\frac{d^3p}{(2\pi)^3}\frac{(\not p-m)_{\alpha\beta}}{2\omega_p}e^{ip\cdot(x-y)}$ | 第一种排列的两点函数 |
| $\langle0\lvert\bar\psi_\beta(y)\psi_\alpha(x)\rvert0\rangle=-\int\frac{d^3p}{(2\pi)^3}\frac{(\not p+m)_{\alpha\beta}}{2\omega_p}e^{ip\cdot(x-y)}$ | 反序两点函数原式，指数符号见图 06 提醒 |
| $S_F(x-y)=i\int\frac{d^4p}{(2\pi)^4}\frac{\not p-m}{p^2+m^2-i\epsilon}e^{ip\cdot(x-y)}$ | Dirac 场的 Feynman 传播子 |
| $\not\partial=\gamma^\mu\partial_\mu$，$(i\not\partial-m)\psi=0$，$(\not p+m)(\not p-m)=-(p^2+m^2)$ | Dirac 方程与分子化简，沿用图 07 省写单位矩阵的记法 |
| $(i\not\partial_x-m)_{\alpha\beta}(S_F)_{\beta\gamma}(x-y)=i\delta_{\alpha\gamma}\delta^4(x-y)$ | Green 函数方程 |
| $T\{\psi_\alpha(x)\bar\psi_\beta(y)\}=\Theta(x^0-y^0)\psi_\alpha(x)\bar\psi_\beta(y)-\Theta(y^0-x^0)\bar\psi_\beta(y)\psi_\alpha(x)$ | 费米场时间序乘积的定义 |
| $(S_F)_{\alpha\beta}(x-y)=\langle0\lvert T\{\psi_\alpha(x)\bar\psi_\beta(y)\}\rvert0\rangle$ | 传播子的时间序表示 |
| $F_{\mu\nu}=\partial_\mu A_\nu-\partial_\nu A_\mu$，$\partial_\mu F^{\mu\nu}=0$，$(g^{\mu\nu}\Box-\partial^\mu\partial^\nu)A_\mu=0$ | 场强与无源 Maxwell 方程 |
| $A_\mu(x)=\int\frac{d^4p}{(2\pi)^4}\widetilde A_\mu(p)e^{ip\cdot x}$，$(-g^{\mu\nu}p^2+p^\mu p^\nu)\widetilde A_\mu=0$ | 势的 Fourier 展开与动量空间方程 |
| $(-g^{\mu\nu}p^2+p^\mu p^\nu)p_\nu=0$ | 固定规范前算符不可逆的原因 |
| $A'_\mu=A_\mu+\partial_\mu\alpha$，$\mathcal L=-\frac14 F^{\mu\nu}F_{\mu\nu}$ | 规范变换与不变的 Maxwell 拉格朗日量 |
| $\partial_\mu A^\mu=0$ | Lorenz 规范 |
| $\mathcal L_\xi=-\frac14F^{\mu\nu}F_{\mu\nu}-\lambda(\partial_\mu A^\mu)^2$ | 加入平方项的拉格朗日量 |
| $(\partial_\mu A^\mu)^2=0$，$\partial_\mu F^{\mu\nu}+2\partial^\nu[\lambda\,\partial_\mu A^\mu]=0$ | 图 13 将 $\lambda(x)$ 视为场时的两条变分方程 |
| $\lambda=\frac{1}{2\xi}$，$\partial_\mu F^{\mu\nu}+\frac{1}{\xi}\partial^\nu\partial^\mu A_\mu=0$ | 取固定参数后的场方程，见图 13 提醒 |
| $[-g^{\mu\nu}p^2+(1-\frac{1}{\xi})p^\mu p^\nu]\widetilde A_\mu=0$ | 固定规范后的动量空间方程 |
| $\widetilde\Pi_{\mu\nu}=\frac{-i}{p^2-i\epsilon}[g_{\mu\nu}-(1-\xi)\frac{p_\mu p_\nu}{p^2}]$ | 动量空间的光子 Feynman 传播子 |
| $\widetilde\Pi_{\mu\rho}[-g^{\rho\nu}p^2+(1-\frac{1}{\xi})p^\rho p^\nu]=i\delta_\mu{}^\nu$ | $\epsilon\to0$ 时的乘积验证 |
| $\Pi_{\mu\nu}(x-y)=\int\frac{d^4p}{(2\pi)^4}\widetilde\Pi_{\mu\nu}e^{ip\cdot(x-y)}$ | 位置空间的光子传播子 |

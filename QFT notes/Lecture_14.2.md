---
title: 量子场论导论 Lecture 14.2
date:
tags:
  - 量子场论导论
  - lecture
  - 旋量双线性
  - Lorentz变换
  - Dirac方程
  - 平面波解
source: 课堂板书
generate: GPT-6.3-Astra-High
---

# Lecture 14.2: 旋量双线性的 Lorentz 变换、Dirac 方程与平面波解

## 本节内容概览

本节从 Dirac 代数出发，选取 $4\times4$ 复矩阵的一组基，考察各类基矩阵在 Lorentz 变换下的行为。随后证明旋量双线性 $\bar\psi\Gamma\psi$ 与 $\Gamma$ 按相同的方式变换，并据此选取 Dirac 拉格朗日量中的各项。对 $\bar\psi$ 变分得到 Dirac 方程，再由两个一阶算符的乘积说明它的解也满足 Klein–Gordon 方程。最后构造两支平面波解 $u^s(p)$ 和 $v^s(p)$，并列出它们的归一化与正交关系。

## 01. 上次课回顾：Lorentz 群与 Dirac 代数

对应图片：01

### 板书整理

![[Picture/14.2/01.png]]

**Last time**

- Lorentz 群的 Lie 代数。
- 酉表示（Unitary representations）。同一行列出 Dirac 表示的生成元

  $$
  S^{\mu\nu}=\frac{i}{4}[\gamma^\mu,\gamma^\nu].
  $$

- Dirac 场 $\psi_\alpha(x)$。
- 旋量双线性（Spinor bilinear）与 Dirac 共轭

  $$
  \bar\psi\,\underset{4\times4}{\Gamma}\,\chi,
  \qquad
  \bar\psi\equiv\psi^\dagger\gamma^0.
  $$

- Dirac 代数

  $$
  \{\gamma^\mu,\gamma^\nu\}=-2g^{\mu\nu}.
  $$

### 解释

$\Gamma$ 作用在四分量旋量上。要判断一个双线性在 Lorentz 变换下如何变化，接下来先考察这些 $4\times4$ 矩阵。本讲的反对易关系右端带负号，后面化简二阶微分算符时也沿用这一约定。

> [!warning]
> **板书检查提醒**
>
> 位置：第 01 张图片的回顾，参见图 06。
>
> 板书内容：“Unitary representations” 与 “Dirac rep” 写在同一行。
>
> 检查结果：若将此行理解为有限维 Dirac 表示对所有 Lorentz 变换都满足通常的酉性，则需限定范围。
>
> 说明：空间转动可由酉矩阵表示，boost 一般不满足 $M^\dagger M=\mathbf1$。图 06 实际用到的是 $M^\dagger\gamma^0M=\gamma^0$。
>
> 注意：以上为检查提示，未修改原板书内容。

## 02. 复矩阵空间的 16 个基矩阵

对应图片：02

### 板书整理

![[Picture/14.2/02.png]]

任取 16 个线性无关的 $4\times4$ 复矩阵，都可以构成这一空间的一组基。板书选取下列矩阵（Convenient choice）。

| 基矩阵 | 矩阵个数 | 板书旁注 |
| --- | ---: | --- |
| $\mathbf1$ | 1 | 单位矩阵 |
| $\gamma^\mu$ | 4 | |
| $S^{\mu\nu}$ | 6 | 对 $\mu\leftrightarrow\nu$ 反对称 |
| $\gamma^\mu\gamma^5$ | 4 | |
| $\gamma^5$ | 1 | |
| 合计 | 16 | ✓ |

其中

$$
\begin{aligned}
\gamma^5
&\equiv i\gamma^0\gamma^1\gamma^2\gamma^3\\
&=\begin{pmatrix}
-\mathbf1&0\\
0&\mathbf1
\end{pmatrix}\\
&=-\frac{i}{4!}\varepsilon^{\mu\nu\rho\sigma}
\gamma_\mu\gamma_\nu\gamma_\rho\gamma_\sigma.
\end{aligned}
$$

### 解释

$S^{\mu\nu}$ 的两个指标互换时变号，只有 6 个独立分量。五组矩阵共 $1+4+6+4+1=16$ 个。板书给出这组基并核对了个数，未展开线性无关性的证明。$\gamma^5$ 的最后一种写法把四个指标全部交给全反对称张量收缩，便于在图 05 中追踪变换产生的符号。

## 03. 基矩阵的 Lorentz 变换

对应图片：03、04、05

### 板书整理

#### 03.1 变换的定义与分类

![[Picture/14.2/03.png]]

定义矩阵 $\Gamma$ 的 Lorentz 变换为

$$
\Gamma\longmapsto M^{-1}\Gamma M,
\qquad
\left(M=e^{\frac{i}{2}\omega_{\mu\nu}S^{\mu\nu}}\right).
$$

板书框出如下分类。

$$
\boxed{
\begin{aligned}
\mathbf1,\ \gamma^5 &\longrightarrow \text{scalars}\\
\gamma^\mu,\ \gamma^\mu\gamma^5 &\longrightarrow \text{vectors}\\
S^{\mu\nu} &\longrightarrow \text{tensor}
\end{aligned}}
$$

**证明。** 取无穷小参数 $\omega_{\mu\nu}$，写出

$$
M=\mathbf1+\frac{i}{2}\omega_{\mu\nu}S^{\mu\nu}.
$$

#### 03.2 单位矩阵与 $\gamma^\mu$

![[Picture/14.2/04.png]]

$$
\mathbf1\longmapsto M^{-1}\mathbf1 M=\mathbf1
\qquad\checkmark
$$

$$
\begin{aligned}
\gamma^\mu\longmapsto M^{-1}\gamma^\mu M
&=\left(\mathbf1-\frac{i}{2}\omega_{\rho\sigma}S^{\rho\sigma}\right)
\gamma^\mu
\left(\mathbf1+\frac{i}{2}\omega_{\rho\sigma}S^{\rho\sigma}\right)\\
&=\gamma^\mu+\frac{i}{2}\omega_{\rho\sigma}
[\gamma^\mu,S^{\rho\sigma}].
\end{aligned}
$$

蓝笔展开对易子。

$$
\begin{aligned}
\omega_{\rho\sigma}[\gamma^\mu,S^{\rho\sigma}]
&=\frac{i}{4}\omega_{\rho\sigma}
[\gamma^\mu,[\gamma^\rho,\gamma^\sigma]]\\
&=\frac{i}{2}\omega_{\rho\sigma}
[\gamma^\mu,\gamma^\rho\gamma^\sigma]\\
&=\frac{i}{2}\omega_{\rho\sigma}
\left(\underline{\gamma^\mu\gamma^\rho\gamma^\sigma}
-\gamma^\rho\gamma^\sigma\gamma^\mu\right).
\end{aligned}
$$

红笔在第二个三矩阵乘积下方标出换序过程。

$$
\begin{aligned}
\gamma^\rho\gamma^\sigma\gamma^\mu
&=-\gamma^\rho\gamma^\mu\gamma^\sigma
-2\gamma^\rho g^{\sigma\mu}\\
&=\underline{\gamma^\mu\gamma^\rho\gamma^\sigma}
+2\gamma^\sigma g^{\rho\mu}-2\gamma^\rho g^{\sigma\mu}.
\end{aligned}
$$

两处下划线标出的项相消，蓝笔计算续为

$$
\begin{aligned}
\omega_{\rho\sigma}[\gamma^\mu,S^{\rho\sigma}]
&=2i\omega_{\rho\sigma}\gamma^\rho g^{\sigma\mu}\\
&=2i\omega_\rho{}^\mu\gamma^\rho.
\end{aligned}
$$

代回黑笔主式。

$$
\begin{aligned}
M^{-1}\gamma^\mu M
&=\gamma^\mu-\omega_\rho{}^\mu\gamma^\rho\\
&=(\delta^\mu{}_\rho+\omega^\mu{}_\rho)\gamma^\rho\\
&=\Lambda^\mu{}_\rho\gamma^\rho.\qquad\checkmark
\end{aligned}
$$

#### 03.3 $\gamma^5$ 与行列式

![[Picture/14.2/05.png]]

$$
\begin{aligned}
\gamma^5\longmapsto M^{-1}\gamma^5M
&=-\frac{i}{4!}\varepsilon^{\mu\nu\rho\sigma}
 M^{-1}\gamma_\mu\gamma_\nu\gamma_\rho\gamma_\sigma M\\
&=-\frac{i}{4!}\varepsilon^{\mu\nu\rho\sigma}
 (M^{-1}\gamma_\mu M)(M^{-1}\gamma_\nu M)
 (M^{-1}\gamma_\rho M)(M^{-1}\gamma_\sigma M)\\
&=-\frac{i}{4!}\varepsilon_{\mu\nu\rho\sigma}
 \Lambda^\mu{}_{\mu'}\Lambda^\nu{}_{\nu'}
 \Lambda^\rho{}_{\rho'}\Lambda^\sigma{}_{\sigma'}
 \gamma^{\mu'}\gamma^{\nu'}\gamma^{\rho'}\gamma^{\sigma'}.
\end{aligned}
$$

黄笔用下括号标出行列式的 Leibniz 公式。

$$
\underbrace{\varepsilon_{\mu\nu\rho\sigma}
\Lambda^\mu{}_{\mu'}\Lambda^\nu{}_{\nu'}
\Lambda^\rho{}_{\rho'}\Lambda^\sigma{}_{\sigma'}}
_{\displaystyle =\det(\Lambda)\,\varepsilon_{\mu'\nu'\rho'\sigma'}}.
$$

于是板书分出两支。

$$
\begin{aligned}
M^{-1}\gamma^5 M&=\gamma^5\det(\Lambda)\\
&=\begin{cases}
\gamma^5 & \text{proper Lorentz transf.}\ \longrightarrow\ \text{scalar}\ \checkmark\\
-\gamma^5 & \text{improper}\ \longrightarrow\ \text{pseudo-scalar}.
\end{cases}
\end{aligned}
$$

### 解释

图 04 只保留 $\omega$ 的一阶项。$\omega_{\rho\sigma}$ 的反对称性使内层对易子的两项贡献相同，也给出 $-\omega_\rho{}^\mu=\omega^\mu{}_\rho$。图 05 在相邻的 $\gamma$ 矩阵间插入 $MM^{-1}$，四个矢量变换矩阵与 $\varepsilon$ 收缩后只剩一个行列式因子。

图 03 的分类先按与恒等变换连续相连的变换理解。图 05 表明，若再计入 $\det\Lambda=-1$ 的变换，$\gamma^5$ 是赝标量，$\gamma^\mu\gamma^5$ 相应为赝矢量。图中没有另写 $\gamma^\mu\gamma^5$ 和 $S^{\mu\nu}$ 的逐步证明。

> [!warning]
> **板书检查提醒**
>
> 位置：第 03 张图片的指数表示与第 05 张图片的 improper 分支。
>
> 板书内容：$M=e^{\frac{i}{2}\omega_{\mu\nu}S^{\mu\nu}}$，随后讨论 $\det\Lambda=-1$ 时 $M^{-1}\gamma^5M=-\gamma^5$。
>
> 检查结果：指数式本身不能生成行列式为 $-1$ 的变换。
>
> 说明：图 05 的行列式计算只用到了 $\gamma^\mu$ 的矢量变换律。要把该计算用于非正规变换，需另给出实现相应变换律的矩阵 $M$。板书未展开这一延拓。
>
> 注意：以上为检查提示，未修改原板书内容。

## 04. 旋量双线性的变换律

对应图片：06

### 板书整理

![[Picture/14.2/06.png]]

**命题。** 双线性 $\bar\psi\Gamma\psi$ 与 $\Gamma$ 按相同的方式变换。

**证明。** 在 Lorentz 变换下，

$$
\psi\longmapsto M\psi.
$$

于是

$$
\begin{aligned}
\bar\psi\longmapsto\overline{(M\psi)}
&=(M\psi)^\dagger\gamma^0\\
&=\psi^\dagger M^\dagger\gamma^0\\
&=\psi^\dagger\underbrace{M^\dagger\gamma^0 M}_{=\gamma^0\ \text{(exercise)}}M^{-1}\\
&=\bar\psi M^{-1}.
\end{aligned}
$$

板书将 $M^\dagger\gamma^0M=\gamma^0$ 的验证留作练习。因此

$$
\boxed{\bar\psi\Gamma\psi\longmapsto
\bar\psi M^{-1}\Gamma M\psi}.
$$

### 解释

右侧旋量带来 $M$，左侧 Dirac 共轭旋量带来 $M^{-1}$。两者恰好将中间的矩阵变为 $M^{-1}\Gamma M$，所以图 03–05 的矩阵分类可以直接用于双线性。

## 05. Dirac 拉格朗日量的构造与厄米性

对应图片：07、08

### 板书整理

#### 05.1 按导数阶数选取双线性

![[Picture/14.2/07.png]]

为 Dirac 旋量 $\psi$ 寻找一个二次拉格朗日量。假定局域性（locality）和 Poincaré 不变性，特别要求在 Lorentz 变换下不变，包括非正规变换（improper）。

| 导数阶数 | 板书选项 | 处理 |
| --- | --- | --- |
| 零阶 | $\bar\psi\mathbf1\psi$ | ✓ |
| 一阶 | $\bar\psi\gamma^\mu\partial_\mu\psi$ | ✓ |
| 二阶 | Two derivative | 忽略，旁注为 “usually ghost instability” |

**旁注。** 如果不要求非正规 Lorentz 变换下的不变性，就还有更多选择，例如 $\bar\psi\gamma^5\psi$。

#### 05.2 动能项为什么带 $i$

![[Picture/14.2/08.png]]

**结果。**

$$
\mathcal L=i\bar\psi\gamma^\mu\partial_\mu\psi-m\bar\psi\psi.
$$

**备注。** 板书用箭头指向第一项的 $i$，说明它使 $\mathcal L$ 为实。对未乘 $i$ 的项取厄米共轭，

$$
\begin{aligned}
(\bar\psi\gamma^\mu\partial_\mu\psi)^\dagger
&=\overline{\bar\psi\gamma^\mu\partial_\mu\psi}\\
&=\partial_\mu\bar\psi\,\overline{\gamma^\mu}\psi\\
&=\partial_\mu\bar\psi\,\gamma^\mu\psi\\
&\overset{\mathrm{IBP}}{=}-\bar\psi\gamma^\mu\partial_\mu\psi.
\end{aligned}
$$

黄笔将最后一行标为反厄米（anti-hermitian）。因此板书写出

$$
i\bar\psi\gamma^\mu\partial_\mu\psi
\quad\text{is hermitian (real)}.\qquad\checkmark
$$

右栏框出上面用到的性质。

$$
\boxed{\overline{\gamma^\mu}=\gamma^\mu}
$$

**右栏证明。** 时间分量满足

$$
\overline{\gamma^0}
=\gamma^0(\gamma^0)^\dagger\gamma^0
=\gamma^0.\qquad\checkmark
$$

旁注为

$$
(\gamma^0)^2=\mathbf1,\qquad
(\gamma^0)^\dagger=\gamma^0.
$$

空间分量满足

$$
\begin{aligned}
\overline{\gamma^i}
&=\gamma^0(\gamma^i)^\dagger\gamma^0\\
&=-\gamma^0\gamma^i\gamma^0\\
&=\gamma^i\gamma^0\gamma^0=\gamma^i.\qquad\checkmark
\end{aligned}
$$

### 解释

零阶项直接采用标量。一阶项用 $\gamma^\mu$ 提供的矢量指标与 $\partial_\mu$ 收缩。取共轭时，导数从 $\psi$ 转到 $\bar\psi$ 上，分部积分（IBP）把导数移回去并带来负号。$i$ 在共轭时也变号，两个负号相消。

> [!warning]
> **板书检查提醒**
>
> 位置：第 08 张图片，标有 IBP 的等号及其后的厄米性结论。
>
> 板书内容：$\partial_\mu\bar\psi\,\gamma^\mu\psi\overset{\mathrm{IBP}}{=}-\bar\psi\gamma^\mu\partial_\mu\psi$。
>
> 检查结果：此等号在作用量积分中舍去边界项后成立。两个局域表达式一般相差一个全导数。
>
> 说明：由乘积法则，$\partial_\mu\bar\psi\,\gamma^\mu\psi=\partial_\mu(\bar\psi\gamma^\mu\psi)-\bar\psi\gamma^\mu\partial_\mu\psi$。因此这里的实性结论针对边界项消失时的作用量，或相差全导数的拉格朗日密度。
>
> 注意：以上为检查提示，未修改原板书内容。

## 06. 从变分到 Dirac 方程，再到 Klein–Gordon 方程

对应图片：09、10（上部）

### 板书整理

#### 06.1 Euler–Lagrange 方程

![[Picture/14.2/09.png]]

由于 $\psi$ 是复场，可以对作用量选取下列两组等价的变分变量，并将每组中的两个变量视为独立的。

$$
\psi,\psi^\dagger\quad\longleftrightarrow\quad\psi,\bar\psi.
$$

对 $\bar\psi$ 写出 Euler–Lagrange 方程，

$$
\Rightarrow\quad
\frac{\partial\mathcal L}{\partial\bar\psi}
-\partial_\mu\left(
\underbrace{\frac{\partial\mathcal L}{\partial(\partial_\mu\bar\psi)}}_{=0}
\right)=0.
$$

于是得到 **Dirac 方程**。

$$
\Rightarrow\quad
\boxed{i\gamma^\mu\partial_\mu\psi-m\psi=0}
$$

#### 06.2 Dirac 方程的解也满足 K–G 方程

![[Picture/14.2/10.png]]

**备注。** 若 $\psi$ 满足 Dirac 方程，则它也满足 Klein–Gordon 方程。考虑

$$
\underbrace{(-i\gamma^\mu\partial_\mu-m)
(i\gamma^\nu\partial_\nu-m)}\psi=0.
$$

黄笔逐行展开两个括号的乘积。

$$
\begin{aligned}
&(-i\gamma^\mu\partial_\mu-m)(i\gamma^\nu\partial_\nu-m)\\
&\quad=\gamma^\mu\gamma^\nu\partial_\mu\partial_\nu+m^2\\
&\quad=\frac12\{\gamma^\mu,\gamma^\nu\}\partial_\mu\partial_\nu+m^2\\
&\quad=-g^{\mu\nu}\partial_\mu\partial_\nu+m^2\\
&\quad=-\Box+m^2.
\end{aligned}
$$

末行从 $m^2$ 引出箭头，标为 “mass ✓”。

### 解释

图 08 所取的 $\mathcal L$ 只含 $\partial_\mu\psi$，所以对 $\partial_\mu\bar\psi$ 的偏导为零。图 10 中两个一阶算符相乘时，含一次导数的交叉项抵消。普通偏导可交换，故 $\partial_\mu\partial_\nu$ 只选出 $\gamma^\mu\gamma^\nu$ 的对称部分，恰好可以代入图 01 的反对易关系。

## 07. 平面波解 $u(p)$ 的构造

对应图片：10（下部）、11、12、13

### 板书整理

#### 07.1 平面波形式与旋量约束

接图 10 下部（原图见第 06.2 小节）。取平面波解

$$
\psi(x)=u(p)e^{ip\cdot x},
$$

其中给定

$$
p^\mu=(\omega_p,\vec p),\qquad
\omega_p\equiv\sqrt{\vec p^{\,2}+m^2}.
$$

![[Picture/14.2/11.png]]

$u(p)$ 受到 Dirac 方程的约束。由

$$
\partial_\mu\psi=ip_\mu u(p)e^{ip\cdot x}
$$

得到

$$
\Rightarrow\quad\boxed{(\gamma^\mu p_\mu+m)u(p)=0}
\tag{1}
$$

红笔注明，$\gamma^\mu p_\mu+m$ 是 $4\times4$ 矩阵，$u(p)$ 是四分量旋量。这里保留板书原式号 $(1)$。

**解。**

$$
u(p)=
\begin{pmatrix}
\sqrt{\omega_p-\vec\sigma\cdot\vec p}\,\cdot\xi\\[4pt]
\sqrt{\omega_p+\vec\sigma\cdot\vec p}\,\cdot\xi
\end{pmatrix}.
$$

蓝笔注明，根式为 $2\times2$ 矩阵，$\vec\sigma$ 表示 Pauli 矩阵，$\xi$ 为任意二分量旋量。右下角说明 $\sqrt A$ 的含义是

$$
\sqrt A\sqrt A=A.
$$

#### 07.2 用 $2\times2$ 分块验证解

![[Picture/14.2/12.png]]

**证明。** 将式 $(1)$ 写成 $2\times2$ 分块形式。

$$
\begin{pmatrix}
m&-\omega_p+\vec\sigma\cdot\vec p\\
-\omega_p-\vec\sigma\cdot\vec p&m
\end{pmatrix}
\begin{pmatrix}u_L\\u_R\end{pmatrix}
=0.
$$

代入 $u(p)$，左端成为

$$
\begin{pmatrix}
\left[
m\sqrt{\omega_p-\vec\sigma\cdot\vec p}
+(-\omega_p+\vec\sigma\cdot\vec p)
 \sqrt{\omega_p+\vec\sigma\cdot\vec p}
\right]\cdot\xi\\[6pt]
\left[
m\sqrt{\omega_p+\vec\sigma\cdot\vec p}
+(-\omega_p-\vec\sigma\cdot\vec p)
 \sqrt{\omega_p-\vec\sigma\cdot\vec p}
\right]\cdot\xi
\end{pmatrix}
$$

$$
=\begin{pmatrix}
\sqrt{\omega_p-\vec\sigma\cdot\vec p}
\left[m-
\underline{\sqrt{\omega_p-\vec\sigma\cdot\vec p}
\sqrt{\omega_p+\vec\sigma\cdot\vec p}}
\right]\cdot\xi\\[6pt]
\sqrt{\omega_p+\vec\sigma\cdot\vec p}
\left[m-
\sqrt{\omega_p+\vec\sigma\cdot\vec p}
\sqrt{\omega_p-\vec\sigma\cdot\vec p}
\right]\cdot\xi
\end{pmatrix}
=0.\quad\checkmark
$$

右上角红笔给出恒等式

$$
(\vec\sigma\cdot\vec a)(\vec\sigma\cdot\vec b)
=\vec a\cdot\vec b+i(\vec a\times\vec b)\cdot\vec\sigma.
$$

蓝笔从上分块的下划线引到右侧，计算两个平方根的乘积。

$$
\begin{aligned}
\sqrt{\omega_p-\vec\sigma\cdot\vec p}
\sqrt{\omega_p+\vec\sigma\cdot\vec p}
&=\sqrt{\omega_p^2-(\vec\sigma\cdot\vec p)^2}\\
&=\sqrt{\omega_p^2-\vec p^{\,2}}=m.
\end{aligned}
$$

#### 07.3 由二分量基得到两组 $u^s(p)$

![[Picture/14.2/13.png]]

由于 $\xi$ 任意，可以选一组基，用两个任意系数表示它。一组方便的基是

$$
\xi^1=\begin{pmatrix}1\\0\end{pmatrix},
\qquad
\xi^2=\begin{pmatrix}0\\1\end{pmatrix}.
$$

于是 $u(p)$ 是下列旋量的任意线性组合。

$$
\boxed{
u^s(p)=
\begin{pmatrix}
\sqrt{\omega_p-\vec\sigma\cdot\vec p}\,\cdot\xi^s\\[4pt]
\sqrt{\omega_p+\vec\sigma\cdot\vec p}\,\cdot\xi^s
\end{pmatrix},
\qquad s=1,2.}
$$

### 解释

在 $e^{ip\cdot x}$ 上，每个 $\partial_\mu$ 给出 $ip_\mu$。它与 Dirac 方程中的 $i$ 相乘产生负号，整式再乘 $-1$ 就得到式 $(1)$ 的 $+m$。上下两个分块由同一个 $\xi$ 决定。将红笔恒等式中的 $\vec a,\vec b$ 都取为 $\vec p$，叉积项消失，两个方括号就都化为零。

> [!warning]
> **板书检查提醒**
>
> 位置：第 11–12 张图片，矩阵平方根与乘积的化简。
>
> 板书内容：$\sqrt A\sqrt A=A$，并把两个矩阵平方根的乘积化为 $\sqrt{\omega_p^2-\vec p^{\,2}}=m$。
>
> 检查结果：仅凭平方等于原矩阵这一条件，不能唯一确定平方根的分支。
>
> 说明：这里两个矩阵都是 $\vec\sigma\cdot\vec p$ 的函数，彼此对易，且 $\omega_p\geqslant\lvert\vec p\rvert$。取它们的半正定平方根后，可以在共同的本征基中逐项相乘。最后一步用到 $\sqrt{m^2}=\lvert m\rvert$，质量取 $m\geqslant0$ 时结果为 $m$。分块中的标量按乘单位矩阵理解。
>
> 注意：以上为检查提示，未修改原板书内容。

## 08. 另一支平面波解 $v(p)$

对应图片：14

### 板书整理

![[Picture/14.2/14.png]]

回顾 K–G 方程还允许

$$
p^0=-\omega_p=-\sqrt{\vec p^{\,2}+m^2}.
$$

于是

$$
\begin{aligned}
\Rightarrow\quad\psi(x)&\propto e^{ip\cdot x}\\
&=e^{-ip^0t}e^{i\vec p\cdot\vec x}\\
&=e^{i\omega_pt}e^{i\vec p\cdot\vec x}.
\end{aligned}
$$

蓝笔箭头指向空间因子中的 $\vec p$。它可以任取，写出完整解时会对它积分，因此可重新标记 $\vec p\to-\vec p$。

$$
\begin{aligned}
&\longrightarrow e^{i\omega_pt}e^{-i\vec p\cdot\vec x}\\
&=e^{-ip\cdot x}.
\end{aligned}
$$

$$
\Rightarrow\quad\psi(x)=v(p)e^{-ip\cdot x}.
$$

重复求 $u$ 时的论证，板书直接给出

$$
\boxed{
v^s(p)=
\begin{pmatrix}
\sqrt{\omega_p-\vec\sigma\cdot\vec p}\,\cdot\eta^s\\[4pt]
-\sqrt{\omega_p+\vec\sigma\cdot\vec p}\,\cdot\eta^s
\end{pmatrix},
\qquad s=1,2.}
$$

一组方便的基（Useful basis）为

$$
\eta^1=\begin{pmatrix}1\\0\end{pmatrix},
\qquad
\eta^2=\begin{pmatrix}0\\1\end{pmatrix}.
$$

### 解释

第一行的 $p^0$ 取负根。改写为 $e^{-ip\cdot x}$ 后，指数中的 $p$ 又按图 10 的 $p^\mu=(\omega_p,\vec p)$ 标记。箭头表示对整族解重新编号，固定 $\vec p$ 的单个平面波在反转空间动量后通常会改变。与 $u^s(p)$ 对照，$v^s(p)$ 的下分块多了一个负号。

## 09. 旋量的归一化与正交关系

对应图片：15

### 板书整理

![[Picture/14.2/15.png]]

**恒等式（练习）。**

$$
\boxed{
\begin{aligned}
\bar u^s(p)u^{s'}(p)&=2m\,\delta^{ss'},\\
\bar v^s(p)v^{s'}(p)&=-2m\,\delta^{ss'},\\
\bar u^s(p)v^{s'}(p)&=0=\bar v^s(p)u^{s'}(p).
\end{aligned}}
$$

图下方仍保留图 09 的框式，右侧标有 “Dirac equation”。

$$
\Rightarrow\quad
\boxed{i\gamma^\mu\partial_\mu\psi-m\psi=0}
$$

### 解释

各式两边的旋量取相同的 $p$，横线表示 Dirac 共轭。同类旋量之间的结果由 $\delta^{ss'}$ 选出相同的基标签，$u$ 与 $v$ 的归一化系数符号相反。两种次序的混合双线性都为零。图下方的方程是保留的板书，图中没有从这些恒等式再次推导场方程。

# 本节知识结构

Dirac 共轭与反对易关系  
↓  
选取 16 个基矩阵，定义 $\gamma^5$  
↓  
由 $M^{-1}\Gamma M$ 判断变换类型，借 $\det\Lambda$ 区分标量与赝标量  
↓  
证明 $\bar\psi\Gamma\psi$ 与 $\Gamma$ 同步变换  
↓  
按导数阶数选取二次项，用分部积分确定动能项的因子 $i$  
↓  
对 $\bar\psi$ 变分得到 Dirac 方程，两个一阶算符相乘得到 K–G 算符  
↓  
代入 $u(p)e^{ip\cdot x}$，分块验证解并选择 $\xi^s$  
↓  
重标记另一支平面波的动量，得到 $v^s(p)e^{-ip\cdot x}$  
↓  
检验两支旋量的归一化与正交关系（练习）

# 核心公式清单

| 公式 | 含义 |
| --- | --- |
| $S^{\mu\nu}=\frac{i}{4}[\gamma^\mu,\gamma^\nu]$，$\{\gamma^\mu,\gamma^\nu\}=-2g^{\mu\nu}$ | Dirac 表示的生成元与代数约定 |
| $\bar\psi\equiv\psi^\dagger\gamma^0$ | Dirac 共轭 |
| $\gamma^5\equiv i\gamma^0\gamma^1\gamma^2\gamma^3=-\frac{i}{4!}\varepsilon^{\mu\nu\rho\sigma}\gamma_\mu\gamma_\nu\gamma_\rho\gamma_\sigma$ | $\gamma^5$ 的两种写法 |
| $\Gamma\mapsto M^{-1}\Gamma M$，$M=e^{\frac{i}{2}\omega_{\mu\nu}S^{\mu\nu}}$ | 矩阵变换与连续变换的指数表示 |
| $M^{-1}\gamma^\mu M=\Lambda^\mu{}_\rho\gamma^\rho$ | 矢量变换律 |
| $M^{-1}\gamma^5M=\gamma^5\det(\Lambda)$ | 非正规变换下变号 |
| $M^\dagger\gamma^0M=\gamma^0$，$\bar\psi\mapsto\bar\psi M^{-1}$ | 共轭旋量的变换 |
| $\bar\psi\Gamma\psi\mapsto\bar\psi M^{-1}\Gamma M\psi$ | 双线性的变换 |
| $\mathcal L=i\bar\psi\gamma^\mu\partial_\mu\psi-m\bar\psi\psi$，$\overline{\gamma^\mu}=\gamma^\mu$ | Dirac 拉格朗日量及厄米性检查所用关系 |
| $i\gamma^\mu\partial_\mu\psi-m\psi=0$ | Dirac 方程 |
| $(-i\gamma^\mu\partial_\mu-m)(i\gamma^\nu\partial_\nu-m)=-\Box+m^2$ | 一阶算符的乘积 |
| $p^\mu=(\omega_p,\vec p)$，$\omega_p=\sqrt{\vec p^{\,2}+m^2}$ | 两支平面波改写后共用的动量标签 |
| $\psi(x)=u(p)e^{ip\cdot x}$，$(\gamma^\mu p_\mu+m)u(p)=0$ | 第一支及其约束 |
| $(\vec\sigma\cdot\vec a)(\vec\sigma\cdot\vec b)=\vec a\cdot\vec b+i(\vec a\times\vec b)\cdot\vec\sigma$ | Pauli 矩阵恒等式 |
| $\sqrt{\omega_p-\vec\sigma\cdot\vec p}\sqrt{\omega_p+\vec\sigma\cdot\vec p}=m$ | 分块验证中的乘积 |
| $u^s(p)=\begin{pmatrix}\sqrt{\omega_p-\vec\sigma\cdot\vec p}\,\xi^s\\ \sqrt{\omega_p+\vec\sigma\cdot\vec p}\,\xi^s\end{pmatrix}$ | 第一支的两个基旋量，$s=1,2$ |
| $\psi(x)=v(p)e^{-ip\cdot x}$，$v^s(p)=\begin{pmatrix}\sqrt{\omega_p-\vec\sigma\cdot\vec p}\,\eta^s\\ -\sqrt{\omega_p+\vec\sigma\cdot\vec p}\,\eta^s\end{pmatrix}$ | 第二支及其基旋量，$s=1,2$ |
| $\bar u^s(p)u^{s'}(p)=2m\delta^{ss'}$，$\bar v^s(p)v^{s'}(p)=-2m\delta^{ss'}$ | 同类旋量的归一化 |
| $\bar u^s(p)v^{s'}(p)=0=\bar v^s(p)u^{s'}(p)$ | 混合正交关系 |

# 板书完整性与数学检查

- **图片覆盖。** 共 15 张，按 01–15 顺序整理并逐张嵌入，无缺号、重号或未排序图片。图 10 的上、下两部分分别见第 06.2、07.1 小节，图 15 下部保留的 Dirac 方程已注明来源。
- **辨认情况。** 所有图片均可读，未发现需要猜补的关键符号。图 11 的 $(1)$ 为板书原编号。未见可靠授课日期，日期留空。
- **推导范围。** 图 03–05 展开了 $\mathbf1$、$\gamma^\mu$ 和 $\gamma^5$ 的变换。图 06 的矩阵恒等式与图 15 的旋量恒等式均保留为练习。图 14 只说明重复 $u$ 的论证，未补写中间步骤。
- **数学复核。** 图 01 的酉性、图 03–05 的非正规变换、图 08 的分部积分及图 11–12 的平方根选取，分别在第 01、03、05、07 节标出适用条件。按这些条件核对，对易子换序、K–G 算符的负号、两支平面波的相位与 $\pm2m$ 的归一化相互一致，未发现明确的代数笔误。

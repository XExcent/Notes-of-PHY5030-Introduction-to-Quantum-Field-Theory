---
title: 量子场论导论 Lecture 15.1
date:
tags:
  - 量子场论导论
  - lecture
  - Dirac场量子化
  - 自旋求和
  - 等时反对易关系
  - 哈密顿量
  - U1对称性
source: 课堂板书
generate: GPT-6.3-Astra-High
---

# Lecture 15.1: Dirac 场的量子化、哈密顿量与 $U(1)$ 对称性

## 本节内容概览

本节先回顾 Dirac 方程的两支平面波解，列出旋量恒等式和自旋求和规则。随后把场展开为动量模式，对产生、湮灭算符假设反对易关系，由两粒子态的反对称性引出 Pauli 不相容原理。求出场的共轭动量后，利用自旋求和验证等时反对易关系。接着计算哈密顿量，比较反对易关系与对易关系对基态的影响。最后由整体 $U(1)$ 对称性得到守恒流，并指出费米子与反费米子所带的荷符号相反。

## 01. 上次课回顾与旋量恒等式

对应图片：01、02

### 板书整理

![[Picture/15.1/01.jpg]]

**提醒**　作业周五截止（HW due Friday）。

**上次课（Last time）**　先回顾 Lorentz 不变的旋量双线性（Lorentz invariant spinor bilinears），再写出 Dirac 拉格朗日量

$$
\mathcal L=i\bar\psi\gamma^\mu\partial_\mu\psi-m\bar\psi\psi .
$$

红笔将质量项前的负号标为「conventional」（约定）。Dirac 方程右侧的两支箭头分别指向两种平面波解。

$$
i\gamma^\mu\partial_\mu\psi-m\psi=0
\quad\longrightarrow\quad
\begin{cases}
\psi(x)=u(p)e^{ip\cdot x},\\
\psi(x)=v(p)e^{-ip\cdot x}.
\end{cases}
$$

右上角标出四动量，红笔注明能量分量。

$$
p^\mu=(\omega_p,\vec p),\qquad
\omega_p=\sqrt{\vec p^{\,2}+m^2}.
$$

**解（Solutions）**

$$
\begin{aligned}
u^s(p)&=
\begin{pmatrix}
\sqrt{\omega_p-\vec\sigma\cdot\vec p}\,\cdot\xi^s\\[4pt]
\sqrt{\omega_p+\vec\sigma\cdot\vec p}\,\cdot\xi^s
\end{pmatrix},\\[6pt]
v^s(p)&=
\begin{pmatrix}
\sqrt{\omega_p-\vec\sigma\cdot\vec p}\,\cdot\eta^s\\[4pt]
-\sqrt{\omega_p+\vec\sigma\cdot\vec p}\,\cdot\eta^s
\end{pmatrix},
\qquad s=1,2 .
\end{aligned}
$$

![[Picture/15.1/02.jpg]]

**恒等式（Identities，练习）**

$$
\begin{aligned}
\bar u^s(p)u^{s'}(p)&=2m\,\delta^{ss'},\\
\bar v^s(p)v^{s'}(p)&=-2m\,\delta^{ss'},\\
\bar u^s(p)v^{s'}(p)&=0=\bar v^s(p)u^{s'}(p).
\end{aligned}
$$

下面一行的 $p$ 旁用红笔标出 $(\omega_p,\vec p)$。

$$
\bar u^s(p)\gamma^\mu u^{s'}(p)
=2p^\mu\delta^{ss'}
=\bar v^s(p)\gamma^\mu v^{s'}(p).
$$

$$
\begin{aligned}
\bar u^s(\omega_p,\vec p)\gamma^0 v^{s'}(\omega_p,-\vec p)
&=0\\
&=\bar v^s(\omega_p,\vec p)\gamma^0 u^{s'}(\omega_p,-\vec p).
\end{aligned}
$$

### 解释

两组混合内积的动量条件不同。$\bar u v$ 中两支旋量取相同的四动量。插入 $\gamma^0$ 后，$\bar u\gamma^0=u^\dagger$，末行取的是能量相同、三动量相反的两支旋量。

## 02. 自旋求和规则与 Feynman 斜线记号

对应图片：03

### 板书整理

![[Picture/15.1/03.jpg]]

**自旋求和规则（Spin-sum rules）**

$$
\boxed{
\begin{aligned}
\sum_s u^s(p)\bar u^s(p)&=-\not p+m,\\
\sum_s v^s(p)\bar v^s(p)&=-\not p-m.
\end{aligned}
}
$$

**Feynman 斜线记号（Feynman slash notation）**　对任意 $a^\mu$，定义

$$
\boxed{\not a\equiv\gamma^\mu a_\mu}.
$$

将第一条规则写出旋量指标（With indices），得到

$$
\sum_s u_\alpha^s(p)\bar u_\beta^s(p)
=-(\gamma^\mu)_{\alpha\beta}p_\mu+m\delta_{\alpha\beta}.
$$

### 解释

上一节的 $\bar u^s u^{s'}$ 是行旋量乘列旋量，得到一个数。这里的 $u^s\bar u^s$ 是列旋量乘行旋量，保留了 $\alpha,\beta$ 两个指标。因此矩阵式中的 $m$ 在分量式中写成 $m\delta_{\alpha\beta}$。

## 03. Dirac 场的模式展开与费米子态

对应图片：04、05、06

### 板书整理

![[Picture/15.1/04.jpg]]

**量子化（Quantization）**　Dirac 方程的通解为

$$
\boxed{
\begin{aligned}
\psi(x)
&=\int\frac{d^3p}{(2\pi)^3}\frac{1}{\sqrt{2\omega_p}}
\sum_{s=1,2}
\Big[
a_{\vec p}^s u^s(p)e^{ip\cdot x}\\
&\qquad\qquad{}+b_{\vec p}^{s\dagger}v^s(p)e^{-ip\cdot x}
\Big].
\end{aligned}
}
$$

**假设反对易关系**　旁注为「Spin-statistics theorem」（自旋–统计定理）。

$$
\boxed{
\begin{aligned}
\{a_{\vec p}^s,a_{\vec q}^{s'\dagger}\}
&=\{b_{\vec p}^s,b_{\vec q}^{s'\dagger}\}\\
&=(2\pi)^3\delta^{ss'}\delta^3(\vec p-\vec q),\\[4pt]
\{a_{\vec p}^s,a_{\vec q}^{s'}\}
&=0=\{b_{\vec p}^s,b_{\vec q}^{s'}\}\\
&=\{a_{\vec p}^s,b_{\vec q}^{s'}\}=\cdots .
\end{aligned}
}
$$

![[Picture/15.1/05.jpg]]

**湮灭算符（Annihilation operators）**　$a_{\vec p}^s,b_{\vec p}^s$ 满足

$$
a_{\vec p}^s|0\rangle=0=b_{\vec p}^s|0\rangle .
$$

**产生算符（Creation operators）**

$$
\begin{aligned}
a_{\vec p}^{s\dagger}|0\rangle
&\longrightarrow \text{单费米子态},\\
b_{\vec p}^{s\dagger}|0\rangle
&\longrightarrow \text{单反费米子态}.
\end{aligned}
$$

**两粒子态（Two particle state）**

$$
a_{\vec p}^{s\dagger}a_{\vec q}^{s'\dagger}|0\rangle
=-a_{\vec q}^{s'\dagger}a_{\vec p}^{s\dagger}|0\rangle
$$

$$
\longrightarrow\quad
a_{\vec p}^{s\dagger}a_{\vec p}^{s\dagger}|0\rangle=0
\quad\longrightarrow\quad
\text{Fermi–Dirac 统计}
\quad\longrightarrow\quad
\text{Pauli 不相容原理}.
$$

![[Picture/15.1/06.jpg]]

**注**　费米子和反费米子有相同的质量 $m$，所带的荷符号相反。板书在「opposite」与「charge」之间补入了「sign of」。

### 解释

交换两个费米子产生算符，两粒子态就多出一个负号。当三动量和自旋标号都相同时，交换前后是同一个态，它只能为零。这就是同一费米子模式不能被重复占据的原因。

## 04. 场的共轭动量

对应图片：06

### 板书整理

接图 06 下半部的「Field momentum」。先分出拉格朗日量中含 $\dot\psi$ 的一项。

$$
\begin{aligned}
\mathcal L
&=i\bar\psi\gamma^\mu\partial_\mu\psi-m\bar\psi\psi\\
&=i\bar\psi\gamma^0\dot\psi+\cdots .
\end{aligned}
$$

$$
\begin{aligned}
\Longrightarrow\quad
\frac{\partial\mathcal L}{\partial\dot\psi}
&=i\bar\psi\gamma^0
=i\psi^\dagger\gamma^0\gamma^0
=\boxed{i\psi^\dagger}\\
&=i\int\frac{d^3p}{(2\pi)^3}\frac{1}{\sqrt{2\omega_p}}
\sum_s\Big[
b_{\vec p}^s v^{s\dagger}(p)e^{ip\cdot x}\\
&\qquad\qquad{}+a_{\vec p}^{s\dagger}u^{s\dagger}(p)e^{-ip\cdot x}
\Big].
\end{aligned}
$$

黄笔从第二项的指数引出 $t=0$ 和积分变量替换 $\vec p\to-\vec p$。

$$
e^{-ip\cdot x}\Big|_{t=0}
=e^{-i\vec p\cdot\vec x}
\ \xrightarrow{\ \vec p\to-\vec p\ }\ 
e^{i\vec p\cdot\vec x}.
$$

### 解释

由 $\bar\psi=\psi^\dagger\gamma^0$ 和 $(\gamma^0)^2=1$，时间导数的系数就是 $i\psi^\dagger$。在积分中反转三动量时，$\omega_p$ 不变，算符的动量下标和旋量的三动量自变量都要随之反转。

## 05. 等时反对易关系的验证

对应图片：07、08、09

### 板书整理

![[Picture/15.1/07.jpg]]

**等时关系（One finds，练习）**

$$
\boxed{
\begin{aligned}
\{\psi_\alpha(0,\vec x),i\psi_\beta^\dagger(0,\vec y)\}
&=i\delta_{\alpha\beta}\delta^3(\vec x-\vec y),\\
\{\psi_\alpha(0,\vec x),\psi_\beta(0,\vec y)\}
&=0\\
&=\{\psi_\alpha^\dagger(0,\vec x),\psi_\beta^\dagger(0,\vec y)\}.
\end{aligned}
}
$$

**证明（Proof）**　将两组模式代入第一条反对易关系。

$$
\begin{aligned}
&\{\psi_\alpha(0,\vec x),i\psi_\beta^\dagger(0,\vec y)\}\\
&=i\int\frac{d^3p}{(2\pi)^3}\frac{d^3q}{(2\pi)^3}
\frac{1}{2\sqrt{\omega_p\omega_q}}\sum_{s,s'}\\
&\quad\times\Big\{
a_{\vec p}^s u_\alpha^s(\omega_p,\vec p)
+b_{-\vec p}^{s\dagger}v_\alpha^s(\omega_p,-\vec p),\\
&\qquad\quad
b_{\vec q}^{s'}v_\beta^{s'\dagger}(\omega_q,\vec q)
+a_{-\vec q}^{s'\dagger}u_\beta^{s'\dagger}(\omega_q,-\vec q)
\Big\}
e^{i\vec p\cdot\vec x}e^{i\vec q\cdot\vec y}.
\end{aligned}
$$

左下角黄笔写出 $\{A,B\}=\{B,A\}$。两组下划线和箭头标出有贡献的算符配对。

$$
\begin{aligned}
\{b_{-\vec p}^{s\dagger},b_{\vec q}^{s'}\}
&\longrightarrow (2\pi)^3\delta^{ss'}\delta^3(\vec p+\vec q),\\
\{a_{\vec p}^s,a_{-\vec q}^{s'\dagger}\}
&\longrightarrow (2\pi)^3\delta^{ss'}\delta^3(\vec p+\vec q).
\end{aligned}
$$

![[Picture/15.1/08.jpg]]

利用上面的 $\delta$ 函数和 $\delta^{ss'}$，接上式得

$$
\begin{aligned}
&=i\int\frac{d^3p}{(2\pi)^3}\frac{1}{2\omega_p}
\sum_s\Big[
u_\alpha^s(\omega_p,\vec p)u_\beta^{s\dagger}(\omega_p,\vec p)\\
&\qquad\qquad
+v_\alpha^s(\omega_p,-\vec p)v_\beta^{s\dagger}(\omega_p,-\vec p)
\Big]e^{i\vec p(\vec x-\vec y)} .
\end{aligned}
$$

黄笔在 $u^\dagger$ 和 $v^\dagger$ 后分别标出插入 $(\gamma^0)^2$ 的位置，并注明 $(\gamma^0)^2=\mathbf 1$。

$$
\begin{aligned}
u_\beta^\dagger
&=\big(u^\dagger\cdot(\gamma^0)^2\big)_\beta\\
&=(u^\dagger\gamma^0)_\gamma(\gamma^0)_{\gamma\beta}\\
&=\bar u_\gamma(\gamma^0)_{\gamma\beta}.
\end{aligned}
$$

回到积分，

$$
\begin{aligned}
&=i\int\frac{d^3p}{(2\pi)^3}\frac{1}{2\omega_p}
\sum_s\Big[
u_\alpha^s(\omega_p,\vec p)\bar u_\gamma^s(\omega_p,\vec p)\\
&\qquad\qquad
+v_\alpha^s(\omega_p,-\vec p)\bar v_\gamma^s(\omega_p,-\vec p)
\Big](\gamma^0)_{\gamma\beta}
e^{i\vec p\cdot(\vec x-\vec y)} .
\end{aligned}
$$

黄笔括线下给出整个自旋求和的值。

$$
\begin{aligned}
&\sum_s\Big[
u_\alpha^s(\omega_p,\vec p)\bar u_\gamma^s(\omega_p,\vec p)
+v_\alpha^s(\omega_p,-\vec p)\bar v_\gamma^s(\omega_p,-\vec p)
\Big]\\
&=\Big[
\gamma^0\omega_p-\vec\gamma\cdot\vec p+m
+\gamma^0\omega_p+\vec\gamma\cdot\vec p-m
\Big]_{\alpha\gamma}.
\end{aligned}
$$

板书划去互相抵消的 $-\vec\gamma\cdot\vec p$ 与 $+\vec\gamma\cdot\vec p$、$+m$ 与 $-m$。

![[Picture/15.1/09.jpg]]

左栏接图 08 的积分，黄笔在两个 $\gamma^0$ 下标出指标收缩的结果。

$$
\begin{aligned}
&=i\int\frac{d^3p}{(2\pi)^3}
\underbrace{(\gamma^0)_{\alpha\gamma}(\gamma^0)_{\gamma\beta}}_{=\delta_{\alpha\beta}}
e^{i\vec p\cdot(\vec x-\vec y)}\\
&=i\delta_{\alpha\beta}\delta^3(\vec x-\vec y).
\qquad\checkmark
\end{aligned}
$$

**右栏黄笔旁算**　将两条自旋求和规则分别展开。

$$
\begin{aligned}
\sum_s u^s(\omega_p,\vec p)\bar u^s(\omega_p,\vec p)
&=-\not p+m\\
&=-\gamma^0p_0-\vec\gamma\cdot\vec p+m\\
&=\gamma^0\omega_p-\vec\gamma\cdot\vec p+m,\\[5pt]
\sum_s v^s(\omega_p,\vec p)\bar v^s(\omega_p,\vec p)
&=-\not p-m\\
&=\gamma^0\omega_p-\vec\gamma\cdot\vec p-m .
\end{aligned}
$$

$$
\vec\gamma\equiv(\gamma^1,\gamma^2,\gamma^3).
$$

### 解释

- 图 07 中两组配对都要求 $\vec q=-\vec p$，所以两个指数合成 $e^{i\vec p\cdot(\vec x-\vec y)}$。图 08 首行省写了点乘号，下方同一个指数写出了点乘号。
- 图 09 右栏按 $p_0=-\omega_p$ 展开 $-\not p$。右栏两式都取 $\vec p$，而图 08 的 $v$ 项取 $-\vec p$，因此只有它的空间动量项变号。
- 相消后留下 $2\omega_p\gamma^0$。其中 $2\omega_p$ 与积分中的 $1/(2\omega_p)$ 相消，余下的 $\gamma^0$ 与右侧的 $\gamma^0$ 相乘给出单位矩阵。最后的平面波积分给出三维 $\delta$ 函数。

## 06. 哈密顿量与基态

对应图片：10、11

### 板书整理

![[Picture/15.1/10.jpg]]

**哈密顿量（Hamiltonian）**　板书在两个因子下分别标注「momentum」和「field」。

$$
\mathcal H
=\underbrace{i\psi^\dagger}_{\text{momentum}}
\cdot\underbrace{\dot\psi}_{\text{field}}-\mathcal L .
$$

$$
\begin{aligned}
\Longrightarrow\quad
\mathcal H
&=i\psi^\dagger\dot\psi-i\bar\psi\gamma^\mu\partial_\mu\psi
+m\bar\psi\psi\\
&=i\psi^\dagger\dot\psi-i\bar\psi\gamma^0\dot\psi
-i\bar\psi\vec\gamma\cdot\vec\nabla\psi+m\bar\psi\psi .
\end{aligned}
$$

黄笔划去了第二行互相抵消的前两项，得到

$$
\Longrightarrow\quad
\boxed{\mathcal H=-i\bar\psi\vec\gamma\cdot\vec\nabla\psi+m\bar\psi\psi},
\qquad
\underline{H=\int d^3x\,\mathcal H}.
$$

![[Picture/15.1/11.jpg]]

**技巧（Trick）**　不失一般性，取 $t=0$ 计算。板书将由场展开算出下式留作练习。

$$
H=\int\frac{d^3p}{(2\pi)^3}\,\omega_p
\sum_s\Big[
a_{\vec p}^{s\dagger}a_{\vec p}^s
-b_{\vec p}^s b_{\vec p}^{s\dagger}
\Big].
$$

红笔括线标出 $b_{\vec p}^s b_{\vec p}^{s\dagger}$ 的换序。

$$
b_{\vec p}^s b_{\vec p}^{s\dagger}
=-b_{\vec p}^{s\dagger}b_{\vec p}^s
+(2\pi)^3\delta^3(\vec 0).
$$

红笔将常数项标为「vacuum energy $\to$ ignore」。略去真空能后，

$$
\Longrightarrow\quad
H=\int\frac{d^3p}{(2\pi)^3}\,\omega_p
\sum_s\Big[
\underbrace{a_{\vec p}^{s\dagger}a_{\vec p}^s}_{\sim\,\text{费米子数}}
+\underbrace{b_{\vec p}^{s\dagger}b_{\vec p}^s}_{\sim\,\text{反费米子数}}
\Big].
$$

**注**　如果改为假设对易关系

$$
[b_{\vec p}^s,b_{\vec q}^{s'\dagger}]
=(2\pi)^3\delta^{ss'}\delta^3(\vec p-\vec q),
$$

则会得到

$$
H=\int\cdots\Big[\cdots-b_{\vec p}^{s\dagger}b_{\vec p}^s\Big]
\quad\longrightarrow\quad
\text{没有基态（no ground-state）}.
$$

### 解释

由于 $\bar\psi\gamma^0=\psi^\dagger$，哈密顿密度中的两个时间导数项恰好抵消。对 $H$ 中的 $-bb^\dagger$ 换序时，反对易关系带来的负号与原来的负号抵消，反费米子也贡献正能量。若改用板书末尾的对易关系，反费米子数项就带负号，持续增加占据数会使能量无下界。

## 07. 整体 $U(1)$ 对称性与守恒流

对应图片：12、13

### 板书整理

![[Picture/15.1/12.jpg]]

Dirac 拉格朗日量具有 $U(1)$ 对称性。红笔注明 $\alpha$ 为常数（constant）。

$$
\psi\longmapsto e^{-i\alpha}\psi\equiv\psi'.
$$

$$
\Longrightarrow\quad
\psi^\dagger\longmapsto e^{i\alpha}\psi^\dagger,
\qquad
\bar\psi\longmapsto e^{i\alpha}\bar\psi.
$$

$\Longrightarrow$ 任意双线性均不变（any bilinear is invariant）。

取无穷小的 $\alpha$，

$$
\psi'=\psi-i\alpha\psi
\quad\longrightarrow\quad
\Delta_\alpha=-i\psi .
$$

蓝笔将 $K_\alpha^\mu$ 划去并用箭头指向 $0$。

$$
\begin{aligned}
\Longrightarrow\quad
j_\alpha^\mu
&=\frac{\partial\mathcal L}{\partial(\partial_\mu\psi)}
\Delta_\alpha-\underbrace{K_\alpha^\mu}_{0}\\
&=i\bar\psi\gamma^\mu\cdot(-i\psi).
\end{aligned}
$$

$$
\Longrightarrow\quad
\boxed{j_\alpha^\mu=\bar\psi\gamma^\mu\psi}.
$$

![[Picture/15.1/13.jpg]]

$\longrightarrow$ 费米子和反费米子所带的荷符号相反（在电动力学中，这个荷就是电荷）。

### 解释

这里的双线性指由 $\bar\psi$ 和 $\psi$ 构成的 $\bar\psi\Gamma\psi$。两者的相位正好抵消，且常数 $\alpha$ 不会在求导时产生额外项。无穷小变换中 $\alpha$ 的系数是 $\Delta_\alpha$，代入 Noether 流的表达式便得到上面的结果。图 13 直接给出荷的相对符号，未展开荷算符的计算。

# 本节知识结构

Dirac 拉格朗日量、方程与两支平面波解  
↓  
旋量的归一化、正交关系与自旋求和规则  
↓  
场的模式展开与产生、湮灭算符的反对易关系  
↓  
单粒子态、两粒子态与 Pauli 不相容原理  
↓  
共轭动量 $i\psi^\dagger$ 与等时反对易关系的验证  
↓  
哈密顿量、真空能与基态  
↓  
整体 $U(1)$ 对称性、守恒流与粒子和反粒子的荷

# 核心公式清单

| 公式 | 含义 |
| --- | --- |
| $\mathcal L=i\bar\psi\gamma^\mu\partial_\mu\psi-m\bar\psi\psi$ | Dirac 拉格朗日量 |
| $i\gamma^\mu\partial_\mu\psi-m\psi=0$，$p^\mu=(\omega_p,\vec p)$，$\omega_p=\sqrt{\vec p^{\,2}+m^2}$ | 场方程与在壳四动量 |
| $u^s(p)=\begin{pmatrix}\sqrt{\omega_p-\vec\sigma\cdot\vec p}\,\cdot\xi^s\\ \sqrt{\omega_p+\vec\sigma\cdot\vec p}\,\cdot\xi^s\end{pmatrix}$ | $e^{ip\cdot x}$ 一支的旋量 |
| $v^s(p)=\begin{pmatrix}\sqrt{\omega_p-\vec\sigma\cdot\vec p}\,\cdot\eta^s\\ -\sqrt{\omega_p+\vec\sigma\cdot\vec p}\,\cdot\eta^s\end{pmatrix}$ | $e^{-ip\cdot x}$ 一支的旋量 |
| $\bar u^s(p)u^{s'}(p)=2m\delta^{ss'}$，$\bar v^s(p)v^{s'}(p)=-2m\delta^{ss'}$ | 归一化 |
| $\bar u^s(p)v^{s'}(p)=0=\bar v^s(p)u^{s'}(p)$ | 相同四动量下的正交关系 |
| $\bar u^s(p)\gamma^\mu u^{s'}(p)=2p^\mu\delta^{ss'}=\bar v^s(p)\gamma^\mu v^{s'}(p)$ | 矢量双线性 |
| $\bar u^s(\omega_p,\vec p)\gamma^0v^{s'}(\omega_p,-\vec p)=0=\bar v^s(\omega_p,\vec p)\gamma^0u^{s'}(\omega_p,-\vec p)$ | 三动量相反时的正交关系 |
| $\not a\equiv\gamma^\mu a_\mu$ | Feynman 斜线记号 |
| $\sum_s u^s(p)\bar u^s(p)=-\not p+m$，$\sum_s v^s(p)\bar v^s(p)=-\not p-m$ | 自旋求和规则 |
| $\psi(x)=\int\frac{d^3p}{(2\pi)^3}\frac{1}{\sqrt{2\omega_p}}\sum_{s=1,2}[a_{\vec p}^s u^s(p)e^{ip\cdot x}+b_{\vec p}^{s\dagger}v^s(p)e^{-ip\cdot x}]$ | 场的模式展开 |
| $\{a_{\vec p}^s,a_{\vec q}^{s'\dagger}\}=\{b_{\vec p}^s,b_{\vec q}^{s'\dagger}\}=(2\pi)^3\delta^{ss'}\delta^3(\vec p-\vec q)$ | 非零的模式反对易关系 |
| $a_{\vec p}^s\lvert0\rangle=0=b_{\vec p}^s\lvert0\rangle$，$a_{\vec p}^{s\dagger}a_{\vec p}^{s\dagger}\lvert0\rangle=0$ | 真空条件与同一模式的重复占据 |
| $\frac{\partial\mathcal L}{\partial\dot\psi}=i\psi^\dagger$ | 场的共轭动量 |
| $\{\psi_\alpha(0,\vec x),i\psi_\beta^\dagger(0,\vec y)\}=i\delta_{\alpha\beta}\delta^3(\vec x-\vec y)$ | 场与共轭动量的等时反对易关系 |
| $\{\psi_\alpha(0,\vec x),\psi_\beta(0,\vec y)\}=0=\{\psi_\alpha^\dagger(0,\vec x),\psi_\beta^\dagger(0,\vec y)\}$ | 另外两组等时反对易关系 |
| $\mathcal H=-i\bar\psi\vec\gamma\cdot\vec\nabla\psi+m\bar\psi\psi$，$H=\int d^3x\,\mathcal H$ | 哈密顿密度与总能量 |
| $H=\int\frac{d^3p}{(2\pi)^3}\omega_p\sum_s[a_{\vec p}^{s\dagger}a_{\vec p}^s-b_{\vec p}^s b_{\vec p}^{s\dagger}]$ | 反费米子算符换序前 |
| $H=\int\frac{d^3p}{(2\pi)^3}\omega_p\sum_s[a_{\vec p}^{s\dagger}a_{\vec p}^s+b_{\vec p}^{s\dagger}b_{\vec p}^s]$ | 换序并略去真空能后 |
| $\psi\mapsto e^{-i\alpha}\psi$，$\Delta_\alpha=-i\psi$，$j_\alpha^\mu=\bar\psi\gamma^\mu\psi$ | 整体相位变换、无穷小变换系数与守恒流 |

# 板书完整性与数学检查

- **图片覆盖**　01–13 共 13 张，编号连续，无缺图、重号或整张不可读的图片。图 06 上部承接粒子态，下部开始计算共轭动量，原图嵌入两节交界处。
- **辨读与省略**　图 06 末行右方括号下端贴近照片边缘，式内两项可辨。图 08 首行指数中的点乘号按原样省写。图 02 的恒等式和图 11 的模式积分标为练习，图 07–09 只展开第一条等时关系的证明。
- **符号与推导**　按图 09 的 $p_0=-\omega_p$ 核对了图 03 的斜线记号和图 08 的动量反向。图 11 的红笔换序针对 $bb^\dagger$，代回 $H$ 时还要计入括号中原有的负号。图 12 的双线性按本课的 $\bar\psi\Gamma\psi$ 理解。在上述约定下，未发现明确的数学错误。

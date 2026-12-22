---
title: "量子场论导论 Lecture 16.1"
date: 2026-12-22
tags:
  - 量子场论导论
  - lecture
  - 光子偏振
  - 电磁场量子化
  - 量子电动力学
  - 局域U1对称性
  - 费曼规则
  - Bhabha散射
source: "课堂板书"
---

# Lecture 16.1: 光子的横向偏振与量子化、QED 费曼规则和 Bhabha 散射

## 本节内容概览

本节先回顾 Lorenz 规范下的光子传播子，比较 $\xi=1$ 时空间分量与时间分量的符号。接着从平面波解确定两个横向偏振，写出偏振求和、实场展开、对易关系和哈密顿量。引入 QED 拉格朗日量后，板书从电流耦合出发验证局域 $U(1)$ 对称性，再用规范协变导数改写相互作用。最后列出外线、内线和顶点的费曼规则，以 Bhabha 散射为例比较 $s$ 道与 $t$ 道的相对符号。

## 01. Maxwell 理论回顾与光子传播子

对应图片：01、02

### 板书整理

![[Picture/16.1/01.jpg]]

**考试提醒**（Reminder: exam）。

上次课（Last time）先写出 Maxwell 理论的拉格朗日量和场强定义

$$
\mathcal L=-\frac14 F^{\mu\nu}F_{\mu\nu},
\qquad
F_{\mu\nu}\equiv\partial_\mu A_\nu-\partial_\nu A_\mu .
$$

规范对称性为

$$
A_\mu\mapsto A_\mu+\partial_\mu\alpha(x).
$$

箭头指向 $\alpha(x)$，注明它是“任意”函数，通常要求光滑。

由 Lorenz 规范引出规范固定项

$$
\partial_\mu A^\mu=0
\quad\longrightarrow\quad
\mathcal L_\xi=\mathcal L-\frac{1}{2\xi}(\partial_\mu A^\mu)^2 .
$$

传播子在动量空间和位置空间分别写为

$$
\widetilde\Pi_{\mu\nu}
=\frac{-i}{p^2-i\epsilon}
\left[g_{\mu\nu}-(1-\xi)\frac{p_\mu p_\nu}{p^2}\right],
$$

$$
\Pi_{\mu\nu}(x-y)
=\int\frac{d^4p}{(2\pi)^4}\,
\widetilde\Pi_{\mu\nu}\,e^{ip\cdot(x-y)} .
$$

![[Picture/16.1/02.jpg]]

接上式，板书用勾号确认 Green 函数方程

$$
\left[
g^{\mu\rho}\Box-\partial^\mu\partial^\rho
+\frac1\xi\partial^\mu\partial^\rho
\right]\Pi_{\rho\nu}(x)
=i\delta^\mu_\nu\delta^4(x).
$$

$\xi$ 是任意的，可以选择其值。常用的选择是 Feynman–'t Hooft 规范

$$
\boxed{\xi=1}
\quad\Longrightarrow\quad
\boxed{\widetilde\Pi_{\mu\nu}(p^2)=\frac{-i}{p^2-i\epsilon}g_{\mu\nu}} .
$$

板书从框中分出两支

$$
\widetilde\Pi_{\mu\nu}(p^2)=
\begin{cases}
\displaystyle\frac{-i}{p^2-i\epsilon},&\mu=\nu=x,y,z,\\[6pt]
\displaystyle\frac{+i}{p^2-i\epsilon},&\mu=\nu=0 .
\end{cases}
$$

- 上支对应 $m=0$ 的标量传播子。
- 下支标为 “ghost” propagator。蓝笔向下注明，$A_0$ 不产生粒子，因而这里不构成问题。

### 解释

令 $\xi=1$，含 $p_\mu p_\nu$ 的项消失。两支的符号差来自 $g_{00}$ 与各空间对角元符号相反。板书给 “ghost” 加了引号，指的是时间分量的这个反号。下面选取物理偏振时会明确去掉时间分量。

> [!warning]
> **板书检查提醒**
>
> 位置：图 02，规范参数的取值。
>
> 板书内容：“$\xi$ is arbitrary → can choose any value”。
>
> 检查结果：直接代入时需注意 $\xi=0$。
>
> 说明：图 01 的规范固定项及图 02 的微分算符都含 $1/\xi$。若要取零值，应在合适的表达式中取 $\xi\to0$ 极限。这里选 $\xi=1$ 没有该问题。
>
> 注意：以上为检查提示，未修改原板书内容。

## 02. 平面波解与两个横向偏振

对应图片：03、04、05

### 板书整理

#### 02.1 平面波与能量的两支解

![[Picture/16.1/03.jpg]]

量子化（Quantization）从平面波解开始

$$
A_\mu(x)=\varepsilon_\mu(\vec p)e^{ip\cdot x}
=\varepsilon_\mu(\vec p)e^{-ip^0t}e^{i\vec p\cdot\vec x}.
$$

蓝笔将 $\varepsilon_\mu(\vec p)$ 标作偏振矢量（polarization vector）。右上角红笔另写 $\omega_p=\sqrt{\vec p^{\,2}+m^2}$。

Lorenz 规范下的 Maxwell 方程为 $\Box A_\mu=0$，旁注 “real!”。代入平面波，

$$
\begin{aligned}
\Box A_\mu=0
&\ \longrightarrow\ p\cdot p=0\\
&\ \longrightarrow\ (p^0)^2-\vec p^{\,2}=0\\
&\ \longrightarrow\ p^0=\pm\omega_p,
\qquad \boxed{\omega_p\equiv\lvert\vec p\rvert}.
\end{aligned}
$$

框下标注为无质量粒子（massless particle ✓）。蓝笔从 $\pm$ 引出

$$
\text{2 solutions}\ \longrightarrow\ \text{2 “spin states”}.
$$

对 $\varepsilon_\mu(\vec p)$ 的限制为

$$
\partial_\mu A^\mu=0\quad\longrightarrow\quad p^\mu\varepsilon_\mu=0 .
$$

#### 02.2 去掉时间分量与正交归一化

![[Picture/16.1/04.jpg]]

另外要求 $A_0$ 不产生粒子。最简单的选择是

$$
\varepsilon_0=0\qquad(\text{so }A_0=0).
$$

由此得到

$$
\boxed{
\begin{gathered}
\varepsilon_\mu(\vec p)=\big(0,\vec\varepsilon(\vec p)\big),\\
\vec\varepsilon\cdot\vec p=0 .
\end{gathered}}
$$

蓝笔将点积条件标为**横向偏振**（transverse polarization）。图中 $\vec p$ 向右，$\vec\varepsilon^{\,1}$ 向上，$\vec\varepsilon^{\,2}$ 指向左下，直角记号标出两个偏振方向都垂直于 $\vec p$。

因此 $\vec\varepsilon$ 有两个独立解

$$
\boxed{\varepsilon_\mu^\lambda(\vec p),\qquad\lambda=1,2}.
$$

选择正交归一的基

$$
\boxed{
\vec\varepsilon^{\,\lambda}(\vec p)\cdot
\vec\varepsilon^{\,\lambda' *}(\vec p)=\delta^{\lambda\lambda'}
}.
$$

#### 02.3 完备性关系（练习）

![[Picture/16.1/05.jpg]]

$$
\sum_{\lambda=1,2}
\varepsilon_\mu^{*\lambda}(\vec p)\,
\varepsilon_\nu^\lambda(\vec p)
=g_{\mu\nu}+\hat t_\mu\hat t_\nu-\hat z_\mu\hat z_\nu ,
$$

其中

$$
\hat t^\mu\equiv(1,\vec 0),\qquad
\hat z^\mu\equiv
\frac{p^\mu+(\hat t\cdot p)\hat t^\mu}
{\big[p^2+(\hat t\cdot p)^2\big]^{1/2}} .
$$

### 解释

固定 $\vec p\ne\vec 0$ 后，$\varepsilon_0=0$ 使四维的正交条件化为三维的横向条件。$\vec p$ 的垂直平面有两个独立方向。完备性关系右边先用 $\hat t$ 消去时间方向，再用 $\hat z$ 去掉沿动量的方向，留下这个平面上的投影。

> [!warning]
> **板书检查提醒**
>
> 位置：图 03，$p^0=\pm\omega_p$ 下方的蓝色箭头。
>
> 板书内容：$\pm\ \to\ \text{2 solutions}\ \to\ \text{2 “spin states”}$。
>
> 检查结果：若把第二个箭头理解成从频率正负推出自旋态数，就混淆了两种独立的计数。
>
> 说明：$\pm$ 区分正、负频率。即使固定正频率，图 04 仍给出 $\lambda=1,2$ 两个横向偏振。图 05 的展开也在每个 $\lambda$ 下同时包含两项指数。
>
> 注意：以上为检查提示，未修改原板书内容。

## 03. 实场展开、对易关系与哈密顿量

对应图片：05、06

### 板书整理

**图 05 下半部**接完备性关系。要求通解为实场（demand to be real），框中写为

$$
\boxed{
\begin{aligned}
A_\mu(x)
&=\int\frac{d^3p}{(2\pi)^3}\frac{1}{\sqrt{2\lvert\vec p\rvert}}
\sum_{\lambda=1,2}
\Big[
a_{\vec p}^{\lambda}\varepsilon_\mu^\lambda(\vec p)e^{ip\cdot x}\\
&\hspace{41mm}
+a_{\vec p}^{\lambda\dagger}\varepsilon_\mu^{\lambda *}(\vec p)e^{-ip\cdot x}
\Big].
\end{aligned}}
$$

![[Picture/16.1/06.jpg]]

对易关系（Commutation relations）为

$$
\boxed{
\begin{aligned}
\left[a_{\vec p}^{\lambda},a_{\vec p'}^{\lambda'}\right]
&=0=\left[a_{\vec p}^{\lambda\dagger},a_{\vec p'}^{\lambda'\dagger}\right],\\
\left[a_{\vec p}^{\lambda},a_{\vec p'}^{\lambda'\dagger}\right]
&=(2\pi)^3\delta^{\lambda\lambda'}\delta^3(\vec p-\vec p').
\end{aligned}}
$$

哈密顿量（练习）

$$
H=\int\frac{d^3p}{(2\pi)^3}\,\omega_p
\sum_\lambda a_{\vec p}^{\lambda\dagger}a_{\vec p}^\lambda
\qquad(+\ \text{vacuum energy}).
$$

黄笔在 $\omega_p$ 旁标注 $2\cdot\frac12=1$，其中的 $2$ 指向 “2 spin states”。

### 解释

场展开中的两项互为厄米共轭，偏振矢量也随之取复共轭。对易关系中的两个 $\delta$ 分别匹配偏振与三动量。哈密顿量对每个模式按 $\omega_p$ 计能，真空能另列。每个偏振的零点能系数为 $\tfrac12$，两个偏振合计为 $1$。

## 04. QED 拉格朗日量与电流

对应图片：07、08

### 板书整理

![[Picture/16.1/07.jpg]]

QED 描述光子与 Dirac 旋量的相互作用。黄笔从 Dirac spinor 引出电子和正电子（electron + positron）。

$$
\boxed{
\begin{aligned}
\mathcal L
&=-\frac14 F^{\mu\nu}F_{\mu\nu}
+i\bar\psi\gamma^\mu\partial_\mu\psi-m\bar\psi\psi\\
&\quad+e\bar\psi\gamma^\mu\psi A_\mu .
\end{aligned}}
$$

在 $\mu\sim m_e$ 的尺度上，电子电荷与精细结构常数（fine structure constant）为

$$
\boxed{e\approx-0.303}
\quad\longrightarrow\quad
\boxed{\alpha\equiv\frac{e^2}{4\pi}\approx\frac1{137}} .
$$

![[Picture/16.1/08.jpg]]

**备注 01（板书 ①）　电流**

$$
e\bar\psi\gamma^\mu\psi A_\mu\equiv J_e^\mu A_\mu,
$$

其中

$$
J_e^\mu\equiv e\bar\psi\gamma^\mu\psi
\quad\longrightarrow\quad U(1)\ \text{对称性对应的 Noether 流}.
$$

- 费米子（电子）带电荷 $e$。
- 反费米子（正电子）带电荷 $-e$。

### 解释

本讲把电子电荷的负号放在 $e$ 本身。读相互作用项时，$A_\mu$ 的系数就是电流 $J_e^\mu$。精细结构常数只含 $e^2$，与电荷正负无关。

## 05. 局域 $U(1)$ 对称性与规范协变导数

对应图片：08、09、10

### 板书整理

**备注 02（板书 ②）　两种对称性的“统一”**

图 08 最后一行指出，$U(1)$ 对称性和规范对称性被“统一”了（unified）。

![[Picture/16.1/09.jpg]]

局域 $U(1)$ 对称性（local $U(1)$ symmetry）为

$$
\boxed{
\begin{aligned}
A_\mu&\mapsto A_\mu+\partial_\mu\alpha(x),\\
\psi&\mapsto e^{ie\alpha(x)}\psi .
\end{aligned}}
$$

**证明**　板书在代入时简写 $\alpha(x)$ 为 $\alpha$。

$$
\begin{aligned}
\mathcal L'
&=-\frac14F^{\mu\nu}F_{\mu\nu}
+i\big(e^{-ie\alpha}\bar\psi\big)\gamma^\mu
\partial_\mu\big(e^{ie\alpha}\psi\big)
-m\bar\psi\psi\\
&\quad+e\bar\psi\gamma^\mu\psi
\big(A_\mu+\partial_\mu\alpha\big)\\
&=\mathcal L \quad\checkmark
\end{aligned}
$$

![[Picture/16.1/10.jpg]]

**备注 03（板书 ③）　使对称性显式可见**

定义规范协变导数（gauge covariant derivative）

$$
\boxed{D_\mu\equiv\partial_\mu-ieA_\mu}.
$$

于是

$$
\mathcal L=-\frac14F^{\mu\nu}F_{\mu\nu}
+i\bar\psi\gamma^\mu D_\mu\psi-m\bar\psi\psi .
$$

黄笔在 $D_\mu\psi$ 下加括线，指出它在局域 $U(1)$ 对称变换下协变地变换。验证下式留作练习

$$
D_\mu\psi\mapsto e^{ie\alpha(x)}D_\mu\psi .
$$

### 解释

图 09 最后一步用了乘积求导法则。导数作用在相位上时，动能项多出 $-e\bar\psi\gamma^\mu\psi\,\partial_\mu\alpha$，恰与 $A_\mu$ 变换带来的项抵消。图 10 把这两项合在 $D_\mu$ 中，使 $D_\mu\psi$ 与 $\psi$ 带相同的相位。这里的 $\alpha(x)$ 是规范变换参数，和图 07 的精细结构常数 $\alpha$ 含义不同。

## 06. 费曼规则中的线型与外线因子

对应图片：11、12

### 板书整理

![[Picture/16.1/11.jpg]]

**图示约定**　两条实线上方的动量 $p$ 都指向右方。红笔强调，实线**线上的箭头**表示负电荷的流向（flow of negative charge）。

| 线型 | 线外动量箭头 | 线上的箭头 | 粒子 |
| --- | --- | --- | --- |
| 实线 | $p\ \rightarrow$ | $\rightarrow$ | 电子 |
| 实线 | $p\ \rightarrow$ | $\leftarrow$ | 正电子 |
| 波浪线 | 图中未标 | 无 | 光子 |

**光子外线**　阴影圆在左，波浪线向右延伸。

| 外线 | 线外箭头及标记 | 外线因子 |
| --- | --- | --- |
| 出射光子 | $\xrightarrow{p,\lambda}$ | $\varepsilon_\mu^{\lambda *}(\vec p)$ |
| 入射光子 | $\xleftarrow{p,\lambda}$ | $\varepsilon_\mu^\lambda(\vec p)$ |

![[Picture/16.1/12.jpg]]

**费米子外线**　阴影圆仍在左。按图自上而下，线外箭头标记动量和自旋，实线上的箭头标记负电荷流。

| 外线 | 线外箭头及标记 | 实线箭头 | 外线因子 |
| --- | --- | --- | --- |
| 出射电子 | $\xrightarrow{p,s}$ | $\rightarrow$ | $\bar u^s(\vec p)$ |
| 入射电子 | $\xleftarrow{p,s}$ | $\leftarrow$ | $u^s(\vec p)$ |
| 出射正电子 | $\xrightarrow{p,s}$ | $\leftarrow$ | $v^s(\vec p)$ |
| 入射正电子 | $\xleftarrow{p,s}$ | $\rightarrow$ | $\bar v^s(\vec p)$ |

### 解释

先看动量箭头指向阴影圆还是离开它，以确定入射或出射。再看实线箭头，若与动量同向就取电子的 $u$ 系列，反向就取正电子的 $v$ 系列。出射电子和入射正电子的旋量带横线，出射光子的偏振矢量取复共轭。

## 07. 内线传播子、顶点与电荷守恒

对应图片：12、13

### 板书整理

**图 12 下半部**给出内线（internal lines）的传播子。光子波浪线左端为 $\mu$，右端为 $\nu$，动量 $p$ 向右，

$$
\mu\ \overset{p\,\rightarrow}{\sim\!\sim\!\sim}\ \nu
\quad=\quad -i\frac{g_{\mu\nu}}{p^2-i\epsilon}.
$$

实线动量 $p$ 向右，线上的箭头也向右，

$$
\overset{p\,\rightarrow}{\longrightarrow}
\quad=\quad-i\frac{(\not p-m)}{p^2+m^2-i\epsilon}.
$$

![[Picture/16.1/13.jpg]]

实线动量 $p$ 仍向右，线上的箭头改向左，

$$
\overset{p\,\rightarrow}{\longleftarrow}
\quad=\quad-i\frac{(-\not p-m)}{p^2+m^2-i\epsilon}.
$$

**顶点**　相互作用项为

$$
\mathcal L_{\mathrm{int}}=e\bar\psi\gamma^\mu\psi A_\mu .
$$

红笔分别指出 $\bar\psi$ 产生电子，$\psi$ 产生正电子。顶点图中左上实线的箭头指入顶点，左下实线的箭头指出顶点，右侧接指标为 $\mu$ 的光子波浪线。顶点因子为

$$
ie\gamma^\mu .
$$

**电荷守恒**要求每个顶点的实线箭头一个进、一个出。

**对称因子**　原板书写作 “Symmetry factor → no! (all particles distinguishable)”。

### 解释

光子内线直接使用图 02 的 $\xi=1$ 结果。比较两条费米子内线，负电荷流相对动量反向时，相当于把分子中的 $\not p$ 换成 $-\not p$，分母中的 $p^2$ 不变。顶点处两条带电线的箭头首尾相接，光子线不携带电荷。

> [!warning]
> **板书检查提醒**
>
> 位置：图 12、13，费米子内线的整体符号。
>
> 板书内容：同向为 $-i(\not p-m)/(p^2+m^2-i\epsilon)$，反向为 $-i(-\not p-m)/(p^2+m^2-i\epsilon)$。
>
> 检查结果：与 [[Lecture_15.2]] 中 $S_F(x-y)$ 的动量空间系数相差一个整体负号。
>
> 说明：上一讲采用 $e^{ip\cdot(x-y)}$，写的是 $+i(\not p-m)/(p^2+m^2-i\epsilon)$。若同向内线直接取该 $S_F$，则两式前因子可能均应为 $+i$。这是沿用上一讲约定时的推测，本图未另述收缩次序或符号约定。
>
> 注意：以上为检查提示，未修改原板书内容。

> [!warning]
> **板书检查提醒**
>
> 位置：图 13，关于对称因子的末行。
>
> 板书内容：“no! (all particles distinguishable)”。
>
> 检查结果：这句简写的适用范围需要限定。
>
> 说明：就图 14 固定外线的两个树图而言，保持外线标记不动时，没有可互换而仍得到同一图的内部结构，故无额外对称因子。这不能推出同种粒子都可区分。下一张板书另外讨论了交换全同费米子的相对负号。
>
> 注意：以上为检查提示，未修改原板书内容。

## 08. 树图的符号规则与 Bhabha 散射

对应图片：14、15

### 板书整理

#### 08.1 两个树图的相对负号

![[Picture/16.1/14.jpg]]

**符号规则（树图）**　若两个图只相差一对全同费米子的交换，把两图贡献相加时必须带一个相对负号。

**例　Bhabha 散射**

$$
e^-e^+\longrightarrow e^-e^+ .
$$

图中黑、蓝两色标出动量和自旋，红色数字另给外线编号。两幅图的外线位置相同。

| 位置 | 红色编号 | 动量、自旋 | 粒子与动量方向 | 实线箭头相对于顶点 |
| --- | --- | --- | --- | --- |
| 左上 | $1$ | $p_1,s_1$ | 入射电子 | 进 |
| 左下 | $1'$ | $p_2,s_2$ | 入射正电子 | 出 |
| 右上 | $2$ | $p_1',s_1'$ | 出射电子 | 出 |
| 右下 | $2'$ | $p_2',s_2'$ | 出射正电子 | 进 |

板书以两幅图表示振幅，图间为红色减号

$$
i\mathcal M
=\underbrace{\text{左、右顶点由光子相连}}_{s\text{-channel}}
\;-\;
\underbrace{\text{上、下顶点由光子相连}}_{t\text{-channel}} .
$$

- **$s$ 道**　左侧 $1,1'$ 接入同一顶点，右侧 $2,2'$ 接到另一顶点。光子内线水平向右，动量标为 $p_1+p_2$。
- **$t$ 道**　上方 $1,2$ 接到同一顶点，下方 $1',2'$ 接到另一顶点。光子内线竖直向下，动量标为 $p_1-p_1'$。
- **右侧红色交叉图**　左上和左下标 $p_1,p_2$，右上和右下标 $p_1',p_2'$。右上方 $p_1'$ 旁特别注明 “outgoing positron”。此图旁画有大叉，结论为 **no $u$-channel**。

#### 08.2 用外线编号确定符号

![[Picture/16.1/15.jpg]]

符号规则的操作是给外部费米子任意指定标签（assign arbitrary labels to external fermions）。

$s$ 道写成

$$
\left[\underbrace{1\ \ 1'}_{\text{one vertex}},\quad 2'\ \ 2\right].
$$

黄笔括线标明一对编号对应一个顶点，先写箭头指入顶点的那条线（first arrow going in）。

$t$ 道写成

$$
\begin{gathered}
\left[1\ \ 2,\quad 2'\ \ 1'\right]\\
\downarrow\ (-)\\
\left[1\ \ 2,\quad 1'\ \ 2'\right]\\
\downarrow\\
\big[
\end{gathered}
$$

黄笔弯箭头从 $1'$ 指向左边的 $2'$，第一次交换旁标有 $(-)$。第二个向下箭头后，图中只写了左方括号，未见后续标签。

### 解释

红色编号与动量下标是两套记号。例如 $1'$ 是入射正电子，动量为 $p_2$。按每个顶点“先入后出”的负电荷流顺序读图，$s$ 道右端读作 $2',2$，$t$ 道下端读作 $2',1'$。直接比较两道最初的标签序列，第二位和第四位互换了一次，所以图 14 两图之间取相对负号。红色交叉图会把动量 $p_1'$ 所在的出射线变成正电子，与指定的出射电子不符。

# 本节知识结构

Maxwell 理论与 Lorenz 规范固定  
↓  
光子 Green 函数与 $\xi=1$ 时的分量符号  
↓  
平面波解、横向偏振与完备性  
↓  
实场展开、对易关系与哈密顿量  
↓  
QED 拉格朗日量、电荷与 Noether 流  
↓  
局域 $U(1)$ 对称性与规范协变导数  
↓  
费曼规则中的外线、内线、顶点与电荷流  
↓  
树图的相对符号与 Bhabha 散射的 $s$ 道、$t$ 道

# 核心公式清单

| 公式 | 含义 |
| --- | --- |
| $\mathcal L=-\frac14F^{\mu\nu}F_{\mu\nu}$，$F_{\mu\nu}=\partial_\mu A_\nu-\partial_\nu A_\mu$ | Maxwell 理论与场强 |
| $\mathcal L_\xi=\mathcal L-\frac1{2\xi}(\partial_\mu A^\mu)^2$ | Lorenz 规范固定项 |
| $\widetilde\Pi_{\mu\nu}=\frac{-i}{p^2-i\epsilon}\left[g_{\mu\nu}-(1-\xi)\frac{p_\mu p_\nu}{p^2}\right]$ | 一般 $\xi$ 下的光子传播子 |
| $\Pi_{\mu\nu}(x-y)=\int\frac{d^4p}{(2\pi)^4}\widetilde\Pi_{\mu\nu}e^{ip\cdot(x-y)}$ | 位置空间表示 |
| $[g^{\mu\rho}\Box-\partial^\mu\partial^\rho+\frac1\xi\partial^\mu\partial^\rho]\Pi_{\rho\nu}(x)=i\delta^\mu_\nu\delta^4(x)$ | Green 函数方程 |
| $\xi=1$，$\widetilde\Pi_{\mu\nu}(p^2)=\frac{-i}{p^2-i\epsilon}g_{\mu\nu}$ | Feynman–'t Hooft 规范及光子内线 |
| $A_\mu(x)=\varepsilon_\mu(\vec p)e^{ip\cdot x}$，$p^0=\pm\omega_p$，$\omega_p=\lvert\vec p\rvert$ | 平面波与无质量色散关系 |
| $p^\mu\varepsilon_\mu=0$，$\varepsilon_0=0$，$\vec\varepsilon\cdot\vec p=0$ | 物理偏振的选取 |
| $\vec\varepsilon^{\,\lambda}(\vec p)\cdot\vec\varepsilon^{\,\lambda' *}(\vec p)=\delta^{\lambda\lambda'}$ | 两个横向偏振正交归一 |
| $\sum_{\lambda=1,2}\varepsilon_\mu^{*\lambda}(\vec p)\varepsilon_\nu^\lambda(\vec p)=g_{\mu\nu}+\hat t_\mu\hat t_\nu-\hat z_\mu\hat z_\nu$ | 偏振完备性，$\hat t,\hat z$ 见 02.3 |
| $A_\mu(x)=\int\frac{d^3p}{(2\pi)^3\sqrt{2\lvert\vec p\rvert}}\sum_{\lambda=1,2}[a_{\vec p}^\lambda\varepsilon_\mu^\lambda(\vec p)e^{ip\cdot x}+a_{\vec p}^{\lambda\dagger}\varepsilon_\mu^{\lambda *}(\vec p)e^{-ip\cdot x}]$ | 实光子场的模式展开 |
| $[a_{\vec p}^\lambda,a_{\vec p'}^{\lambda'\dagger}]=(2\pi)^3\delta^{\lambda\lambda'}\delta^3(\vec p-\vec p')$ | 湮灭与产生算符的对易关系，同类算符对易 |
| $H=\int\frac{d^3p}{(2\pi)^3}\omega_p\sum_\lambda a_{\vec p}^{\lambda\dagger}a_{\vec p}^\lambda\quad(+\ \text{vacuum energy})$ | 自由光子哈密顿量 |
| $e\approx-0.303$，$\alpha=e^2/(4\pi)\approx1/137$ | $\mu\sim m_e$ 时的电子电荷和精细结构常数 |
| $J_e^\mu=e\bar\psi\gamma^\mu\psi$，$\mathcal L_{\mathrm{int}}=J_e^\mu A_\mu$ | 电流与相互作用项 |
| $A_\mu\mapsto A_\mu+\partial_\mu\alpha(x)$，$\psi\mapsto e^{ie\alpha(x)}\psi$ | 局域 $U(1)$ 变换 |
| $D_\mu=\partial_\mu-ieA_\mu$，$D_\mu\psi\mapsto e^{ie\alpha(x)}D_\mu\psi$ | 规范协变导数及其作用 |
| $\mathcal L=-\frac14F^{\mu\nu}F_{\mu\nu}+i\bar\psi\gamma^\mu D_\mu\psi-m\bar\psi\psi$ | QED 拉格朗日量的协变写法 |
| $\varepsilon_\mu^{\lambda *}(\vec p),\ \varepsilon_\mu^\lambda(\vec p)$ | 依次为出射、入射光子 |
| $\bar u^s(\vec p),\ u^s(\vec p),\ v^s(\vec p),\ \bar v^s(\vec p)$ | 依次为出射电子、入射电子、出射正电子、入射正电子 |
| $-i\frac{(\not p-m)}{p^2+m^2-i\epsilon}$，$-i\frac{(-\not p-m)}{p^2+m^2-i\epsilon}$ | 动量与负电荷流同向、反向的内线原式，见第 07 节提醒 |
| $ie\gamma^\mu$ | QED 顶点因子 |
| $i\mathcal M=(s\text{ 道图})-(t\text{ 道图})$，$p_1+p_2,\ p_1-p_1'$ | Bhabha 散射的相对符号及两条光子内线各自的动量 |

# 板书完整性与数学检查

- **覆盖情况**　图 01–15 共 15 张，编号连续，无重号或未编号图片，原图按顺序各嵌入一次。图 05、08、12 各跨相邻两节。
- **日期依据**　15 张照片的原始拍摄日期均为 2026-12-22。
- **可读性**　无整张无法辨认的图片。图 15 末行只有左方括号，未续写排列。图 05、06 的产生算符上标用 $\dagger$ 排印，与偏振矢量的复共轭星号区分。
- **练习与省略**　图 05 的完备性关系、图 06 的哈密顿量和图 10 的协变变换均标为练习。图 09 直接写出 $\mathcal L'=\mathcal L$，相消的原因列在解释中。
- **需核对处**　图 02 的 $\xi=0$ 极限、图 03 的频率与偏振计数、图 12–13 的费米子传播子整体符号及图 13 的对称因子适用范围，均已在相应位置保留板书并附检查提醒。
- **散射例题**　图 14 的两个光子动量与顶点动量守恒相符。图 15 的两组初始标签相差一次对换，与图 14 标出的相对负号一致。

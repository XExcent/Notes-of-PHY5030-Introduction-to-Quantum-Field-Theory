---
title: 量子场论导论 Lecture 13.2
date: 2026-12-04
tags:
  - 量子场论导论
  - lecture
  - 四点顶点
  - β函数
  - 量纲嬗变
  - 洛伦兹群表示
source: 课堂板书
generate: GPT-6.2-Astra-High
---

# Lecture 13.2：从四点散射振幅到跑动耦合与量纲嬗变，初识场的洛伦兹变换

## 本节内容概览

课堂从 $\phi^4$ 理论的四点顶点出发，用费曼参数和维数正则化计算一圈散射振幅，并在散射阈值定义物理耦合 $\lambda_{\rm ph}$。利用 $\lambda_{\rm ph}$ 与重整化标度 $\mu$ 无关的条件，得到一圈 $\beta$ 函数，积分后读出耦合随能量的变化。随后用能标 $\Lambda$ 改写跑动耦合，讨论朗道极点、量纲嬗变以及 $\Lambda$ 对参考标度的独立性。最后转入旋量场，从标量、矢量与二阶张量的洛伦兹变换归纳出一般多分量场的变换律。

# 01. 回顾精确四点顶点

对应图片：01

## 板书整理

**图 01**　上次课的两个概念是精确顶点函数与物理耦合常数。在 $\phi^4$ 理论中，把四条外线的动量 $p_1,p_2,p_3,p_4$ 都取为流入，板书按图形定义

$$
-iV_4(p_1,p_2,p_3,p_4)
\equiv \text{四点树图}+\text{两顶点的一圈泡图}
+\cdots+\text{四点反项图}.
$$

反项图的四条外线接在一个带圈的叉号上。接着考虑同时含有三次和四次相互作用的例子，

$$
\mathcal L_{\rm int}
=-\frac{g}{3!}\phi^3-\frac{\lambda}{4!}\phi^4.
$$

此时 $-iV_4$ 的图展开先画四点接触图、泡图与省略号，再画四条外线分别接在四个三点顶点上的圈图、省略号，以及一个顶点接两条外线、另外两个顶点各接一条外线的圈图。

![[Picture/13.2/01.jpg]]

## 解释

读圈图时可以沿圈数顶点上接了几条线。图中的泡图由两个四点顶点组成。在混合相互作用的例子里，四个三点顶点也能围成一圈并留下四条外线，两个三点顶点和一个四点顶点同样可以做到这一点。

# 02. 用费曼参数计算一圈散射积分

对应图片：02、03

## 板书整理

**图 02**　$2\to2$ 散射振幅先写成树级、三个道的一圈修正与反项之和。板书展开了 $s$ 道，

$$
\begin{aligned}
i\mathcal M=-i\lambda\Bigg[1
&+\frac{i\lambda}{2}\int\frac{d^4q}{(2\pi)^4}
\frac{1}{q^2+m^2-i\epsilon}
\frac{1}{(q+p_1+p_2)^2+m^2-i\epsilon}\\
&+ (t,u\text{ 两道的同类项})+\delta_\lambda
\Bigg]+\mathcal O(\lambda^3).
\end{aligned}
$$

以下只计算方括号里的 $s$ 道项。作维数正则化后，该项为

$$
\frac{i\lambda\mu^\varepsilon}{2}
\int\frac{d^dq}{(2\pi)^d}
\frac{1}{q^2+m^2-i\epsilon}
\frac{1}{(q+p_1+p_2)^2+m^2-i\epsilon}.
$$

用费曼参数公式合并分母，

$$
\frac1{AB}=\int_0^1 dx\,\frac{1}{[A+(B-A)x]^2},
$$

于是积分变为

$$
\frac{i\lambda\mu^\varepsilon}{2}\int_0^1 dx
\int\frac{d^dq}{(2\pi)^d}
\frac{1}{\big[q^2+m^2-i\epsilon+
\big((p_1+p_2)^2+2q\cdot(p_1+p_2)\big)x\big]^2}.
$$

其中 $(p_1+p_2)^2=-s$。为配方，令

$$
\ell^\mu\equiv q^\mu+(p_1+p_2)^\mu x,
\qquad
\ell^2=q^2+2q\cdot(p_1+p_2)x+(p_1+p_2)^2x^2.
$$

平移积分变量后得到

$$
\frac{i\lambda\mu^\varepsilon}{2}\int_0^1 dx
\int\frac{d^d\ell}{(2\pi)^d}
\frac{1}{[\ell^2-x(1-x)s+m^2-i\epsilon]^2}.
$$

![[Picture/13.2/02.jpg]]

**图 03**　取 $d=4-\varepsilon$。承接上一式，板书的 Wick 转动一行写为

$$
\overset{\rm Wick}{=}
\frac{i\lambda\mu^\varepsilon}{2}
\frac{i}{(4\pi)^{d/2}}\,
\Gamma\!\left(\frac{\varepsilon}{2}\right)
\left[\frac{4\pi}{-x(1-x)s+m^2}\right]^{\varepsilon/2}.
$$

随后作 Laurent 展开，板书给出

$$
\begin{aligned}
&=-\frac{\lambda}{32\pi^2}
\left[\frac{2}{\varepsilon}+
\int_0^1 dx\,\log\!\left(
\frac{\tilde\mu^2}{-x(1-x)s+m^2}\right)\right]\\
&=-\frac{\lambda}{32\pi^2}
\left[\frac{2}{\varepsilon}
+2\!\left(\log\frac{\tilde\mu}{m}+1\right)-f(s)\right],
\end{aligned}
$$

其中

$$
f(s)\equiv
\sqrt{1-\frac{4m^2}{s}}\,
\log\!\left[
\frac{\sqrt{1-\frac{4m^2}{s}}+1}
     {\sqrt{1-\frac{4m^2}{s}}-1}
\right].
$$

板书在右侧标出两个极限，

$$
\lim_{s\to4m^2} f(s)=0,\qquad
\lim_{s\to0} f(s)=2.
$$

![[Picture/13.2/03.jpg]]

> [!warning] 板书检查提醒
> **位置**　图 03 的 Wick 转动一行。原式写有 $(4\pi)^{-d/2}[4\pi/(m^2-x(1-x)s)]^{\varepsilon/2}$，且这一行未写 $\int_0^1 dx$。
>
> **检查结果**　Wick 转动只处理圈动量，费曼参数仍须积分。记 $\Delta=m^2-x(1-x)s$，由 $d=4-\varepsilon$ 有
> $$
> (4\pi)^{-d/2}\Delta^{-\varepsilon/2}
> =(4\pi)^{-2}(4\pi/\Delta)^{\varepsilon/2}.
> $$
> 板书同时保留左式的前因子和右式括号中的 $4\pi$，会在有限项里多出一个 $\log(4\pi)$。下一行恢复了参数积分，采用的是课程中 $\tilde\mu=\sqrt{4\pi}\,e^{-\gamma/2}\mu$ 的展开结果。上文保留原式。

## 解释

配方把外动量的依赖集中到 $m^2-x(1-x)s$ 中，所以同一次积分可以用于三个道。$\varepsilon$ 控制积分维数，传播子里的 $-i\epsilon$ 则规定极点绕行方向。图 03 省写了这个无穷小量；在阈值以上读对数时，分支仍由图 02 的 $-i\epsilon$ 确定。

# 03. 三个道的求和、反项与阈值处的物理耦合

对应图片：04、05

## 板书整理

**图 04**　把 $s$ 道结果和 $t,u$ 两道相加，三个相同的极点项合成 $6/\varepsilon$，

$$
i\mathcal M=-i\lambda\left\{1-\frac{\lambda}{32\pi^2}
\left[\frac{6}{\varepsilon}
+6\!\left(\log\frac{\tilde\mu}{m}+1\right)
-f(s)-f(t)-f(u)\right]+\delta_\lambda\right\}
+\mathcal O(\lambda^3).
$$

在 $\overline{\rm MS}$ 方案中，反项为

$$
\delta_\lambda^{(\overline{\rm MS})}
=\frac{3\lambda}{16\pi^2}
\left[\frac1{\varepsilon}+\log\!\left(\sqrt{4\pi}\,e^{-\gamma/2}\right)\right]
+\mathcal O(\lambda^2).
$$

代回振幅，得到

$$
i\mathcal M^{(\overline{\rm MS})}
=-i\lambda\left\{1-\frac{\lambda}{32\pi^2}
\left[6\!\left(\log\frac{\mu}{m}+1\right)-f(s)-f(t)-f(u)\right]\right\}
+\mathcal O(\lambda^3).
$$

在 $s=4m^2,\ t=0,\ u=0$ 处定义物理耦合。由图 03 的极限，三个 $f$ 项的和为 $0+2+2=4$，故

$$
\begin{aligned}
-i\lambda_{\rm ph}
&\equiv i\mathcal M(s=4m^2,t=0,u=0)\\
&=-i\lambda\left\{1-\frac{\lambda}{32\pi^2}
\left[6\!\left(\log\frac{\mu}{m}+1\right)-4\right]\right\}
+\mathcal O(\lambda^3).
\end{aligned}
$$

![[Picture/13.2/04.jpg]]

**图 05**　化简上式，得到 $\overline{\rm MS}$ 方案中两种耦合的关系，

$$
\boxed{\lambda_{\rm ph}=\lambda\left[
1-\frac{\lambda}{16\pi^2}\left(3\log\frac{\mu}{m}+1\right)\right]
+\mathcal O(\lambda^3).}
$$

课堂由此转向 $\beta$ 函数。物理耦合必须与 $\mu$ 无关，而上式显含 $\mu$，所以其中的拉格朗日参数应理解成 $m(\mu),\lambda(\mu)$。要求

$$
\frac{d\lambda_{\rm ph}}{d\log\mu}=0.
$$

![[Picture/13.2/05.jpg]]

## 解释

反项进入振幅时带有整体因子 $-i\lambda$，因此 $\delta_\lambda$ 中正比于 $\lambda$ 的一项就能抵消振幅中正比于 $\lambda^2$ 的发散。阈值条件固定了散射运动学。此后改变 $\mu$ 时，各跑动参数和显式对数的变化必须在同一个物理振幅里抵消。

# 04. 从标度独立性导出一圈 $\beta$ 函数

对应图片：06、07

## 板书整理

**图 06**　先对 $\lambda_{\rm ph}$ 取对数，按 $\lambda$ 展开，

$$
\begin{aligned}
\log\lambda_{\rm ph}
&=\log\lambda+
\log\!\left[1-\frac{\lambda}{16\pi^2}
\left(3\log\frac{\mu}{m}+1\right)\right]\\
&=\log\lambda-\frac{\lambda}{16\pi^2}
\left(3\log\frac{\mu}{m}+1\right)+\mathcal O(\lambda^2).
\end{aligned}
$$

> 此处用了 $\log(1+y)=y+\mathcal O(y^2)$，第一行按图 05 已知的微扰精度书写。

两边对 $\log\mu$ 求全导数。既要对前面的 $\lambda$ 求导，也要对 $\log(\mu/m)$ 求导，

$$
\begin{aligned}
0={}&\frac{d\log\lambda}{d\log\mu}
-\frac{1}{16\pi^2}\frac{d\lambda}{d\log\mu}
\left(3\log\frac{\mu}{m}+1\right)\\
&-\frac{3\lambda}{16\pi^2}
\left[1-\frac{d\log m}{d\log\mu}\right]
+\mathcal O(\lambda^2).
\end{aligned}
$$

板书标出 $d\log m/d\log\mu=\mathcal O(\lambda)$，然后将等式两边乘以 $\lambda$。

![[Picture/13.2/06.jpg]]

**图 07**　承接上一步，质量导数的贡献已并入三阶余项，

$$
0=\frac{d\lambda}{d\log\mu}
-\frac{\lambda}{16\pi^2}\frac{d\lambda}{d\log\mu}
\left(3\log\frac{\mu}{m}+1\right)
-\frac{3\lambda^2}{16\pi^2}+\mathcal O(\lambda^3).
$$

右端要与显式的二阶项相抵，故 $d\lambda/d\log\mu$ 从 $\mathcal O(\lambda^2)$ 起。第二项还多乘一个 $\lambda$，属于 $\mathcal O(\lambda^3)$，在当前阶数略去。于是板书框出

$$
\boxed{\frac{d\lambda}{d\log\mu}
=\frac{3\lambda^2}{16\pi^2}+\mathcal O(\lambda^3)
\equiv\beta(\lambda).}
$$

![[Picture/13.2/07.jpg]]

## 解释

$\beta(\lambda)$ 给出每改变一个单位的 $\log\mu$，重整化耦合随之改变多少。系数中的 $3$ 可以追溯到图 04 的三个散射道。图 06 保留质量导数是为了先做完整的求导，再根据它乘了多少个 $\lambda$ 判断在哪一阶开始有贡献。

# 05. 积分求跑动耦合：高能极点与低能行为

对应图片：08、09、10

## 板书整理

**图 08**　从 $\beta(\lambda)=3\lambda^2/(16\pi^2)+\mathcal O(\lambda^3)$ 出发。假设 $\lvert\lambda\rvert\ll1$，截断级数并分离变量，

$$
\frac{d\lambda}{d\log\mu}=\frac{3\lambda^2}{16\pi^2}
\quad\Longrightarrow\quad
\frac{d\lambda}{\lambda^2}=\frac{3}{16\pi^2}\,d\log\mu.
$$

选参考标度 $\mu_0$，使 $\lvert\lambda(\mu_0)\rvert\ll1$。从 $\mu_0$ 积分到 $\mu$，

$$
\int_{\lambda(\mu_0)}^{\lambda(\mu)}
\frac{d\lambda}{\lambda^2}
=\frac{3}{16\pi^2}\int_{\mu_0}^{\mu}d\log\mu,
\qquad
\frac1{\lambda(\mu_0)}-\frac1{\lambda(\mu)}
=\frac{3}{16\pi^2}\log\frac{\mu}{\mu_0}.
$$

![[Picture/13.2/08.jpg]]

**图 09**　解出任意标度处的一圈跑动耦合，

$$
\boxed{\lambda(\mu)=
\frac{\lambda(\mu_0)}
{1-\dfrac{3}{16\pi^2}\lambda(\mu_0)\log(\mu/\mu_0)}.}
$$

课堂的第一条讨论是 $\beta(\lambda)>0$。取 $\mu$ 与实验能量 $E$ 同阶，对于正的初始耦合，$E$ 越高，$\lambda$ 越大。能量足够高时，微扰展开会失效。

![[Picture/13.2/09.jpg]]

**图 10**　接着看分母趋于零的条件，

$$
\frac{3}{16\pi^2}\lambda(\mu_0)\log\frac{E}{\mu_0}\ \longrightarrow\ 1.
$$

一圈解在这一能量出现**朗道极点**（Landau pole）。

第二条讨论沿相反方向改变能量。降低 $E$ 时，$\lambda$ 减小，板书称为**红外自由**（infrared free）。这里还有质量尺度 $m$。在当前定阶微扰表达式里，不能任意降低 $\mu$，因为

$$
\mu\ll m
\quad\Longrightarrow\quad
\left|\log\frac{\mu}{m}\right|\gg1.
$$

![[Picture/13.2/10.jpg]]

## 解释

图 09 的解假定沿途都可以用一圈 $\beta$ 函数。分母越接近零，耦合越大，推导时用到的弱耦合条件就越差。低能端的限制来自另一处：图 05 的修正含有 $\lambda\log(\mu/m)$，很大的对数可以抵消小耦合原本带来的抑制。

# 06. 量纲嬗变与参考标度的独立性

对应图片：11、12、13

## 板书整理

**图 11**　第三条讨论是**量纲嬗变**（dimensional transmutation）。定义能标

$$
\Lambda\equiv\mu_0\exp\!\left(\frac{16\pi^2}{3\lambda(\mu_0)}\right)
\quad\Longrightarrow\quad
\log\frac{\Lambda}{\mu_0}=\frac{16\pi^2}{3\lambda(\mu_0)}.
$$

用 $\Lambda$ 改写图 09 中的分母，

$$
\begin{aligned}
1-\frac{3}{16\pi^2}\lambda(\mu_0)\log\frac{\mu}{\mu_0}
&=1-\frac{3}{16\pi^2}\lambda(\mu_0)
\left(\log\frac{\Lambda}{\mu_0}-\log\frac{\Lambda}{\mu}\right)\\
&=\frac{3}{16\pi^2}\lambda(\mu_0)\log\frac{\Lambda}{\mu}.
\end{aligned}
$$

![[Picture/13.2/11.jpg]]

**图 12**　代回跑动耦合，分子、分母中的 $\lambda(\mu_0)$ 消去，

$$
\boxed{\lambda(\mu)=\frac{16\pi^2}{3\log(\Lambda/\mu)}.}
$$

朗道极点出现在 $\mu=\Lambda$。板书随后给出量子电动力学（QED）的例子，

$$
\mu_0\simeq m_e\simeq511\,{\rm keV}
\quad\longrightarrow\quad
\alpha(\mu_0)\simeq\frac1{137}
\quad\longrightarrow\quad
\Lambda_{\rm QED}\sim10^{286}\,{\rm eV}.
$$

这是板书给出的 QED 极点能标估计。回到标量理论，给定能标 $\Lambda$ 后，无量纲耦合 $\lambda$ 就可以由 $\mu$ 与 $\Lambda$ 的比值求出。以一个有量纲的能标取代参考点处的无量纲耦合作为输入，就是这里的量纲嬗变。

![[Picture/13.2/12.jpg]]

**图 13**　板书进一步证明 $\Lambda$ 与参考标度 $\mu_0$ 无关。换取另一个参考标度 $\mu_1$，定义

$$
\Lambda_1\equiv\mu_1\exp\!\left(\frac{16\pi^2}{3\lambda(\mu_1)}\right).
$$

取对数，并将 $\mu_1$ 处的耦合与 $\mu_0$ 处的耦合联系起来，

$$
\begin{aligned}
\log\Lambda_1
&=\log\mu_1+\frac{16\pi^2}{3\lambda(\mu_1)}\\
&=\log\mu_0+\log\frac{\mu_1}{\mu_0}
+\frac{16\pi^2}{3\lambda(\mu_0)}
\frac{\lambda(\mu_0)}{\lambda(\mu_1)}.
\end{aligned}
$$

由图 09 的跑动解，

$$
\frac{\lambda(\mu_0)}{\lambda(\mu_1)}
=1-\frac{3}{16\pi^2}\lambda(\mu_0)\log\frac{\mu_1}{\mu_0}.
$$

因此两个参考标度之比的对数恰好抵消，

$$
\begin{aligned}
\log\Lambda_1
&=\log\mu_0+\log\frac{\mu_1}{\mu_0}
+\frac{16\pi^2}{3\lambda(\mu_0)}
-\log\frac{\mu_1}{\mu_0}\\
&=\log\Lambda
\quad\Longrightarrow\quad
\Lambda_1=\Lambda.
\end{aligned}
$$

![[Picture/13.2/13.jpg]]

## 解释

改用 $\mu_1$ 时，作为初始条件的耦合也要随之改成 $\lambda(\mu_1)$。图 13 中抵消的两项恰好分别来自参考标度和参考耦合的变化，说明同一条一圈跑动曲线给出同一个 $\Lambda$。写成 $\log\Lambda$、$\log\mu_0$ 时默认用同一能量单位，作差后只剩标度之比的对数。

# 07. 旋量场的引入：场的洛伦兹变换

对应图片：14、15

## 板书整理

**图 14**　课堂转入旋量场，先回顾洛伦兹群的表示。从这里起，$\Lambda$ 表示洛伦兹变换。时空点的坐标变换为

$$
x^\mu\longmapsto x'^\mu=\Lambda^\mu{}_\nu x^\nu.
$$

标量场在对应点取相同的值，

$$
\phi(x)\longmapsto\phi'(x')=\phi(x)
\quad\Longrightarrow\quad
\phi'(x)=\phi(\Lambda^{-1}\!\cdot x).
$$

类似地，矢量场和二阶张量场分别满足

$$
V'^\mu(x)=\Lambda^\mu{}_\nu V^\nu(\Lambda^{-1}\!\cdot x),
$$

$$
T'^{\mu\nu}(x)=\Lambda^\mu{}_\rho\Lambda^\nu{}_\sigma
T^{\rho\sigma}(\Lambda^{-1}\!\cdot x).
$$

更高阶张量依此类推。

![[Picture/13.2/14.jpg]]

**图 15**　用抽象指标把这些变换合写为

$$
\Phi'_A(x)=M_{AB}(\Lambda)\,\Phi_B(\Lambda^{-1}\!\cdot x).
$$

其中 $A,B,\ldots$ 遍历场 $\Phi$ 的全部独立分量，重复指标 $B$ 求和。

![[Picture/13.2/15.jpg]]

## 解释

要得到变换后的场在 $x$ 处的值，先找到变换前对应的点 $\Lambda^{-1}\!\cdot x$，再用矩阵 $M(\Lambda)$ 组合该点的场分量。标量只有一个分量，矩阵就是 $1$；对矢量，矩阵元是 $\Lambda^\mu{}_\nu$；对二阶张量，每个指标各带一个洛伦兹矩阵。这正是图 15 用一对抽象指标统一书写的内容。

# 本节知识结构

四点精确顶点的图展开（01）  
↓  
费曼参数合并分母、配方、Wick 转动与一圈函数 $f(s)$（02–03）  
↓  
三个道求和，$\overline{\rm MS}$ 反项消去发散，在阈值定义 $\lambda_{\rm ph}$（04–05）  
↓  
对 $\log\mu$ 求全导数，按 $\lambda$ 的阶数取舍，得到 $\beta(\lambda)$（06–07）  
↓  
积分得到 $\lambda(\mu)$，讨论高能朗道极点和低能红外行为（08–10）  
↓  
以 $\Lambda$ 改写无量纲耦合，证明更换参考标度所得的 $\Lambda$ 相同（11–13）  
↓  
转入旋量场，归纳标量、矢量、张量及一般多分量场的洛伦兹变换律（14–15）

# 核心公式清单

| 公式 | 含义 |
| --- | --- |
| $\mathcal L_{\rm int}=-g\phi^3/3!-\lambda\phi^4/4!$ | 图 01 用来辨认四点圈图的混合相互作用例子 |
| $\displaystyle\frac1{AB}=\int_0^1\frac{dx}{[A+(B-A)x]^2}$ | 合并泡图的两个传播子分母 |
| $\ell^\mu=q^\mu+(p_1+p_2)^\mu x,\quad (p_1+p_2)^2=-s$ | 配方后分母为 $[\ell^2+m^2-x(1-x)s-i\epsilon]^2$ |
| $\displaystyle f(s)=\sqrt{1-\frac{4m^2}{s}}\log\!\frac{\sqrt{1-4m^2/s}+1}{\sqrt{1-4m^2/s}-1}$ | 单道有限部分中的运动学函数，$f(4m^2)$ 和 $f(0)$ 的极限值分别为 $0$ 和 $2$ |
| $\displaystyle -\frac{\lambda}{32\pi^2}\left[\frac{2}{\varepsilon}+2\left(\log\frac{\tilde\mu}{m}+1\right)-f(s)\right]$ | 提出树级因子 $-i\lambda$ 后的 $s$ 道一圈贡献 |
| $\displaystyle\delta_\lambda^{(\overline{\rm MS})}=\frac{3\lambda}{16\pi^2}\left[\frac1\varepsilon+\log\!\left(\sqrt{4\pi}\,e^{-\gamma/2}\right)\right]+\mathcal O(\lambda^2)$ | 四点反项 |
| $\displaystyle i\mathcal M^{(\overline{\rm MS})}=-i\lambda\left\{1-\frac{\lambda}{32\pi^2}\left[6\left(\log\frac{\mu}{m}+1\right)-f(s)-f(t)-f(u)\right]\right\}+\mathcal O(\lambda^3)$ | 三个道求和并减除发散后的振幅 |
| $-i\lambda_{\rm ph}\equiv i\mathcal M(4m^2,0,0)$ | 在双粒子阈值定义物理耦合 |
| $\displaystyle\lambda_{\rm ph}=\lambda\left[1-\frac{\lambda}{16\pi^2}\left(3\log\frac{\mu}{m}+1\right)\right]+\mathcal O(\lambda^3)$ | 阈值处的物理耦合与跑动耦合的关系 |
| $\displaystyle\frac{d\lambda_{\rm ph}}{d\log\mu}=0,\quad\beta(\lambda)=\frac{d\lambda}{d\log\mu}=\frac{3\lambda^2}{16\pi^2}+\mathcal O(\lambda^3)$ | 从物理耦合的标度独立性确定一圈跑动 |
| $\displaystyle\frac1{\lambda(\mu_0)}-\frac1{\lambda(\mu)}=\frac{3}{16\pi^2}\log\frac{\mu}{\mu_0}$ | 一圈跑动方程的积分形式 |
| $\displaystyle\lambda(\mu)=\frac{\lambda(\mu_0)}{1-\frac{3}{16\pi^2}\lambda(\mu_0)\log(\mu/\mu_0)}$ | 给定一个参考点即可求其他标度的耦合 |
| $\displaystyle\Lambda=\mu_0\exp\!\frac{16\pi^2}{3\lambda(\mu_0)},\quad\lambda(\mu)=\frac{16\pi^2}{3\log(\Lambda/\mu)}$ | 量纲嬗变，一圈解在 $\mu=\Lambda$ 处分母为零 |
| $\displaystyle\mu_1\exp\!\frac{16\pi^2}{3\lambda(\mu_1)}=\mu_0\exp\!\frac{16\pi^2}{3\lambda(\mu_0)}$ | 更换参考点保持一圈能标 $\Lambda$ 不变 |
| $x'^\mu=\Lambda^\mu{}_\nu x^\nu,\quad \phi'(x)=\phi(\Lambda^{-1}\!\cdot x)$ | 坐标与标量场的洛伦兹变换 |
| $V'^\mu(x)=\Lambda^\mu{}_\nu V^\nu(\Lambda^{-1}\!\cdot x)$ | 矢量场的变换 |
| $T'^{\mu\nu}(x)=\Lambda^\mu{}_\rho\Lambda^\nu{}_\sigma T^{\rho\sigma}(\Lambda^{-1}\!\cdot x)$ | 二阶张量场的变换 |
| $\Phi'_A(x)=M_{AB}(\Lambda)\Phi_B(\Lambda^{-1}\!\cdot x)$ | 一般多分量场的变换 |

---
title: 量子场论导论 Lecture 16.2
date: 2026-12-25
tags:
  - 量子场论导论
  - lecture
  - Bhabha散射
  - 自旋求和
  - Dirac矩阵的迹
  - Ward恒等式
  - 光子偏振
  - 康普顿散射
source: 课堂板书
generate: GPT-6.3-Astra-High
---

# Lecture 16.2: Bhabha 散射的自旋求和、Ward 恒等式与康普顿散射

## 本节内容概览

本节从 Bhabha 散射的两幅树图出发，用费米子外线的排列解释 $s$ 道与 $t$ 道之间的相对负号。为计算非极化截面，板书对初态自旋取平均、对末态自旋求和，将 $s$ 道振幅模方化为两个 Dirac 迹，再用 $s,t,u$ 表示动量内积。接着从外线光子的源和规范不变性得到 Ward 恒等式，用它把两个横向偏振的求和写成协变形式。最后画出康普顿散射的两幅树图，写出 $s$ 道振幅及相应的迹表达式。

## 01. Bhabha 散射的两幅树图与相对负号

对应图片：01、02

### 板书整理

![[Picture/16.2/01.jpg]]

**课堂提醒**　考试（exam）、选做作业（optional HW）。

上次课讲了 QED 的费曼规则。板书在旁边画出一个顶点，两段带箭头的费米子线与一条光子波浪线相接。

**Bhabha 散射**

$$
e^-e^+\longrightarrow e^-e^+ .
$$

两幅图的外线标记相同。红色数字标记线端，黑色标注给出动量和自旋。

| 位置 | 红色编号 | 动量与自旋 | 动量方向 | 费米子箭头 |
| --- | --- | --- | --- | --- |
| 左上 | $1$ | $p_1,s_1$ | 入射 | 指向顶点 |
| 左下 | $1'$ | $p_2,s_2$ | 入射 | 离开顶点 |
| 右上 | $2$ | $p_1',s_1'$ | 出射 | 离开顶点 |
| 右下 | $2'$ | $p_2',s_2'$ | 出射 | 指向顶点 |

$$
i\mathcal M
=\underbrace{(\text{左、右顶点间交换光子})}_{\equiv\,i\mathcal M_s}
-\underbrace{(\text{上、下顶点间交换光子})}_{=\,i\mathcal M_t}
+(\text{loop corrections}).
$$

- **$s$ 道**　左、右顶点标为 $(\mu),(\nu)$，内光子动量 $p_1+p_2$ 向右。红色辅助线从左下向左上、从右上向右下，分别沿两条费米子线逆箭头行进。
- **$t$ 道**　上方连接 $1,2$，下方连接 $2',1'$，内光子动量 $p_1-p_1'$ 向下。
- **右侧旁图**　交叉连线图上画有蓝色叉号。下方两条从阴影圆团向右伸出的实线，线上的箭头均向右。动量 $p$ 向右时标为 $\bar u$，向左时标为 $\bar v$。

![[Picture/16.2/02.jpg]]

按费米子线写出两组排列，板书在第二行箭头上方标出 3 次置换（3 permutations）。

$$
\begin{aligned}
s\text{-channel}:&\quad [1\ \ 1',\quad 2'\ \ 2],\\
t\text{-channel}:&\quad [1\ \ 2,\quad 2'\ \ 1']
\xrightarrow{\text{3 permutations}}
[1\ \ 1',\quad 2'\ \ 2].
\end{aligned}
$$

$$
(-1)^3=-1\quad\longrightarrow\quad\text{sign rule}.
$$

符号规则的来源是费米子 Wick 收缩中的额外负号。板书用时间排序示意这一点。

$$
\langle 0|T\{\bar\psi\psi\}|0\rangle
\sim
\Theta(x^0-y^0)\bar\psi\psi
-\Theta(y^0-x^0)\psi\bar\psi .
$$

### 解释

从 $t$ 道排列出发，把末尾的 $1'$ 向左移两位，再交换最右两项，恰好需要三次相邻交换。每次交换费米子算符都带来一个负号，所以两图相减。时间排序式的 $\sim$ 只示意两种次序的相对符号，右边省写了真空矩阵元。

## 02. 从 $s$ 道振幅到非极化截面

对应图片：02、03

### 板书整理

图 02 下半部强调，写 $i\mathcal M_s$ 时，总从一条费米子线的**终点**开始。红色括线依次标出第一条费米子线、第二条费米子线和内部光子。

$$
\begin{aligned}
i\mathcal M_s
={}&\underbrace{\big[\bar v^{s_2}(p_2)(ie)\gamma^\mu u^{s_1}(p_1)\big]}_{\text{first fermion line}}\\
&\times\underbrace{\big[\bar u^{s_1'}(p_1')(ie)\gamma^\nu v^{s_2'}(p_2')\big]}_{\text{second fermion line}}
\underbrace{\frac{-ig_{\mu\nu}}{(p_1+p_2)^2-i\epsilon}}_{\text{internal photon}} .
\end{aligned}
$$

右侧蓝字定义 $s\equiv-(p_1+p_2)^2$。分母的 $\epsilon$ 处有红色斜线与趋于零的箭头。

![[Picture/16.2/03.jpg]]

$$
\Rightarrow\quad
i\mathcal M_s
=\frac{-ie^2}{s}
\big[\bar v^{s_2}(p_2)\gamma^\mu u^{s_1}(p_1)\big]
\big[\bar u^{s_1'}(p_1')\gamma_\mu v^{s_2'}(p_2')\big].
$$

计算截面需要

$$
\begin{aligned}
|\mathcal M|^2
&=|\mathcal M_s-\mathcal M_t|^2\\
&=|\mathcal M_s|^2+|\mathcal M_t|^2
-2\operatorname{Re}(\mathcal M_s^*\mathcal M_t).
\end{aligned}
$$

实验上通常关心**非极化截面**（unpolarized cross section）。

01. 对初态自旋态取平均。
02. 对末态自旋态求和。

本例的初态为 $e^-,e^+$，共有 $4$ 种自旋组合。板书框出

$$
\boxed{
\overline{|\mathcal M|^2}
\equiv\frac14\sum_{s_1,s_2,s_1',s_2'}|\mathcal M|^2
}.
$$

### 解释

光子传播子的 $g_{\mu\nu}$ 把两个顶点的指标缩并起来。两幅树图的振幅先相减，再取模方，因此干涉项带负号。初态的两个粒子各有两种自旋选择，平均因子是 $1/(2\times 2)$。末态的各种自旋组合都计入结果。

## 03. 将自旋求和写成两个 Dirac 迹

对应图片：04

### 板书整理

![[Picture/16.2/04.jpg]]

继续计算 $\mathcal M_s$。板书省略旋量的动量自变量，共轭振幅用另一组指标 $\nu$。

$$
\begin{aligned}
\overline{|\mathcal M_s|^2}
={}&\frac{e^4}{4s^2}\sum_{s_1,s_2,s_1',s_2'}
[\bar v^{s_2}\gamma^\mu u^{s_1}]
[\bar v^{s_2}\gamma^\nu u^{s_1}]^\dagger\\
&\qquad\times
[\bar u^{s_1'}\gamma_\mu v^{s_2'}]
[\bar u^{s_1'}\gamma_\nu v^{s_2'}]^\dagger\\
={}&\frac{e^4}{4s^2}
\operatorname{tr}\!\left[(-\not p_2-m)\gamma^\mu(-\not p_1+m)\gamma^\nu\right]\\
&\qquad\times
\operatorname{tr}\!\left[(-\not p_1'+m)\gamma_\mu(-\not p_2'-m)\gamma_\nu\right].
\end{aligned}
$$

**核验第一条迹**（蓝线所标部分）。展开旋量指标，按自旋标号分别求和。

$$
\begin{aligned}
&\sum_{s_1,s_2}
[\bar v^{s_2}\gamma^\mu u^{s_1}]
[\bar v^{s_2}\gamma^\nu u^{s_1}]^\dagger\\
&=\sum_{s_1,s_2}
\bar v_\alpha^{s_2}(\gamma^\mu)_{\alpha\beta}u_\beta^{s_1}
\cdot\bar u_\gamma^{s_1}(\gamma^\nu)_{\gamma\delta}v_\delta^{s_2}\\
&=(\gamma^\mu)_{\alpha\beta}(\gamma^\nu)_{\gamma\delta}
\underbrace{\sum_{s_1}u_\beta^{s_1}\bar u_\gamma^{s_1}}_{=(-\not p_1+m)_{\beta\gamma}}
\underbrace{\sum_{s_2}v_\delta^{s_2}\bar v_\alpha^{s_2}}_{(-\not p_2-m)_{\delta\alpha}}\\
&=\operatorname{tr}[\cdots]\quad\checkmark .
\end{aligned}
$$

末行方括号内是同上记号，指向蓝线标出的第一条迹。

### 解释

取共轭后，第二个双线性因子中的旋量次序反转。于是 $u\bar u$ 和 $v\bar v$ 可以各自使用完备性关系。沿 $\alpha\to\beta\to\gamma\to\delta\to\alpha$ 读出矩阵乘积，首尾指标相同并求和，正好得到迹。

## 04. 展开第一条迹并缩并两个迹

对应图片：05、06

### 板书整理

![[Picture/16.2/05.jpg]]

板书选取第一条迹，右上角注明 $\not p\equiv\gamma^\rho p_\rho$。先按质量的幂次展开，再写出动量分量。

$$
\begin{aligned}
&\operatorname{tr}\!\left[(-\not p_2-m)\gamma^\mu(-\not p_1+m)\gamma^\nu\right]\\
&=\operatorname{tr}[\not p_2\gamma^\mu\not p_1\gamma^\nu]
-m^2\operatorname{tr}[\gamma^\mu\gamma^\nu]\\
&\quad-m\operatorname{tr}[\not p_2\gamma^\mu\gamma^\nu]
+m\operatorname{tr}[\gamma^\mu\not p_1\gamma^\nu]\\
&=p_{2\rho}p_{1\sigma}\operatorname{tr}[\gamma^\rho\gamma^\mu\gamma^\sigma\gamma^\nu]
-m^2\operatorname{tr}[\gamma^\mu\gamma^\nu]\\
&\quad-mp_{2\rho}\operatorname{tr}[\gamma^\rho\gamma^\mu\gamma^\nu]
+mp_{1\sigma}\operatorname{tr}[\gamma^\mu\gamma^\sigma\gamma^\nu]\\
&=4\left[p_{1\mu}p_{2\nu}+p_{1\nu}p_{2\mu}
-g_{\mu\nu}\,p_1\cdot p_2+m^2g_{\mu\nu}\right].
\end{aligned}
$$

> [!warning]
> **板书检查提醒**
>
> **位置**　图 05，第一条迹的末行。
>
> **板书内容**　左端有 $\gamma^\mu,\gamma^\nu$，右端写作 $4[p_{1\mu}p_{2\nu}+p_{1\nu}p_{2\mu}-g_{\mu\nu}\,p_1\cdot p_2+m^2g_{\mu\nu}]$。
>
> **检查结果**　自由指标的位置发生了变化。
>
> **说明**　若此处没有另作降指标操作，按左端推测，右端可能应为 $4[p_1^\mu p_2^\nu+p_1^\nu p_2^\mu-g^{\mu\nu}\,p_1\cdot p_2+m^2g^{\mu\nu}]$，以便和图 04 第二条迹的下指标缩并。
>
> 注意：以上为检查提示，未修改原板书内容。

![[Picture/16.2/06.jpg]]

**命题**（Proposition）

$$
\operatorname{tr}[\gamma^{\mu_1}\cdots\gamma^{\mu_n}]=0
\qquad(n\text{ 为奇数}),
$$

$$
\operatorname{tr}[\gamma^\mu\gamma^\nu]=-4g^{\mu\nu},
$$

$$
\operatorname{tr}[\gamma^\mu\gamma^\nu\gamma^\rho\gamma^\sigma]
=4\left(g^{\mu\nu}g^{\rho\sigma}
-g^{\mu\rho}g^{\nu\sigma}
+g^{\mu\sigma}g^{\nu\rho}\right).
$$

板书直接给出两个迹缩并后的结果（Eventually）。分子系数处有擦改，现写为 $8$。

$$
\begin{aligned}
\overline{|\mathcal M_s|^2}
=\frac{8e^4}{s^2}\Big[&
(p_1\cdot p_1')(p_2\cdot p_2')
+(p_1\cdot p_2')(p_1'\cdot p_2)\\
&+4m^2\big((p_1\cdot p_2)+(p_1'\cdot p_2')\big)+4m^4\Big].
\end{aligned}
$$

> [!warning]
> **板书检查提醒**
>
> **位置**　图 06，两个迹缩并后的质量项，延续至图 07。
>
> **板书内容**　提取 $8e^4/s^2$ 后，方括号末两项是 $+4m^2((p_1\cdot p_2)+(p_1'\cdot p_2'))+4m^4$。
>
> **检查结果**　质量项的符号和系数与图 04–05 的迹不一致。
>
> **说明**　记 $a=p_1\cdot p_2$、$b=p_1'\cdot p_2'$。去掉每条迹的公因子 $4$ 后，第一条迹中不显含 $m$ 的部分与度规缩并给出 $2a-4a=-2a$，第二条同理给出 $-2b$。两个 $m^2g$ 项相乘给出 $4m^4$。再计入图 04 的 $1/4$ 并提出图 06 的公因子，推测括号内相应两项应为 $-m^2(a+b)+2m^4$。
>
> 注意：以上为检查提示，未修改原板书内容。

### 解释

展开式中两个正比于 $m$ 的项都含三个 $\gamma$ 矩阵，取迹后消失。二矩阵迹本身带负号，乘上 $-m^2$ 就得到正的度规项。四矩阵迹给出另外三个动量结构。

## 05. 用 $s,t,u$ 表示外线动量的内积

对应图片：06、07

### 板书整理

图 06 下方标注 **Note**，对在壳（on-shell）的 $e^-,e^+$ 有 $p^2=-m^2$。

$$
\begin{aligned}
s&=-(p_1+p_2)^2\\
&=-p_1^2-p_2^2-2(p_1\cdot p_2)\\
&=2m^2-2(p_1\cdot p_2).
\end{aligned}
$$

![[Picture/16.2/07.jpg]]

$$
\Rightarrow\qquad p_1\cdot p_2=\frac{2m^2-s}{2}.
$$

**练习**（Exercise）

$$
\begin{aligned}
p_1'\cdot p_2'&=\frac{2m^2-s}{2},\\
p_1\cdot p_1'&=\frac{t-2m^2}{2}=p_2\cdot p_2',\\
p_1\cdot p_2'&=\frac{u-2m^2}{2}=p_2\cdot p_1'.
\end{aligned}
$$

代入图 06 的板书原式得到

$$
\begin{aligned}
\Rightarrow\quad
\overline{|\mathcal M_s|^2}
=\frac{8e^4}{s^2}\Bigg[&
\left(\frac{t-2m^2}{2}\right)^2
+\left(\frac{u-2m^2}{2}\right)^2\\
&+4m^2(2m^2-s)+4m^4\Bigg].
\end{aligned}
$$

### 解释

入射与出射的总动量相等，所以 $p_1\cdot p_2$ 与 $p_1'\cdot p_2'$ 相等。另两组内积分别成对出现，代入后给出两个平方项。图 07 的代入与图 06 原式一致，质量项的疑点见第 04 节。这里算到 $s$ 道模方，图 03 中的 $t$ 道模方和干涉项未在本组板书中展开。

## 06. 从光子源的守恒到 Ward 恒等式

对应图片：08、09、10

### 板书整理

![[Picture/16.2/08.jpg]]

**Ward identity**　考虑一幅带有外线光子的图。$i\mathcal M$ 右边画出一个阴影圆团，接一条向右出射的光子波浪线，箭头上标 $p,\lambda$，线端写 $\varepsilon_\mu^\lambda(\vec p)$。

黄笔在阴影圆团下加括线，把这部分记作 $\widetilde J^\mu(p)$。箭头指向上标 $\mu$，注明要使结果成为一个标量（in order to produce a scalar）。可以把 $\widetilde J^\mu$ 看作光子的“源”（source）。

![[Picture/16.2/09.jpg]]

这里的 Fourier 变换为

$$
\widetilde J^\mu(p)=\int d^4x\,J^\mu(x)e^{-ip\cdot x}.
$$

相互作用项 $\mathcal L_{\mathrm{int}}$ 必须与规范不变性相容。板书把分部积分标为 IBP。

$$
\begin{aligned}
\mathcal L_{\mathrm{int}}
\longmapsto\quad\mathcal L_{\mathrm{int}}'
&=J^\mu(A_\mu+\partial_\mu\alpha)\\
&\underset{\mathrm{(IBP)}}{=}
\mathcal L_{\mathrm{int}}
\underbrace{-\left(\partial_\mu J^\mu\right)\cdot\alpha}_{\overset{!}{=}0}.
\end{aligned}
$$

由于 $\alpha$ 任意，得到电荷守恒（Conservation of charge）。

$$
\Longrightarrow\qquad\boxed{\partial_\mu J^\mu=0}.
$$

> [!warning]
> **板书检查提醒**
>
> **位置**　图 09，规范变换后的分部积分。
>
> **板书内容**　$J^\mu(A_\mu+\partial_\mu\alpha)\underset{\mathrm{(IBP)}}{=}\mathcal L_{\mathrm{int}}-(\partial_\mu J^\mu)\alpha$。
>
> **检查结果**　等号需要在作用量积分下理解。
>
> **说明**　逐点展开 $J^\mu\partial_\mu\alpha$ 还会出现全导数 $\partial_\mu(J^\mu\alpha)$。当边界项消失时，在积分中可以略去它。
>
> 注意：以上为检查提示，未修改原板书内容。

![[Picture/16.2/10.jpg]]

在 Fourier 空间中，板书框出 **Ward 恒等式**

$$
\boxed{p_\mu\widetilde J^\mu=0}.
$$

### 解释

外线光子提供一个带下指标的偏振矢量，其余部分留下一个上指标与之缩并。把流守恒式作 Fourier 变换，导数带来与 $p_\mu$ 成正比的因子，因此源与光子四动量的缩并为零。

## 07. 两个横向偏振的求和与度规替换

对应图片：10、11、12

### 板书整理

图 10 继续写出给定偏振 $\lambda$ 时的振幅

$$
i\mathcal M^{(\lambda)}
=\widetilde J^\mu\varepsilon_\mu^\lambda(\vec p).
$$

于是

$$
\begin{aligned}
\overline{|\mathcal M|^2}
&\propto\sum_\lambda|\mathcal M^{(\lambda)}|^2\\
&=\sum_\lambda
\widetilde J^\mu\widetilde J^{*\nu}
\varepsilon_\mu^\lambda\varepsilon_\nu^{*\lambda}.
\end{aligned}
$$

选择坐标轴使得

$$
p^\mu=(|\vec p|,0,0,|\vec p|).
$$

考虑线偏振

$$
\begin{aligned}
\varepsilon_\mu^1&=(0,1,0,0),\\
\varepsilon_\mu^2&=(0,0,1,0).
\end{aligned}
$$

右侧示意图中，$\vec p$ 向右，$\vec\varepsilon^{\,1}$ 向上，$\vec\varepsilon^{\,2}$ 斜向左下。

![[Picture/16.2/11.jpg]]

代入两种线偏振，得到板书式 (1)。

$$
\Rightarrow\quad
\sum_{\lambda=1,2}|\mathcal M^{(\lambda)}|^2
=|\widetilde J^1|^2+|\widetilde J^2|^2 .
\tag{1}
$$

在上述坐标系中，Ward 恒等式给出

$$
\begin{aligned}
0&=-|\vec p|\,\widetilde J^0+|\vec p|\,\widetilde J^3\\
&\Rightarrow\quad \widetilde J^0=\widetilde J^3\\
&\Rightarrow\quad -|\widetilde J^0|^2+|\widetilde J^3|^2=0 .
\end{aligned}
\tag{2}
$$

板书将 $(1)+(2)$，得到

$$
\begin{aligned}
\sum_\lambda|\mathcal M^{(\lambda)}|^2
&=-|\widetilde J^0|^2+|\widetilde J^1|^2
+|\widetilde J^2|^2+|\widetilde J^3|^2\\
&=g_{\mu\nu}\widetilde J^\mu\widetilde J^{*\nu}.
\end{aligned}
$$

![[Picture/16.2/12.jpg]]

因此，计算带有外线光子的图的非极化概率时，板书给出替换

$$
\boxed{
\sum_\lambda\varepsilon_\mu^\lambda\varepsilon_\nu^{\lambda *}
\longrightarrow g_{\mu\nu}
}.
$$

箭头旁注，此替换比一般的完备性关系更简单（simpler than the general completeness relation）。

### 解释

式 (1) 只含两个横向分量。对非零光子动量，Ward 恒等式使时间分量与纵向分量相等，它们在式 (2) 中以相反符号出现。把这一对相消的项加回去，便得到度规缩并。图 08、10 沿用板书的 $\varepsilon_\mu^\lambda$ 写法，所选线偏振矢量为实数，复共轭不改变其分量。

> [!warning]
> **板书检查提醒**
>
> **位置**　图 12，框内的偏振求和替换。
>
> **板书内容**　$\sum_\lambda\varepsilon_\mu^\lambda\varepsilon_\nu^{\lambda *}\longrightarrow g_{\mu\nu}$。
>
> **检查结果**　箭头表示在满足 Ward 恒等式的振幅及其共轭之间作替换。
>
> **说明**　图 10 的两个偏振矢量直接求和给出 $\operatorname{diag}(0,1,1,0)$。只有在与守恒源缩并后，图 11 的式 (2) 才保证用 $g_{\mu\nu}$ 得到相同结果。单幅图是否满足该条件需要另行检查。
>
> 注意：以上为检查提示，未修改原板书内容。

## 08. 康普顿散射的两幅图与 $s$ 道振幅

对应图片：13、14

### 板书整理

![[Picture/16.2/13.jpg]]

**Compton scattering**

$$
e^-\gamma\longrightarrow e^-\gamma .
$$

板书用箭头指出末态的 $\gamma$ 是光子。两幅图使用同一套外线标记。

| 位置 | 外线 | 标记 |
| --- | --- | --- |
| 左上 | 入射电子 | $p_1,s$ |
| 左下 | 入射光子 | $p_2,\lambda$ |
| 右上 | 出射光子 | $p_1',\lambda'$ |
| 右下 | 出射电子 | $p_2',s'$ |

$$
i\mathcal M
=\underbrace{(\text{左图})}_{s\text{-channel}\,\equiv\,i\mathcal M_s}
+(\text{右图}).
$$

- **左图**　电子与光子在左顶点入射，右顶点接两条出射线。电子内线向右，红字标出 $p_1+p_2$。蓝色箭头从出射电子端沿费米子线回到入射电子端。
- **右图**　上顶点连接入射电子与出射光子，下顶点连接入射光子与出射电子。电子内线向下，红字标出 $p_1-p_1'$。

![[Picture/16.2/14.jpg]]

按左图蓝色箭头的顺序写出 $s$ 道振幅。

$$
\begin{aligned}
i\mathcal M_s
={}&\left[
\bar u^{s'}(p_2')(ie)\gamma^\mu
\frac{i(\not p_1+\not p_2-m)}
{(p_1+p_2)^2+m^2-i\epsilon}
(ie)\gamma^\nu u^s(p_1)
\right]\\
&\qquad\times\varepsilon_\mu^{\lambda' *}(p_1')\,
\varepsilon_\nu^\lambda(p_2)\\
={}&\frac{-ie^2}{m^2-s}\,
\varepsilon_\mu^{\lambda' *}\varepsilon_\nu^\lambda
\left[\bar u^{s'}\gamma^\mu
(\not p_1+\not p_2-m)\gamma^\nu u^s\right].
\end{aligned}
$$

板书在模方中单列两个光子的偏振因子，箭头下方标注 Ward。

$$
\overline{|\mathcal M_s|^2}
\propto
\sum_{\lambda,\lambda'}
\varepsilon_\mu^{\lambda' *}\varepsilon_\rho^{\lambda'}
\cdot\varepsilon_\nu^\lambda\varepsilon_\sigma^{*\lambda}
\xrightarrow[\mathrm{Ward}]{}g_{\mu\rho}\,g_{\nu\sigma}.
$$

左侧括线从 $\overline{|\mathcal M_s|^2}$ 引向下式，板书在此直接写出迹。

$$
\begin{aligned}
\overline{|\mathcal M_s|^2}
=\frac{e^4}{4(s-m^2)^2}\operatorname{tr}\Big[&
(2\not p_2'+4m)(\not p_1+\not p_2-m)\\
&\times(2\not p_1+4m)(\not p_1+\not p_2-m)\Big].
\end{aligned}
$$

### 解释

此例中出射电子的动量是 $p_2'$，出射光子的动量是 $p_1'$。从出射电子端读图，先遇到带 $\mu$ 的顶点，再经过电子传播子到达带 $\nu$ 的顶点。旋量上标中的 $s$ 表示自旋，分母中的 $s$ 表示 $-(p_1+p_2)^2$。模方前的 $1/4$ 对应入射电子的两种自旋和入射光子的两种偏振。

> [!warning]
> **板书检查提醒**
>
> **位置**　图 14，单独对康普顿散射 $s$ 道作两次偏振替换。
>
> **板书内容**　$\overline{|\mathcal M_s|^2}\propto\sum_{\lambda,\lambda'}\varepsilon_\mu^{\lambda' *}\varepsilon_\rho^{\lambda'}\varepsilon_\nu^\lambda\varepsilon_\sigma^{*\lambda}\xrightarrow[\mathrm{Ward}]{}g_{\mu\rho}g_{\nu\sigma}$。
>
> **检查结果**　单独的 $s$ 道一般不满足第 07 节所需的 Ward 恒等式。
>
> **说明**　把入射光子的偏振换成其动量时，单幅图一般会留下非零项。图 13 两幅图相加后，这些项才相消。若先对总振幅使用度规替换，再展开模方，末行的迹可以理解为其中来自 $s$ 道自乘的一项。单独取这一项时，不能据此认定它等于只对物理横向偏振求和的 $s$ 道模方。
>
> 注意：以上为检查提示，未修改原板书内容。

# 本节知识结构

Bhabha 散射的两幅树图与费米子交换的相对负号  
↓  
按费米子线终点写 $i\mathcal M_s$，展开树级振幅模方与干涉项  
↓  
初态自旋平均、末态自旋求和，利用旋量完备性得到两个迹  
↓  
展开 $\gamma$ 矩阵的迹，用在壳条件把动量内积换成 $s,t,u$  
↓  
外线光子的源 $\widetilde J^\mu$、规范不变性与电荷守恒  
↓  
Ward 恒等式使时间分量和纵向分量的贡献相消  
↓  
在守恒源之间用 $g_{\mu\nu}$ 计算偏振和  
↓  
康普顿散射的两幅树图、$s$ 道振幅与迹表达式

# 核心公式清单

| 公式 | 含义 |
| --- | --- |
| $(-1)^3=-1$，$\mathcal M=\mathcal M_s-\mathcal M_t$ | Bhabha 散射两幅树图的相对符号 |
| $i\mathcal M_s=-\frac{ie^2}{s}[\bar v^{s_2}(p_2)\gamma^\mu u^{s_1}(p_1)][\bar u^{s_1'}(p_1')\gamma_\mu v^{s_2'}(p_2')]$ | Bhabha 散射的 $s$ 道振幅 |
| $\lvert\mathcal M\rvert^2=\lvert\mathcal M_s\rvert^2+\lvert\mathcal M_t\rvert^2-2\operatorname{Re}(\mathcal M_s^*\mathcal M_t)$ | 树级平方项与干涉项 |
| $\overline{\lvert\mathcal M\rvert^2}=\frac14\sum_{s_1,s_2,s_1',s_2'}\lvert\mathcal M\rvert^2$ | 非极化自旋平均与求和 |
| $\sum_{s_1}u_\beta^{s_1}\bar u_\gamma^{s_1}=(-\not p_1+m)_{\beta\gamma}$，$\sum_{s_2}v_\delta^{s_2}\bar v_\alpha^{s_2}=(-\not p_2-m)_{\delta\alpha}$ | 图 04 的旋量完备性关系 |
| $\not p=\gamma^\rho p_\rho$，$\operatorname{tr}[\gamma^{\mu_1}\cdots\gamma^{\mu_n}]=0$（$n$ 为奇数） | 斜杠记号与奇数个矩阵的迹 |
| $\operatorname{tr}[\gamma^\mu\gamma^\nu]=-4g^{\mu\nu}$ | 两个矩阵的迹 |
| $\operatorname{tr}[\gamma^\mu\gamma^\nu\gamma^\rho\gamma^\sigma]=4(g^{\mu\nu}g^{\rho\sigma}-g^{\mu\rho}g^{\nu\sigma}+g^{\mu\sigma}g^{\nu\rho})$ | 四个矩阵的迹 |
| $p^2=-m^2$，$s=-(p_1+p_2)^2$，$p_1\cdot p_2=p_1'\cdot p_2'=(2m^2-s)/2$ | 在壳条件与同侧外线的内积 |
| $p_1\cdot p_1'=p_2\cdot p_2'=(t-2m^2)/2$，$p_1\cdot p_2'=p_2\cdot p_1'=(u-2m^2)/2$ | 练习中的两组内积 |
| $\overline{\lvert\mathcal M_s\rvert^2}=\frac{8e^4}{s^2}[(\frac{t-2m^2}{2})^2+(\frac{u-2m^2}{2})^2+4m^2(2m^2-s)+4m^4]$ | Bhabha 散射图 07 原式，质量项见第 04 节提醒 |
| $\widetilde J^\mu(p)=\int d^4x\,J^\mu(x)e^{-ip\cdot x}$，$\partial_\mu J^\mu=0$ | 源的 Fourier 变换与电荷守恒 |
| $p_\mu\widetilde J^\mu=0$，$i\mathcal M^{(\lambda)}=\widetilde J^\mu\varepsilon_\mu^\lambda(\vec p)$ | Ward 恒等式与给定偏振的振幅 |
| $\sum_\lambda\lvert\mathcal M^{(\lambda)}\rvert^2=g_{\mu\nu}\widetilde J^\mu\widetilde J^{*\nu}$，$\sum_\lambda\varepsilon_\mu^\lambda\varepsilon_\nu^{\lambda *}\to g_{\mu\nu}$ | 与守恒源缩并时的偏振求和 |
| $i\mathcal M_s=\frac{-ie^2}{m^2-s}\varepsilon_\mu^{\lambda' *}\varepsilon_\nu^\lambda[\bar u^{s'}\gamma^\mu(\not p_1+\not p_2-m)\gamma^\nu u^s]$ | 康普顿散射的 $s$ 道振幅 |
| $\overline{\lvert\mathcal M_s\rvert^2}=\frac{e^4}{4(s-m^2)^2}\operatorname{tr}[(2\not p_2'+4m)(\not p_1+\not p_2-m)(2\not p_1+4m)(\not p_1+\not p_2-m)]$ | 图 14 末行原式，适用范围见第 08 节提醒 |

# 板书完整性与数学检查

- **覆盖情况**　图 01–14 共 14 张，编号连续，无重号、缺号或未编号图片。原图按顺序各嵌入一次，图 02、06、10 分别跨相邻两节。
- **日期依据**　图 02–14 的原始拍摄日期均为 2026-12-25。图 01 未读到原始拍摄时间。
- **可读性**　无整张无法辨认的图片。图 01 局部反光，图 06 分子有擦改痕迹，现有系数 $8$ 在图 07 再次出现。
- **推导范围**　图 04 展示第一条迹的分量核验。图 06 直接给出缩并结果，图 07 将另三组内积列为练习。图 13 两图相加，图 14 只展开左图，止于迹表达式。
- **代数核对**　图 02 的排列奇偶性与图 01 的负号相符。图 05 末行自由指标的位置、图 06–07 的质量项见第 04 节提醒。
- **适用条件**　图 09 的分部积分要求边界项消失。图 12 的度规替换以 Ward 恒等式为前提，图 14 单图的处理见第 08 节提醒。

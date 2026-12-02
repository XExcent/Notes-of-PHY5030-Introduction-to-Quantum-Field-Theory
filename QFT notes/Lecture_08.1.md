---
title: 量子场论导论 Lecture 08.1
date: 2026-10-27
tags:
  - 量子场论导论
  - lecture
  - LSZ约化公式
  - 渐近态
  - 接触项
  - 时间排序
source: 课堂板书
generate: GPT-6-Astra-High
---

# Lecture 08.1: LSZ 约化公式、接触项与渐近算符关系的证明

## 本节内容概览

本节从上次课的散射、粒子衰变及 LSZ 约化公式回顾出发，说明场的物理质量、真空期望值和单粒子矩阵元的归一化条件。随后用渐近产生与湮灭算符表示入射态、出射态和散射矩阵元，给出 LSZ 公式。接着通过二点函数的时间排序与等时对易关系，逐步说明接触项的来源，并联系自由场的费曼传播子。最后利用分部积分和渐近自由条件，证明渐近算符之差与场的四维积分之间的关系，并讨论这一推导对具体相互作用形式的独立性。

<!-- 授课日期取自图 01、02、04 至 13 一致的原始拍摄日期。 -->

---

# 01. 上节回顾与量子场的定义

对应图片：

- 01

## 板书整理

![[Picture/08.1/01.jpg]]

课堂提醒：作业、考试（HW, exam）。

上节内容：

- $2\to2$ 散射。
- 粒子衰变。
- LSZ 约化公式。

引入含时算符 $\widetilde a_{\vec p}(t)$、$\widetilde a^{+}_{\vec p}(t)$，板书列出

$$
\widetilde a_{\vec p}(t)|\Omega\rangle=0,
\qquad \forall t,
$$

并说明：对易关系在任意时刻成立（Commutation relations, $\forall t$）。本图没有展开对易关系的具体形式。

定义量子场：

$$
\phi(x)=\int\frac{d^3p}{(2\pi)^3\sqrt{2\omega_p}}
\left[
\widetilde a_{\vec p}(t)e^{ip\cdot x}
+\widetilde a^{+}_{\vec p}(t)e^{-ip\cdot x}
\right].
$$

约定

$$
p\cdot x\equiv-\omega_p t+\vec p\cdot\vec x,
\qquad
\omega_p\equiv\sqrt{\vec p^{\,2}+m^2}.
$$

## 解释

$|\Omega\rangle$ 表示相互作用理论的真空。这里把显式平面波因子与算符本身的时间依赖分开；不能因为展开式外形类似自由场，就直接把有限时刻的 $\widetilde a_{\vec p}(t)$ 当成时间不变的自由场算符。后续所有相位符号均沿用本图的 $p\cdot x$ 约定。

---

# 02. 物理质量与场的归一化条件

对应图片：

- 02

## 板书整理

![[Picture/08.1/02.jpg]]

按定义，$m$ 是与场 $\phi$ 对应的粒子的**物理质量**（physical mass）。

一般而言，这个 $m$ 不同于拉格朗日量中 $\phi^2$ 项所含的质量参数。板书写为

$$
\mathcal L=\cdots-\frac{m'^2}{2}\phi^2+\cdots,
$$

并指出在相互作用理论中

$$
m'\ne m.
$$

板书提出两个条件（Proposition）：

$$
\boxed{\langle\Omega|\phi(x)|\Omega\rangle=0}
\qquad\text{“tadpole cancellation”},
$$

即蝌蚪项消除条件；以及

$$
\boxed{\langle\vec p;t|\phi(x)|\Omega\rangle=e^{-ip\cdot x}}
\qquad\text{“wave-function normalization”},
$$

即波函数归一化条件。

## 解释

本图区分了粒子的物理质量 $m$ 与拉格朗日量参数 $m'$。两个矩阵元条件分别固定场的真空期望值和场与所定义单粒子态之间的归一化；这里按板书保留态标记中的时间 $t$。

---

# 03. 拉格朗日量系数与时间排序

对应图片：

- 03

## 板书整理

![[Picture/08.1/03.jpg]]

通常，上述两个条件会使拉格朗日量的系数偏离自由理论的数值。实际上，还会有更多条件，包括电子电荷等其他可观测量所对应的条件。

板书写出

$$
\mathcal L
=-\frac12 Z(\partial\phi)^2
-\frac{m'^2}{2}\phi^2
+Y\phi
+(\text{interactions}).
$$

在自由理论中，

$$
Y=0,\qquad Z=1,\qquad m'=m.
$$

右侧红字补充时间排序的例子：当 $t_2>t_1$ 时，

$$
T\{O(t_1)O(t_2)\}=O(t_2)O(t_1).
$$

## 解释

$Y$、$Z$ 和 $m'$ 分别出现在场的一次项、动能项和质量项中。时间排序 $T$ 将时间较晚的算符放到左边；本节讨论的是标量玻色场，板书此处没有涉及费米算符交换的符号。

---

# 04. 渐近态与散射矩阵元

对应图片：

- 04

## 板书整理

![[Picture/08.1/04.jpg]]

本节只考虑与 $\phi$ 对应的**一种粒子类型**（Only one particle type $\sim\phi$）。

入射渐近态：

$$
|i;-\infty\rangle
=\sqrt{2\omega_1}\sqrt{2\omega_2}\cdots
\widetilde a^{+}_{\vec p_1}(-\infty)
\widetilde a^{+}_{\vec p_2}(-\infty)\cdots
|\Omega\rangle.
$$

出射渐近态的左矢：

$$
\langle f;+\infty|
=\sqrt{2\omega'_1}\sqrt{2\omega'_2}\cdots
\langle\Omega|
\widetilde a_{\vec p'_1}(+\infty)
\widetilde a_{\vec p'_2}(+\infty)\cdots.
$$

散射矩阵元的定义及板书展开为

$$
\begin{aligned}
\langle f|\hat S|i\rangle
&\equiv\langle f;+\infty|i;-\infty\rangle\\
&=\sqrt{2\omega_1\cdots2\omega'_1\cdots}\,
\langle\Omega|
\widetilde a_{\vec p'_1}(+\infty)\cdots
\widetilde a_{\vec p_1}(-\infty)\cdots
|\Omega\rangle.
\end{aligned}
$$

板书标注：上述算符乘积已经按时间排序（already time-ordered）。因此继续写成

$$
\langle f|\hat S|i\rangle
=\sqrt{2\omega_1\cdots2\omega'_1\cdots}\,
\langle\Omega|T\{
\widetilde a_{\vec p'_1}(+\infty)\cdots
\widetilde a_{\vec p_1}(-\infty)\cdots
\}|\Omega\rangle.
$$

> [!warning]
> **板书检查提醒**
>
> 位置：图片 04 下半部的两行散射矩阵元。
>
> 板书内容：入射因子写为 $\widetilde a_{\vec p_1}(-\infty)$，未写产生算符的上标。
>
> 检查结果：疑似漏写 $+$。
>
> 说明：由本图上方的入射态定义，这两行的入射因子应对应 $\widetilde a^{+}_{\vec p_1}(-\infty)$。若按原式直接用湮灭算符作用于真空，矩阵元会消失。下一张板书在对应位置写出了产生算符。
>
> 注意：以上为检查提示，未修改原板书内容。

右侧回顾单粒子态定义：

$$
|\vec p;t\rangle\equiv
\sqrt{2\omega_p}\,\widetilde a^{+}_{\vec p}(t)|\Omega\rangle.
$$

记号：$\{\vec p_1,\vec p_2,\ldots\}$ 是初态粒子的动量；$\{\vec p'_1,\vec p'_2,\ldots\}$ 是末态粒子的动量。能量满足

$$
\omega_p\equiv\sqrt{\vec p^{\,2}+m^2},
\qquad
\omega'_p\equiv\sqrt{\vec p'^{\,2}+m^2}.
$$

## 解释

初态在 $t\to-\infty$ 定义，末态在 $t\to+\infty$ 定义；它们的内积给出散射矩阵元。每个 $\sqrt{2\omega}$ 来自板书采用的单粒子态归一化。由于出射算符的时间晚于入射算符，原有的左右次序已经符合时间排序。

---

# 05. 渐近算符之差与待证命题

对应图片：

- 05

## 板书整理

![[Picture/08.1/05.jpg]]

承接上一图，板书将矩阵元改写为

$$
\begin{aligned}
\langle f|\hat S|i\rangle
={}&\sqrt{2\omega_1\cdots2\omega'_1\cdots}\,
\langle\Omega|T\Big\{
\left[
\widetilde a_{\vec p'_1}(+\infty)
-\widetilde a_{\vec p'_1}(-\infty)
\right]\cdots\\
&\hspace{2em}\times
\left[
\widetilde a^{+}_{\vec p_1}(-\infty)
-\widetilde a^{+}_{\vec p_1}(+\infty)
\right]\cdots
\Big\}|\Omega\rangle.
\end{aligned}
$$

板书用箭头解释加入的两项：

- $\widetilde a_{\vec p'_1}(-\infty)$ 移向右边，并湮灭 $|\Omega\rangle$。
- $\widetilde a^{+}_{\vec p_1}(+\infty)$ 移向左边，并湮灭 $\langle\Omega|$。

> [!warning]
> **板书检查提醒**
>
> 位置：图片 05 顶部，把算符乘积直接换成渐近算符差的乘积。
>
> 板书内容：移向真空后，所添加的项被视为零。
>
> 检查结果：此步省略了移动算符时可能出现的对易子项，需说明所讨论的散射部分或动量条件。
>
> 说明：把入射湮灭算符移过入射产生算符时，一般会产生正比于 $(2\pi)^3\delta^{(3)}(\vec p'_j-\vec p_k)$ 的项，对应粒子不发生散射而直接通过的贡献。若排除了这些动量重合项，或已单独处理相应的非散射贡献，板书的简写才可直接使用；不能仅凭“湮灭真空”便忽略它们。
>
> 注意：以上为检查提示，未修改原板书内容。

随后提出命题（Proposition）：

$$
\boxed{
\sqrt{2\omega_p}
\left[\widetilde a_{\vec p}(+\infty)
-\widetilde a_{\vec p}(-\infty)\right]
=i\int d^4x\,e^{-ip\cdot x}
(-\Box+m^2)\phi(x)
}.
$$

相应的产生算符关系为

$$
\boxed{
\sqrt{2\omega_p}
\left[\widetilde a^{+}_{\vec p}(-\infty)
-\widetilde a^{+}_{\vec p}(+\infty)\right]
=i\int d^4x\,e^{+ip\cdot x}
(-\Box+m^2)\phi(x)
}.
$$

## 解释

这两个命题把无穷远时刻的算符差换成对场的时空积分，是接下来写出 LSZ 公式的关键。板书先使用命题，稍后再证明；这里保持这一顺序。对实标量场，第二式也可由第一式取厄米共轭后将两边乘以 $-1$ 得到。

---

# 06. LSZ 约化公式与接触项的出现

对应图片：

- 06

## 板书整理

![[Picture/08.1/06.jpg]]

把上一图的两个命题代入散射矩阵元：

$$
\begin{aligned}
\langle f|\hat S|i\rangle
=\langle\Omega|T\Big\{
&\left[i\int d^4x_1\,e^{ip_1\cdot x_1}
(-\Box_{x_1}+m^2)\phi(x_1)\right]\cdots\\
&\times\left[i\int d^4x'_1\,e^{-ip'_1\cdot x'_1}
(-\Box_{x'_1}+m^2)\phi(x'_1)\right]\cdots
\Big\}|\Omega\rangle.
\end{aligned}
$$

板书框出 **LSZ formula**：

$$
\boxed{
\begin{aligned}
\langle f|\hat S|i\rangle
={}&\left[i\int d^4x_1\,e^{ip_1\cdot x_1}
(-\Box_{x_1}+m^2)\right]\cdots\\
&\times\left[i\int d^4x'_1\,e^{-ip'_1\cdot x'_1}
(-\Box_{x'_1}+m^2)\right]\cdots\\
&\times\langle\Omega|T\{
\phi(x_1)\cdots\phi(x'_1)\cdots
\}|\Omega\rangle\\
&+(\text{contact terms}).
\end{aligned}
}
$$

其中每个初态粒子对应一个不带撇的积分，每个末态粒子对应一个带撇的积分。

## 解释

公式将散射矩阵元与真空中的时间排序场关联函数联系起来。入射因子是 $e^{+ip\cdot x}$，出射因子是 $e^{-ip'\cdot x'}$，都由前一图的算符关系确定。把微分算符从时间排序内部移到外部会产生接触项，不能把这一步视为普通代数换序；板书保留了这些项，并在后面解释其来源。上一节关于非散射贡献的检查提示同样适用于此处的矩阵元记号。

---

# 07. 接触项：二点函数的例子与时间排序展开

对应图片：

- 07

## 板书整理

![[Picture/08.1/07.jpg]]

接触项（Contact terms）具有

$$
\text{contact terms}\propto\delta^{(4)}(x_i-x_j)
$$

的形式。当把 $(-\Box_x+m^2)$ 从 $T\{\cdots\}$ 中移出时，会出现这类项。

例子：

$$
\begin{aligned}
&(-\Box_x+m^2)
\langle\Omega|T\{\phi(x)\phi(y)\}|\Omega\rangle\\
&\quad=\langle\Omega|T\{
[(-\Box_x+m^2)\phi(x)]\phi(y)
\}|\Omega\rangle
-i\delta^{(4)}(x-y).
\end{aligned}
$$

板书把微分算符分解为

$$
-\Box_x+m^2
=\partial_t^2-\vec\nabla_x^{\,2}+m^2,
$$

并指出 $-\vec\nabla_x^{\,2}+m^2$ 可以自由移入时间排序内部。

证明从时间排序的定义开始。取 $x=(t,\vec x)$、$y=(t',\vec x')$，则

$$
\begin{aligned}
&\langle\Omega|T\{\phi(t,\vec x)\phi(t',\vec x')\}|\Omega\rangle\\
&\quad\equiv\Theta(t-t')
\langle\Omega|\phi(t,\vec x)\phi(t',\vec x')|\Omega\rangle\\
&\qquad+\Theta(t'-t)
\langle\Omega|\phi(t',\vec x')\phi(t,\vec x)|\Omega\rangle.
\end{aligned}
$$

旁注为

$$
\partial_t\Theta(t-t')=\delta(t-t').
$$

## 解释

时间排序由阶跃函数决定，时间微分会作用在这些阶跃函数上，因而产生 $\delta$ 分布。空间微分和质量项不对时间阶跃函数求导，所以额外项只需从 $\partial_t^2$ 中寻找。上式中接触项的系数使用了课堂随后写出的等时对易关系，其归一化条件在第 09 节一并检查。

---

# 08. 一次时间求导：等时场对易子为零

对应图片：

- 08

## 板书整理

![[Picture/08.1/08.jpg]]

板书说明：只需考虑 $\partial_t^2$。先对上一图的二点函数求一次导数；以 $(\cdots)$ 保留板书对该函数的简写：

$$
\begin{aligned}
\partial_t(\cdots)
={}&\Theta(t-t')
\langle\Omega|\partial_t\phi(t,\vec x)\,
\phi(t',\vec x')|\Omega\rangle\\
&+\Theta(t'-t)
\langle\Omega|\phi(t',\vec x')\,
\partial_t\phi(t,\vec x)|\Omega\rangle\\
&+\delta(t-t')
\langle\Omega|
[\phi(t,\vec x),\phi(t',\vec x')]
|\Omega\rangle.
\end{aligned}
$$

在 $\delta(t-t')$ 的作用下，对易子取等时值：

$$
[\phi(t,\vec x),\phi(t',\vec x')]
\ \longrightarrow\
[\phi(t,\vec x),\phi(t,\vec x')]=0.
$$

板书说明：这个零来自 $\widetilde a_{\vec p}(t)$、$\widetilde a^{+}_{\vec p}(t)$ 的对易关系。

因此

$$
\partial_t(\cdots)
=\langle\Omega|T\{
\partial_t\phi(t,\vec x)\,\phi(t',\vec x)
\}|\Omega\rangle.
$$

> [!warning]
> **板书检查提醒**
>
> 位置：图 08 末行，第一次求导的结果。
>
> 板书内容：第二个场写作 $\phi(t',\vec x)$。
>
> 检查结果：空间坐标疑似漏了一撇。
>
> 说明：本图前两行中第二个场的自变量均为 $(t',\vec x')$。对 $t$ 求导不会改变这个空间坐标，图 09 也沿用了 $\vec x'$。
>
> 注意：以上为检查提示，未修改原板书内容。

> 此处使用了 $\delta(t-t')$ 将对易子限制到等时，以及等时场对易子为零的性质。

## 解释

第一次求导虽然形式上产生一个 $\delta(t-t')$ 项，但它乘着零的等时场对易子，因此没有留下接触项。这个结论只说明一次时间导数的情况；还需继续计算第二次导数。

---

# 09. 二次时间求导：得到四维接触项

对应图片：

- 09

## 板书整理

![[Picture/08.1/09.jpg]]

对上一图的结果再求一次时间导数：

$$
\begin{aligned}
\partial_t^2(\cdots)
={}&\langle\Omega|T\{
\partial_t^2\phi(t,\vec x)\,\phi(t',\vec x')
\}|\Omega\rangle\\
&+\delta(t-t')\langle\Omega|
[\partial_t\phi(t,\vec x),\phi(t,\vec x')]
|\Omega\rangle.
\end{aligned}
$$

板书标出等时对易关系

$$
[\partial_t\phi(t,\vec x),\phi(t,\vec x')]
=-i\delta^{(3)}(\vec x-\vec x').
$$

所以第二项为

$$
\begin{aligned}
&\delta(t-t')\langle\Omega|
[\partial_t\phi(t,\vec x),\phi(t,\vec x')]
|\Omega\rangle\\
&\qquad=-i\delta^{(4)}(x-x')\langle\Omega|\Omega\rangle.
\end{aligned}
$$

板书采用真空归一化

$$
\langle\Omega|\Omega\rangle\equiv1.
$$

于是接触项为 $-i\delta^{(4)}(x-x')$，与图片 07 的例子相符。

> [!warning]
> **板书检查提醒**
>
> 位置：图片 09 的等时对易关系，以及图片 07 的接触项系数。
>
> 板书内容：$[\partial_t\phi(t,\vec x),\phi(t,\vec x')]=-i\delta^{(3)}(\vec x-\vec x')$。
>
> 检查结果：该式使用了场的特定正则归一化，与图片 03 中一般的动能系数 $Z$ 之间需要说明约定。
>
> 说明：若图片 03 的拉格朗日量没有额外的导数相互作用，则共轭动量为 $\pi=Z\partial_t\phi$。由正则关系 $[\phi(t,\vec x),\pi(t,\vec x')]=i\delta^{(3)}(\vec x-\vec x')$，可得 $[\partial_t\phi(t,\vec x),\phi(t,\vec x')]=-i\delta^{(3)}(\vec x-\vec x')/Z$。因此，直接使用板书的单位系数需要 $Z=1$，或另行说明场和共轭动量所采用的归一化；单粒子矩阵元的归一化本身不能代替这一说明。
>
> 注意：以上为检查提示，未修改原板书内容。

## 解释

第二次求导出现的是 $\partial_t\phi$ 与 $\phi$ 的等时对易子，它不再为零。时间的 $\delta(t-t')$ 与空间的 $\delta^{(3)}(\vec x-\vec x')$ 合成四维 $\delta$ 分布，说明这一贡献只支撑在两个时空点重合的位置。

---

# 10. 自由场传播子的格林函数方程与命题证明的起点

对应图片：

- 10

## 板书整理

![[Picture/08.1/10.jpg]]

在自由理论中，

$$
|\Omega\rangle=|0\rangle,
$$

并有

$$
\langle0|T\{\phi(x)\phi(x')\}|0\rangle
=D_F(x-x'),
$$

以及自由场方程

$$
(-\Box_x+m^2)\phi(x)=0.
$$

因此，利用前面的接触项关系，板书得到

$$
\boxed{
(\Box_x-m^2)D_F(x-x')
=i\delta^{(4)}(x-x')
}.
$$

板书标注：格林函数（Green function）。

接着开始证明图片 05 的命题（Proof of the proposition）。考虑某个函数 $f(x)$，满足

$$
\lim_{|\vec x|\to\infty}f(x)=0.
$$

## 解释

自由场本身满足齐次场方程，但时间排序二点函数因接触项而满足带点源的方程，因此是相应微分算符的格林函数。随后引入的 $f(x)$ 用于先建立分部积分恒等式，再将该恒等式用于量子场；这里的极限是空间无穷远的极限。

---

# 11. 空间分部积分与时间导数的因式分解

对应图片：

- 11

## 板书整理

![[Picture/08.1/11.jpg]]

沿用图 10 的 $f(x)$，把平面波的时间和空间部分写开，再对空间变量分部积分（板书红字 IBP）：

$$
\begin{aligned}
i\int d^4x\,e^{-ip\cdot x}(-\Box+m^2)f(x)
&=i\int d^4x\,e^{i\omega_pt}e^{-i\vec p\cdot\vec x}
  (\partial_t^2-\vec\nabla^{\,2}+m^2)f(x)\\
&=i\int d^4x\,e^{i\omega_pt}e^{-i\vec p\cdot\vec x}
  (\partial_t^2+\vec p^{\,2}+m^2)f(x).
\end{aligned}
$$

> [!warning]
> **板书检查提醒**
>
> 位置：图 10 末行至图 11 的空间分部积分。
>
> 板书内容：$\lim_{|\vec x|\to\infty}f(x)=0$，随后略去分部积分的空间表面项。
>
> 检查结果：单凭这个逐点极限，还不足以保证两次分部积分的表面项都消失。
>
> 说明：推导需要含 $f$ 和空间一阶导数的边界积分消失。例如，光滑且在空间具有紧支撑的 $f$ 满足这一要求。
>
> 注意：以上为检查提示，未修改原板书内容。

红字把同一个算符依次写为

$$
\begin{aligned}
\partial_t^2+\vec p^{\,2}+m^2
&=\partial_t^2+\omega_p^2\\
&=(\partial_t+i\omega_p)(\partial_t-i\omega_p)\\
&=-i\partial_t(i\partial_t+\omega_p)+\omega_p(i\partial_t+\omega_p).
\end{aligned}
$$

乘回积分前的 $i$，上面的积分成为

$$
\int d^4x\,e^{-i\vec p\cdot\vec x}e^{i\omega_pt}
\left[
\partial_t(i\partial_t+\omega_p)f(x)
+i\omega_p(i\partial_t+\omega_p)f(x)
\right].
$$

蓝字对第一项使用乘积求导法则：

$$
e^{i\omega_pt}\partial_t(i\partial_t+\omega_p)f
=\partial_t\!\left[e^{i\omega_pt}(i\partial_t+\omega_p)f\right]
-(\partial_te^{i\omega_pt})(i\partial_t+\omega_p)f.
$$

板书划去了最后的负项与上一行相应的正项，因为 $\partial_te^{i\omega_pt}=i\omega_pe^{i\omega_pt}$。

## 解释

空间分部积分让 $-\vec\nabla^{\,2}$ 作用在平面波上，给出 $\vec p^{\,2}$。再用 $\omega_p^2=\vec p^{\,2}+m^2$，时间部分便可以合成一个全导数，下一步只需计算时间积分的两个端点。

---

# 12. 在时间端点代入场的展开

对应图片：

- 12

## 板书整理

![[Picture/08.1/12.jpg]]

接图 11 的最后一步，

$$
\begin{aligned}
i\int d^4x\,e^{-ip\cdot x}(-\Box+m^2)f(x)
&=\int d^4x\,e^{-i\vec p\cdot\vec x}
  \partial_t\!\left[e^{i\omega_pt}(i\partial_t+\omega_p)f\right]\\
&=\left[e^{i\omega_pt}\int d^3x\,e^{-i\vec p\cdot\vec x}
  (i\partial_t+\omega_p)f\right]_{t=-\infty}^{t=+\infty}.
\end{aligned}
$$

应用于 $\phi$。将图 01 的场展开代入端点表达式，场展开的动量积分变量记为 $\vec q$：

$$
\begin{aligned}
&i\int d^4x\,e^{-ip\cdot x}(-\Box+m^2)\phi\\
&=\Bigg[e^{i\omega_pt}\int d^3x\,e^{-i\vec p\cdot\vec x}
(i\partial_t+\omega_p)
\int\frac{d^3q}{(2\pi)^3\sqrt{2\omega_q}}
\left[\widetilde a_{\vec q}(t)e^{iq\cdot x}
+\widetilde a^{+}_{\vec q}(t)e^{-iq\cdot x}\right]
\Bigg]_{t=-\infty}^{t=+\infty}.
\end{aligned}
$$

红字标出 $iq\cdot x=-i\omega_qt+i\vec q\cdot\vec x$。展开时间导数，并合并空间相位：

$$
\begin{aligned}
=\Bigg[&e^{i\omega_pt}\int\frac{d^3q}{(2\pi)^3\sqrt{2\omega_q}}\int d^3x\,
\Big[
\widetilde a_{\vec q}(t)(\omega_q+\omega_p)
e^{-i\omega_qt}e^{i(\vec q-\vec p)\cdot\vec x}\\
&+\widetilde a^{+}_{\vec q}(t)(-\omega_q+\omega_p)
e^{i\omega_qt}e^{-i(\vec q+\vec p)\cdot\vec x}\\
&+\partial_t\widetilde a_{\vec q}(t)[\cdots]
+\partial_t\widetilde a^{+}_{\vec q}(t)[\cdots]
\Big]\Bigg]_{t=-\infty}^{t=+\infty}.
\end{aligned}
$$

板书以 $[\cdots]$ 略写最后两项的因子，并在各项旁标出筛选过程：

- 第一项的空间积分给出与 $\delta^3(\vec q-\vec p)$ 成正比的因子，故 $\omega_q=\omega_p$，留下 $\omega_q+\omega_p=2\omega_p$。
- 第二项的空间积分给出与 $\delta^3(\vec q+\vec p)$ 成正比的因子。尽管 $\vec q=-\vec p$，仍有 $\omega_q=\omega_p$，故 $-\omega_q+\omega_p=0$。
- 蓝字把 $\partial_t\widetilde a_{\vec q}(t)$ 与 $\partial_t\widetilde a^{+}_{\vec q}(t)$ 连到“在 $t=\pm\infty$ 为零”，旁注说明算符渐近趋于自由理论的 $a,a^{+}$。

## 解释

空间积分选择动量，时间微分区分平面波的两种频率。两者合用后只留下湮灭算符项。最后两项的消失使用了板书的渐近自由条件，此步只在两个时间端点使用。

---

# 13. 取端点之差与 LSZ 的适用范围

对应图片：

- 13

## 板书整理

![[Picture/08.1/13.jpg]]

保留图 12 中选出的项，上式继续为

$$
\begin{aligned}
&\left[
e^{i\omega_pt}\cdot\frac{1}{\sqrt{2\omega_p}}
\cdot\widetilde a_{\vec p}(t)\cdot 2\omega_p\cdot e^{-i\omega_pt}
\right]_{t=-\infty}^{t=+\infty}\\
&=\left.\sqrt{2\omega_p}\,\widetilde a_{\vec p}(t)
\right|_{t=-\infty}^{t=+\infty}\\
&=\sqrt{2\omega_p}
\left[\widetilde a_{\vec p}(+\infty)-\widetilde a_{\vec p}(-\infty)\right].
\end{aligned}
$$

板书结语指出，证明没有指定 $\phi$ 的拉格朗日量或哈密顿量的具体形式，由此称 LSZ 公式适用于“任何量子场”（any quantum field），并举出声子、质子、中子等例子，说明场也可描述非基本粒子的激发。

> [!warning]
> **板书检查提醒**
>
> 位置：图 13 的结语。
>
> 板书内容：LSZ 公式适用于“any quantum field”。
>
> 检查结果：这句话的适用范围需要结合证明的前提理解。
>
> 说明：图 02 要求场与单粒子态有非零重叠，图 12 使用了自由渐近粒子态。具体相互作用可以不同，但仍须存在相应的稳定渐近激发。板上的算符与色散关系针对标量场；对质子、中子等有自旋的粒子，外线算符和归一化须作相应调整。声子例子也需要采用该模式的色散关系。
>
> 注意：以上为检查提示，未修改原板书内容。

## 解释

端点式中的两个时间相位抵消，$2\omega_p/\sqrt{2\omega_p}$ 给出命题中的归一化因子。这就从四维积分导出了图 05 的第一条命题。对于这里的实场，取厄米共轭并反转端点差的次序，即得到图 05 的第二条命题。

---

# 本节知识结构

上节回顾与含时算符的场展开（01）  
↓  
物理质量、真空期望值和单粒子矩阵元的归一化条件（02–03）  
↓  
渐近态的内积 → 渐近算符差 → LSZ 约化公式（04–06）  
↓  
展开时间排序 → 一次求导的等时对易子为零 → 二次求导留下接触项（07–09）  
↓  
自由场费曼传播子的格林函数方程（10）  
↓  
空间分部积分 → 时间全导数 → 渐近端点的动量筛选 → 算符差命题及其适用范围（10–13）

# 核心公式清单

| 公式 | 含义 |
| --- | --- |
| $p\cdot x=-\omega_pt+\vec p\cdot\vec x,\quad\omega_p=\sqrt{\vec p^{\,2}+m^2}$ | 平面波相位与物理质量约定（01） |
| $\phi(x)=\int\frac{d^3p}{(2\pi)^3\sqrt{2\omega_p}}[\widetilde a_{\vec p}(t)e^{ip\cdot x}+\widetilde a^{+}_{\vec p}(t)e^{-ip\cdot x}]$ | 含时算符的场展开（01） |
| $\langle\Omega\vert\phi(x)\vert\Omega\rangle=0,\quad\langle\vec p;t\vert\phi(x)\vert\Omega\rangle=e^{-ip\cdot x}$ | 蝌蚪项消除与波函数归一化（02） |
| $\mathcal L=-\tfrac12 Z(\partial\phi)^2-\tfrac12 m'^2\phi^2+Y\phi+(\text{interactions})$ | 自由理论取 $Y=0,\ Z=1,\ m'=m$（03） |
| $\vert\vec p;t\rangle=\sqrt{2\omega_p}\,\widetilde a^{+}_{\vec p}(t)\vert\Omega\rangle,\quad\langle f\vert\hat S\vert i\rangle=\langle f;+\infty\vert i;-\infty\rangle$ | 单粒子态归一化与散射矩阵元（04） |
| $\sqrt{2\omega_p}[\widetilde a_{\vec p}(+\infty)-\widetilde a_{\vec p}(-\infty)]=i\int d^4x\,e^{-ip\cdot x}(-\Box+m^2)\phi(x)$ | 出射外线对应的湮灭算符差（05、13） |
| $\sqrt{2\omega_p}[\widetilde a^{+}_{\vec p}(-\infty)-\widetilde a^{+}_{\vec p}(+\infty)]=i\int d^4x\,e^{ip\cdot x}(-\Box+m^2)\phi(x)$ | 入射外线对应的产生算符差（05） |
| $\langle f\vert\hat S\vert i\rangle=[i\int d^4x_1\,e^{ip_1\cdot x_1}(-\Box_{x_1}+m^2)]\cdots[i\int d^4x'_1\,e^{-ip'_1\cdot x'_1}(-\Box_{x'_1}+m^2)]\cdots\langle\Omega\vert T\{\phi(x_1)\cdots\phi(x'_1)\cdots\}\vert\Omega\rangle+(\text{contact terms})$ | 各外线分别作用于时间排序关联函数（06） |
| $\partial_t\Theta(t-t')=\delta(t-t'),\quad[\phi(t,\vec x),\phi(t,\vec x')]=0$ | 第一次求导产生的等时项消失（07–08） |
| $[\partial_t\phi(t,\vec x),\phi(t,\vec x')]=-i\delta^{(3)}(\vec x-\vec x')$ | 第二次求导留下等时项，系数沿用图 09 的归一化（09） |
| $(-\Box_x+m^2)\langle\Omega\vert T\{\phi(x)\phi(y)\}\vert\Omega\rangle=\langle\Omega\vert T\{[(-\Box_x+m^2)\phi(x)]\phi(y)\}\vert\Omega\rangle-i\delta^{(4)}(x-y)$ | 二点函数的接触项及其符号（07–09） |
| $(\Box_x-m^2)D_F(x-x')=i\delta^{(4)}(x-x')$ | 自由场费曼传播子满足的格林函数方程（10） |
| $\partial_t^2+\omega_p^2=(\partial_t+i\omega_p)(\partial_t-i\omega_p)$ | 时间微分算符的因式分解（11） |
| $i\int d^4x\,e^{-ip\cdot x}(-\Box+m^2)f(x)=\left[e^{i\omega_pt}\int d^3x\,e^{-i\vec p\cdot\vec x}(i\partial_t+\omega_p)f\right]_{t=-\infty}^{t=+\infty}$ | 四维积分化为两个时间端点之差（11–12） |

# 板书完整性与数学检查

图 01 至 13 编号连续，均已按序引用。图 12 的 $[\cdots]$ 是原板书对导数项系数的省写。图 04、08 的疑似漏写，以及图 05、09、11、13 涉及的对易关系、边界条件和适用范围，均在相应推导旁标注。

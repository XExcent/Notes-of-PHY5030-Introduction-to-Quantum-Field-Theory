# PHY5030 *Introduction to Quantum Field Theory* &#x20;

量子场论导论　·　16 周　·　28 讲　·　421 张板书原图

[从第一讲读起](QFT%20notes/Lecture_01.1.md) · [分讲目录](#分讲目录) · [本地阅读](#本地阅读) · [下载笔记与板书（ZIP）](https://github.com/XExcent/Notes-of-PHY5030-Introduction-to-Quantum-Field-Theory/archive/refs/heads/main.zip)

这是我用 AI 辅助整理的 PHY5030 中文课堂笔记。课程从相对论量子力学遇到的困难讲起，依次讨论场的量子化、散射理论和重整化，最后用量子电动力学的费曼规则分析 Bhabha 散射与康普顿散射。

## 如何使用

**在线查阅**　点击目录中的讲题阅读笔记，点击右侧的图片数量查看该讲板书。GitHub 会把 `![[Picture/…]]` 显示为文本，可以按其中的文件名查图。想让板书直接出现在推导旁，推荐[用 Obsidian 阅读](#本地阅读)。

**复习公式**　先读每讲开头的「本节内容概览」，再看讲末的「本节知识结构」和「核心公式清单」。需要核对某一步时，可以回到正文，按课堂顺序对照板书和推导。

**对照推导**　以 [第 8 周第 1 次课](QFT%20notes/Lecture_08.1.md) 的第 07–09 节为例。对标量场的时间有序二点函数求时间导数，为什么第一次求导没有留下接触项，第二次却有？

- [图 07](Picture/08.1/07.jpg)　用阶跃函数写出时间排序。
- [图 08](Picture/08.1/08.jpg)　第一次求导时，δ 函数乘以两个场的等时对易子，这一项为零。
- [图 09](Picture/08.1/09.jpg)　第二次求导时，场的时间导数与场的等时对易子不为零，留下四维 δ 函数。系数所用的归一化约定见该节的「板书检查提醒」。

## 分讲目录

讲次按「周次.课次」编号。例如，`08.1` 表示第 8 周第 1 次课，对应 `QFT notes/Lecture_08.1.md` 和 `Picture/08.1/`。

### 相对论与经典场论

| 讲次 | 课堂笔记 | 板书原图 |
| :--- | :--- | ---: |
| 01.1 | [为什么需要量子场论？Klein–Gordon 方程与 Fock 空间](QFT%20notes/Lecture_01.1.md) | [16 张](Picture/01.1/) |
| 01.2 | [从多粒子薛定谔方程到洛伦兹不变性](QFT%20notes/Lecture_01.2.md) | [15 张](Picture/01.2/) |
| 02.1 | [洛伦兹变换与场的表示](QFT%20notes/Lecture_02.1.md) | [16 张](Picture/02.1/) |
| 02.2 | [场算符的时空变换与经典场论基础](QFT%20notes/Lecture_02.2.md) | [18 张](Picture/02.2/) |
| 02.3 | [自由场、相互作用与矢量场方程](QFT%20notes/Lecture_02.3.md) | [16 张](Picture/02.3/) |
| 03.1 | [哈密顿量与 Noether 定理](QFT%20notes/Lecture_03.1.md) | [19 张](Picture/03.1/) |
| 04.1 | [能量动量张量、外源与标量场](QFT%20notes/Lecture_04.1.md) | [16 张](Picture/04.1/) |

### 标量场量子化、散射与 LSZ 约化

| 讲次 | 课堂笔记 | 板书原图 |
| :--- | :--- | ---: |
| 05.1 | [实标量场的正则量子化、哈密顿量与多粒子态](QFT%20notes/Lecture_05.1.md) | [14 张](Picture/05.1/) |
| 06.1 | [粒子态的归一化、场对易子与推迟传播子](QFT%20notes/Lecture_06.1.md) | [14 张](Picture/06.1/) |
| 06.2 | [推迟传播子与初值问题、费曼传播子和散射截面](QFT%20notes/Lecture_06.2.md) | [14 张](Picture/06.2/) |
| 07.1 | [散射概率、洛伦兹不变相空间与二体散射截面](QFT%20notes/Lecture_07.1.md) | [16 张](Picture/07.1/) |
| 07.2 | [二体散射、粒子衰变与 LSZ 约化公式](QFT%20notes/Lecture_07.2.md) | [13 张](Picture/07.2/) |
| 08.1 | [LSZ 约化公式、接触项与渐近算符](QFT%20notes/Lecture_08.1.md) | [13 张](Picture/08.1/) |

### 微扰论、费曼图与重整化

| 讲次 | 课堂笔记 | 板书原图 |
| :--- | :--- | ---: |
| 08.2 | [拉格朗日微扰论、Schwinger–Dyson 方程、Ward–Takahashi 恒等式与 Wick 定理](QFT%20notes/Lecture_08.2.md) | [15 张](Picture/08.2/) |
| 09.1 | [微扰展开、费曼规则与蝌蚪图抵消](QFT%20notes/Lecture_09.1.md) | [15 张](Picture/09.1/) |
| 10.1 | [蝌蚪图抵消、Wick 旋转与维数积分](QFT%20notes/Lecture_10.1.md) | [14 张](Picture/10.1/) |
| 10.2 | [正则化与动量空间费曼规则](QFT%20notes/Lecture_10.2.md) | [12 张](Picture/10.2/) |
| 11.1 | [动量空间费曼规则与散射截面](QFT%20notes/Lecture_11.1.md) | [15 张](Picture/11.1/) |
| 11.2 | [精确传播子、自能与维数正则化](QFT%20notes/Lecture_11.2.md) | [16 张](Picture/11.2/) |
| 12.1 | [φ⁴ 理论的一圈自能、重整化方案与反常量纲](QFT%20notes/Lecture_12.1.md) | [13 张](Picture/12.1/) |
| 13.1 | [重整化标度、外线截肢与四点顶点的一圈修正](QFT%20notes/Lecture_13.1.md) | [17 张](Picture/13.1/) |
| 13.2 | [四点散射振幅、跑动耦合与量纲嬗变](QFT%20notes/Lecture_13.2.md) | [15 张](Picture/13.2/) |

### 旋量、Dirac 场与量子电动力学

| 讲次 | 课堂笔记 | 板书原图 |
| :--- | :--- | ---: |
| 14.1 | [洛伦兹群生成元、Dirac 与 Weyl 表示、旋量双线性](QFT%20notes/Lecture_14.1.md) | [17 张](Picture/14.1/) |
| 14.2 | [旋量双线性的洛伦兹变换、Dirac 方程与平面波解](QFT%20notes/Lecture_14.2.md) | [15 张](Picture/14.2/) |
| 15.1 | [Dirac 场的量子化、哈密顿量与 U(1) 对称性](QFT%20notes/Lecture_15.1.md) | [13 张](Picture/15.1/) |
| 15.2 | [Dirac 场的自旋与传播子、光子传播子](QFT%20notes/Lecture_15.2.md) | [15 张](Picture/15.2/) |
| 16.1 | [光子的横向偏振与量子化、QED 费曼规则与 Bhabha 散射](QFT%20notes/Lecture_16.1.md) | [15 张](Picture/16.1/) |
| 16.2 | [Bhabha 散射的自旋求和、Ward 恒等式与康普顿散射](QFT%20notes/Lecture_16.2.md) | [14 张](Picture/16.2/) |

## 本地阅读

完整仓库解压后约占 **1.2 GB**，其中大部分是板书原图。

1. [下载 ZIP](https://github.com/XExcent/Notes-of-PHY5030-Introduction-to-Quantum-Field-Theory/archive/refs/heads/main.zip) 并解压，也可以用下方的 Git 命令获取笔记。
2. 在 [Obsidian](https://obsidian.md/download) 的仓库管理界面选择 **Open folder as vault**（打开本地仓库），选中**同时包含 `QFT notes` 和 `Picture` 的文件夹**。只打开 `QFT notes` 会找不到板书。
3. 保持受限模式即可阅读，无需启用随仓库附带的 Obsidian Git 插件。
4. 按 `Ctrl + O`（macOS 用 `Cmd + O`），输入 `Lecture_01.1`，打开第一讲。切到阅读视图后，应能在第一节看到板书。

要跨讲查找概念，打开左侧搜索，输入 `path:"QFT notes" LSZ` 即可找到笔记中提及 LSZ 的位置。也可以把 `LSZ` 换成 `传播子` 或 `Bhabha`。

### 用 Git 下载和更新

首次下载时，在准备存放笔记的目录中执行以下命令，随后将新建的 `PHY5030` 文件夹作为 Obsidian 仓库打开。

```bash
git clone --depth 1 https://github.com/XExcent/Notes-of-PHY5030-Introduction-to-Quantum-Field-Theory.git PHY5030
```

以后在同一父目录运行以下命令即可更新。若在原文件里做了批注，更新前请先备份。

```bash
git -C PHY5030 pull --ff-only
```

## 整理说明与勘误

笔记按板书顺序编排。「板书整理」记录课堂内容，「解释」补充推导思路。遇到疑似笔误、识别偏差或需要补充的条件时，笔记通常保留原式，另附「检查提醒」。部分讲次还附有检查报告。

这份笔记仅供学习参考。AI 转录的公式和审阅批注都可能出错，遇到疑点请结合原图、上下文和教材核实。

欢迎在 [Issues](https://github.com/XExcent/Notes-of-PHY5030-Introduction-to-Quantum-Field-Theory/issues) 中指出问题。请注明**讲次、章节或图片编号**，并附上有疑问的原式和判断依据。

提示词归档 · [原首页提示词](archive/gene0.md) · [笔记生成提示词](archive/generate.md) · [审阅提示词](archive/review.md)

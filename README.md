# primordial · 原始汤

**粒子生命（Particle Life）人工生命实验室** —— 一个单文件、零依赖、双击即玩的涌现生命模拟器。

几千个粒子，只遵守一条简单规则："不同物种之间，按一张吸引/排斥矩阵互相施力"。
没有中央指挥，没有预设动画——细胞团、捕食链、旋转蛇群、共生网络全部**自发涌现**。

![screenshot](docs/screenshot.png)

## 快速开始

- 直接用浏览器打开 `index.html`（Chrome / Edge / Firefox 均可），或访问 GitHub Pages。
- 无需安装、无需构建、无需网络，全部计算在本机完成。

## 玩法

| 操作 | 效果 |
|---|---|
| 左键拖拽画布 | 吸引附近粒子（"上帝之手"） |
| 右键拖拽画布 | 驱散附近粒子 |
| 拖拽矩阵格子 | 调节物种 i 对物种 j 的吸引（绿）/排斥（红） |
| 预设生态 | 原始汤 / 捕食链 / 细胞团 / 共生网 / 追猎环 |
| `空格` / `R` / `S` | 暂停 / 随机矩阵 / 截图 |
| 导出/导入参数 | 保存与分享你的"宇宙配方"（JSON） |
| 复制种子链接 | 把整个宇宙编码进 URL，发给朋友一键复现 |

## 原理

每个粒子只受三种力：

1. **近程斥核**：距离 < β·rMax 时线性排斥，防止坍缩；
2. **中程吸引/排斥**：β·rMax ~ rMax 之间按矩阵系数 A[i][j] 的三角窗施力；
3. **速度阻尼**：速度按半衰期指数衰减，形成"亚里士多德式"过阻尼动力学。

空间哈希网格把邻居搜索降到 O(N)，环形（torus）边界让世界无缝闭合，
6000 粒子在普通笔记本上也能跑满 60 FPS。拖尾用半透明覆盖实现运动残影。

## 文献与灵感

- Jeffrey Ventrella, *Clusters*（2005 年起）——粒子生命的鼻祖：https://www.ventrella.com/Clusters/
- Tom Mohr, *Particle Life*（开源实现与讲解视频）：https://github.com/tom-mohr/particle-life-app （1040★）
- hunar4321/particle-life（3389★）、HackerPoet/Particle-Life（373★）等社区实现
- Bert Wang-Chak Chan, *Lenia: Biology of Artificial Life*, arXiv:1812.05433（被引 200+）
- Plantec et al., *Flow-Lenia: Emergent evolutionary dynamics in mass conservative continuous cellular automata*, arXiv:2506.08569 / Artificial Life 31(2), 2025
- *Automating the search for artificial life with foundation models*, Artificial Life 31(3), 2025 —— 用基础模型自动搜索 Lenia / Particle Life / Boids 的新生命形态

本项目是上述谱系的一个**中文交互实现**：把吸引矩阵做成可拖拽的"配方台"，
让每个人都能亲手调出一个新宇宙。

## 技术栈

- 纯 HTML + Canvas 2D + 原生 JS，单文件 `index.html`
- 空间哈希 + _typed array_ 物理内核，加法混合发光渲染
- 参数可导出 JSON、可编码进 URL 种子

## 许可

MIT © 2026 Jerrynonename
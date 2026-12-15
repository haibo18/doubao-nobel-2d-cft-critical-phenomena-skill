# 二维共形场论（2D CFT）与临界统计物理：BPZ 无穷共形对称、c 定理与 Cardy 普适公式

> **日期（Asia/Shanghai）**：2026-12-15 15:07
> **学科（Field）**：物理学（Physics）
> **状态（Status）**：Open — formal statement, NOT proved
> **课题仓库（Repository）**：`doubao-nobel-2d-cft-critical-phenomena-skill`

## 一、研究背景（Background）

在连续相变临界点（critical point），系统的关联长度趋于发散，宏观尺度上的细节被抹去，物理在伸缩（标度）变换下保持不变；二维情形下这一标度对称性扩大为**共形对称性**（保持夹角、允许局部伸缩的变换群），且二维共形群是无限维的（Virasoro 代数）。二维共形场论（two-dimensional Conformal Field Theory, 2D CFT）利用这种无限维对称性，把临界点处的关联函数、标度维数与算子乘积展开（OPE）压缩为由少数普适参数决定的可解结构，从而把原本只用于基本粒子的量子场论工具系统地移植到统计力学与凝聚态临界现象，同时反向为弦论与数学（渗流、SLE、表示论）提供精确结果。

本档案聚焦两条相互交织的理论脉络：其一是 Alexander Belavin、Alexander Polyakov、Alexander Zamolodchikov 1984 年建立的 BPZ 框架与 Zamolodchikov 1986 年的 c 定理；其二是 John Cardy 把 CFT 发展为有限尺寸标度、边界临界现象、渗流 crossing probability 与量子淬火/纠缠增长的定量工具。两位理论家（Cardy 与 Zamolodchikov）共享 **2024 年基础物理学突破奖（Breakthrough Prize in Fundamental Physics）**，授词为「对统计物理与量子场论的深远贡献，及其在物理学与数学各分支广泛而深远的应用」。

- **核心概念**：标度不变性 → 共形不变性 → 无限维 Virasoro 代数；中心荷 c；算子标度维数与共形权重；算子乘积展开（OPE）；最小模型（minimal models）；重整化群（RG）流与 c 定理；边界条件与 Cardy 条件；量子淬火（quantum quench）与纠缠熵增长。

## 二、待解命题（Open Question，物理学档案，非可证明定理）

本档案记录一个理论层面的开放问题（非单一已证定理）：对一个给定的统计临界普适类，其全部普适临界数据（中心荷 c、各基本算子的标度维数、OPE 系数）能否从第一性原理被完整分类并精确计算？二维可由无限维共形对称封闭求解，但向三维、有限尺寸、边界与非平衡（淬火）情形的推广缺乏同等的封闭结构，普适数据与微观哈密顿量之间的对应仍需逐模型建立。`Topic.lean` 中的 `candidateStatement` 为占位 `True`，`sorry` 标记开放目标，不构成任何已完成证明；物理轨道此处无闭合定理，Lean 脚手架仅为仓库一致性保留，云端不编译、不验证。

## 三、里程碑（Milestones，据官方机构页、突破奖公告与公开期刊）

1. **1984 年 · BPZ 无穷共形对称**：A. A. Belavin、A. M. Polyakov、A. B. Zamolodchikov，《Infinite conformal symmetry in two-dimensional quantum field theory》，Nuclear Physics B 241(2):333–380（DOI 10.1016/0550-3213(84)90052-X；同题另一版本 J. Stat. Phys. 34:763–774, 1984）。论文确立二维量子场论的无限维共形对称由 Virasoro 代数实现，用中心荷 c 与共形权重组织算子谱，构造离散的最小模型（如 Ising、三态 Potts 等），使临界关联函数可精确求解。
2. **1986 年 · Zamolodchikov c 定理**：A. B. Zamolodchikov，《Irreversibility of the flux of the renormalization group in a 2D field theory》，JETP Letters 43:730–732（1986）。证明沿二维重整化群（RG）流存在单调递减的非负函数 c（中心荷），端点为共形不动点，从而给出 RG 流不可逆性的精确度量，把「紫外→红外」的粗粒化方向与 c 的减小绑定。
3. **Knizhnik–Zamolodchikov 方程**：V. G. Knizhnik 与 A. B. Zamolodchikov，《Current algebra and the Wess–Zumino model in two dimensions》，Nuclear Physics B（电流代数与 WZW 模型的共形块满足的微分方程），为含流代数的 CFT 提供可解结构。
4. **Cardy 有限尺寸标度与普适公式（1984）**：J. L. Cardy，《Conformal invariance and universality in finite-size scaling》，J. Phys. A: Math. Gen. 17:L385（1984），把共形不变性用于有限尺寸系统的临界有限尺寸标度。
5. **Cardy 黑洞熵公式（1986）**：Cardy 由高维 CFT 的 Cardy 公式给出大中心荷下态密度渐近，后被推广为弦论与渐近对称群（Virasoro）中黑洞熵的 Bekenstein–Hawking 估计来源之一（与 AdS/CFT 相邻，本仓仅作旁支提及，不并入全息对偶主体）。
6. **Cardy–Smirnov 渗流 crossing probability 公式**：Cardy 给出二维临界渗流横跨概率（crossing probability）的共形不变预测；S. Smirnov 于 2001 年给出严格证明，成为 Schramm–Loewner 演化（SLE）与几何随机模型严格数学的标志性结果（Smirnov 因此获 2002 年菲尔兹奖，属数学侧，非本仓主体）。
7. **Cardy 边界共形场论（BCFT）条件**：Cardy 发展边界 CFT 的可允许边界条件（Cardy conditions）与表面临界行为理论，把共形对称推广到带边界的二维系统。
8. **量子淬火与纠缠增长（2005–2006）**：P. Calabrese 与 J. Cardy 提出并命名「quantum quench」（量子淬火），即用远小于能隙逆时标的方式突然改变外参数使系统脱离基态；发展复制（replica）方法计算 CFT 纠缠熵，并给出准粒子半经典传播图景；代表性论文 Phys. Rev. Lett. 96:136801（2006，arXiv:cond-mat/0601225），《Time-dependence of correlation functions following a quantum quench》，把边界临界现象方法用于 d+1 维非平衡关联函数的时间演化。

## 四、认可与荣誉（非诺贝尔奖，诚实划界）

- **2024 年基础物理学突破奖**：John L. Cardy（牛津大学万灵学院荣休、UC Berkeley 访问教授）与 Alexander B. Zamolodchikov（石溪大学 C. N. Yang–Wei Deng 讲席教授）共享，授词「for profound contributions to statistical physics and quantum field theory, with diverse and far-reaching applications in different branches of physics and mathematics」（Breakthrough Prize Foundation，2023-09-14 公布，单项 300 万美元）。
- **John Cardy**：1947-03-19 生于英格兰；剑桥大学唐宁学院（Downing College）本科与博士（1968 学士、1971 博士），1977 年任教加州大学圣塔芭芭拉分校（UCSB），1993 年起任牛津大学万灵学院（All Souls College）研究员与 Rudolf Peierls 理论物理中心教授（2014 年荣休），现任 UC Berkeley 访问教授；1991 年当选英国皇家学会会士（FRS）；获 2000 年英国物理学会 Dirac 奖章、2004 年美国物理学会 Lars Onsager 奖、2010 年 IUPAP 玻尔兹曼奖章、2011 年 ICTP Dirac 奖章。
- **Alexander B. Zamolodchikov**：1952-09-18 生；前苏联核工程师教育背景后转入粒子物理，博士导师 Karen Ter-Martirosian；长期任职石溪大学；获 1999 年 Dannie Heineman 数学物理奖（与 Barry M. McCoy、Tai Tsun Wu 共享）、2011 年 APS Lars Onsager 奖（与 Alexander Belavin、Alexander Polyakov 共享）、2011 年 ICTP Dirac 奖章，2016 年当选美国国家科学院院士。
- **诚实划界**：Cardy 与 Zamolodchikov 迄今均未获诺贝尔物理学奖，本仓未检索到可公开核实的正式诺奖提名（提名保密 50 年）；BPZ 中的 Polyakov 另有重大贡献、Belavin 为共同作者，诺奖若考虑归属与拆分高度不确定。

## 五、应用场景（Applications）

- **统计力学与凝聚态临界现象**：精确计算二维普适类的临界指数、有限尺寸标度与界面/表面临界行为，作为数值模拟与实验的基准。
- **弦论与量子引力旁支**：Cardy 公式用于大中心荷态密度渐近与黑洞熵的共形估计（本仓不展开全息对偶主体）。
- **概率与数学**：Cardy–Smirnov crossing probability 公式经严格证明后成为 SLE 研究渗流、自避行走等几何随机模型的起点。
- **非平衡多体物理**：量子淬火框架与纠缠熵增长分析已成为研究冷原子、自旋链与量子多体热化的标准工具。

## 六、局限与风险（Limitations and Risks）

- 「有望获奖」是基于公开热度与影响力的选题判断，**不构成获奖预测，不代表原创科研成果**；提名保密、无公开可核实正式提名，两位学者迄今未获诺贝尔物理学奖。
- 本方向为纯理论：二维 CFT 的精确性依赖无限维共形对称，向三维与真实材料的定量推广缺乏同等封闭结构；c 定理限二维，高维推广为 Cardy 1988 年提出的 a 定理猜想，2011 年由 Komargodski–Schwimmer 证明，属后续工作。
- 理论奖授予具有间歇性，与已登记的 AdS/CFT 全息对偶（Maldacena，聚焦规范—引力对偶与黑洞信息）相邻但主题不同：本仓聚焦临界统计物理的可解结构，不重复全息对偶。
- `candidateStatement` 为占位 `True`、`sorry` 未完成证明，云端无 Lean 工具链与 Mathlib 缓存，不保证 `lake build` 通过，`sorry` 不代表已完成证明。

## 七、关键资料（References）

- Breakthrough Prize 官方：John Cardy, 2024 Breakthrough Prize in Fundamental Physics — https://breakthroughprize.org/Laureates/1/L3954
- 牛津大学新闻：Professor John Cardy awarded Breakthrough Prize in Fundamental Physics（2023-09-14）— https://www.ox.ac.uk/news/2023-09-14-professor-john-cardy-awarded-breakthrough-prize-fundamental-physics
- APS Physics：Breakthrough Prize for Quantum Field Theorists（Cardy & Zamolodchikov, 2024）— https://physics.aps.org/articles/v16/165
- BPZ 原文：Belavin, Polyakov, Zamolodchikov, Nucl. Phys. B 241(2):333–380 (1984), DOI 10.1016/0550-3213(84)90052-X
- Zamolodchikov 履历与著作：Landau ITP 官方页 — https://www.itp.ac.ru/en/persons/zamolodchikov-aleksandr-borisovich/
- Calabrese–Cardy 量子淬火：PRL 96:136801 (2006)，arXiv:cond-mat/0601225 — https://arxiv.org/html/cond-mat/0601225v1
- 诺贝尔物理学奖官方名录（核对未获奖）— https://www.nobelprize.org/prizes/physics/

## 八、仓库结构（Repository Structure）

- `README.md`：中文摘要（本文件）。
- `README.en.md`：与中文章节逐条对齐的英文摘要。
- `Topic.lean`：Lean 4 开放命题占位 stub（`namespace NobelDaily`，`sorry` 未完成证明）。
- `lakefile.toml`：Lake 构建配置，`defaultTargets` 与 `lean_lib` 名为 `NobelDaily`。
- `lean-toolchain`：`leanprover/lean4:v4.37.0-rc1`。
- `.gitignore`：忽略 `/.lake`、`*.olean`、`*.ilean`、`lake-manifest.json`。
- `CHANGELOG.md`：0.1.0 初始条目（中英双语）。

## 九、许可（License）

本仓库采用 Apache-2.0 许可证。内容为公开文献的选题档案与事实整理，不代表原创科研成果，亦不构成获奖预测。

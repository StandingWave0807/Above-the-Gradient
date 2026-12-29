# 梯度之上 · 人工智能引论

*Above the Gradient*　｜　邻苯二酚 · ChatGPT

《梯度之上》是一套中文人工智能讲义，共六册。前三册从数学与统计基础讲到神经网络和语言模型的内部结构，第四册讨论搜索、决策与强化学习，最后两册讨论模型的训练、部署和评测。

本仓库收录六份分册 PDF 和一份合订 PDF。各册有独立目录、页码和参考文献。合订本另有跨册跳转，适合在相关章节之间对照阅读。

<p align="center">
<a href="https://raw.githubusercontent.com/StandingWave0807/Above-the-Gradient/main/books/01-foundations.pdf"><img src="images/cover-1.png" width="32%" alt="第一册　数学与机器学习基础"></a>
<a href="https://raw.githubusercontent.com/StandingWave0807/Above-the-Gradient/main/books/02-deep-learning.pdf"><img src="images/cover-2.png" width="32%" alt="第二册　深度学习架构与生成模型"></a>
<a href="https://raw.githubusercontent.com/StandingWave0807/Above-the-Gradient/main/books/03-language-models.pdf"><img src="images/cover-3.png" width="32%" alt="第三册　大语言模型原理与架构"></a>
<br>
<a href="https://raw.githubusercontent.com/StandingWave0807/Above-the-Gradient/main/books/04-reinforcement-learning.pdf"><img src="images/cover-4.png" width="32%" alt="第四册　强化学习、搜索与推理决策"></a>
<a href="https://raw.githubusercontent.com/StandingWave0807/Above-the-Gradient/main/books/05-training.pdf"><img src="images/cover-5.png" width="32%" alt="第五册　大模型预训练、微调与安全对齐"></a>
<a href="https://raw.githubusercontent.com/StandingWave0807/Above-the-Gradient/main/books/06-inference.pdf"><img src="images/cover-6.png" width="32%" alt="第六册　大模型推理系统、评测与应用"></a>
</p>

## 下载与查阅

[下载六册合订本（7,430 页，67.2 MiB）](https://raw.githubusercontent.com/StandingWave0807/Above-the-Gradient/main/books/complete.pdf)

点击封面或表中的书名可直接打开相应 PDF。若 GitHub 文件页显示 `Invalid PDF` 或预览加载失败，可使用下面的链接下载到本地，再用 PDF 阅读器打开。浏览器若直接展示文档，可在阅读器工具栏中选择下载。

| 册次 | 分册 PDF | 页数 | 文件大小 |
| --- | --- | ---: | ---: |
| 第一册 | [数学与机器学习基础](https://raw.githubusercontent.com/StandingWave0807/Above-the-Gradient/main/books/01-foundations.pdf) | 1,020 | 7.7 MiB |
| 第二册 | [深度学习架构与生成模型](https://raw.githubusercontent.com/StandingWave0807/Above-the-Gradient/main/books/02-deep-learning.pdf) | 1,536 | 12.2 MiB |
| 第三册 | [大语言模型原理与架构](https://raw.githubusercontent.com/StandingWave0807/Above-the-Gradient/main/books/03-language-models.pdf) | 1,244 | 12.2 MiB |
| 第四册 | [强化学习、搜索与推理决策](https://raw.githubusercontent.com/StandingWave0807/Above-the-Gradient/main/books/04-reinforcement-learning.pdf) | 1,183 | 13.5 MiB |
| 第五册 | [大模型预训练、微调与安全对齐](https://raw.githubusercontent.com/StandingWave0807/Above-the-Gradient/main/books/05-training.pdf) | 1,361 | 11.0 MiB |
| 第六册 | [大模型推理系统、评测与应用](https://raw.githubusercontent.com/StandingWave0807/Above-the-Gradient/main/books/06-inference.pdf) | 1,086 | 10.4 MiB |

正文页码从各册第一章起算，封面、扉页和目录也占用 PDF 文件页。下文的样页按**分册 PDF 文件页**标注。使用合订本时，建议先从书签选择册次和章节，再按小节标题定位。第一册末的《中英术语对照》也收录了后续各册常用的英文名称和缩写。

## 内容与样页

以下图片取自本仓库的 PDF。点击图片可以查看原页大图。

### 第一册与第二册　从样本到模型

第一册介绍线性代数、矩阵求导、概率统计、信息论与优化，再讨论线性模型、核方法、决策树、概率建模和因果推断。第三章从两份试卷成绩出发。甲答对八十题，乙答对七十八题。要计算随机抽去一道题后分差改变的概率，还须知道有多少道题只有一方答对。第 3.10 节用两组总分相同的答题记录说明了这一点。

第二册从反向传播、归一化和优化器讲起，随后讨论卷积、序列、注意力、图网络与生成模型。第十三章在扩散模型之前引入随机过程。同一辆车从甲地出发，两天后停在甲地的概率为 7/10，平稳分布给出的概率为 3/5。增加独立模拟的次数可以减小对前一个量的估计误差。要观察分布怎样趋近平稳，还要改变每条轨迹的长度。

| 第一册 · 第 290 页 · 配对比较 | 第二册 · 第 969 页 · 模拟次数与轨迹长度 |
| --- | --- |
| [![第一册第 290 页，配对比较与假设检验](images/page-1.png)](images/page-1.png) | [![第二册第 969 页，独立模拟次数与轨迹长度](images/page-2.png)](images/page-2.png) |

### 第三册与第四册　模型结构与决策

第三册讨论分词、语言建模目标、位置编码、注意力、混合专家和状态空间模型，后半册涉及可解释性、上下文学习、多模态建模与推理。第七章把专家的参数量、每个位置实际调用的参数量和一批请求的分配情况分开计算。样页给出两个位置同时选中同一专家、容量仅够接收一个请求时的计算过程。

第四册从逻辑、约束和马尔可夫决策过程出发，讨论价值估计、策略优化、模仿学习、搜索、多智能体与基于反馈的训练。第七章的路径搜索例子中，两条候选路径的当前估值相同，走到终点的总代价却不同。后文据此讨论队列中的展开次序和搜索的停止条件。

| 第三册 · 第 390 页 · 专家容量 | 第四册 · 第 325 页 · 路径搜索 |
| --- | --- |
| [![第三册第 390 页，专家容量与路由冲突](images/page-3.png)](images/page-3.png) | [![第四册第 325 页，估值并列时的路径搜索](images/page-4.png)](images/page-4.png) |

### 第五册与第六册　训练、推理与评测

第五册按训练过程组织内容，依次讨论数据准备、算力与存储预算、扩展定律、低精度计算、分布式训练和后训练。第九章比较教师给出的完整概率分布与单个标签。即使两个候选都没有被选为答案，教师给它们分配的概率仍可能相差很大。样页从交叉熵出发，说明这部分信息怎样进入学生模型的训练目标。

第六册讨论解码、注意力内核、量化、推理服务、评测和应用。第四章分别计算读取模型权重与读取历史键值所需的数据量。多条请求可以共用一次读入的权重，各自的历史记录却仍须分别读取。读这一节时，可对照第五册第二章关于算力与带宽的讨论，核对每个估算所用的硬件参数和单位。

| 第五册 · 第 741 页 · 知识蒸馏 | 第六册 · 第 394 页 · 批处理与算术强度 |
| --- | --- |
| [![第五册第 741 页，软标签与交叉熵](images/page-5.png)](images/page-5.png) | [![第六册第 394 页，批处理与算术强度](images/page-6.png)](images/page-6.png) |

## 按主题阅读

初次接触机器学习的读者，可以先读第一册前言，根据例题回查所需的数学知识。已熟悉矩阵运算、条件概率和梯度下降的读者，也可以从具体问题进入。

| 主题 | 建议阅读顺序 |
| --- | --- |
| 如何比较两个模型的成绩 | 第一册第三章的配对比较与重抽样 → 第一册第十二章的可靠实验 → 第六册第五章的评测可靠性 |
| 为什么长上下文会增加推理成本 | 第二册第七章的注意力机制 → 第三册第四章的位置编码与长上下文 → 第六册第二章的注意力内核与第四章的缓存管理 |
| 一条生成结果怎样影响下一次训练 | 第四册第四章的策略梯度 → 第四册第十三、十四章的偏好与可验证奖励 → 第五册第十章的离线偏好优化 |
| 怎样估算一次训练所需的资源 | 第五册第二章的硬件边界 → 第三章的资源分配 → 第五章的并行与通信 → 第六章的小模型预训练 |

## 编写与勘误

编写过程中使用了多个 AI 模型辅助起草、推导、校读和排版。本仓库提供阅读版 PDF，未附完整的实验环境、数据集和训练检查点。书中的构造算例用于说明推导或展示反例。引用数值时，请区分给定参数下的计算结果、实际运行记录和仍待执行的实验方案。涉及模型版本、硬件配置和论文结论时，可按各册参考文献回查原始资料。

如发现公式、数据、引文或排版问题，欢迎在 [Issues](https://github.com/StandingWave0807/Above-the-Gradient/issues) 提交勘误。请注明册次、章节、所用文件和页码，附上相关原文或截图。若涉及计算结果，提供输入数值与出现分歧的步骤，有助于复核。

## 许可

[![CC BY-NC-SA 4.0](https://img.shields.io/badge/License-CC%20BY--NC--SA%204.0-lightgrey.svg)](https://creativecommons.org/licenses/by-nc-sa/4.0/deed.zh-hans)

本书采用[知识共享 署名-非商业性使用-相同方式共享 4.0 国际许可协议](https://creativecommons.org/licenses/by-nc-sa/4.0/deed.zh-hans)授权，全文见 [LICENSE](LICENSE)。可自由复制、分发和改编，须署名、不得商用，改编作品须以同一协议发布。商业使用请联系作者另行授权。

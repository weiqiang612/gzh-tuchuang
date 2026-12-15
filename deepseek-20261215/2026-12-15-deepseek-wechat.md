12 月 14 日晚，DeepSeek 发布新版本 <strong style="color:#0f4c81;">DeepSeek-V4.1-Flash-1214</strong>。官方更新日志（Change Log）里最受关注的一句很短：模型由英伟达与华为昇腾 950DT 联合训练（jointly trained on NVIDIA and Ascend 950DT GPUs）。

看到这句话，最容易冒出两个问题：昇腾 950DT 进了训练，是不是说明它已经在这次训练里扛起了主力？官方放出的五项跑分涨了一大截，含金量到底有多少？逐条对完 12 月 14 日官方更新日志、官方发布说明与 Hugging Face 官方模型卡（官方发布的模型说明页），我觉得最紧要的是先把「已经确认的动作」和「还没公开的证据」拆开看。

官方白纸黑字确认两家不同厂商的芯片共同参与了 1214 版训练，并把模型仓库和权重（运行模型所需的参数文件）按 MIT 协议（限制极少的宽松开源协议）开源，确实是扎实进展；但界线也必须划死——官方未披露两种芯片的占比与分工，现有公开材料判断不了各自承担了多少工作；官方自报的五项跑分大幅走高，截至 12 月 15 日也暂未见同口径的公开第三方复测。

<section style="background-color:#0f4c81;color:#ffffff;text-align:center;padding:14px 16px;margin:28px 0 18px;font-size:18px;font-weight:bold;line-height:1.6;border-radius:4px;">一、跨厂商联合训练难在哪，为什么还要专门考「写算子」</section>

先标边界：<strong style="color:#0f4c81;">下面拆解的是不同厂商芯片在同一训练阶段协作时的通用工程难点；DeepSeek 1214 版的具体协作方式、集群拓扑、芯片比例、精度策略与阶段分工均未公开，本文不做猜测，也不把这些通用难点直接等同于本次训练已证实遇到并解决的问题。</strong>

不同厂商的芯片如果在同一训练阶段协作，需要确认三件事：

- <strong style="color:#0f4c81;">算子适配与调优</strong>：算子（kernel）是跑在芯片上的底层数学加速程序。矩阵乘法等计算能不能用上各自硬件支持的算子，必要时要做适配和调优。
- <strong style="color:#0f4c81;">数值精度要求</strong>：两边使用的数值格式和计算实现，能不能满足训练的精度要求。
- <strong style="color:#0f4c81;">多卡通信配合</strong>：多卡需要交换数据时，通信能不能跟上计算，避免部分芯片等数据。

给昇腾适配和调优算子，就是其中一项工程工作。看懂这一点，就能读懂官方发布说明里的一个信号：DeepSeek 称 1214 版强化了「为模型训练所需的能力」，包括写算子与基础设施、框架设计，并列出了两套内部基准——`Internal-RSI-Infra-Bench` 与 <strong style="color:#0f4c81;"><code>Internal-Ascend-Kernel-Bench</code></strong>，后者专门评估<strong style="color:#0f4c81;">模型为昇腾 950DT 编写复杂算子</strong>的能力。

DeepSeek 在发布说明里公布了两套内部评测的自报结果（附有成绩图），但现有官方材料未见可公开取得的题集和完整复测设置——读者可以看到厂商报出的成绩，独立复现仍缺条件。这项评测说明团队在衡量模型给昇腾 950DT 写算子的能力，但边界同样要明说：建了评测不能外推成「已在专项训练模型写算子」或模型已能自行训练；1214 训练是否用过模型生成的算子，官方没有披露。

<section style="background-color:#0f4c81;color:#ffffff;text-align:center;padding:14px 16px;margin:28px 0 18px;font-size:18px;font-weight:bold;line-height:1.6;border-radius:4px;">二、五项跑分涨了不少，拆开口径再看含金量</section>

看分数先钉两条底线：<strong style="color:#0f4c81;">以下五项新旧版成绩均为 DeepSeek 更新日志与 Hugging Face 官方模型卡自报，截至 12 月 15 日暂未见同口径的公开第三方复测；按官方在模型卡里对基准整体表现的自评，整体水平与数倍体量的开源模型相当，但仍落后于领先的闭源模型。</strong>

对照官方跑分卡（图一），这里只与同系列 1017 上代同表纵向比，不做跨模型硬比。官方在模型卡脚注中注明，<strong style="color:#0f4c81;">1214 版的编码类分数使用 Claude Code 框架测得</strong>（该脚注指向 1214 版，无法据此确认 1017 版的框架配置完全一致）。五项能力与口径如下：

![图一：官方跑分对照卡](https://gcore.jsdelivr.net/gh/weiqiang612/gzh-tuchuang@main/deepseek-20261215/2026-12-15-deepseek-fig2-benchmarks.png)

- <strong style="color:#0f4c81;">Terminal Bench 4.1（39.2 → 61.1）</strong>：考模型在终端（命令行界面）里连续处理复杂工程任务的能力，涨幅突出。
- <strong style="color:#0f4c81;">Terminal Bench Science 0.1（11.3 → 46.5）</strong>：偏向科研与科学计算场景的终端任务。
- <strong style="color:#0f4c81;">SWE-sweep（4.9 → 13.1）</strong>：考模型能在真实代码仓里自行发现并修复多少已知缺陷。DeepSeek 自报的新版得分约为上版的 2.7 倍。
- <strong style="color:#0f4c81;">OSWorld V2.1（原表标星号，74.9\* → 83.3\*）</strong>：考直接看屏操作电脑完成任务。<strong style="color:#0f4c81;">盯紧图一底部星号注</strong>：两版测的都是官方离线子集（仅 82 个无网任务），不是全集，不可与全集横比。
- <strong style="color:#0f4c81;">THU-ResearchMath（42.7 → 65.7）</strong>：清华 65 道研究级数学题的私有测试集，考高难度数学推理。

官方同表的五项分数都提高了，科学终端任务和研究级数学也有明显变化。两版的完整测试设置及开源后同口径的独立复测仍值得关注。

<section style="background-color:#0f4c81;color:#ffffff;text-align:center;padding:14px 16px;margin:28px 0 18px;font-size:18px;font-weight:bold;line-height:1.6;border-radius:4px;">三、已确认和没说的，拆开两栏看边界</section>

把争论拉回公开材料，对照边界卡（图二）上下两栏一眼就能分清。

![图二：已确认与未公开边界卡](https://gcore.jsdelivr.net/gh/weiqiang612/gzh-tuchuang@main/deepseek-20261215/2026-12-15-deepseek-fig3-confirmed.png)

图二上半栏是<strong style="color:#0f4c81;">官方已确认的五项</strong>：英伟达与华为昇腾 950DT 联合训练；网页、App 与 API（开发者调用接口）同步切到 1214 版；DeepSeek 官方 API 仍用 `deepseek-flash` 且价格不变；模型仓库与权重按 MIT 协议在 Hugging Face 开源，魔搭同步上线；并行工具调用与 Computer Use 能力强化。

决定「两种芯片各自扛了多少」的关键信息，全在图二下半栏的<strong style="color:#0f4c81;">四项官方未公开内容</strong>里：两种芯片各自占比；分工落在打底子的预训练还是精调的后训练；用了多少颗芯片、如何互联；以及英伟达具体型号。除此之外，外部验证也有一道缺口：前述五项跑分与效率曲线均为官方自报，截至 12 月 15 日暂未见同口径的公开第三方复测。

至于分工细节，<strong style="color:#0f4c81;">据凤凰网科技引行业人士说法</strong>，该媒体先前了解到的一种尝试是先用昇腾 950DT 训练、再用英伟达芯片做更高精度调整，并称其为过渡方案。这属于媒体引述行业人士的说法，<strong style="color:#0f4c81;">并非 DeepSeek 官方确认</strong>，官方更新日志也没有证实这就是 1214 版的实际分工。在占比与阶段分工公开前，现有材料判断不了两种芯片各自承担了多少工作，也推不出谁在这次训练里扛主力。

<section style="background-color:#0f4c81;color:#ffffff;text-align:center;padding:14px 16px;margin:28px 0 18px;font-size:18px;font-weight:bold;line-height:1.6;border-radius:4px;">四、落到使用上：官方 API 同名同价换版，快在哪</section>

回到实际使用者，这次 1214 版最实在的落点有两个。

一是<strong style="color:#0f4c81;">多端同步换版，官方 API 同名同价</strong>。网页、App 与 API 同步切到 1214 版；已用 <strong style="color:#0f4c81;">DeepSeek 官方 API</strong> 的开发者可以沿用原来的 `deepseek-flash` 调用，调用方式不变。计费单价没变，实际账单还要看用量与缓存命中情况。这里顺手划一条线：联合训练说的是训练用硬件，公开材料没有交代线上推理硬件是否更换，能确认的是官方 API 背后已切到新版模型。

二是<strong style="color:#0f4c81;">并行工具调用压低任务耗时</strong>。如果几个工具请求互不依赖，同时发出就能少等几轮。DeepSeek 称，1214 在总输出长度与上代相近的情况下，靠并行调用缩短了测试任务的端到端总用时（从接任务到出结果的总用时）。

看官方效率原图（图三）右侧的 `Terminal-Bench 4.1` 面板：横轴是端到端实际用时（小时，越左越快），纵轴是 Pass@1（一次尝试的通过率，越高越好）。在图示的 Low、High、Max 各档，1214 版的深蓝色星形点都落在 1017 版浅蓝色三角点的左上方——按官方自测曲线，一次通过率更高的同时，任务用时更短。

![图三：官方效率原图](https://gcore.jsdelivr.net/gh/weiqiang612/gzh-tuchuang@main/deepseek-20261215/2026-12-15-deepseek-fig-pareto-official.png)

另一块是官方强调的 <strong style="color:#0f4c81;">Computer Use</strong>（自主操作电脑执行长程任务）能力升级，以及从零构建完整项目（含 3D 建模、从视频重建动态场景）的能力增强。官方使用指南把触发条件写得很明确，<strong style="color:#0f4c81;">三个前提缺一不可</strong>：一是接入<strong style="color:#0f4c81;">支持该功能的智能体（Agent）框架</strong>（包括 DeepSeek Harness、Codex、Claude Code、OpenCode 等），二是由人<strong style="color:#0f4c81;">授予所需权限</strong>，三是给出<strong style="color:#0f4c81;">明确指令</strong>——满足后，模型<strong style="color:#0f4c81;">可在后台</strong>读屏并操作电脑完成一系列步骤。权限边界与指令清晰度，仍要人来兜底。

<section style="background-color:#0f4c81;color:#ffffff;text-align:center;padding:14px 16px;margin:28px 0 18px;font-size:18px;font-weight:bold;line-height:1.6;border-radius:4px;">五、等下一幕的两个检验点</section>

至此全貌已经清晰：官方确认英伟达与华为昇腾 950DT 联合训练 1214 版、用内部基准专门评估模型为昇腾 950DT 编写复杂算子的能力、多端同步换版且官方 API 同名同价，这些是已落地的动作；两种芯片的占比、阶段分工、用量互联、英伟达具体型号仍未公开，内部基准的题集与完整复测设置未见公开，五项跑分与效率曲线截至 12 月 15 日也暂未见同口径的公开第三方复测。

仓库与权重已按 MIT 协议开源，接下来盯两件事就够了：社区同口径的独立复测能否撑住官方自报的跑分与提速曲线，以及 DeepSeek 后续会否披露两种芯片的具体分工与算子能力进展。答案落地前，把确认的动作当真动作看，把留白交回给证据。

（AI 辅助，核实自 DeepSeek 官方更新日志、官方发布说明与使用指南、Hugging Face 官方模型卡及凤凰网科技报道）

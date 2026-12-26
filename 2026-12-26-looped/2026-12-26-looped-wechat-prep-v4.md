把同一个 28 人的项目组拉回会议室多复盘一轮，而不是再招 28 个新人——办公室工位确实省下来了，但每次出方案多开一轮会，实际是省了人力还是拖慢了节奏，不能拍脑袋下结论，得看复盘流程怎么精简、项目本身卡在哪儿，最后靠实测说话。

这就是这两天在 AI 圈刷屏的 <strong>Looped（循环层架构）</strong>。12 月 23 日，<strong>zai-org</strong> 在 Hugging Face 发布了采用循环层设计的 <strong>GLM-5.4 开放权重</strong>（采用自定义许可，并非标准开源）；12 月 24 日 UTC（北京时间 25 日），xAI 创始人、X 平台掌门人 <strong>埃隆·马斯克</strong> 发帖预热 <strong>Grok 4.8</strong> 的同方向进展，抛出 <strong>1.8T（马斯克自述的 1.8 万亿参数规模）</strong> 以及 3.6T 循环模型已启动训练等说法。

两条消息撞在一起，不少人把“循环层”当成了既省硬件又能白赚性能的捷径，甚至琢磨要不要盯着 1.8T 提前换订阅或干等。

核完两边公开信息，先把核心判断放最前面：<strong>Looped 不是免费午餐。它在设计上用重复执行部分解码器层来少存独立权重，但每生成一个词元仍要多跑对应层数；至于省存储与多计算的实际净收益和延迟变化，并非必然定论，必须落到真实硬件与业务上实测。</strong>

更关键的是，两边眼下完全不在同一证据层级：<strong>GLM-5.4 开放权重可下载、可核验（但属自定义许可，非标准开源）；Grok 4.8 只有马斯克 12 月 24 日 UTC 几句发帖自述，无模型卡（公开记录模型架构、能力边界与评测数据的技术说明）、无基准、无定价、无确切日期，也无循环次数。两者绝不横比性能，别按 1.8T 数字下单或干等。</strong>

<h2 style="background:#0F4C81;color:#fff;text-align:center;padding:8px 12px;border-radius:4px;font-size:18px;">一、白话拆机制：循环层省了什么，为何不能写死“必然”</h2>

把传统大模型想成工厂流水线。以前想让模型想得更深，做法是拉长流水线——在解码器里从 78 道工序扩到 106 道，每道工序配一套独立参数。模型变深了，显卡内存（显存）里也得老老实实多存一份参数，存储与传输压力跟着涨。

<strong>Looped（循环层架构）换了排班法：不再一路加新工位，而是让解码器里同一批神经网络层被反复走两遍。</strong>

看权重已放出、结构透明的 GLM-5.4，算式一目了然：<strong>26 + 28×2 + 24 = 106</strong>。但必须先钉死一个常被省略的范围——<strong>“78 存、106 跑”仅指解码器层</strong>。解码器物理上只存 <strong>78 层</strong>（前 26 层 + 中间 28 层 + 后 24 层）；每次推理时，数据走完前 26 层，在中间 28 层连跑两轮，再走完后 24 层，解码器实际执行深度达到 <strong>106 层</strong>。而在解码器之外，整套模型还包含文本词嵌入、24 层视觉编码器（ViT）以及输出头（LM head 与 MTP head），并不在 78/106 这组数字里。

下面图一来自 vLLM 官方公布的 GLM-5.4 解码器循环结构图，上半部分直观标出了这组仅限解码器层的 78 存 106 跑路径及外侧模块，下半部分则展开了第二轮循环的内部机制。

<p style="text-align:center;"><img src="https://gcore.jsdelivr.net/gh/weiqiang612/gzh-tuchuang@main/2026-12-26-looped/fig1-loop-decoder.png" alt="图一" style="width:100%;height:auto;display:block;margin:0 auto;" /></p>

图一是 vLLM 官方的解码器循环结构图，只看上半部分就能对上 26 + 2×28 + 24 = 106：物理存 78 层、中间 28 层跑两遍，文本嵌入、24 层 ViT 和输出头在外侧；下半部分是第二轮复用首轮 top-k 的细节。

看清图一的下半部分，就能明白为何不能把循环层简单写成“必然省多少显存、必然慢多少延迟”：

一方面，相比把 106 层拆成全独立权重，少存 28 层解码器参数确实能压低权重存储占用，同时每生成一个 <strong>Token（词元，大模型读写文字的最小切分单位）</strong>要在解码器侧多走一轮前向路径，这意味着它不是零成本的免费午餐。

另一方面，<strong>省存储与多计算的真实账本并不存在一刀切的“必然”结果</strong>。图一明确显示，GLM-5.4 在第二轮循环中并不重跑完整的 DSA 索引器，而是复用第一轮挑出的 top-k 位置，再与自身 128-token 滑窗 KV 在 512 维潜空间合并计算；再加上实际推理究竟卡在显存带宽还是算力、并发有多高、上下文有多长，都会直接改写延迟与吞吐表现。结构本身只是权衡起点，最终划不划算必须靠真实负载实测验证。

<h2 style="background:#0F4C81;color:#fff;text-align:center;padding:8px 12px;border-radius:4px;font-size:18px;">二、GLM-5.4 实证、许可与部署账：货在台面上，三件事要核清</h2>

12 月 23 日上线 Hugging Face 的 <strong>zai-org/GLM-5.4</strong>，给出了眼下可直接验货的样本。

先看硬规格。它采用 <strong>MoE（混合专家，总参数很大、每次推理只唤醒一小部分干活）</strong>结构，总参 <strong>754B</strong>、单步激活 <strong>约 32B</strong>——一句话分清两者：<strong>总参决定权重存储量级，激活是每 token 实际参与的计算量</strong>。此外，它支持 <strong>1M 上下文</strong>（百万级词元输入窗口）与 <strong>MXFP8</strong>（8 位低精度浮点压缩格式，用来压低存储与显存带宽压力）；主流推理引擎 <strong>vLLM</strong> 与 <strong>SGLang</strong> 在发布当日（day0）即提供支持。

真正准备落地前，有三笔硬账避不开：

<strong>第一笔是许可边界：开放权重、自定义许可，并非标准开源。</strong>Hugging Face 模型卡标注其许可为 <strong>other（自定义 GLM-5.4 License）</strong>，不同于 MIT 或 Apache 2.0 这类标准开源许可。核对官方仓库 LICENSE 第 2 条原文口径：若被许可方或其关联方运营 <strong>MaaS（模型即服务，指通过 API 等方式向第三方提供允许其对输入、参数或训练数据行使实质性控制的推理或微调服务；不含仅将模型嵌入终端产品特定功能/框架，或单纯转发他人托管模型请求）</strong> 业务，且被许可方及关联方在 <strong>任意连续 12 个月内被许可方与关联方合计收入超过 10 亿美元</strong>（或等值其他货币），则在使用本模型或其衍生作品进行任何商业用途之前，<strong>须通过 Z.AI 的安全审查</strong>（范围与方式由 Z.AI 合理确定）。大厂与云服务商评估接入前，合规审查要先算进日程。

<strong>第二笔是硬件门槛仍在集群级。</strong>解码器省下 28 层独立权重存储、MXFP8 也在减负，但总盘子仍是 754B。vLLM 参考测试跑在 <strong>12 卡 GB300</strong> 上，它面向的是专业算力集群，离轻量化单卡随手跑相去甚远。

<strong>第三笔是速度数字不能脱离条件照搬，必须按自家业务实测。</strong>vLLM 公布的 <strong>465 tok/s</strong> 是<strong>每用户速度（P90 词元间延迟的倒数）</strong>，必须连同限定一起读：<strong>12 卡 GB300、单会话、非正式、AgentX 口径、约 97% 前缀缓存命中、合成接受长度（评测里用模拟的投机解码每步接受词元长度估算加速，非真实回放实测）</strong>，不能误作总吞吐。下面图二就是 vLLM 这组非正式口径的原图，最右端 465.1 对应的是每用户速度，纵轴才是每卡吞吐，两者别看混。在自家硬件、真实并发与真实提示词分布上跑出数据之前，绝不能拿这组非正式单会话数字拍板集群预算。

<p style="text-align:center;"><img src="https://gcore.jsdelivr.net/gh/weiqiang612/gzh-tuchuang@main/2026-12-26-looped/fig2-agentx.png" alt="图二" style="width:100%;height:auto;display:block;margin:0 auto;" /></p>

图二是 vLLM 公布的 AgentX 非正式口径原图，横轴是 P90 每用户速度、纵轴是每卡吞吐，465 在最右端，只代表单会话交互速度。

<h2 style="background:#0F4C81;color:#fff;text-align:center;padding:8px 12px;border-radius:4px;font-size:18px;">三、Grok 4.8 自述边界：12 月 24 日 UTC 热帖很热闹，五件证据全缺席</h2>

转向 <strong>12 月 24 日 UTC（北京时间 25 日）</strong>马斯克在 X 平台的原帖，就能明白为何不能把 Grok 4.8 和 GLM-5.4 放进同一张对比表。

核对原话，马斯克只给了四句自述信号：自述 1.8T 循环版大幅超越 1.7T 非循环版（<strong>far outperformed</strong>），未公布具体指标；1.8T 正处于 <strong>RL（强化学习，模型通过反馈反复试错调优的后训练阶段）</strong>阶段，预计圣诞后不久至少发布 beta；并称 <strong>3.6T 循环模型已开始训练、约 20 天训练完成</strong>——注意，这句说的是<strong>训练完成时间，并非约 20 天后公开发布</strong>，训练跑完到后训练、评测与上线之间仍有变量。

比“说了什么”更关键的，是摆在明面上的<strong>五无验证缺口</strong>：<strong>无模型卡</strong>（架构边界与局限未公开）、<strong>无公开基准</strong>（“大幅超越”没写测什么、高多少）、<strong>无价格</strong>（计费与订阅额度未公布）、<strong>无确切日期</strong>（只给口头窗口）、<strong>无循环次数</strong>（解码器存几层、跑几轮、实际延迟怎么变全无交代）。

一边是权重和许可条款摊在 Hugging Face 任人拆检的 GLM-5.4，一边是门后只有掌门人 12 月 24 日 UTC 预告的 Grok 4.8。在 beta 与独立基准落地前，强行横比谁更强，等于拿可核账本去比预告片。

<h2 style="background:#0F4C81;color:#fff;text-align:center;padding:8px 12px;border-radius:4px;font-size:18px;">四、考据与信息边界：四处易传歪的细节单拎核清</h2>

把考据层和主叙事拆开，这里集中交代四处最容易被二手转述讲走样的边界：

<strong>第一，为什么 465 tok/s 的限定缺一不可。</strong>上述 12 卡 GB300 上的数字是<strong>每用户速度（P90 词元间延迟的倒数）</strong>，不是高并发总吞吐；出自 vLLM <strong>非正式 AgentX 口径</strong>，约 <strong>97% 前缀缓存命中</strong>，且采用<strong>合成接受长度</strong>（投机解码评测里预设模拟的每步接受词元数，非真实回放实测）。删掉任何一项只传“465 tok/s”，都会把特定单会话交互上限误读成通用生产吞吐。

<strong>第二，780GB 分片量级仅作二手参考。</strong>社区平台 dev.to 有二手记录提及 GLM-5.4 权重分片在约 <strong>780GB 量级</strong>，未经一手逐文件复核，仅作直观体量感参考，实际装机以官方仓库 zai-org/GLM-5.4 文件清单与推理框架文档为准。

<strong>第三，外围评测短板旁枝暂不作定论。</strong>社区讨论偶见提及 KingBench 或检索类短板，但尚缺一手完整对照数据，此处仅作考据留痕，不作结论展开。

<strong>第四，二手硬件规模传闻全数剔除。</strong>圣诞前后流传的 Grok 3.6T 硬件相关二手数字均缺一手核实，与当前决策无关，本文不采信、不替官方补前提。

<h2 style="background:#0F4C81;color:#fff;text-align:center;padding:8px 12px;border-radius:4px;font-size:18px;">五、落在手里怎么做：两类读者的判断清单</h2>

<strong>开发者与算力运维团队：</strong>可直接下载评估 GLM-5.4 开放权重，但先做两步功课——一是核对自定义 GLM-5.4 License，确认自身或关联方是否触及 MaaS 且任意连续 12 个月被许可方与关联方合计收入超 10 亿美元的安全审查门槛；二是别把“78 存 106 跑”当成必然红利或必然拖累，直接在 vLLM 或 SGLang 上用真实请求压测自家业务的显存占用、1M 上下文吞吐与真实延迟，绝不拿前述非正式单会话每用户速度 465 tok/s 数字定集群规模。

<strong>日常订阅与非部署用户：</strong>现在最稳妥的动作是按兵不动。别冲着 1.8T、far outperformed 或“3.6T 约 20 天训练完成”的预告提前买单、换订阅或干等。下一站盯两件事：圣诞后 Grok 4.8 beta 的公开实测，以及社区对 GLM-5.4 的独立复现。

架构可以循环复用，合规账、实测账和证据账跳过不了——等真机实测落地，再决定值不值得为它买单。

（AI 辅助；核实源：Hugging Face 官方仓库 zai-org/GLM-5.4 与 LICENSE、vLLM 官方解码器循环结构图与非正式公开口径、埃隆·马斯克 12 月 24 日 UTC X 平台原帖；780GB 分片量级标注为 dev.to 二手未一手核实参考；无亲测）

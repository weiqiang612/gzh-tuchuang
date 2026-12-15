用过旧版 AI 操作电脑的人，大概都被它的慢磨过脾气：下完指令干等好几秒，光标才挪一下，点错还得重来。

OpenAI 刚在 ChatGPT macOS 应用里上线 Skydive，做的仍是 AI 看屏点鼠敲键盘（业内称 computer use），但底层换了路数。先说判断：按 OpenAI 官方自测，它把看到新信息到点击的响应速度拉快了十几到二十几倍，桌面任务单次耗时从十来分钟压到约两分钟；代价同样扎眼——最快档只有 Pro 500 可用（Pro 100、Pro 200、Pro 500 为 Pro 的三个档位名），且与 ChatGPT Work、写代码工具 Codex 共用套餐内额度，即便把 Pro 500 整周套餐内额度全投最快档，日均也约 23 分钟。

<section style="background-color:#0f4c81;color:#ffffff;text-align:center;padding:14px 16px;margin:28px 0 18px;font-size:18px;font-weight:bold;line-height:1.6;border-radius:4px;">一、快了多少？自测数据与官方示例</section>

以下速度和耗时数据均来自 OpenAI 官方博客自测，尚待大规模独立复测。

对比同一模型 GPT-6.1 Terra 在 ChatGPT 原有电脑操作功能（Fast 档）上的表现，量的是看到新信息到点击的响应速度：Skydive 默认档（Default）快 17 倍，最快档（Fastest）快 26 倍。放到专门考 AI 真实桌面多步骤操作的公开评测 OSWorld 2.1 里，单任务耗时从约 11 分钟缩到约 2 分钟，官方称与旧版准确率相近；此外，OpenAI 还引述了人类单任务中位耗时约 1.6 小时作为背景参考。

除了直接代为点击和操作，OpenAI 官方博客还举了一个交互教学示例：教用户使用修图软件里的「图层蒙版」（局部遮挡或露出画面的功能）时，Skydive 可以在屏幕上直接圈出该点击的位置给用户看；如果觉得光标移动太快，还能手动调整鼠标速度。

官方也坦承局限：应用渲染或网页本身响应慢，会拖慢 Skydive；部分应用本身限制操作速度，AI 也跨不过去。

<section style="background-color:#0f4c81;color:#ffffff;text-align:center;padding:14px 16px;margin:28px 0 18px;font-size:18px;font-weight:bold;line-height:1.6;border-radius:4px;">二、点击响应为什么能大幅提速？截图循环改实时流</section>

同一个底层模型，点击响应怎么突然跨台阶？看官方机制对比图就很清楚（图一）。

![图一：官方机制对比图，Previous Models 截图循环 vs Skydive 实时音视频流](https://gcore.jsdelivr.net/gh/weiqiang612/gzh-tuchuang@main/skydive-20261215/official-filmstrip.jpg)

按官方实现说明，这次变化有三处：把截图循环改成实时流、优化了推理栈，并重做了连接电脑的软件。先看图一上半部分的「Previous Models」：旧版 computer use 展示的是串行截图循环——请求截图、传图给模型、模型输出动作、再截新图。

看图一下半部分的「Skydive」：流程改成并行轨道——桌面实时视频流（Live Video）持续喂给模型，语音模式下麦克风语音流（Live Audio）也实时传输，模型在音视频流不停传输的同时连续输出动作。

从「拍一张看一眼」变成「实时边看边听」，配合节奏也变了：你话还没说完，它就可能先迈出第一步；看到它点歪或临时改主意，可以中途直接给新指令，不必干等整轮跑完，不过最终能否顺利改过来，仍取决于实际执行结果。

背景一句交代：OpenAI 9 月已有云端常驻智能体 Dots，这次 Skydive 补的是实时本地桌面这一层。

<section style="background-color:#0f4c81;color:#ffffff;text-align:center;padding:14px 16px;margin:28px 0 18px;font-size:18px;font-weight:bold;line-height:1.6;border-radius:4px;">三、爽感背后的硬账单：最快档日均约 23 分钟</section>

交互变快之后，额度怎么算得按官方披露的计量口径看，不能直接拿底层音视频传输原理去猜扣费细则。算账前先盯紧两条规则：操作动作和麦克风监听都会耗额度；且与 ChatGPT Work 和写代码工具 Codex 共用套餐内额度。

看按 OpenAI 官方数据绘制的额度对照卡（图二），蓝条与橙条的反差一目了然。以下为各首发开放档位（Pro 100、Pro 200、Pro 500 为 Pro 的三个档位名）在「整周套餐内额度全部只花在 Skydive 上」前提下、按每周 7 天平摊的估算换算：

![图二：Skydive 额度时长对照卡](https://gcore.jsdelivr.net/gh/weiqiang612/gzh-tuchuang@main/skydive-20261215/skydive-fig-quota.jpg)

- Pro 100、Business Premium：每周 5 小时，日均约 43 分钟。
- Pro 200：每周 10 小时，日均约 1 小时 26 分钟。
- Pro 500：Default 默认档每周 25 小时（日均约 3 小时 34 分钟），或独享的 Fastest 最快档每周 2.7 小时（日均约 23 分钟）——这两个时长是同一份套餐内周额度的两种花法，不是叠加。

盯紧图二最短的那根橙条：同是 Pro 500，25 小时缩到 2.7 小时——按官方额度表全投估算反推，Fastest 耗额度约为 Default 的 9 倍（这是表内可估时长隐含的换算，并非官方承诺每个动作都按固定倍率扣量）。点击响应自测从 17 倍拉到 26 倍，按全投估算折算，时长代价十分陡峭。

再加上 ChatGPT Work 和 Codex 写代码也要分同一份套餐内额度，在我看来，单靠套餐内额度，Skydive 现阶段撑不起全天持续监听或持续执行；同样只是我的个人判断，更现实的用法或许是遇到跨软件重复活或陌生专业软件时开几分钟救急，用完及时关麦——不过关麦只停止监听计量，仍在执行的动作依旧会计量。

<section style="background-color:#0f4c81;color:#ffffff;text-align:center;padding:14px 16px;margin:28px 0 18px;font-size:18px;font-weight:bold;line-height:1.6;border-radius:4px;">四、刹车、隐私底线与使用门槛</section>

响应和动作变快之后，最怕乱点闯祸和泄露隐私。

操作刹车上，Skydive 内置实时安全检查，可拦截风险动作；执行发送消息、永久删除文件等某些操作前，会暂停几秒请你检查。控制权偏向人手优先：动一下鼠标可以接管指针并暂缓任务，但部分动作仍可能继续，而且停止移动鼠标后，Skydive 仍可能重新控制指针；要结束当前任务，可以点击停止按钮，或在一秒内连按两次 Esc——如果此时输入框里有闪烁光标，应直接点停止按钮，按 Esc 可能会清空草稿。

隐私边界要看清「常规不存、触发留痕」：官方声明屏幕画面和麦克风音频不存储，但触发安全审查时可能保留输入或口述的文字稿、屏幕文字摘要与动作记录。桌面上如果开着公司内部文档或私人聊天窗，开它之前最好先收干净。

准入门槛同样不低：macOS 首发逐步推送，首发正式名单未含常见的 Plus 档；Pro 首批排除欧洲经济区、英国和瑞士，Business Premium 席位在 ChatGPT 已开放地区逐步推送，Windows 及上述三地的 Pro 支持仍在推进中。对国内大多数读者而言，它眼下更多是前沿交互切片——就「边看边指挥」这类实时交互体验而言，我个人觉得它算跨过了一道门槛，但这还远不等于跨软件任务已经普遍可靠；算力成本何时降下来、真实复杂软件里稳不稳，才是下一道考题。

<section style="background-color:#0f4c81;color:#ffffff;text-align:center;padding:14px 16px;margin:28px 0 18px;font-size:18px;font-weight:bold;line-height:1.6;border-radius:4px;">五、延伸思路：给具身智能换个更快的「大脑」？</section>

跳出桌面，这套实时流架构也让我想到具身智能（AI 操控机器人的方向）。过去通用大模型当「大脑」，受限于高延迟：截图、上传、推理、下发的回合制，反应总慢一拍。Skydive 把反应延迟压低一个数量级（官方自测点击响应默认档快 17 倍），让「云端看画面出指令 + 本地控制器执行」的大小脑分层更可行——但这只是思路，不是结论。

发布当天已有社区实验：@10xmylife（海明Dev）12 月 15 日 16:55 在 X 发了段标着「SkyDive + General S0」的视频，聊天记录称用 sharpa 的 s0、zero shot（未经专门训练直接上手）把钉子立了起来。不过这仅为聊天截图转述，无公开技术说明，底层控制方式未核实。

门槛仍在：一是力控频率，抓握和平衡需要本地高频微调（高频本地闭环），云端替不了；二是算力成本，Pro 500 全投额度跑最快档一周约 2.7 小时，机器人长时间运转账算不过来。
如果一个能实时盯屏、还能中途听你给新指令的 AI 坐在电脑前，你最想先把哪件重复活丢给它？

（AI辅助，核实自OpenAI官方博客与帮助中心；具身实验引 X 帖 @10xmylife 聊天截图转述，未核实）

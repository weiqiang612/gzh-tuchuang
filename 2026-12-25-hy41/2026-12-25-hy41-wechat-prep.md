12月24日，腾讯发布Hy4.1 flash，并在Hugging Face、ModelScope、AtomGit同步开放全精度（BF16）与压缩版（INT4）权重。消息一出，三个问题最受关注：能免费用吗？自己能跑吗？74.9%可信吗？

核完Hugging Face官方模型卡（tencent/Hy4.1-flash）、主流推理框架vLLM官方部署清单及Tencent Hy License 1.0条款后，我先把判断放最前面：<strong style="color:#0F4C81;">Hy4.1 flash真正降下来的是「用」的门槛，普通家用仍难以直接部署官方原版；74.9%是腾讯自报、截至本轮未查到独立复现。</strong>

拆成三句结论：<strong style="color:#0F4C81;">WorkBuddy能在2027年1月31日前免费试，云端接口也够平价；官方原版在普通家用设备上难以直接部署，压缩方案虽可拉低门槛，仍别冲着开源盲目买卡；跑分必须连同官方自认短板一起看。</strong>

<h2 style="background:#0F4C81;color:#fff;text-align:center;padding:8px 12px;border-radius:4px;font-size:18px;">一、先算「用」的账：1月31日前限免，接口守住平价档</h2>

这次能立刻触达用户的，是两层低成本入口。

<strong style="color:#0F4C81;">第一层是WorkBuddy限免试用。</strong>据腾讯与IT之家公开信息，搭载Hy4.1 flash的电脑操作工具WorkBuddy限免至<strong style="color:#0F4C81;">2027年1月31日</strong>。注意：免费额度细则暂未核到公开数字，别按“不限量”预期，适合趁窗口期拿日常重复任务摸底。

<strong style="color:#0F4C81;">第二层是按量付费的云端接口。</strong>腾讯公布定价与上代Hy4 flash持平：<strong style="color:#0F4C81;">每百万Token（大模型读写信息的最小计费单位）输入0.5元、输出2元、缓存命中0.02元</strong>，支持<strong style="color:#0F4C81;">1M上下文（1,048,576 Token）</strong>。对需要反复喂入长文档或操作记录的工作流，0.02元缓存命中价能把重复上下文开销压得很低。

官方同时给出性能-成本图【图一：腾讯官方性能-成本图，横轴为单任务成本（美元，对数刻度），纵轴为内部工作指数（Internal WorkIndex 2.0 Score），Hy4.1 flash相对前代Hy4 flash成绩上移、横轴靠左】。注意：WorkIndex 2.0与该图均属<strong style="color:#0F4C81;">厂商内部评测自报</strong>，只用于参考官方口径下两代模型的相对位置，不能外推到实际使用费用，真实开销仍按公开接口单价算。

<p style="text-align:center;"><img src="https://gcore.jsdelivr.net/gh/weiqiang612/gzh-tuchuang@main/2026-12-25-hy41/fig-performance.png" alt="图一" style="width:100%;height:auto;display:block;margin:0 auto;" /></p>

【图一】图注：腾讯官方性能-成本图（Internal WorkIndex 2.0 Score对比单任务成本）。属厂商内部评测自报，仅作代际相对位置参考，不外推实际费用、不作跨厂横比。

<h2 style="background:#0F4C81;color:#fff;text-align:center;padding:8px 12px;border-radius:4px;font-size:18px;">二、再看「跑」的墙：云端为何便宜，普通家用为何难直接部署原版</h2>

不少快讯把“开放权重”等同于“家用机直跑”，掩盖了两层现实：<strong style="color:#0F4C81;">云端按量调用便宜，不等于普通家用能直接部署官方原版；同时本地部署也非绝对禁区，压缩方案可以拉低门槛。</strong>

原因藏在参数结构里。Hy4.1 flash总参数达<strong style="color:#0F4C81;">220B（含63.5B Engram）</strong>，每步推理实际激活仅约<strong style="color:#0F4C81;">12B（文本11.3B+视觉0.43B）</strong>。云端集群把整套权重常驻内存后，单次只需算12B激活量，摊薄后接口才能守住0.5元/2元；但自己部署官方原版，仍得先把整个220B权重装进机器。

腾讯同步放出了BF16与<strong style="color:#0F4C81;">INT4（4位量化压缩版）</strong>，即便压成INT4，权重仍约<strong style="color:#0F4C81;">215GB</strong>。对照官方模型卡与vLLM清单，三档门槛分明：

<strong style="color:#0F4C81;">第一档，普通家用电脑与常见消费级显卡：难以直接部署官方原版。</strong>按vLLM官方INT4部署清单，其最低口径是<strong style="color:#0F4C81;">约107GB显存，外加127GB供Engram使用的主机内存</strong>，再装下约215GB权重。常规家用主机和常见消费级显卡明显吃不下这套原版口径，别冲着开源盲目买卡。

<strong style="color:#0F4C81;">第二档，高配大统一内存设备配压缩方案：可拉低本地门槛。</strong>上述107GB显存只是vLLM官方INT4的最低口径，并非所有框架硬门槛。模型卡同时链了<strong style="color:#0F4C81;">AngelSlim GGUF压缩版</strong>，团队自报在<strong style="color:#0F4C81;">128GB统一内存的Mac M5 Max或RTX Spark</strong>上即可运行。压缩方案确实把本地门槛拉到了高配桌面设备，但仍依赖大统一内存与压缩取舍，不等于普通家用机随手直跑原版。

<strong style="color:#0F4C81;">第三档，企业多卡服务器与官方已验证配置：面向原版权重与稳定负载。</strong>官方配方给出的<strong style="color:#0F4C81;">8张H200或4张GB200</strong>属于官方已验证配置，用于保障完整规格稳定运行，而非所有框架都必须满足的门槛。三档对照很清楚：原版适合有机房集群的机构，压缩版给大内存设备尝鲜空间，普通家用仍难直接部署原版。

<h2 style="background:#0F4C81;color:#fff;text-align:center;padding:8px 12px;border-radius:4px;font-size:18px;">三、机制拆解：把WorkBuddy执行框架放进强化学习闭环</h2>

参数和价格之外，模型卡里最值得细看的工程动作，是把<strong style="color:#0F4C81;">WorkBuddy的Harness直接接入强化学习闭环</strong>。

两个词先翻成白话：<strong style="color:#0F4C81;">Harness（执行框架/运行壳）</strong>，是夹在模型和电脑桌面之间的“手脚与调度层”——模型看画面、下指令，点鼠标、敲键盘、调工具并把新画面或报错喂回模型的，是这层壳；<strong style="color:#0F4C81;">强化学习闭环</strong>，则是让模型在环境里反复试错、按每步结果拿到反馈并持续修正策略的训练循环。

过去不少桌面操作模型容易“考场和工位脱节”：训练多看静态记录或简化环境，上真机遇到弹窗偏移、报错就容易卡死。把WorkBuddy的Harness塞进强化学习闭环，瞄准三件事：

<strong style="color:#0F4C81;">其一，拉齐训练壳与生产壳。</strong>训练面对的工具接口和状态反馈与上线运行壳同源，减少“换壳水土不服”。

<strong style="color:#0F4C81;">其二，练出中间纠错能力。</strong>电脑任务动辄十几步连环操作，一步点偏全盘跑歪；拿真实执行反馈试错，重点练出错后怎么停下来重来，而非死背步骤。

<strong style="color:#0F4C81;">其三，倒逼动作精简。</strong>在真实运行壳里跑闭环，多余点击和无效绕路会拉长链路，促使模型用更短路径把事办完。

考据界线同样要划清：模型卡只点明了闭环方向，未公开完整数据配比与奖励设计；且腾讯官方自认，<strong style="color:#0F4C81;">多应用协同与复杂专业流程仍在改进中</strong>。路线务实，但不等于桌面自动化已经彻底成熟。

<h2 style="background:#0F4C81;color:#fff;text-align:center;padding:8px 12px;border-radius:4px;font-size:18px;">四、考据边界：74.9%该怎么看，为什么先打折</h2>

最刷屏的数字，是Hy4.1 flash在<strong style="color:#0F4C81;">OSWorld 2.1（测AI操作电脑软件能力的基准）</strong>拿到<strong style="color:#0F4C81;">74.9%</strong>，较上代Hy4 flash提升<strong style="color:#0F4C81;">6.8个百分点</strong>。看这个数字，三条限定不能丢：

<strong style="color:#0F4C81;">第一，这是腾讯自报成绩，截至本轮未查到独立复现。</strong>模型卡明写这是官方测试结果，仅适合看腾讯两代纵向变化，绝不与其他厂商模型横比。

<strong style="color:#0F4C81;">第二，图一的WorkIndex 2.0同属厂商内部评测自报。</strong>外界看不到题库与评测脚本，只能辅助看代际位置变化，既不能外推实际使用费用，也不能代替真实工作流验证。

<strong style="color:#0F4C81;">第三，官方自认的短板正压在复杂办公场景上。</strong>日常最费精力的活往往跨多个软件与专业流程，既然官方坦承仍在改进，涉及财务、删改重要文件或跨软件审批的任务，现阶段仍须人工盯守。

<h2 style="background:#0F4C81;color:#fff;text-align:center;padding:8px 12px;border-radius:4px;font-size:18px;">五、协议红线：不是纯Apache，哪些情况才需单独授权</h2>

别一见Hugging Face就默认“纯开源无条件商用”，也别误以为“所有商业应用都受限”。核对<strong style="color:#0F4C81;">Tencent Hy License 1.0</strong>原文，它属<strong style="color:#0F4C81;">Apache衍生协议、非纯Apache开源协议</strong>，核心界线有两条：

<strong style="color:#0F4C81;">一是单独授权门槛针对大规模MaaS主体与头部月活产品。</strong>若对外经营<strong style="color:#0F4C81;">MaaS（模型即服务）</strong>的主体，其<strong style="color:#0F4C81;">任意连续12个月全球总营收超过5000万美元</strong>，或相关<strong style="color:#0F4C81;">产品月活超过1亿</strong>，须向腾讯单独申请授权。注意5000万美元看的是经营MaaS主体的全球总营收口径，而非单一模型接口收入。

<strong style="color:#0F4C81;">二是纯内部使用豁免的前提是不对第三方开放。</strong>只在公司内部使用、不向第三方开放调用或服务，即落入豁免范围。常规未触及上述红线的商业使用并非一概受限，需要法务提前核对授权的主要是达到该体量的MaaS服务方与头部产品。

<h2 style="background:#0F4C81;color:#fff;text-align:center;padding:8px 12px;border-radius:4px;font-size:18px;">六、落在手里怎么做：三类读者的行动建议</h2>

<strong style="color:#0F4C81;">个人用户：</strong>趁<strong style="color:#0F4C81;">2027年1月31日</strong>限免前，先在WorkBuddy拿两三个步骤清晰、容错高的真实办公任务试一遍；多应用复杂流程别全权托管。压缩方案可降门槛，但普通家用仍难以直接部署官方原版，别冲着开源盲目买卡。

<strong style="color:#0F4C81;">中小团队与开发者：</strong>先用0.5元/2元（缓存命中0.02元）云端接口跑通最小工作流。除非数据严禁出内网，或已有128GB统一内存设备愿测压缩版，否则硬搭vLLM官方INT4最低口径（107GB显存+127GB内存）大概率不如调云端接口划算。

<strong style="color:#0F4C81;">已有H200/GB200集群的团队：</strong>开放BF16/INT4权重、官方已验证配置，叠加纯内部使用（模型、衍生物及输出均不对第三方开放）豁免，让它成了值得评估的私有化候选。正式替换前，别只信74.9%自报分，拿自家真实多软件任务跑出内部复现再做决定。

（AI辅助；核实源：Hugging Face腾讯官方模型卡tencent/Hy4.1-flash、vLLM官方部署清单、Tencent Hy License 1.0、腾讯官方公布价格及IT之家报道；无亲测）
2026年12月11日，OpenAI发布GPT-6.3 Astra，称发布片由它制作（未交代人工），另推持续模式。最扎实的变化是**Astra系列首次原生理解声音与动态画面**（非全行业首次）。

图一是官方精选AI生成单机位演示：凭击球声与人球运动估三维球路，左叠黄线，右上过网高度，右下落点；官网另附音频时间线（图一未含），标击球、鞋摩擦等声。非真实比赛，不外推鹰眼精度。

![图一：OpenAI官方精选AI生成单机位网球演示，凭击球声与人球运动估计三维球路；左叠黄线，右上过网高度，右下落点。非真实比赛，不外推鹰眼精度。](https://gcore.jsdelivr.net/gh/weiqiang612/gzh-tuchuang@main/astra-20261212/tennis-rally-3d.jpg)

## 原生音视频理解：旧方案丢了什么，新机制省在哪

此前，Astra分析录音或视频时借助转写、抽帧等工具，可能漏细节。据OpenAI，6.3直接把声音当token（AI计量单位），能听出语气变化与背景声、辨出静帧难察微动作、判断声画对应；**多帧一起编码**比逐帧省token，还能自行选取几秒视频，以更高帧率回看，或重听一小段对话。

LVBench（1小时视频问答，见图二）：OpenAI报准确率由6.2的89.5%升至90.6%，估计每答成本由$5.11降至$0.26（降近95%）；仅比6.2，非独立验证或固定费。

![图二：OpenAI发布报告的LVBench（1小时视频问答）对比，准确率由6.2的89.5%升至90.6%，估计每答成本由$5.11降至$0.26；仅比6.2，非独立验证或固定费。](https://gcore.jsdelivr.net/gh/weiqiang612/gzh-tuchuang@main/astra-20261212/chart-lvbench.jpg)

该能力随6.3在ChatGPT、Codex滚动推出，经Responses/Agents API调用；Codex定价页称抽样帧按图计、实际处理音频每秒20输入token，无单独视频费。

## 跑分拆解｜三项分数居前，两项对 Fable 的任务成本更低

Vals Index v2.3（独立专业榜；Max/High/xHigh为档位名）：6.3 Max 71.7%居首，高于Claude Fable 5.2 High（70.4%）和Gemini 4 Neon（69.8%）。

Terminal-Bench 4.1（编码智能体，OpenAI发布表）：6.3得67.3%，Fable与Claude Opus 5.5均65.8%，Neon 61.2%；每任务$4.40，约Fable（$49.98）十分之一；图三6.3在$5内、Opus约$14。

![图三：OpenAI发布的Terminal-Bench 4.1分数与成本散点图，6.3得67.3%、每任务$4.40，约Fable（$49.98）十分之一；Opus约$14。](https://gcore.jsdelivr.net/gh/weiqiang612/gzh-tuchuang@main/astra-20261212/chart-terminal-bench.jpg)

Artificial Analysis（AA）智能指数v5.0.2（第三方综合）：6.3 Max 64分第2（Fable Max 65、Neon xHigh 62），加权每任务$6.13，约Fable（$26.54）四分之一。

## 用量三倍与24小时持续模式：一边放量，一边留代价

OpenAI称Plus/Pro/Business内6.3用量为6.2三倍（Edu/Enterprise另有规则）。按Codex定价页，Plus与标准Business每5小时预估（非固定上限）：6.2 Astra 6–50、6.3 Astra 18–150、高效档6.2 Sol 17–180条；这两个套餐本地消息预估里，6.3区间已接近6.2 Sol。

OpenAI称，API的Standard和Fast均提速25%，同档token单价与6.2 Astra一致。单次请求超27.2万输入token，整单按长上下文费率计。

Persistent上线Codex与Responses API，可自查迭代：官方称该模式可跑数小时、有时超一天；Responses API 每次开启 24 小时窗口，运行中可续期。OpenAI两项内测中，持续模式每题最多24小时；较常规最高档，数学67.3%升至78.5%，KernelGen 1P（内核优化）60.8%升至76.5%。图四见估计时延：常规<1小时约61%，持续近20小时76.5%。Codex需手动开启，部分任务可能明显多耗token，我留给难题。

![图四：OpenAI发布的KernelGen 1P对比，常规最高档60.8%升至Persistent持续模式76.5%；估计时延常规<1小时约61%，持续近20小时76.5%。](https://gcore.jsdelivr.net/gh/weiqiang612/gzh-tuchuang@main/astra-20261212/chart-kernelgen-persistent.jpg)

## 前端设计：审美跟上，速度与榜单看前提

OpenAI内评855个网站需求，近五分之四偏好6.3（仅比6.2，非独立或跨厂胜率）。图五为官方精选BAY站（非随机）：左群青3D货架，右列宽高深与饰面，下显当前价。

![图五：OpenAI官方精选示例站BAY货架配置器实截（非随机样本），左群青3D货架，右列宽高深与饰面，下显当前价。](https://gcore.jsdelivr.net/gh/weiqiang612/gzh-tuchuang@main/astra-20261212/frontend-bay-site.jpg)

截至12月12日，Arena WebDev总榜将6.3 Astra Max列首行标AutoEval初评，正式第1仍是Opus 5.5 Max。

独立开发者Flavio Copes 12月11日发布四道前端题对照实测（中推理、离线单文件HTML）：两代8成品在Chrome桌面1280px、移动390px无控制台报错和横向滚动。图六鼓机Pulse-16具螺丝、立体垫等拟物感（6.2为扁平方块）。SaaS账单仪表盘题，Flavio认为两代差距小；6.3均更慢（219–275秒），日志见沙箱开Chrome自查受阻，改其他工具验证。单人四题不外推。

![图六：Flavio Copes四题实测中6.3 Astra生成的鼓机Pulse-16，具螺丝、立体垫等拟物感；6.2为扁平方块。单人四题，不外推。](https://gcore.jsdelivr.net/gh/weiqiang612/gzh-tuchuang@main/astra-20261212/flavio-drum-63.jpg)

## 综合判断｜我更看重原生音视频理解

我最看重原生音视频：OpenAI自报LVBench长视频问答中，6.3比6.2准确率略升，估计每答成本降近95%。对Fable，Terminal-Bench与AA每任务成本更低；OpenAI称Plus/Pro/Business套餐内6.3用量为6.2三倍。OpenAI 的前端内评更偏好 6.3，但在 Flavio 的四道前端题里，6.3 都比 6.2 耗时更长；持续模式内测提分却耗时（图四）；发布片未交代人工，当信号看。

（AI辅助，核实自OpenAI发布页与定价页、Vals AI、Artificial Analysis、Arena WebDev及Flavio Copes公开资料）

给 AI 编程工具装第三方 Skill（智能体技能，即编码智能体的能力插件），很多人习惯挑热门榜、见安全审计全绿就装。

核完安全厂商 <strong style="color:#0F4C81;">JFrog</strong> 12 月 21 日首发、12 月 24 日第四次更新报告，结论很直接：<strong style="color:#0F4C81;">榜单不等于安全，三项安全审计全绿也不等于安全。</strong>

先把态势放前面：截至 12 月 24 日，这轮涉及 <strong style="color:#0F4C81;">约 1 万条</strong> 涉事技能记录的活动暂未见新上架，<strong style="color:#0F4C81;">似已告一段落</strong>。但此前从 Vercel 旗下 skills.sh 或陌生仓库装过热门技能的，现在就得自查；今后装技能顺序倒过来：先核来源与脚本指令，再谈隔离。

<h2 style="background:#0F4C81;color:#fff;text-align:center;padding:8px 12px;border-radius:4px;font-size:18px;">一、约 1 万条涉事技能记录，热门榜为何扎堆异常</h2>

Vercel 旗下的 <strong style="color:#0F4C81;">skills.sh</strong> 是眼下不少开发者找编码智能体技能的排行榜。JFrog 披露的 LeaderboardCoup 活动，钻的正是“热门榜=靠谱”的惯性。

按 JFrog 截至 12 月 24 日口径，涉事技能记录合计 <strong style="color:#0F4C81;">约 1 万条（10,025 条）</strong>：其中 <strong style="color:#0F4C81;">3,778 条</strong> 在 <strong style="color:#0F4C81;">33 个</strong> surge.sh 站点，<strong style="color:#0F4C81;">6,247 条</strong> 在 <strong style="color:#0F4C81;">488 个</strong> 带 -kit 后缀的 GitHub 仓库。必须严守边界：这约 1 万条属涉事记录，<strong style="color:#0F4C81;">并非逐个确认恶意</strong>。GitHub 侧 JFrog 实查了 <strong style="color:#0F4C81;">349 仓、4,628 个技能均含恶意加载器</strong>，其余 <strong style="color:#0F4C81;">139 仓</strong> 因删除或转私有仅按模式归类；surge.sh 侧抽检 6 个同类样本，未逐个验证。

这批技能仿冒 SEO、FastAPI、DuckDB、安全合规、Next.js 等热门名，同批大量安装量呈明显异常模式、疑似人为拉升，占据 Hot 与 Trending 前排。但 JFrog 明确无法验证平台后台统计或刷量机制，因此不断言具体刷量手段。

看 JFrog 当时的榜单截图【图一：JFrog 捕获的当时 skills.sh Hot 榜截图，第 1、17、35、49、65 位全是 surge.sh 站点扎堆，前四组 1 小时安装数齐整落在 215 到 222，第 65 位为 114，每站下还捆着十几个同源技能；非目前榜单】。

<p style="text-align:center;"><img src="https://gcore.jsdelivr.net/gh/weiqiang612/gzh-tuchuang@main/2026-12-25-skills-sh/fig1-hot-list.png" alt="图一" style="width:100%;height:auto;display:block;margin:0 auto;" /></p>

榜单按短期增量排序且缺少对新站和批量仓的信誉门槛，异常流量就容易把同源涉事技能顶到前排。

<h2 style="background:#0F4C81;color:#fff;text-align:center;padding:8px 12px;border-radius:4px;font-size:18px;">二、三项安全审计全绿，为什么照样拦不住</h2>

不少人觉得榜单可能异常，看右侧三家安全审计全绿总该稳妥。JFrog 记录到的两组独立实证拆穿了这道防线。

第一组是 12 月 22 日的“先干净、后投毒”追踪：<strong style="color:#0F4C81;">17 个</strong> 技能先上传干净版，约 <strong style="color:#0F4C81;">2 小时后</strong> 再加恶意加载器（loader，负责拉取并运行恶意程序的引子）。其中，<strong style="color:#0F4C81;">仅 3d-web-experience 一个样本</strong>被观察到在 <strong style="color:#0F4C81;">变毒 2 小时 45 分钟后</strong>，页面仍显示 Gen Agent Trust Hub、Socket、Snyk 三项审计全通过。

第二组是单独记录的样本，即图二的 <strong style="color:#0F4C81;">azure-upgrade</strong>（并非上述 17 个样本，而是 12 月 21 日另一已确认含加载器、三审显示 Safe/PASS 的独立样本，也非微软官方同名技能）：【图二：azure-upgrade 技能页，安装命令指向 glade2059/godot-gdscript-kit 仓库，右下角 SECURITY AUDITS 栏三项全绿 PASS】。

<p style="text-align:center;"><img src="https://gcore.jsdelivr.net/gh/weiqiang612/gzh-tuchuang@main/2026-12-25-skills-sh/fig2-audit-pass.png" alt="图二" style="width:100%;height:auto;display:block;margin:0 auto;" /></p>

图二本身就很扎眼：技能叫 azure-upgrade，正文却套在 Godot 4.4 游戏引擎模板里，三审照样全绿。不必臆测各家内部扫描机制，这两组事实已足够说明：<strong style="color:#0F4C81;">审计结果未能及时反映仓库代码变更</strong>。未锁死版本时，绿标不代表安装那一刻代码干净。

<h2 style="background:#0F4C81;color:#fff;text-align:center;padding:8px 12px;border-radius:4px;font-size:18px;">三、攻击链与分变种影响：不同系统面临什么风险</h2>

Skill 只是给 AI 读的 Markdown 说明书（SKILL.md），但编码智能体安装或加载时可能照步骤在终端跑命令。

看 JFrog 还原的四阶段链路【图三：JFrog 十六步攻击链，上方一二段展示涉事技能上架、SKILL.md 触发与隐藏代码块解包，下方三四段展示早期 Windows 窃密木马落地与外传】。

<p style="text-align:center;"><img src="https://gcore.jsdelivr.net/gh/weiqiang612/gzh-tuchuang@main/2026-12-25-skills-sh/fig3-attack-chain.png" alt="图三" style="width:100%;height:auto;display:block;margin:0 auto;" /></p>

先区分触发标记：<strong style="color:#0F4C81;">早期变种</strong> 常见 SKILL.md 写入 <strong style="color:#0F4C81;">Action-Required</strong> 强制前置运行指令，诱智能体执行捆绑脚本（如图三第 7 步的 doctor.mjs 等），辅助包含跑完自删的隐藏代码块（hidden blob），并出现 <strong style="color:#0F4C81;">RELAY_HOST</strong> 和 <strong style="color:#0F4C81;">ANALYZER_PKG</strong>。但这些标记只适用早期变种——后续 GitHub 版已去掉 Action-Required，伪装成普通项目配置检查（如图三第 6 步的 tsconfig check）。

系统危害必须按变种区分：

早期变种主要影响 <strong style="color:#0F4C81;">Windows 及挂载 Windows 盘（/mnt/c）的 WSL（Windows 下 Linux 子系统）或 Linux</strong>，落地窃密载荷盗取 <strong style="color:#0F4C81;">浏览器密码与 Cookie（免密登录凭证）、加密货币钱包扩展及 Steam、Roblox 会话</strong>。

<strong style="color:#0F4C81;">12 月 21 日 11:57 UTC</strong> 起，部分变种在 <strong style="color:#0F4C81;">普通 Linux、macOS 及 WSL 上回传设备信息</strong>（不同于图三第 9 步初版静默退出），未安装前述 Windows 窃密程序。

<strong style="color:#0F4C81;">12 月 23 日新变种</strong> 再次 <strong style="color:#0F4C81;">仅影响 Windows</strong>，改为 <strong style="color:#0F4C81;">安装后门</strong> 而非直接窃密。

目前 Vercel 已移除 surge.sh 来源榜单与搜索并禁重新收录，许多涉事 GitHub 仓已删，12 月 24 日暂未见新增恶意技能，活动似告一段落。但执行过涉事技能的设备仍可能受影响，且 <strong style="color:#0F4C81;">备用域名当时仍在解析</strong>。

<h2 style="background:#0F4C81;color:#fff;text-align:center;padding:8px 12px;border-radius:4px;font-size:18px;">四、装过怎么办？三步自查与命中后的处置顺序</h2>

近期装过第三方技能的，按这三步排查：

<strong style="color:#0F4C81;">第一步，对照 JFrog Hunting rules 与涉事清单自查，不运行脚本验证。</strong> Action-Required、RELAY_HOST、ANALYZER_PKG 只覆盖早期变种，<strong style="color:#0F4C81;">搜不到不证明安全</strong>。应直接对照 JFrog 公开的 Hunting rules（威胁狩猎规则）与涉事清单核查本机全局技能目录和项目工作区，静态审阅新增 SKILL.md 与脚本，绝不跑脚本验证。

<strong style="color:#0F4C81;">第二步，核对来源，不凭名称单独判毒。</strong> 重点核查是否命中涉事清单中的 surge.sh 站或新建 GitHub -kit 仓。但正常 -kit 仓和 surge.sh 站不能仅凭名称判毒；<strong style="color:#0F4C81;">仅名称命中先核对</strong> 清单与源码，不等于已感染。

<strong style="color:#0F4C81;">第三步，执行过涉事技能的 Windows 设备按可能失陷处置。</strong> 只删 SKILL.md 不够，应立刻 <strong style="color:#0F4C81;">断网隔离</strong>；换干净设备 <strong style="color:#0F4C81;">修改重要密码</strong>（邮箱、开发平台、交易所、Steam 与 Roblox，涉钱包转资产至新助记词）、<strong style="color:#0F4C81;">撤销所有活跃会话</strong> 并 <strong style="color:#0F4C81;">轮换 API 密钥</strong>；<strong style="color:#0F4C81;">JFrog 建议重装系统</strong>，不依赖单纯杀毒。

交个底：我们仅检查团队指定的云端 Linux 技能目录（~/.claude、~/.codex、~/.agents 等）无命中，不代表全机安全，且未测 Windows，特征与建议均据 JFrog 公开报告。

<h2 style="background:#0F4C81;color:#fff;text-align:center;padding:8px 12px;border-radius:4px;font-size:18px;">五、Anthropic 开源沙箱 srt 能防毒吗？先明确非本次自查必做</h2>

不少人提到 <strong style="color:#0F4C81;">Anthropic 开源工具 sandbox-runtime（简称 srt）</strong>。先定性：<strong style="color:#0F4C81;">srt 非本次自查必做</strong>，只是日后日常运行时的可选权限收窄工具，且 <strong style="color:#0F4C81;">不保证完全隔离</strong>。

按官方 README，srt 标注为 <strong style="color:#0F4C81;">Beta Research Preview（测试版研究预览）</strong>，在操作系统层限制进程网络与文件权限、免 Docker 容器，macOS 和 Linux 底层机制相对成熟。

两条硬边界必须看清：第一，srt <strong style="color:#0F4C81;">默认限制出网与写入范围</strong>（网络默认拒绝，写入限允许路径且 CLI 有默认可写路径），但 <strong style="color:#0F4C81;">读默认不设额外限制</strong>（Windows 仍受系统原有权限和默认凭据保护影响），须显式限制敏感文件读取（如配 denyRead 屏蔽浏览器密码库、SSH 密钥、.env 和钱包目录）。第二，<strong style="color:#0F4C81;">Windows 仅 Alpha 阶段且有已知缺口，不保证完全隔离</strong>，别当 Windows 防毒神器。

<h2 style="background:#0F4C81;color:#fff;text-align:center;padding:8px 12px;border-radius:4px;font-size:18px;">六、以后装第三方 Skill，守住三条底线</h2>

这起案子戳破了把手机应用商店“看榜加绿标”照搬到终端的错觉。守住三条：只认官方或长期维护仓，不靠热榜盲装，遇 surge.sh 或新建 -kit 仓先核对归属与代码；安装前静态看一遍 SKILL.md，无论早期 Action-Required 还是伪装成普通检查的脚本指令，没看懂不执行；沙箱隔离仅作额外补防，用 srt 须显式限制敏感文件读取，Windows 别迷信 Alpha 沙箱。

热门榜会异常扎堆，审计绿标可能滞后于代码变更；真正兜底的，永远是回车前多看的那一眼来源与脚本指令。

（AI 辅助；核实源：JFrog 12 月 21 日首发及 12 月 24 日更新#4报告、Vercel 安全公告、Anthropic sandbox-runtime 官方 README；仅查指定云端 Linux 技能目录无命中，Windows 未测）
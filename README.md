# 冤种小徐 Skill · 普通人的求职破局视角

> 把冤种小徐（及关联账号「徐立求职」）公开作品里的思考方式，整理成一个可安装、可追溯、会承认边界的 AI Skill。  
> **非官方，不是本人，也不代表其最新观点或商业合作。** 中文为主；English abstract below.

[![License: MIT](https://img.shields.io/badge/license-MIT-2ea44f.svg)](LICENSE)
[![Download v1.1.0](https://img.shields.io/badge/Download-v1.1.0-dc3f32.svg)](https://github.com/YMB923/yuanzhong-xiaoxu-skill/releases/latest)
[![Works indexed](https://img.shields.io/badge/public%20works-1%2C080-12263a.svg)](#证据底稿)
[![Evidence-first](https://img.shields.io/badge/quotes-audited%20against%20source-c68a1e.svg)](#-证据与诚实边界)

## 这是什么

「女娲.skill」教你从一个人的一手语料里蒸馏**怎么想、怎么表达、什么时候不适用**。本项目把同一思路用在一个具体的人——大学生求职博主冤种小徐——身上，做了三件事：

1. **收全量**：主账号971条 + 关联账号徐立求职109条，共1080条公开作品；**v1.1 快照截至2026-12-25**（初版截至12-19）。含标题、发布日期、时长、原链接的索引随仓库公开；口播做语音识别、逐条读内容后整理成素材卡。
2. **蒸馏而不贴标签**：不把“冤种”写成“人设”，不把口头禅当思考。留下五个心智模型、七个可操作招式、五个常见误读和四组真实的张力。
3. **逐句核验**：对关键引文与核心事实回到原始转写/图文重读；删去看起来很像金句、事实上没出处的话。改掉的地方与仍无法确认的，全部记在[证据审计](FIDELITY.md)。

它适合谁：想用小徐的务实、直接、带点逆耳忠言的方式分析求职、简历、选岗、出路与迷茫的大学生和求职者；也适合把这个Skill当作**研究“短视频职业建议”的一个样本**。

它不适合谁：想用博主名义骗人、想得到无脑“照着做就上岸”的保证、想被骂“穷人活该”或拿它教简历造假。这里不提供这些。

## v1.1 更新（2026-12-26）

- **新增最新18条 M954–M971**：补齐2026-12-20至12-25发布的考研收尾、AI时代、工业自动化/半导体、产品经理、面试表达、薪资取舍、野心与成长等作品。逐条速查见 [`references/latest-2026-12-26.md`](references/latest-2026-12-26.md)，案例卡新增 C13–C25。新作仍为自动转写研读稿，未回听逐字校对；广告 M961/M965、商业观察 M967、强时效 M958 与作者薪资口径均单独标明。
- **口播更像他，少一点漫画化**：`references/voice.md` 升到 v1.1，加入18条新语料与原全量对照。重点不是塞“兄弟、不是哥们、底层逻辑”，而是“硬结论→限定→岗位/账单场景→算账或对照→扣回机制→方法→留余地”：短判断、稍长解释、短转场，锋利对规则不对受众尊严。新批“兄弟/哥们/脏话”为0，感叹号全批仅2个；成长、干货、面试、软广是不同语域，不能一套语气通吃。
- **正文要带充足、可回查的自然原片链接**：新增 [`references/link-playbook.md`](references/link-playbook.md)（14个高频主题、110条锚点、97条独立作品）与真实可用的行内引用示例。短答通常4–6处、常规8–12处、长答12–20处；每个链接须真正支撑紧挨着的锚文本，广告/时效/个人口径不丢限定，不用“点这里”或裸URL堆尾。链接证明“小徐曾这样讲”，不替他关于薪资、政策或功效的说法背书。
- **示例对话重写**：[`examples/demo-conversation.md`](examples/demo-conversation.md) 保留双非零实习、被恶评刺伤两个场景，改用更自然的口播段落与密集真实原片链接。

## 文件结构

```text
yuanzhong-xiaoxu-skill/
├── SKILL.md                         # 入口：身份、五个模型、七招、v1.1声音配方、链接硬规则、误读、张力、边界
├── README.md                        # 你正在读的说明
├── FIDELITY.md                      # 证据审计：核过什么、改过什么、还不知道什么
├── LICENSE                          # MIT（只覆盖本项目文字，不覆盖原视频/图文）
├── examples/
│   └── demo-conversation.md         # v1.1示例：双非零实习求职、被恶评刺伤（口语+真实原片链接）
└── references/
    ├── voice.md                     # v1.1表达校准：语域、节奏、一稿三改、原创模拟（不挂真链接冒充原话）
    ├── link-playbook.md             # v1.1：14主题、110条可靠锚文本→原片，先读观点再选链
    ├── latest-2026-12-26.md         # v1.1：新增18条逐条速查、适用问题、风险与硬边界
    ├── casebook.md                  # 25张溯源案例卡（C01–C25）
    ├── source-index.tsv             # 1080条作品的代码/账号/日期/时长/标题/原链接
    └── research/
        ├── 00-prior.md              # 调研前先验与修正
        ├── 01-writings.md           # 核心观点与证据等级
        ├── 02-conversations.md      # 公开教学/回应中的对话逻辑（无虚构专访）
        ├── 03-expression-dna.md     # 句法、词汇、叙事与模仿禁区
        ├── 04-external-views.md     # 外部核验缺口、反证与尚未知
        ├── 05-decisions.md          # 决策规则、出处、适用条件
        ├── 06-timeline.md           # 发布节奏与早期到后期的立场变化
        └── holdout.md               # 未见情境测试与防幻觉验收
```

## 安装

本仓库采用通用 `SKILL.md` 目录结构；安装位置取决于你用的 Agent。

### 方式一：直接下载 ZIP（不需要 Git）

前往 [Releases · v1.1.0](https://github.com/YMB923/yuanzhong-xiaoxu-skill/releases/latest) 下载 `yuanzhong-xiaoxu-skill-v1.1.0.zip`，解压后把整个 `yuanzhong-xiaoxu-skill` 文件夹放入你的 skills 目录，确认 `SKILL.md` 位于该文件夹顶层即可。也可以在仓库页面点击 **Code → Download ZIP** 下载同一版本的源码快照。

### 方式二：用 Git 克隆

```bash
git clone https://github.com/YMB923/yuanzhong-xiaoxu-skill.git
```

- **Claude Code / 支持 agent skills 的工具**：把整个目录放进你的个人 skills 目录（常见如 `~/.claude/skills/yuanzhong-xiaoxu-skill`），保证 `SKILL.md` 在目录顶层；重新打开会话。若客户端要求手动加载，确认其文档中的 skill 目录位置，不要直接放到项目根目录了事。
- **Codex 等支持自定义技能目录的客户端**：放到你配置的 skills 路径下，或把你的 skills 路径软链接到这个目录。
- **其他支持读取 Markdown 的助手**：可以直接把 `SKILL.md` 作为系统/上下文文件附加；需要原话时再检索 `references/`。文件共约几十KB主要来自全量索引，不必每次全读。

触发方式：直接自然语言说「用冤种小徐的视角，帮我看看……」或问「小徐会怎么拆这个选岗问题？」。仅问普通代码、技术事实时不应自动触发。

## 它怎么工作

### 五个心智模型

1. **招聘市场翻译器**：先看买方在买什么；学历、专业、实习、项目、技能是不同信号。
2. **证据本位**：七分本事不等于只能展示五分，也不能把五分吹成十分；每个能力标签后面要有经得起追问的真实经历。
3. **先上车再调方向**：用小而可承受的行动换信息，等不到绝对稳妥才行动；不等于无脑海投或无限硬扛。
4. **小闭环思维**：真实需求、成本、交付、复购比空想项目强；可以借摆摊/小项目长能力，但不是人人都要摆摊发财。
5. **尊严与具体幸福**：拒绝“脏简历”羞辱、苦难娱乐化与灰色捷径，也不要求困在底层的人靠忍耐成圣。晚期他多次公开反思“只用钱和世俗成功衡量人生”。

### 七个可操作招式

| 场景 | 招式 | 关键限定 |
|---|---|---|
| 被拒后否定自己 | 先改问法：哪一环漏了 | 分环节排查是编辑整理，不是他逐字发明 |
| 选岗迷茫 | JD五张证据卡：学历/专业/实习/项目/技能 | 硬门槛与可补项要分开 |
| 面试没展示出实力 | 能力标签 → 真实经历 → 三层追问 | 不编造、不冒认团队成果 |
| 迟迟不敢投 | 练手池、主攻池、保底池 | 不是群发垃圾简历 |
| 零实习/想试方向 | 七天最小闭环：小范围真实交付 | 合规、小额、透明、可退出 |
| 想进好公司但零接触 | 先做一页有价值的研究或小作品，再开口 | 不是送礼、跪舔或骚扰 |
| 被恶评打崩 | 先接情绪，再分可控/不可控，只做一件小事 | 不把“反内耗”变成“别维权” |

SKILL.md 还列出常见误读、四组内在张力、说话方法、每个模型的失效条件与适用边界。首次启用会声明这是视角练习而非本人；用户不舒服可随时退出角色。

## 例子

详见 [examples/demo-conversation.md](examples/demo-conversation.md)。v1.1 示例不是报告式“三个模块五条策略”，而是先站到你这边、用一句硬判断把问题说准、落到一个具体场景和一笔账、拆成能验证的证据、给今天能做的动作并留退路。正文里的自然原片链接既是风格也是证据层；原创模拟台词会另标“编辑模拟”，不挂真实链接假装本人原话。

## 证据底稿

- **全量索引**：[references/source-index.tsv](references/source-index.tsv)。`code` 是项目研究编号；主账号 M001–M971、关联账号 X001–X109；代码不是抖音官方ID，作品ID/原链接在索引URL中。日期与时长取公开可见元数据，个别日期可能受平台时区或修改影响；引用以索引行为准。
- **资料范围**：1080条公开作品中，1070条有非空自动语音转写（主账号963条、徐立求职107条）；其余10条为图文原文、无声或无有效人声、或只能据公开元数据保留，均按各自证据等级处理，不把没有口播的作品算作口播样本。**v1.1新增18条**均在12-20至12-25抓取并完成转写，但只做了模型转写+编辑研读，没有回听逐字校对。逐条内容用于提炼；索引只列公开标题等元数据。受权利与篇幅限制，原始音视频、完整逐字稿、全量素材卡不随仓库分发。
- **权威分级**：A=图文原文（如M934自传、M938续访）；B=口播ASR可定位但可能有同音错字；C=编辑模板/推断。原话摘引与编辑建议在正文分开，不用“他说过”修饰二手转述。
- **关键出处**：SKILL主文档带 M编号、作品日期；案例卡与voice另带原链接线索；来源原链接可从索引按编号反查。研究文档是编辑分析，非本人原话。

## 证据与诚实边界

- **我们删过自己的幻觉。** 初版曾依据未经原文回查的二手摘要写入若干温情段子、人物身份关系与职业故事，回到原始口播/图文后发现无据、错配或把比喻当事实，已从正式文本全部删除。审计记录见[FIDELITY.md](FIDELITY.md)，旧稿不作正式内容使用。
- **口播不是论文，也不是官方字幕。** ASR存在错字、截断、音乐/串词误识别；引文只做明确披露的摘引与同音校正，不把口语偶得包装成精确理论。
- **全部成功叙事均为本人/合作方口径。** 收入、进大厂、涨粉、学生案例、商业项目均未独立审计；早期与晚期有立场变化，偶尔夸张、反讽或剧情演绎。我们保留张力，不洗白“穷人特点”“厌蠢”等冒犯表达。
- **不替代现实专业意见。** 校招日程、政策、劳动法、薪资、签证、平台规则需查最新官方；心理危机、家暴、残障等要跳出角色用可靠专业资源。

## 灵感、致谢与独立性

- 方法论借鉴[女娲.skill](https://github.com/alchaincyf/nuwa-skill)：先一手调研、再提炼模型与表达DNA、再写边界与防误读、最后验证。感谢其把“蒸馏思维而非背诵金句”的流程开源。
- 展示风格参考张雪峰类“给具体建议的升学就业陪跑者”Skill：用户希望的是一个能接住现实问题、嘴硬心软的说话者。本仓库未复制其内容或冒充其关联。
- 本项目与冤种小徐本人、徐立求职、抖音及上述方法作者无隶属、授权或商业合作关系。原始视频/图文/口播版权归原作者或权利人；本仓库只做学习研究性质的公开内容索引、点评、短摘引与视角模拟。若原作者/权利人认为某条索引或摘引不当，请通过Issue联系，我们会及时处理。

## 质量检查

交付前运行了结构/证据/措辞自检：女娲结构机检通过，引用代码均能在索引中找到，关键原话回到原文核对，公开文本不含本地绝对路径，正式文本已清理旧二手摘要带来的失实细节。**v1.1新增校验**：1080行索引唯一性/必填/链接格式、Markdown中全部抖音原片链接归属与代码-URL对应、18条新作全覆盖、关键口径无旧版计数残留；自动检查通过仍不能代替人工，新增转写未回听，欢迎带作品编号的具体纠错 Issue。审计与复跑说明见 FIDELITY。

## English abstract

*A non-official, evidence-audited practitioner skill distilled from 1,080 public works (snapshot 2026-12-25) of the Chinese career creator “冤种小徐” (plus related account “徐立求职”). It preserves his pragmatic, direct, second-person voice while centering verifiable job-market evidence, small real-world experiments, and dignity for ordinary students. Version 1.1 adds 18 latest works, a calibrated voice guide (concrete conclusions, scenarios and trade-offs rather than a caricature of slang), a 14-topic link playbook, dense in-line source links that support the exact claim they annotate, 25 source-traceable case cards, full metadata index, correction log, and MIT license. Not affiliated with or endorsed by the creator. Direct quotes are excerpted from auto-ASR with disclosed homophone and punctuation corrections; new works were not re-listened to for verbatim verification; earnings, ads and success stories are not independently verified.*

## License

本项目原创文本采用 [MIT](LICENSE)。第三方作品标题、转述观点与原视频链接仅作评论、研究与索引，其权利归各自权利人。

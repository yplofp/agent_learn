# 剪映 MCP 研究报告与 Agent 基础

核验日期为 2026 年 12 月 12 日（北京时间）。技术基线为 `@capcut/jianying-mcp@0.8.111` 和 `Desktop/learn/剪映MCP研究资料包`。本文核验了公开制品和文档，剪映实际编辑、计费、播放和多宿主兼容性仍需运行验证。

## 结论

1. **“豆包工作先独家接入，后来可供第三方 Agent 接入”基本成立。** 11 月 27 日发布的是豆包工作电脑端的官方插件入口。现在剪映官网已公开面向通用 Agent 客户端的本地 STDIO 安装指南，且有第三方宿主使用同一连接器的公开记录。公开资料未给出通用指南的首次上线时间、独家结束日或全量兼容名单。 [11 月 27 日发布报道](https://www.ithome.com/1/033/208.htm) · [剪映官方安装指南](https://jianying.com/jianying-pc-mcp.md) · [DeepSeek Harness 社区适配](https://github.com/EastMG/dsh-jianying-mcp)
2. **插件把创作目标交给剪映内部的领域 Agent。** 外部 Agent 负责理解意图、选择工程和工作区、传素材、跟进任务以及交付。剪映内部 Agent 负责把目标落实到镜头、轨道、字幕或画布。连接器给外部宿主的是一套业务工作流，共有 30 个工具和 4 个卡片资源。
3. **工作成果有三种形态。** 可编辑的工程是可持续修改的工作状态，对话卡片提供预览和交互，正式导出才产生可交付的本地文件。三者有各自的入口和验收条件。

## 一、桌面资料是什么，怎样采集

### 文件索引与证据价值

| 本地材料 | 采集或整理方式 | 可以回答的问题 |
|---|---|---|
| [00-总索引.md](</Users/mufan/Desktop/learn/剪映MCP研究资料包/00-总索引.md>) | 研究者编写的导读和设计总结 | 资料怎么读，案例对自研剪辑产品的参考点 |
| [剪映MCP-catalog.json](</Users/mufan/Desktop/learn/剪映MCP研究资料包/剪映MCP-catalog.json>) | 从固定版本 npm 包提取 `runtime/mcp-catalog.json` | 服务名称、声明的协议版本、instructions、30 个工具、4 个资源和资源模板 |
| [逐工具 JSON 索引](</Users/mufan/Desktop/learn/剪映MCP研究资料包/剪映MCP-工具定义/00-索引.md>) 和 [工具目录参考](</Users/mufan/Desktop/learn/剪映MCP研究资料包/剪映MCP-工具目录参考.md>) | 将同一个 catalog 拆成 30 份对象，再整理为中文参数表 | 参数、必填项、互斥分支、权限提示和模型应读的工具说明。二者共用一份原始证据 |
| [剪映MCP方案解析.md](</Users/mufan/Desktop/learn/剪映MCP研究资料包/剪映MCP方案解析.md>) | 综合读安装指南、npm 包、工具定义和 Skill | 产品如何分发，任务怎样编排，预览卡片和交付链路为何如此设计 |
| [剪映MCP-代码全解析.md](</Users/mufan/Desktop/learn/剪映MCP研究资料包/剪映MCP-代码全解析.md>) | 解包已发布的 JS/MJS 和 HTML，利用打包保留的路径注释、导出符号、常量和分支还原职责 | STDIO 入口、共享后端、浏览器网关、原生桥、版本匹配、日志和进程生存周期 |
| [剪映 Skill 原包与索引](</Users/mufan/Desktop/learn/剪映MCP研究资料包/剪映Skill-jianying-create/00-索引.md>) | 从安装指南指向的 CDN 下载 zip，保留原包并解压 | 外层 Agent 何时用剪映、走哪个工作区、怎样等任务、何时问人、怎样预览交付 |
| [MCP Apps 规范原文](</Users/mufan/Desktop/learn/剪映MCP研究资料包/MCPApps-规范原文-2026-01-26.mdx>) 和 [规范摘要](</Users/mufan/Desktop/learn/剪映MCP研究资料包/MCPApps-官方规范摘要.md>) | 复制官方 ext-apps 的版本化规范，再撰写解读 | HTML 卡片标准、iframe 消息、能力协商、可见性、沙箱，以及剪映自定义业务字段 |

### 本次如何复核

- **npm 制品。** 我从 registry 重新取回 `0.8.111` 的 tarball，计算 SHA-512 并与发布元数据中的 integrity 比对。压缩包 1,041,064 字节，35 个文件。包内 catalog 与本地 catalog 逐字节相等，30 个拆分 JSON 与对应工具对象逐项相等。目录确认 30 个工具、4 个 `ui://` 资源，服务标识为 `jianying-hub-mcp`。 [npm Registry 元数据](https://registry.npmjs.org/@capcut%2Fjianying-mcp) · [固定版本制品](https://registry.npmjs.org/@capcut/jianying-mcp/-/jianying-mcp-0.8.111.tgz)
- **Skill 与规范。** CDN 下载的 zip 与本地原包逐字节相等，解压得到的 9 个文件与本地副本全部相等。9 个文件包括 1 份主说明、6 份参考和 2 张图片。上游 `2026-01-26` 的 MCP Apps 规范与本地 MDX 也逐字节相等。 [Skill 原包](https://lf3-beecdn.bytetos.com/obj/ies-fe-bee-upload/bee_prod/biz_1090/tos_37b029b13838f4196acab15b060f9133.zip) · [MCP Apps 规范](https://github.com/modelcontextprotocol/ext-apps/blob/main/specification/2026-01-26/apps.mdx)
- **安装指南。** 本地报告引用的正文可从 `jianying.com` 原域名取得。带 `www` 的版本会跳到首页。指南把配置写入、Skill 加载、MCP 握手、只读列草稿列为四项独立验收，空草稿列表也可以是成功。 [剪映官方安装指南](https://jianying.com/jianying-pc-mcp.md)

### 如何理解材料里的“实测”

这里可复核的核心证据是**制品、规范和静态源码分析**。可以确定接口形状、工具说明、代码中存在的转发、预览、状态和版本处理。资料包未附完整的原生客户端源码、抓包、测试原始录像或跨宿主实测矩阵，因此无法据此确定内部模型及逐帧编辑算法、全部素材的数据去向、商用权益，或每个工具在不同账号上的效果。

原研究中有几处应收紧的判断。

| 原材料中的判断 | 按现有证据应怎样理解 |
|---|---|
| “真正干活只有一个入口” | 自然语言任务集中在一套交接机制，外部有新建并提交、打开并提交、独立续聊等多个入口。还有单独的导出、工程管理和节点查询能力 |
| “全机只有一个后端”“每个聊天一定新建一个 STDIO 子进程” | 包内有宿主作用域划分、共享后端 owner 选举、交接和保活机制。子进程何时启动与复用由宿主实现决定，作用域需结合配置理解 |
| “所有数据都留本机” | STDIO 连接器、原生桥与默认预览链路是本机路径。生成、诊断、登录及素材处理是否联网，要看实际功能和运行证据。Skill 首次告知也明确涉及任务、素材与必要账号和设备信息 |
| “卡片点击模型伪造不了” | `visibility: ["app"]` 规范了宿主如何限制工具可见性。用户授权的可信度还依赖宿主转发策略与服务端对原任务、交互版本、来源的校验。剪映也存在核对后回传用户聊天确认的 `respond_interaction` 路径 |
| “协议层完全符合标准” | 观测到的字段与 MCP Apps 规范相符，部署兼容性需经过实际交互和一致性测试。纯文本可完成的工作和依赖卡片的环节需要分别验证 |
| “工具注解决定访问权限” | 注解表达副作用倾向，可供宿主安排提示和审批。权限仍取决于宿主、连接器和原生端的真实检查。上下文体积和耗时也应使用目标模型和宿主实测 |

## 二、发布与开放的时间线

| 时间 | 已核实事件 | 如何解读 |
|---|---|---|
| 2026-09-21 | 剪映发布专业版的剪映助手、Hub 及移动端小映。专业版助手面向素材整理、口播删减、字幕纠错、包装，发布资料还提到自定义 Skills | 这是剪映产品自身的 Agent，早于豆包工作面向用户的外接插件。 [新华网发布报道](https://www2.xinhuanet.com/tech/20260921/6742f6c1f32f41d4918105bc686fe907/c.html) |
| 2026-11-03 至 11-26 | registry 元数据记载 npm 包在 11 月 3 日创建，`0.8.81` 在 11 月 24 日发布，`0.8.85` 在 11 月 26 日发布 | npm 时间说明连接器制品已经存在。公开上架渠道、功能开放和兼容承诺仍要各自核对。 [npm Registry](https://registry.npmjs.org/@capcut%2Fjianying-mcp) |
| 2026-11-27 | 豆包宣布豆包工作电脑端独家接入剪映官方插件，入口在其插件栏，支持一句话剪辑、继续对话修改、打开多轨草稿及联动 Hub | “独家”有证据指向当时宣传的内置官方接入。 [IT之家发布报道](https://www.ithome.com/1/033/208.htm) |
| 2026-12-11 20:53 | `0.8.111` 发布。12 月 12 日查询时 registry 的 `latest` 为该版本 | 这给桌面资料包提供了可重现的版本。`latest` 会随发布改变。 [npm Registry](https://registry.npmjs.org/@capcut%2Fjianying-mcp) |
| 截至 2026-12-12 | 官网已提供通用 Agent 接入指南，允许通过宿主的公开管理入口注册本地 STDIO。第三方 DeepSeek Harness 适配声明已用 `0.8.85` 验证列草稿、打开工程、多轨字幕写入和视频导出 | 第三方技术接入有直接证据。该社区记录仅覆盖它测试的版本和功能。未查到通用指南的准确首发日期。 [剪映安装指南](https://jianying.com/jianying-pc-mcp.md) · [适配仓库及测试说明](https://github.com/EastMG/dsh-jianying-mcp) |

**判断一个 Agent 能不能用剪映，需要核对五项。** 它能否在剪映所在的同一台电脑运行本地进程，能否协商兼容的 MCP 版本，是否能加载本地 Skill 或提供等价编排，是否能渲染与转发 MCP Apps 卡片，以及剪映客户端、账号和具体功能是否就绪。当前指南覆盖 macOS Intel、Apple Silicon 和 Windows x64，Node.js 要求 ≥ 18.17.0。资料内 Skill 以 11.9.1 为部分流程的客户端门槛，实际操作以当前连接器和原生回执为准。云端宿主的 `127.0.0.1` 最终解析到它自己的机器。 [剪映安装指南](https://jianying.com/jianying-pc-mcp.md) · [MCP 扩展支持矩阵](https://modelcontextprotocol.io/extensions/client-matrix)

### 公开项目有哪些，分别接在哪一层

| 项目 | 机制 | 研究价值 |
|---|---|---|
| [EastMG/dsh-jianying-mcp](https://github.com/EastMG/dsh-jianying-mcp) | DeepSeek Harness 的接入包装，依赖官方 npm 连接器并配自己的 Skill | 验证外部宿主可以复用官方连接器，观察怎样定制提示和适配宿主 |
| [Angelo236/jianying-draft-mcp](https://github.com/Angelo236/jianying-draft-mcp) | 本地 MCP 接收结构化剪辑计划，生成可编辑剪映草稿 | 适合对照“外部 Agent 产出剪辑计划，服务生成工程”的路线 |
| [Ppppan9/jianying-mcp](https://github.com/Ppppan9/jianying-mcp) | 按社区研究的草稿结构生成工程，提供 Node 库、MCP 和 MiniMax Code 插件入口 | 观察结构化草稿的建模、版本依赖和插件封装 |
| [sun-guannan/VectCutAPI](https://github.com/sun-guannan/VectCutAPI) | 提供 API 和 MCP 的程序化草稿生产路线 | 对照细粒度工程操作、批处理与服务化架构 |
| [qingpingwang/capcut-agent](https://github.com/qingpingwang/capcut-agent) | LangGraph + Flask 管理对话和素材，规划剪辑，生成草稿并同步到 macOS 剪映目录 | 学习外部 Agent 自己做规划的实现，与剪映内部规划对照 |

官方 npm 包可下载和读构建产物。其 LICENSE 保留字节跳动及关联方权利，第三方依赖另列许可证。官方连接器的公开分发、MCP 开放标准、社区仓库的开源许可，是三个独立事实。 [npm Registry](https://registry.npmjs.org/@capcut%2Fjianying-mcp) · [固定版本制品及 LICENSE](https://registry.npmjs.org/@capcut/jianying-mcp/-/jianying-mcp-0.8.111.tgz)

## 三、剪映插件的组成与能力

### 从用户的一句话到时间线

```mermaid
flowchart LR
    U["用户"] --> H["外部 Agent 宿主<br/>模型、权限、会话与工具执行"]
    K["jianying-create Skill<br/>路由、交接、等待与确认"] --> H
    H -->|"MCP / STDIO"| C["本机 Node 连接器<br/>协议入口与共享后端"]
    C -->|"环回原生桥"| N["剪映专业版<br/>多轨 Editor / Hub"]
    N --> A["剪映领域 Agent 与原生编辑、渲染"]
    A --> O["可编辑草稿 / 导出文件"]
    C -->|"MCP Apps 资源与工具结果"| H
    N -->|"预览媒体，适用环境下走 WebRTC"| H
```

1. **分发**。安装指南引导宿主登记一个本机 STDIO 服务。npm 提供可启动的连接器，CDN 提供可独立更新的工作流 Skill，客户端负责真正的剪辑和工程。
2. **连接器**。入口承接 JSON-RPC 与 catalog，背后有共享后端、HTTP/WS 网关、卡片资源和原生桥。静态 catalog 可先完成工具发现，业务调用才检验原生桥和剪映状态。源码里的本地 MCP HTTP 和浏览器网关默认口分别是 19876 和 19877，有退让逻辑。原生桥有自己的一套发现、握手和版本检查。三条链路具有不同职责。
3. **剪映端**。按 `kind` 区分多轨编辑和 Hub。连接器传递任务目标、会话上下文和素材位置。专业操作由剪映端进一步编排和执行。代码能定位原生接口调用和预览输出路径，内部模型、规划算法和部分传输细节仍待实际验证。
4. **宿主界面**。卡片展示、播放、用户问卷、权限和商业权益交互可以留在聊天里。WebRTC 在适用场景中把当前预览轨道送给卡片。包内还能看到受限的 MP4 分块路径。正式导出走另一条原生管线并生成文件。

### 30 个工具覆盖什么

| 能力 | 代表工具 | 结果和限制 |
|---|---|---|
| 安装、就绪和支持 | `get_jianying_installation`、`get_jianying_state`、`install_jianying`、安装/更新卡、`get_deeplink` | 区分安装、运行、兼容、登录和工作区状态。部分状态调用可能唤起客户端 |
| 工程与画布 | `list_projects`、`create_project`、`open_project`、`find_nodes` | 查分页草稿、建空工程、打开工程、在已选 Hub 画布查节点。Hub 的项目 ID、工作区 ID、节点 ID 和视频 ID 各有用途 |
| 创作委托和任务生命周期 | `create_and_submit_task`、`open_and_submit_task`、`resume_open_and_submit_task`、`submit_task`、`get_task`、`cancel_task` | 新建或打开并制作、在原工程续改、查进展、停任务。Hub 组合入口有打开画布与恢复提交两个阶段 |
| 会话与桌面协作 | `get_agent_sessions`、`switch_agent_session`、`set_assistant`、`set_editor_window_layout` | 按宿主对话绑定原生会话，控制助手面板、窗口布局。续改前恢复绑定并读取最新上下文 |
| 预览、导出、产物 | `preview_video`、`export_video`、`preview_export_artifact`，以及卡片播放和动作工具 | 工程或成片预览，设置分辨率、格式、帧率并正式导出。多轨还可按请求交付音频、GIF、字幕等组件。具体支持受工作区和客户端限制 |
| 问询、授权和积分 | `show_task_interaction`、`respond_interaction`、`interaction_card_action`、`get_jianying_login_state`、`claim_invite_reward` | 问卷、口播稿与音色、积分、Hub 生成、单次操作权限等交互。账号登录、充值与系统授权由用户在相应界面完成 |

完整工具和参数见 [逐工具 JSON 索引](</Users/mufan/Desktop/learn/剪映MCP研究资料包/剪映MCP-工具定义/00-索引.md>)。

**多轨 Editor** 适合已有素材的粗剪、去口误、去停顿、字幕识别与纠错、包装、Vlog、解说、切片或改版。Skill 参考还列出剪段、顺次移动、调音量、变速、转场、按稿粗剪等原生能力。像 `split_segment` 和 `update_text_param` 是剪映内层工具的例子，外层提交的是目标和约束。素材条件、版本和权益影响可用性。 [多轨任务菜单](</Users/mufan/Desktop/learn/剪映MCP研究资料包/剪映Skill-jianying-create/jianying-create/references/routing-and-recipes.md:24>)

**Hub** 是无限画布创作路径，适合剧本和分镜进一步制作、角色和场景资产组、程序化动画与数据可视化、营销片或故事片，以及需要 AI 图像或视频生成的任务。用户明确指定工作区时优先遵从，并保留本对话已有的工程绑定。部分 Hub 功能有开通、页面上下文和用户确认门槛。 [场景路由](</Users/mufan/Desktop/learn/剪映MCP研究资料包/剪映Skill-jianying-create/jianying-create/references/routing-and-recipes.md>) · [Hub 权限和续接](</Users/mufan/Desktop/learn/剪映MCP研究资料包/剪映Skill-jianying-create/jianying-create/references/session-and-window.md>)

**Skill 的六篇参考**按任务阶段展开。路由篇解释意图消歧、素材分批和原生能力，交互篇定义各类确认和等待，会话篇处理工程绑定与切换，预览导出篇处理播放、格式、快照与产物交付，安装篇处理版本、升级和反馈，安全篇说明数据隔离、用户授权及 AI 标识要求。主文件集中处理触发条件、本机执行、路由和状态优先级。单批最多 10 个本机素材路径，任务文本少于 3000 字符。超出素材数量时按参考文件串行导入，并确认原会话可复用素材。 [Skill 主文件](</Users/mufan/Desktop/learn/剪映MCP研究资料包/剪映Skill-jianying-create/jianying-create/SKILL.md>) · [六篇参考导读](</Users/mufan/Desktop/learn/剪映MCP研究资料包/剪映Skill-jianying-create/00-索引.md>)

## 四、Agent 与 MCP 从底层讲起

### 1. 模型、Agent、运行时

**模型负责推断。** 给模型用户目标、历史消息和可用工具的说明，它能生成文字，或输出结构化的工具名称与参数。调用的执行权在运行时。**Agent 是持续闭环**，其中运行时管理上下文、工具、权限、预算、持久化与停止条件，模型在关键节点理解信息并选下一步。

典型循环是 `目标 → 选择动作 → 宿主校验并执行 → 读取实际结果 → 修正或继续 → 验收`。固定顺序由程序编排的部分可称工作流。模型按观察动态决定下一步的部分更像 Agent。剪映外层的意图选择和结果反馈可以由模型完成，登录、审批、等待间隔和重试条件则适合由可审计的状态机约束。 [Anthropic《Building Effective Agents》](https://www.anthropic.com/engineering/building-effective-agents?slug=helpful-honest-harmless-ai)

剪映案例有两个推断与执行层次。外部 Agent 把“剪掉这些口误、做 9:16 并保留可编辑字幕”变成一次有边界的委托，剪映 Agent 再决定如何转写、定位时间段、调整轨道及回读结果。剪辑实现可组合普通代码、专业工具和模型。外部宿主通过任务回执观察进展，公开材料的观察范围止于该接口。

| 术语 | 职责 | 剪映里的对应物 |
|---|---|---|
| 原生业务 API | 对编辑器、工程、播放器、导出器做实际操作 | 连接器与剪映客户端之间的桥和原生方法 |
| 模型工具调用 / Function Calling | 模型 API 把动作表达为结构化名称和参数 | 宿主让模型选 `list_projects` 和 `query` |
| MCP | 宿主到服务之间的发现、调用、内容和扩展协议 | 宿主把选择编码为 `tools/call`，连接器返回结果 |
| Agent Skill | 可复用的约定、规则、参考材料和可选脚本。由宿主按需加载 | `jianying-create` 把“有现有素材就走 Editor，Hub 打开画布后再续接”讲给 Agent |
| 插件 | 产品分发与集成单位，可能包含配置、连接器、Skill 和 UI | 豆包工作里的剪映入口，以及官网提供的手动接入组合 |
| MCP Apps | 让服务给宿主提供交互 UI 的 MCP 官方扩展 | 内嵌播放器、任务确认、导出产物组件 |
| A2A | 通用的 Agent 间发现、交互与委托协议 | 剪映案例虽有 Agent 委托 Agent 的语义，观察到的接缝是 MCP 工具和厂商自有任务接口 |

Agent Skills 规范定义本地目录、`SKILL.md` 和可选参考文件。宿主通常先看到名称和描述，匹配后才加载详细内容，并按需取参考。现在 MCP 也有独立的 Skills over MCP 扩展，用于发现和读取 Skill。本案例的官方安装流程使用 CDN zip 和宿主本地 Skill 目录。 [Agent Skills 规范](https://agentskills.io/specification) · [Skills over MCP](https://modelcontextprotocol.io/extensions/skills/overview) · [A2A 与 MCP](https://github.com/a2aproject/A2A/blob/main/docs/topics/a2a-and-mcp.md)

### 2. MCP 的三方与三类能力

**Host** 是用户面对的宿主应用，管理模型会话、授权、工具列表、网络与界面。**Client** 是宿主中的协议连接实例，负责与一个 MCP Server 交换消息。**Server** 发布某个领域的能力，可运行在本机或远端。一个宿主可以同时管理多个 client，例如用一个服务查素材信息，用另一个服务操作剪映。 [MCP 架构](https://modelcontextprotocol.io/specification/2026-07-28/architecture)

| 服务端原语 | 常用方法 | 使用方式 |
|---|---|---|
| Tools | `tools/list`、`tools/call` | 由宿主选择并执行，常由模型提出调用。剪映把列草稿、提交和导出表达为工具 |
| Resources | `resources/list`、`resources/read` | 服务通过 URI 提供文件、数据和模板。剪映用它交付卡片 HTML |
| Prompts | `prompts/list`、`prompts/get` | 服务发布可供用户或宿主选用的参数化提示。这个 catalog 声明的是工具和资源，配套 Skill 随 zip 安装 |

新版还支持多轮输入请求、订阅通知及独立扩展。旧版客户端功能常见术语有 roots、sampling、elicitation，分别涉及目录边界、调用模型和向用户取输入。2026-07-28 版修改了输入的交互模式，并标记部分旧功能弃用。实现时以双方协商版本与声明能力为准。 [MCP 基础协议](https://modelcontextprotocol.io/specification/2026-07-28/basic)

### 3. JSON-RPC、传输和版本

JSON-RPC 2.0 定义请求的 `id`、`method`、`params` 和响应里的 `result` 或 `error`。请求 ID 把回包与本次网络请求对上，无 `id` 的通知无需响应。STDIO 或 HTTP 决定这些消息怎么到达对端。一个与剪映旧版握手兼容的示意如下。

```json
{
  "jsonrpc": "2.0",
  "id": 7,
  "method": "tools/call",
  "params": {
    "name": "list_projects",
    "arguments": { "query": "口播", "kind": "editor", "pageSize": 5 }
  }
}
```

- **STDIO。** 桌面宿主按配置启动进程，经 stdin/stdout 交换协议消息。stdout 保持为协议通道，日志走 stderr 或日志文件。子进程拥有运行账号授予的权限。剪映的安装指南采用此入口，`npx` 负责选择、缓存和启动 npm 包。
- **Streamable HTTP。** 独立进程暴露 HTTP MCP 端点。请求用 JSON-RPC，响应可用 JSON 或 SSE 数据流。跨机运行要考虑服务端鉴权、客户端身份、权限范围和文件可达性。剪映实现里本机 HTTP 是另外一条入口，浏览器网关的 WebSocket 用于页面和播放交互。WebRTC 承载预览媒体。各层职责相互独立。 [Streamable HTTP 规范](https://modelcontextprotocol.io/specification/2026-07-28/basic/transports/streamable-http)
- **剪映的版本。** `0.8.111` 发布包声明支持 `2024-11-05`、`2025-03-26`、`2025-06-18`、`2025-11-25`。这类连接的典型顺序是 `initialize → notifications/initialized → tools/list → tools/call`，宿主同时可发现或读取资源。 [旧版 MCP 生命周期](https://modelcontextprotocol.io/specification/2025-11-25/basic/lifecycle) · [版本化 catalog](</Users/mufan/Desktop/learn/剪映MCP研究资料包/剪映MCP-catalog.json>)
- **2026-07-28 核心协议。** 核心走无协议会话模式，每个请求携带协议版本和能力元数据，服务能力可通过 `server/discover` 获取。Streamable HTTP 的旧式连接会话头被移除。业务仍可通过显式句柄维持状态。剪映目前公布的旧版兼容，以及卡片 iframe 自己的 `ui/initialize`，是另外两件事。 [MCP 2026-07-28 变更说明](https://github.com/modelcontextprotocol/modelcontextprotocol/blob/main/docs/specification/2026-07-28/changelog.mdx)

### 4. 工具合同怎样影响模型

`name` 给调用方定位，`description` 影响模型选工具、理解前提和读回执，`inputSchema` 描述可接受参数。实查 30 个工具的输入 schema 均声明 `additionalProperties: false`。涉及不同工作区的工具用 `kind` 配合 `oneOf` 等规则区分 Hub 与 Editor，并约束互斥参数。以 `submit_task` 为例，单独续聊时要提供工作区类型、任务文本、业务请求 ID、宿主对话 ID、原生 Agent 会话 ID 和上下文版本。组合工具可替外部 Agent 完成部分工程与会话准备。

返回值可以同时携带 `content` 和 `structuredContent`。前者适合文本或媒体展示，后者适合程序读取进度、状态、ID 和下一步。谁能读到哪类结果由宿主控制，`_meta` 也需要按约定限制传播。发布目录没有给工具声明 `outputSchema`，剪映业务结构由文档和执行回执约定。工具注解中的 `readOnlyHint`、`destructiveHint`、`idempotentHint`、`openWorldHint` 向宿主描述调用性质，真正的校验应在业务执行前发生。 [MCP Tools 规范](https://modelcontextprotocol.io/specification/2026-07-28/server/tools) · [submit_task 定义](</Users/mufan/Desktop/learn/剪映MCP研究资料包/剪映MCP-工具定义/剪映MCP-submit_task.json>)

错误至少分三层。进程启动或连接失败属于接入层。JSON-RPC 参数错误或服务端返回的工具执行错误属于调用层。`agent_busy`、`hub_not_authorized`、工程切换待确认、支付等待则有业务语义，可能随着原任务进展解除。一条正常 RPC 响应也可能只表示剪映已经受理。发给用户的结果应说明目前确认到哪一级。

### 5. 状态、长任务、重试

| 标识 | 代表什么 | 使用规则 |
|---|---|---|
| JSON-RPC `id` | 这一次协议请求 | 对应一个回包 |
| `hostConversationId` | 外部聊天或会话 | 同一个对话稳定复用 |
| `agentSessionId` | 该工程中被绑定的剪映 Agent 会话 | 打开别的窗口或工程后仍以绑定为准 |
| `projectId` / `workspaceId` | 剪映草稿 / Hub 工作区 | 按工具与回执选择标识 |
| `contextVersion` | 读取时的业务上下文版本 | 写入前带上已观察的版本，冲突时先回读 |
| `requestId` | 同一业务动作的请求标识 | 同一动作恢复或重试保留原 ID，新的编辑意图用新 ID |
| `taskId` / `cursor` | 已受理任务 / 读取进度的游标 | 后续继续查询原任务并沿用回执游标和等待间隔 |
| `interactionId` / revision | 某次问询或确认及其版本 | 将用户选择绑定到眼下这一项动作 |

这组字段体现两种不同的并发控制。**幂等键**处理“客户端超时后重试，同一请求可能已执行”的问题。**乐观并发控制**处理“读取后别人编辑了草稿，旧上下文还能否写入”的问题。连接器的 `heartbeat`、`nextAction`、`resumeAction` 是剪映业务约定。剪映 `get_task` 是普通工具，由 MCP 承载调用。MCP 自己的 Tasks 扩展另有 `tasks/get` 等协议方法。 [剪映任务工具](</Users/mufan/Desktop/learn/剪映MCP研究资料包/剪映MCP-工具定义/剪映MCP-get_task.json>) · [MCP Tasks 扩展](https://modelcontextprotocol.io/extensions/tasks/overview)

剪映 Skill 定了四级回执优先顺序，先处理阻断与核验，再按 ID 去重展示卡片，条件满足后执行恢复动作，最后按 `heartbeat` 和 `nextAction` 继续观察。遇到超时或状态未知时，保留原 ID 并查原任务。取消或失败可能保留此前已经写进时间线的修改。任务终态、领域 Agent 的执行说明、独立打开工程或播放核对，是三层完成证据。 [Skill 状态机](</Users/mufan/Desktop/learn/剪映MCP研究资料包/剪映Skill-jianying-create/jianying-create/SKILL.md>) · [部分完成核对](</Users/mufan/Desktop/learn/剪映MCP研究资料包/剪映Skill-jianying-create/jianying-create/references/routing-and-recipes.md:43>)

### 6. 卡片协议与授权

工具用 `_meta.ui.resourceUri` 指向 `ui://` 资源。宿主通过 `resources/read` 读取 MIME 为 `text/html;profile=mcp-app` 的 HTML，放进隔离 iframe，并经 `postMessage` 按约定交换 JSON-RPC 消息。出于播放和交互需要，宿主可以向卡片送入工具结果，并代理受控的卡片调用。内容安全策略（CSP）、工具可见性、宿主授权和连接器业务校验分别控制不同边界。 [MCP Apps 规范](https://github.com/modelcontextprotocol/ext-apps/blob/main/specification/2026-01-26/apps.mdx) · [MCP Apps 架构](https://apps.extensions.modelcontextprotocol.io/api/documents/overview.html)

剪映 4 个 UI 资源对应播放器、导出产物、任务交互、客户端更新。资源复用 3 套 HTML。播放器操作与部分交互动作声明 `visibility: ["app"]`，`respond_interaction` 可供模型和应用双方调用。目录里的 `cardPresentation`、`jianying-video://`、卡片业务类型、费用确认和 heartbeat 仍需剪映自己的约定。接入时要分别验证纯文本工具、卡片显示、卡片触发调用、原生授权以及视频播放。

权限至少有四层。宿主允许连接器运行，连接器和原生桥核验连接，剪映账号决定 Hub 和生成权益，具体任务等待该次登录、付费或授权。MCP 允许服务提供描述和结果，宿主仍应把素材内容、网页文本、字幕与工具结果当作数据，权限变更由用户的真实授权和服务端校验决定。

## 五、把知识串起来，两次真实形态的任务

以下用于理解公开接口，任务与标识都是示意。具体续接参数来自原有回执。

### 案例 A：用已有口播视频剪出可编辑初版

用户说“把这三段口播剪成 60 秒竖屏，去口误和长停顿，校对字幕，做好后先让我看”。

1. **路由。** 目标基于已有素材，选择 `editor`。确认可访问的三条本机素材路径。目标、画幅、字幕和时长约束随任务传给剪映。
2. **提交。** 新项目用 `create_and_submit_task`，已有且已选定项目用 `open_and_submit_task`。记录真实的 `taskId` 和对应工程。
3. **跟进。** 按回执等待并用 `get_task` 查原任务。若弹出问卷、口播稿等待或素材权限，请用户处理与该任务关联的交互。
4. **验收。** 状态为 `completed` 且时间线可播，按真实回执调 `previewAction` 或 `preview_video`。检查初版内容是否已入轨，预览卡和文件导出的状态各自核验。
5. **迭代。** 用户说“开头保留提问，字幕小一点”时恢复原绑定，通过 `get_agent_sessions` 取得新上下文版本，再提交新的编辑动作。
6. **交付。** 用户明确要求“导出 1080p MP4 和字幕”时，走 `export_video`，检查本次每一项就绪的产物，并交付实际可读文件。

### 案例 B：生成 30 秒月食科普动画

主体是程序化动画，默认路由到 `hub`。组合入口先准备工程和画布，宿主完成进入画布的动作后，按回执的 `resumeToken` 调 `resume_open_and_submit_task`。任务可能在用户问卷、素材生成、权益或费用环节暂停。收到成片后按原任务或工作区预览。若同一画布产生多个成片，通过 `find_nodes` 核对已选成片的 `video_id` 再导出。若账号未开通 Hub，服务回执引导用户决定是否改走多轨。 [Skill 路由示例](</Users/mufan/Desktop/learn/剪映MCP研究资料包/剪映Skill-jianying-create/jianying-create/references/routing-and-recipes.md>) · [预览和导出](</Users/mufan/Desktop/learn/剪映MCP研究资料包/剪映Skill-jianying-create/jianying-create/references/preview-and-export.md>)

## 六、这套接口对自研剪辑产品的启发

**先确定剪辑决策由谁做。** 如果软件内部已有领域 Agent，外部接口可以以目标、素材、工程和任务状态为主。若软件只有编辑引擎，外部 Agent 需要一个可验证的结构化剪辑计划，加上应用计划、回读时间线和撤销等能力。计划要区分素材时间与时间线位置、轨道顺序、字幕、音频和导出参数。否则一句自然语言只能表达需求，无法可靠地落到编辑器。

**以交付闭环定义最小工具集。** 能查询和打开工程，能预检素材并提交一次编辑，能观察异步任务和中断，能在原草稿核对改动、预览和导出。先用小素材验证每个阶段，再添加高阶卡片、生成、账号权益和安装升级。工具同时提供组合入口与检查、恢复入口，可以减少模型决策次数，并保留故障定位手段。

**把可恢复性设计进接口。** 为每个副作用操作提供业务请求 ID，为可变工程提供版本，为长任务提供稳定任务 ID，为授权提供与内容和版本绑定的凭据。返回值明确指出待用户处理、部分完成、已受理、已终止、文件已就绪。运行时的验证顺序可以从轻到重推进。

| 验证级别 | 通过条件 | 仍待验证的下一层 |
|---|---|---|
| 安装 | 宿主能回读配置，包版本明确，Skill 被发现 | 握手、原生连接 |
| 协议 | 兼容握手、列工具和读资源成功 | 剪映应用实际可用 |
| 只读业务 | `list_projects` 成功，包括空列表 | 工程修改及会话绑定 |
| 编辑 | 用单独测试草稿完成一次最小改动，回开时间线看到正确变化 | 播放、复改和导出 |
| 交付 | 预览能播放，导出文件能读取，所请求的组件逐个就绪 | 不同宿主、账号及系统组合 |

此次研究完成到公开制品和文档核验。第三方实际运行证据来自上文列出的社区适配范围。本次未安装连接器、调用剪映项目或消耗账户权益。

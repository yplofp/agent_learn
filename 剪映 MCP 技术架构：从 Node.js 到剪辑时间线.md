# 剪映 MCP 技术架构：从 Node.js 到剪辑时间线

技术基线为 `@capcut/jianying-mcp@0.8.111`。2026 年 12 月 13 日查询 npm，`latest` 仍指向这个版本。本文依据发布包中的运行代码和 catalog、剪映官方安装指南，以及在你电脑上实际完成的「12月12日」工程剪辑任务。 [npm 发布元数据](https://registry.npmjs.org/@capcut%2Fjianying-mcp) · [剪映官方安装指南](https://jianying.com/jianying-pc-mcp.md)

## 1. 完整框架图

```mermaid
flowchart TB
    User["你<br/>在豆包、Codex 等宿主里提出剪辑要求"]
    subgraph Host["外部 Agent 宿主"]
        Agent["模型和 Agent 运行时<br/>理解目标、选择工具、处理回执"]
        Client["MCP Client<br/>启动连接器、编解码协议消息"]
        AppBridge["宿主的 App Bridge<br/>加载 UI、管控卡片调用"]
        View["聊天里的卡片<br/>由支持 MCP Apps 的宿主隔离渲染"]
        Skill["jianying-create Skill<br/>告诉 Agent 何时使用、如何跟进"]
        Skill --> Agent
        Agent <--> Client
        Client <--> AppBridge
        AppBridge <-->|"postMessage"| View
    end
    subgraph Connector["本机运行的剪映 Node.js 连接器"]
        Front["STDIO 前端<br/>bin/jianying-mcp.cjs → runtime/server.mjs"]
        Catalog["内置 catalog<br/>工具、参数、UI 资源"]
        Back["共享后端进程<br/>工具执行、会话、任务记录、卡片资源"]
        Gateway["浏览器网关<br/>Hub 页面和预览信令"]
        Front <-->|"本机 TCP，逐行 JSON"| Back
        Catalog --> Front
        Back --- Gateway
    end
    subgraph Desktop["剪映专业版"]
        Bridge["原生桥 Native Bridge<br/>项目、会话、任务接口"]
        Edit["剪映内部 Agent<br/>分析素材、规划并调用原生工具"]
        Engine["编辑器与媒体引擎<br/>素材、草稿、时间线、预览、导出"]
        Bridge <--> Edit
        Bridge <--> Engine
        Edit <--> Engine
    end
    User --> Agent
    Client <-->|"第一段 · MCP / JSON-RPC / STDIO"| Front
    Back <-->|"第二段 · 本机 HTTP / 剪映私有业务接口"| Bridge
    Gateway <-->|"页面访问、播放信令或控制"| View
    Gateway <--> Bridge
    Engine -.->|"支持条件下的 WebRTC 预览媒体"| View
```

主链路沿实线从外部宿主走到时间线。你划分的第一段结束在 Node.js 的 MCP 前端。第二段从 Node.js 的业务后端继续，经剪映原生桥把任务交给内部 Agent。两段之间，连接器自己还有一条本机 TCP 链路。右侧预览与卡片在宿主支持时工作。

## 2. 先从 Node.js、进程和通信讲起

**JavaScript 是一门语言。Node.js 是运行这种语言的程序。** 用 `node server.mjs` 启动时，操作系统创建一个 Node.js 进程，把文件交给 Node 运行。Node 用 V8 执行 JavaScript，另外提供 `fs` 访问文件、`net` 建 TCP 连接、`http` 启动 HTTP 服务、`child_process` 启动其他进程等接口。这些接口让普通 JavaScript 代码可以承接桌面连接器的工作。 [Node.js 入门](https://nodejs.org/learn/getting-started/introduction-to-nodejs) · [Node.js 子进程](https://nodejs.org/api/child_process.html)

| 名词 | 从零理解 | 在剪映里的位置 |
|---|---|---|
| 程序文件 | 写在硬盘上的指令，可以启动多次 | `server.mjs` 是一份文件 |
| 进程 | 某个程序正在运行的一份实例，有自己的 PID、内存和打开的文件 | 同一个 `server.mjs` 可以在前端进程和后端进程里分别运行，角色由启动参数决定 |
| 模块 | 程序引用的一块代码。导入通常在当前进程里执行 | `.cjs` 表示 CommonJS，`.mjs` 表示 ES Module。剪映的 `.cjs` 启动器用 `import()` 加载 `server.mjs` |
| 运行时 | 代码得到执行以及调用系统功能的环境 | Node 负责执行 JavaScript。宿主自带的 Node 也可承担这个角色 |
| npm | 软件包登记、下载和管理机制，通常也指它的命令行程序 | npm Registry 发布 `@capcut/jianying-mcp` |
| npx | 运行 npm 包提供的可执行命令，按需解析、下载并缓存包 | `npx -y @capcut/jianying-mcp@latest` 找到并启动包的 `bin` 入口 |

剪映包的 `package.json` 声明可执行名 `jianying-mcp` 指向 `bin/jianying-mcp.cjs`，要求 Node.js ≥ 18.17。这个入口检查环境和打包文件，再在当前 Node 进程中加载 `runtime/server.mjs`。随后，若需要启动共享后端，前端可以让操作系统另起一个 Node 进程，用 `--shared-backend` 运行。可以用这两个动作区分进程边界。

```text
import("./server.mjs")                 当前进程加载代码，PID 相同
启动 node server.mjs --shared-backend  操作系统创建另一个进程，PID 不同
```

**为什么等待一个剪辑任务时，Node 还能服务别的请求？** Node 的事件循环接收管道、网络、定时器等事件。JavaScript 启动一次异步 I/O 后，可以在等待期间把控制权交回事件循环，回包到了再继续运行对应的处理函数。例如 `await fetch(...)` 暂停当前异步函数，其他已就绪的回调仍可运行。同步读大文件、长时间计算也可能阻塞 JavaScript 执行。剪映的长任务进一步把制作交给剪映应用，Node 侧通常先返回任务句柄，后续再按任务查询。 [Node.js 事件循环](https://nodejs.org/learn/asynchronous-work/event-loop-timers-and-nexttick) · [Node.js 非阻塞 I/O](https://nodejs.org/learn/asynchronous-work/overview-of-blocking-vs-non-blocking)

### 进程之间传的是什么

进程各自持有自己的内存。一个进程想调用另一个进程，就得把信息编码成可传输的字节。剪映在不同位置用了三种传输方式。

| 传输 | 数据如何过去 | 对应链路 |
|---|---|---|
| STDIO 管道 | 父进程把字节写入子进程的 `stdin`，再从 `stdout` 读响应。`stderr` 可独立承载日志 | 外部宿主 ↔ Node MCP 前端 |
| 本机 TCP | 两个进程经本机地址和端口连接。TCP 把字节按序交给对方，应用自己识别消息边界 | Node MCP 前端 ↔ Node 共享后端。包内用换行分隔 JSON，包含自有连接与分派消息 |
| 本机 HTTP | 通常在 TCP 上加 HTTP 的请求方法、路径、请求头和响应码。请求体可以装 JSON | Node 共享后端 ↔ 剪映原生桥。包内请求使用本机环回地址并做身份和版本校验 |

`127.0.0.1` 是本机环回地址，端口标识该机器上监听连接的服务。向本机端口发 HTTP 不要求到互联网转一圈。剪映在素材分析或 AI 生成中还可能使用其他服务，实际算法和联网路径需要单独的运行证据。连接器还内置可选的 MCP HTTP 入口，默认端口为 `19876`。浏览器网关的基础默认端口为 `19877`，实际部署可按作用域选端口。STDIO、共享后端的动态 TCP 监听、MCP HTTP、浏览器网关和原生桥各有自己的入口。 [MCP 传输规范](https://modelcontextprotocol.io/specification/2025-11-25/basic/transports) · [Node.js HTTP 工作方式](https://nodejs.org/learn/http/anatomy-of-an-http-transaction)

## 3. 第一段，外部 Agent 到 Node.js

### 宿主创建连接，模型提出调用

1. **宿主读配置并启动连接器。** Codex 里的 MCP Client 管理子进程和管道。此前在你电脑上的配置使用 ChatGPT 自带的 Node，传入 npx 的 JS 入口与剪映包名。用户聊天和剪映连接器可独立存在。
2. **协商和发现。** 本版本的 STDIO 握手使用 `initialize`，随后发送 `notifications/initialized`，再用 `tools/list` 读取工具。catalog 包含 30 个工具和 4 个 UI 资源。在部分冷启动路径，前端可先凭静态 catalog 回答发现请求，等真正要执行业务时再连共享后端。所以“列到了剪映工具”验证的是协议和目录，打开草稿仍需经剪映客户端。 [MCP 握手和生命周期](https://modelcontextprotocol.io/specification/2025-11-25/basic/lifecycle) · [剪映 catalog](</Users/mufan/Desktop/learn/剪映MCP研究资料包/剪映MCP-catalog.json>)
3. **外部模型选择动作。** 宿主把工具说明和参数结构提供给模型。模型选择 `submit_task` 并生成参数，宿主再将该选择序列化为 MCP 消息并写进管道。
4. **前端解析并分派。** `server.mjs` 按换行读取输入、解析 JSON、识别方法和请求编号，根据调用类型直接回复或发到共享后端。返回值经过 `stdout` 回宿主，再供模型和 UI 使用。工具 Schema 定义请求的形状，业务 handler 实现检查与实际动作。 

### 从自然语言变成协议字节

以下是教学用的简化请求。为了便于阅读，示例做了换行缩进，实际 STDIO 发送时每条消息会编码成一行。

```json
{
  "jsonrpc": "2.0",
  "id": 7,
  "method": "tools/call",
  "params": {
    "name": "submit_task",
    "arguments": {
      "kind": "editor",
      "projectId": "示例工程ID",
      "hostConversationId": "示例宿主对话ID",
      "agentSessionId": "示例剪映会话ID",
      "contextVersion": "示例上下文版本",
      "requestId": "edit-vlog-01",
      "prompt": "在现有时间线上增加有节奏的转场，用本工程素材做画中画。",
      "attachments": []
    }
  }
}
```

`method` 是 MCP 的通用动作 `tools/call`，`name` 是剪映工具名，`arguments` 是业务参数。JSON-RPC 的 `id: 7` 用来找到这条请求的回包。它会在下次查询时改变。业务 `requestId` 则标识这次精修本身。接口把用于模型理解的文字、用于程序理解的结构化状态以及卡片元数据通过响应返回。 [MCP 工具规范](https://modelcontextprotocol.io/specification/2025-11-25/server/tools) · [submit_task 工具定义](</Users/mufan/Desktop/learn/剪映MCP研究资料包/剪映MCP-工具定义/剪映MCP-submit_task.json>)

### Skill、Schema 和运行代码各自负责什么

| 内容 | 读取者和职责 | 这次的例子 |
|---|---|---|
| Skill | 宿主加载，指导模型挑工具和走流程 | 已有多轨工程续聊前读会话，按原任务回执等进度 |
| Schema | 宿主和连接器可据此校验参数 | `kind` 选择 Editor 或 Hub，提交要求会话、版本、请求 ID 等字段 |
| JavaScript handler | Node 实际运行这段程序，执行确定性业务逻辑 | 检查登录、工程、会话和版本，记录请求，调用原生桥 |

## 4. 两段之间，为什么还需要一个共享后端

```mermaid
flowchart LR
    H1["同一宿主作用域内的 STDIO 前端 A"]
    H2["同一宿主作用域内的 STDIO 前端 B"]
    Back["共享后端进程<br/>统一处理会话、任务和网关"]
    Native["剪映原生桥<br/>独立应用进程"]
    H1 <-->|"本机 TCP"| Back
    H2 <-->|"本机 TCP"| Back
    Back <-->|"本机 HTTP"| Native
```

外部宿主有自己的进程管理方式。它可以关闭某个工具连接、重启连接器或者重新加载工具配置。剪映的任务、原生会话和预览资源还需要持续存在一段时间。连接器把生命周期较短的协议接口与共享后端分开，通过作用域、发现记录、启动锁和连接管理复用后端，避免同一作用域内同时有多个进程争抢后端所有权。不同宿主、安装来源或运行配置可能划到不同作用域。

在发布包中，前端创建 `createSharedClient`，读取对应作用域的后端发现信息。需要启动时，由运行时代码启动带 `--shared-backend` 的 Node 子进程。后端通过 `net.createServer` 监听本机动态端口，前端按行收发 JSON。重新连接、特殊启动失败、更新接管等有各自的分支。包内还包含状态交接和待命机制。保留记录为恢复提供基础，原生客户端重启等变化仍可能让任务结果无法确认。 [固定版本 npm 发布包](https://registry.npmjs.org/@capcut/jianying-mcp/-/jianying-mcp-0.8.111.tgz)

源码里 `gateway.mjs` 另有可独立启动的命令行入口。该文件注明，共享后端默认在进程内启动浏览器网关。所以框架图将网关画在共享后端这一侧，只有前端与共享后端之间明确画成两个 Node 进程。

## 5. 第二段，Node.js 到剪映内部 Agent

### 先找到运行中的剪映，再请求原生业务接口

1. **原生桥发现。** 发布包包含 `native-discovery.mjs`，通过已知发现文件找到剪映原生桥的信息。剪映连接器持有本机访问凭证，随后进行健康检查和兼容性握手。若客户端还没启动，是否允许尝试唤起由具体调用的业务策略决定。
2. **验证操作条件。** Node 的业务代码区分客户端是否可连接、编辑器是否打开了目标草稿、编辑 Agent 是否启用、当前 Agent 会话是否可读及账号是否满足功能要求。这些条件对应不同的恢复路径。
3. **将 MCP 工具参数转换为原生调用。** 代码里可以看到多轨任务经 `POST /editor/task` 发给原生桥，会话查询使用 `POST /editor/agent/sessions`，编辑状态通过 `GET /editor/state` 获取。这些是从该版本包里可读到的私有业务路由，按客户端兼容性约定调用。
4. **连接器准备要交接的材料。** 它校验任务文本、检查项目和会话、处理附件、整理提交参数并记录任务。对于附件，Node 参与路径验证或暂存，原生调用可收到本机附件路径。上一次精修引用工程已有素材，外部提交带的是自然语言任务，`attachments` 为空。

源码里这些步骤有明确落点。多轨 `submit` 会先找已存在的请求记录，再检查登录、客户端能力、工程和会话，随后暂存附件、保存请求记录，并通过原生客户端包装对象向 `/editor/task` 发 POST。同一业务请求重复到达时，代码核对两次参数并尝试回读已知任务。提交结果不明时返回 `unknown` 与原任务查询动作，避免重复剪辑。 [固定版本发布包](https://registry.npmjs.org/@capcut/jianying-mcp/-/jianying-mcp-0.8.111.tgz) · [会话与恢复规则](</Users/mufan/.agents/skills/jianying-create/references/session-and-window.md>)

### 剪映内部怎样把文字落实到时间线

公开可见的分工是，Node 把创作要求送入剪映的 Agent 会话。剪映侧获得工程与素材上下文，调用素材分析、轨道编辑、转场或图层变换等原生能力，随后回报步骤和结果。我们在上一次任务中实际收到的事件包含「视觉事件信息提取」「添加转场」「添加原始素材」「片段画面缩放与比例」「调整音量」「移动片段在画布中的位置」。

这条接口可以确定两件事。第一，外部传的是目标、约束和工程上下文标识。第二，剪映侧有一套把目标转成原生编辑动作的工具链。具体内部模型、画面分析算法、逐帧处理位置和模型推理服务的部署方式，在现有公开包中没有实现证据。

**Editor 和 Hub 从共享后端处分流。** Editor 面向桌面时间线，以现有工程及剪辑助手会话为主。Hub 面向无限画布、素材生成和成片节点，部分流程先返回打开画布的动作，宿主进入画布后再用 `resume_open_and_submit_task` 继续。两条路线共用外部工具名和一部分任务跟进规则，工程标识与页面上下文各有要求。 [Skill 场景路由](</Users/mufan/.agents/skills/jianying-create/references/routing-and-recipes.md>)

### 剪映端为什么需要这么多 ID

| 字段 | 标识对象 | 防止什么问题 |
|---|---|---|
| `projectId` | 草稿工程 | 改到另一个工程 |
| `hostConversationId` | Codex 或豆包里的这一串对话 | 宿主不同聊天串到同一绑定 |
| `agentSessionId` | 剪映助手里的具体会话 | 用户在剪映界面切到另一个会话后，任务发错地方 |
| `contextVersion` | 刚读到的剪映助手上下文版本 | 从读取到写入期间上下文变化，仍拿旧信息提交 |
| `requestId` | 本次业务动作 | 响应丢失后重试，误触发第二次编辑 |
| `taskId` / `cursor` | 受理后的任务 / 已读进度位置 | 轮询串任务或重复汇报旧事件 |

在多轨实现里，当前版本可以把同一 `requestId` 用作任务标识，两者在业务上分别代表提交和跟进。剪映侧状态能暴露一个活动任务，详细查询还需要连接器自己的请求记录。之前我们先看见了你在剪映里发起的任务 ID，再收到「未知任务」，就符合这层差异。之后由本对话通过 `submit_task` 发起的精修，在同一连接器作用域里可以跟进到终态。 [get_task 工具定义](</Users/mufan/Desktop/learn/剪映MCP研究资料包/剪映MCP-工具定义/剪映MCP-get_task.json>)

## 6. 两个并行结果，任务回执与画面

### 任务通过轻量的结构化回执返回

```mermaid
sequenceDiagram
    participant H as 外部 Agent 宿主
    participant F as Node STDIO 前端
    participant B as Node 共享后端
    participant N as 剪映原生桥和编辑器
    H->>F: tools/call · get_agent_sessions
    F->>B: 本机 TCP 传递
    B->>N: 查询工程上下文和 Agent 会话
    N-->>B: 会话 ID 与上下文版本
    B-->>F: 返回会话信息
    F-->>H: 返回 MCP 响应
    H->>F: tools/call · submit_task
    F->>B: 传递目标与绑定信息
    B->>N: POST /editor/task
    N-->>B: 任务已接收
    B-->>F: taskId、running、heartbeat
    F-->>H: 返回受理回执
    loop 按 heartbeat 提供的间隔和游标
        H->>F: tools/call · get_task
        F->>B: 请求同一任务
        B->>N: 查询原任务
        N-->>B: 步骤、状态及新增事件
        B-->>F: 结构化回执
        F-->>H: 返回 MCP 响应
    end
    B-->>F: completed、实际改动说明、previewAction
    F-->>H: 返回终态回执
```

长任务有三个观察层次。初次工具响应确认受理，进度事件说明剪映执行到哪里，最终回执说明处理结束并给出工程或产物信息。精修任务的初次回执为 `running`，后续按 `heartbeat.pollAfterMs` 与游标追踪。终态里的 `completionScope: "conversation_round"` 和 `outcome: "unverified"` 表示连接器确认本轮结束，画面效果需要用剪映返回的报告和工程预览继续核对。

如果回执要求问卷、确认素材或确认积分，宿主按本次交互处理并等待用户决策。任务轮询、用户确认、恢复动作都属于剪映业务层，当前工具把它们通过 MCP 消息交给外部宿主。 [jianying-create Skill](</Users/mufan/.agents/skills/jianying-create/SKILL.md>)

### 卡片、浏览器网关、WebRTC 各走一段

| 组成 | 谁和谁通信 | 数据是什么 |
|---|---|---|
| MCP Apps | 宿主向服务读取 UI 资源，宿主与隔离的卡片用 `postMessage` 通信 | 卡片 HTML、结构化结果和受控的交互动作 |
| 浏览器网关 | Hub 浏览器页面或播放器连接本机网关 | 页面访问、会话和播放信令。可见实现包含 HTTP 和 WebSocket |
| WebRTC | 适用场景下，剪映预览输出与卡片播放器建立媒体连接 | 实际预览媒体轨。先用信令协商，再把媒体轨交给播放器 |
| 正式导出 | 外部工具请求原生导出流程 | 导出状态和最终文件路径，根据工作区及选项产出相应格式 |

`preview_video` 的回执可以只携带快照、画幅、时长和播放器所需的引用。宿主具备 MCP Apps 能力时，会读取工具关联的 `ui://` HTML 并渲染。WebRTC 负责支持情况下的实时媒体，连接器代码另有受限的本地 MP4 分块路径。模型可见的工具文字和结构化回执，跟卡片中是否确实播出了画面是不同的验证点。 [MCP Apps 架构](https://apps.extensions.modelcontextprotocol.io/api/documents/overview.html) · [剪映预览与导出规则](</Users/mufan/.agents/skills/jianying-create/references/preview-and-export.md>)

上次精修里，剪映列出 **5 处新增转场、3 处新增画中画**。预览请求返回了正确的工程、`时间线01`、1080 × 1920 和 114.8 秒，浏览器卡片能力标记为 `false`。因此我们观察到了工程关联、任务事件、产出说明和预览元数据，实际播放当时未独立验证。

## 7. 用一个短 Node.js 实验看懂第一段

把下段保存为 `stdio-demo.mjs` 后运行 `node stdio-demo.mjs`。它会让同一个文件以两种进程角色运行，打印宿主收到的工具调用响应。该教学例只保留 JSON-RPC 调用和 STDIO 部分。

```js
import { spawn } from 'node:child_process'
import { createInterface } from 'node:readline'

if (process.argv[2] === 'server') {
  const lines = createInterface({ input: process.stdin })

  for await (const line of lines) {
    const request = JSON.parse(line)
    const { name, arguments: args } = request.params
    const response = {
      jsonrpc: '2.0',
      id: request.id,
      result: {
        structuredContent: { receivedTool: name, projectQuery: args.query }
      }
    }
    process.stdout.write(JSON.stringify(response) + '\n')
  }
} else {
  const server = spawn(process.execPath, [process.argv[1], 'server'], {
    stdio: ['pipe', 'pipe', 'inherit']
  })
  const lines = createInterface({ input: server.stdout })
  const request = {
    jsonrpc: '2.0',
    id: 7,
    method: 'tools/call',
    params: {
      name: 'list_projects',
      arguments: { query: '12月12日' }
    }
  }

  server.stdin.end(JSON.stringify(request) + '\n')
  for await (const line of lines) {
    console.log('宿主收到', JSON.parse(line))
  }
}
```

父进程里的 `server.stdin` 指向子进程的标准输入。子进程调用 `process.stdout.write`，父进程就能从 `server.stdout` 按行读取。两边唯一约定的是消息格式。把示例中的 `receivedTool` 换成实际的业务 handler，并补齐握手、工具发现和错误处理，就接近第一段的基本结构。再把 handler 接到共享后端和原生桥，才会触到真实剪映项目。 [Node.js 子进程与管道](https://nodejs.org/api/child_process.html) · [MCP STDIO 规范](https://modelcontextprotocol.io/specification/2025-11-25/basic/transports)

## 8. 对照源码去哪里看

| 问题 | 打开版本化 npm 包里的文件 | 搜索词 |
|---|---|---|
| npx 最终运行了什么？ | `package.json`、`bin/jianying-mcp.cjs` | `bin`、`resolveLaunch`、`await import` |
| 工具目录和握手从哪来？ | `runtime/mcp-catalog.json`、`runtime/server.mjs` | `STATIC_MCP_METHODS`、`dispatchRequest`、`tools/list` |
| STDIO 怎样找到共享后端？ | `runtime/server.mjs` | `createSharedClient`、`serveSharedBackend`、`--shared-backend` |
| 提交怎样桥接到原生接口？ | `runtime/shared-backend.mjs`、`runtime/native-discovery.mjs`、`runtime/native-compatibility.mjs` | `async submit`、`/editor/task`、`/editor/agent/sessions` |
| 有哪些卡片与媒体链路？ | `runtime/gateway.mjs`、`runtime/video-app.html`、`runtime/native-export.mjs` | `startBrowserGateway`、`RTCPeerConnection`、`nativeRequest` |

本次读的是 npm 的构建产物。文件中部分模块已被合并，文件名和进程数不能直接画等号。版本与目录可由 registry 和发布包复查。完整执行链以已观察的多轨精修为例，Hub 分支与跨宿主卡片互动以代码和官方说明为依据。 [固定版本 npm 制品](https://registry.npmjs.org/@capcut/jianying-mcp/-/jianying-mcp-0.8.111.tgz) · [本地代码解析资料](</Users/mufan/Desktop/learn/剪映MCP研究资料包/剪映MCP-代码全解析.md>)

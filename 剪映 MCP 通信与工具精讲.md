# 剪映 MCP 通信与工具精讲

这份讲义从 Node 已经加载 `server.mjs` 开始。主线沿用「12月12日」草稿的多轨精修，目标是用原素材添转场和画中画。打开[通信图解与工具目录（可切换至 0.8.111）](./剪映%20MCP%20通信演示与工具查询.html)，可边读边换步骤。

**证据范围**　2026 年 12 月 14 日，本机 Codex 对应剪映 npm 包 0.8.111。独立只读客户端通过 STDIO 实际核验初始化、工具和资源目录。执行路径依据发布包 JS 和 12 月 12 日任务日志。报文使用示例编号，省略令牌、长文本及非关键字段，按代码重建。内部模型的请求和剪映私有代码未观测。文末可直接跳到本机发布包。

## 第一部分　通信

### 1　先看完整地图

```mermaid
flowchart TB
  User["用户提出修改"] --> Model["外部模型选择工具与参数"]
  Model <--> H["Codex 宿主内的 MCP Client"]
  H <-->|"① 操作系统管道 STDIO · MCP / JSON-RPC"| F["Node 前端 · server.mjs"]
  F -.->|冷启动时可读| C["mcp-catalog.json"]
  F <-->|"② 回环 TCP · 逐行 JSON"| B["Node 共享后端 · 注册表、校验、任务记录"]
  F2["同一作用域的另一个入口"] <-->|独立连接| B
  B <-->|"③ 另一条回环连接 · HTTP + JSON"| N["剪映桌面客户端的原生桥"]
  N <-->|"项目、会话、任务、结果"| A["剪映侧 Agent 与编辑能力"]
  A <--> P["素材、轨道、草稿"]
  H -.->|支持 MCP Apps 时| UI["预览卡片"]
  UI <-->|"④ WebRTC 媒体轨 · 仅适用的预览模式"| V["剪映侧预览输出"]
  P -.-> V
```

图里的剪映 Agent、编辑能力和预览输出是功能划分，不能据此数出剪映内部操作系统进程。上方模型和宿主之间也有通信，这个 npm 包能说明的起点是宿主写给 Node 的数据。模型厂商如何编排上下文、调用哪台推理服务器，属于另一个接口。

### 2　从内存里的一个对象到另一进程的一条消息

**IPC（Inter-Process Communication，进程间通信）** 是总称。两个进程通常有彼此独立的虚拟地址空间。进程甲把变量设为 7，进程乙不会因此多出一个值为 7 的变量。双方得约定通过管道、套接字或共享内存等机制传递数据。这里前两段都是 IPC，前端和后端没有依靠共享一块 JS 堆来沟通。

**序列化** 是把内存里的结构变成可传递的形式。例如 JS 对象 `{query: "剪映"}` 经 `JSON.stringify` 得到文本 `{"query":"剪映"}`，再按 UTF-8 编码成字节。收件方先还原文本，再 `JSON.parse` 得到自己的对象。两边可使用不同语言。JSON 能表示对象、数组、字符串、数值、布尔值和 null，不能把正在执行的 JS 函数直接塞到 JSON 里。

**STDIO** 是进程启动时就能接到的标准输入输出流。在类 Unix 系统里，0、1、2 是这三个文件描述符的惯常编号。操作系统允许把这些流接到管道，管道一头写、另一头读。

```text
宿主写端 ── 管道 ──► Node 的 stdin  (0)  读取 MCP 请求
宿主读端 ◄── 管道 ── Node 的 stdout (1)  写回响应或通知
日志接收方 ◄──────── Node 的 stderr (2)  诊断输出，亦可另写日志文件
```

这段不需要 IP 地址或监听端口。npx 等启动层可以把标准流传给实际入口。不要在协议 stdout 随便打印调试文本，否则接收者可能把它当 JSON 解析。[MCP 传输规范](https://modelcontextprotocol.io/specification/2025-11-25/basic/transports)

**字节流没有天然消息边界。** 假设发送端连续写入两条消息，它们可能一次全到，也可能拆成下面三段。这里用简化 JSON 演示，实际协议还需要其他字段。

```text
第一次读取    {"id":
第二次读取    7}\n{"id":8
第三次读取    }\n
```

第一段只能缓存。第二段发现换行，取出第一条，留下第二条的开头。第三段到达才处理第二条。文本字符串内部的换行会被 JSON 转义，行尾实际的换行字节才用来分隔。前端对 stdin 这样做，内部 TCP 也这样做。下文为便于阅读把单条消息排成多行。

### 3　JSON、JSON-RPC 和 MCP 各规定什么

| 层次 | 解决的问题 | 例子 |
|---|---|---|
| 管道或 TCP | 数据经什么路径送达 | 读写字节 |
| 分帧 | 一条消息在哪里结束 | 这两段用换行 |
| JSON | 字节译成文字后，怎么表达结构 | `{"id":7}` |
| JSON-RPC 2.0 | 如何请求某项操作、配对响应、报告错误 | `id`、`method`、`params`、`result`、`error` |
| MCP | 双方约定有哪些方法、何时调用、返回怎样的数据 | `initialize`、`tools/list`、`tools/call` |
| 剪映工具契约 | 具体业务参数和结果 | `submit_task`、`get_task`、`kind` |

RPC 是 Remote Procedure Call，远程过程调用。「远程」可以只是同一台电脑的另一个进程。调用方写下要做的动作和参数，另一方找到实现、运行、再回传结果。调用方不需要下载对方正在运行的函数。[JSON-RPC 2.0 规范](https://www.jsonrpc.org/specification)

```json
{"jsonrpc":"2.0","id":3,"method":"tools/call","params":{"name":"list_projects","arguments":{"query":"12月12日","pageSize":5}}}
```

- `jsonrpc` 是消息协议版本，和剪映包的 0.8.111、MCP 的日期版本分别管理。
- `id` 让客户端把响应交给等待这次调用的代码。下一轮查询可以换号。
- `method` 是 MCP 层的动作。`params.name` 选择一个剪映工具，`arguments` 才是给它的数据。宿主显示的 `mcp__jianying__` 前缀用于区分服务，发送到这个服务的名称是 `list_projects`。
- 一般的请求有 id，正常响应带同一 id 和 result。RPC 失败有 error。通知省略 id，接收方不回复。例如初始化完成通知。

```json
{"jsonrpc":"2.0","id":3,"result":{"content":[{"type":"text","text":"找到一个匹配项目"}],"isError":false}}
```

上例只展示响应外壳。实际工具还可返回 `structuredContent` 供程序直接处理、`_meta` 供宿主或应用处理。宿主决定把哪些结果交给外部模型。

| 如何判读 | 例子 |
|---|---|
| RPC 失败 | 无此方法时可收到 `error.code = -32601`。JSON 解析失败可收到 -32700 |
| 工具执行遇到问题 | RPC 有 result，内部 `isError:true`，检查工具给出的错误和引导 |
| 工具调用成功，任务还在做 | `isError:false`、`status:"running"` |
| 查询成功，任务没有做成 | 查询结果里可能是 `terminal:true`、`status:"failed"`，继续看 failure |
| 用户目标是否达成 | 阅读最终报告、核对工程和预览，必要时另做导出验证 |

### 4　刚连上时双方先说什么

| 顺序 | 方向 | 消息 | 实际作用 |
|---|---|---|---|
| 1 | 宿主 → 前端 | `initialize` | 说明支持的协议版本、客户端能力与名称 |
| 2 | 前端 → 宿主 | 同 id 的 result | 返回协商版本、serverInfo、capabilities、instructions |
| 3 | 宿主 → 前端 | `notifications/initialized` | 按规范通知已就绪，无须回包 |
| 4 | 宿主 → 前端 | `tools/list` | 获取名称、文字描述、参数结构、相关元数据 |
| 5 | 宿主按需查询 | `resources/list`、`resources/read` | 发现资源，再按 URI 读取 |
| 6 | 宿主按需调用 | `tools/call` | 执行具体操作 |

本次用只读客户端请求 `2025-11-25`，返回同版本、服务名 `jianying-hub-mcp`、版本 `0.8.111`，工具和资源都声明支持目录变化通知。独立测试的结果不能代表每个宿主都会协商同一版本。[MCP 生命周期](https://modelcontextprotocol.io/specification/2025-11-25/basic/lifecycle)

前端可从静态目录回答初始化、ping、工具和资源列表。12 月 12 日本机验证中，17:20:01.848 已返回 30 个工具，17:20:01.866 才开始启动后端。查询草稿时才看到后端走到原生 `POST /editor/projects/query`。这也是为什么安装验证最后还要读一次草稿。HTTP POST 也可以用于带筛选条件的只读查询。

### 5　前端和共享后端之间的 TCP

**IP、端口、套接字、TCP** 各管一件事。IP 地址标识要访问的网络端点所在位置。`127.0.0.1` 是本机回环地址，操作系统让数据在本机网络栈内传递。端口把数据交给对应的监听服务。套接字（socket）是程序用来监听、连接、读写的接口。TCP 提供有序可靠的双向字节流，在断开或异常时应用仍需处理失败。TCP 无法证明剪映已经执行了剪辑。[TCP 标准](https://www.rfc-editor.org/rfc/rfc9293.html) · [Node net 文档](https://nodejs.org/api/net.html)

1. 后端调用 `listen(0,"127.0.0.1")`。0 表示请系统分配空闲端口。后端把端口、进程号、启动标识、协议和连接凭据等记到作用域内的发现记录。
2. 前端读取记录，连接该端口。示意为 `127.0.0.1:临时源端口 → 127.0.0.1:后端监听端口`。多条连接可以连向同一个服务端口，系统通过两端地址和端口区分它们。
3. 新 TCP 连接一般经历 SYN、SYN+ACK、ACK 三次握手，协商初始序号并确认双向通信。内核办理这些细节。应用层随后还有自己的握手。
4. 前端发 `join`，带连接标识、凭据、协议范围、配置与宿主能力。后端校验后回 `joined`，前端核对 bootId、PID 和协议。此时才可以发内部业务消息。
5. 每次发送以换行结束的 JSON。前端用 `sequence` 找回等待这条回复的异步调用。后端按 `type` 区分 request、result、notification、error。TCP 自身的字节序号和应用层的 sequence 是两套编号。

**共享的对象是谁？** 一个外部 MCP 入口有自己的 stdin 和 stdout。若同一宿主打开多个兼容入口，每个都可有自己的管道和连接编号，同时访问同一个后端。它们可以复用原生连接管理、请求记录、交互与预览管理等能力，也能协调部分需要串行的操作。每个入口保留自己的宿主信息和能力。共享后端不保证剪映允许同时修改同一个工程。

```text
Codex 入口甲 ─ TCP 连接甲 ─┐
                          ├─ Codex 作用域的一个兼容后端 ─┐
Codex 入口乙 ─ TCP 连接乙 ─┘                             ├─ 同一台 Mac 上的剪映应用
豆包入口 ───── TCP 连接丙 ─── 豆包作用域的后端 ───────────┘
```

这是支持的拓扑。默认桌面 npx 部署会根据宿主标识和包名派生作用域，具体还受配置、宿主识别和运行时兼容性影响。不能从前端进程数直接推算后端数。共享运行中的后端，与后端重启后从同一目录恢复记录，是两种不同机制。参见[包内 README](</Users/mufan/.npm/_npx/326911970ab8032d/node_modules/@capcut/jianying-mcp/README.md>)。

### 6　同一次编辑，消息如何换了三次外形

既有工程续剪，先调用 `get_agent_sessions` 恢复绑定并读当前上下文。然后才提交。本例的 P1、C1、A1、v4 均为替代值。

**第一段，Codex 经 STDIO 写入 MCP 请求。**

```json
{
  "jsonrpc":"2.0","id":7,"method":"tools/call",
  "params":{"name":"submit_task","arguments":{
    "kind":"editor","projectId":"P1","hostConversationId":"C1",
    "agentSessionId":"A1","contextVersion":"v4",
    "requestId":"edit-7","prompt":"用原片素材增加转场与画中画。","attachments":[]
  }}
}
```

**第二段，前端将原消息放进内部 TCP 消息。** 以下为简写，message 内实际放上面的对象。

```text
{type:"request", sequence:23, clientSource:"codex", message:上面的完整请求}
```

**第三段，共享后端准备原生 HTTP 请求。** 下图仅保留示意头和业务字段。连接器可能按通道在 prompt 前加指引。

```http
POST /editor/task HTTP/1.1
Host: 127.0.0.1:<原生端口>
Content-Type: application/json
[凭据、协议版本、客户端来源等头部省略]

{"projectId":"P1","requestId":"edit-7","agentSessionId":"A1","contextVersion":"v4","prompt":"用原片素材增加转场与画中画。","mcpClientSource":"codex"}
```

这里 `kind` 已经用于选择 editor 分支，`hostConversationId` 用于连接器绑定和请求记录。`attachments:[]` 表明这次没有新交给剪映的附件，仍可使用原工程素材。有新附件时，本机路径可以转换成 `attachmentPaths`。路径只是告诉同一台电脑上的程序去哪里读文件。仅凭这一段流量无法知道后续是否上传了哪些素材到云服务。

### 7　HTTP 如何接到剪映

HTTP 规定请求和响应的含义。请求有方法、目标路径、头部和可选正文。响应有状态码、头部和可选正文。GET 常用于读取，POST 可提交一组参数。正文可用 JSON。此处 Node 使用 `fetch` 访问剪映本机 HTTP 服务。首次访问需要可用的 TCP 连接，后续可以复用连接，也可能因空闲关闭或服务重启而重建。前一段的内部 TCP 连接止于 Node 后端，HTTP 使用面向剪映的另一条连接。[HTTP 基础](https://developer.mozilla.org/en-US/docs/Web/HTTP/Guides/Overview)

| 阶段 | 连接器在做什么 |
|---|---|
| 找服务 | 从原生发现记录取得端口和凭据，构造本机 HTTP 地址。该记录和 shared-backend.json 是两份记录 |
| 检查服务 | 访问原生 health 接口，确认存活、能力与版本 |
| 协商协议 | POST handshake，发送握手版本、插件版本、支持的桥接协议范围。检查选定协议，适用时复用缓存 |
| 核对目标 | 查询登录、功能、工程、会话。读 `/editor/state`，通过 `POST /editor/agent/sessions` 查询会话 |
| 发起任务 | 确认上下文没变，准备附件，写请求记录，调用 `POST /editor/task` |
| 查询任务 | 核对原生实例和任务，调用 `GET /editor/task?taskId=edit-7` |

上面出现四种不同的握手。TCP 握手确保通道可用，MCP initialize 协商宿主与前端，join 协商两个 Node 角色，原生 handshake 协商连接器与剪映。某一层成功不能保证下一层也成功。这里没有经过可选的 HTTP MCP 入口，也无需为普通多轨任务先打开 Hub 网页。

### 8　哪一步真正进入剪映内部 Agent

到 `POST /editor/task` 为止，发布包能看到构造请求的 JS。后面是剪映原生端承接任务的边界。外部有足够证据确认任务关联了一个剪映 Agent 会话，剪映返回执行步骤、进度和结果。可用下面的功能模型理解原生端，但不能据此确定其具体函数名或模型调用次数。

```text
定位工程和 Agent 会话 → 结合现有工程、素材和目标做决策
                      → 执行具体编辑操作 → 更新步骤与任务状态
                      → 形成对话结果，保留编辑后的工程
```

上次外部只提交了一个精修目标。实际反馈出现视觉事件信息提取、添加转场、添加原始素材、片段缩放、调整音量、画布位置等步骤。组合到一起可以解释画中画的形成。一个步骤标题可能代表多次底层操作，也可能只是进度文案。还不能确定内部用了哪些私有 Tool、是否使用 MCP、有哪些隐藏提示或如何在本地和云端分工。

### 9　结果怎样一层一层返回

```mermaid
sequenceDiagram
  participant H as Codex
  participant F as Node 前端
  participant B as Node 后端
  participant J as 剪映原生端
  H->>F: id 7 · tools/call · submit_task
  F->>B: sequence 23 · request
  B->>J: POST /editor/task
  J-->>B: HTTP 响应 · taskId、状态等
  B-->>F: sequence 23 · result · 包含 heartbeat
  F-->>H: id 7 · result
  Note over J: 原生任务可以继续运行
  loop 按回执等待直至终态
    H->>F: 新 id · get_task · 原 taskId 和 cursor
    F->>B: 新 sequence · request
    B->>J: GET /editor/state，核对实例
    B->>J: GET /editor/task?taskId=edit-7
    J-->>B: 状态、步骤、事件等
    B-->>F: 过滤事件，整理下一步或终态
    F-->>H: 同一轮查询的 id 与结果
  end
```

第一次响应可以很快。后端取到原生任务对象后，`editorTaskResult` 排除 prompt、attachmentPaths 等字段，清理长文本，限制返回的上下文，按状态补入 heartbeat。随后通过内部 `sequence` 配对，前端再按原始 `id` 写回 stdout。下面是简化的工具结果片段。

```json
{
  "taskId":"edit-7","status":"running","terminal":false,
  "heartbeat":{"tool":"get_task","pollAfterMs":1000,
    "arguments":{"kind":"editor","taskId":"edit-7","cursor":0}}
}
```

这里的 heartbeat 是**下一步查询指引**。普通路径示例为 1000 毫秒，等待用户时可能不同，实际按回执。没有一根持续几分钟的 HTTP 请求一直等着成片。查询使用新的 JSON-RPC id。

```json
{"jsonrpc":"2.0","id":8,"method":"tools/call","params":{"name":"get_task","arguments":{"kind":"editor","taskId":"edit-7","cursor":0}}}
```

假设剪映返回事件编号 1、2、3、4，宿主已读到 2。本版 editor 分支向原生端查询时 URL 只带 taskId，后端通过 `event.cursor > cursor` 留下 3、4。下一次应采用回执给出的 cursor。无新事件仍可能是正常运行。另有 MCP 的 `notifications/progress` 可在特定调用期间配合 progressToken 使用，和持续追踪剪辑任务的 get_task 轮询分开。

| 编号 | 它标识什么 | 下一轮查询是否变化 |
|---|---|---|
| JSON-RPC id | 单次外部问答 | 换一个 |
| sequence | 某条内部连接上的一次问答 | 在该连接内递增 |
| connectorId | 一个前端与后端的连接身份 | 与连接生命周期相关 |
| hostConversationId | 外部宿主对话 | 同一对话沿用，仅传给声明它的工具 |
| projectId / agentSessionId | 剪映工程 / 该工程内的 Agent 会话 | 续剪时先核对 |
| contextVersion | 提交所依据的会话上下文版本 | 会话有变化就要重新读 |
| requestId / taskId | 一次业务提交 / 受理后的任务 | 本例两者值相同，跟进时用原 taskId |
| cursor | 已读取的事件位置 | 随事件推进 |

**异常恢复**　如果提交超时，客户端可能已经接单。回执为 unknown 时按原任务查，避免重复编辑。遇到 waiting_user 则看回执要求的用户交互。查询遇到 Unknown editor task 时，可能是连接器自己的请求记录里没有该项，甚至还没向剪映查询。之前能看到在剪映自行发起的活动任务，却不能通过这个连接器跟进详情，就符合该实现。

### 10　用本机历史记录检验理解

| 12 月 12 日，北京时间 | 可观察到的事实 |
|---|---|
| 17:31:45.765 | 后端 PID 15862 收到 submit_task |
| 17:31:45.923 | 剪映 POST 回应 200，原生调用日志耗时 138 毫秒 |
| 17:31:45.924 | 工具完成这一轮调用，状态 running |
| 17:31:45.990 | 这次的后端停止 |
| 17:32:11.627 | 后端 PID 15992 首次查到该任务仍在运行 |
| 17:35:36.948 | 记录 completed，累计 202 次 running、1 次 completed 的 get_task 结果 |
| 17:35:47.887 | 预览准备回执 prepared |

本次重新按任务标识核对了 203 条 get_task 工具结果。首次 running 至观察到 completed 相隔约 231 秒。203 次查询不能换算成内部模型推理次数。最值得注意的是提交方后端已经退出，任务仍可被另一个后端查到。连接器在提交前写入 `editor-requests.json`，后续实例能恢复记录，并检查剪映端进程与实例身份。原生客户端重启或换了状态目录时，这条恢复路径可能失效。[提交日志](</Users/mufan/Library/Caches/JianyingHubMCP/15862/mcp-events-2026-12-12.jsonl>) · [查询日志](</Users/mufan/Library/Caches/JianyingHubMCP/15992/mcp-events-2026-12-12.jsonl>) · [预览日志](</Users/mufan/Library/Caches/JianyingHubMCP/17169/mcp-events-2026-12-12.jsonl>)

### 11　WebRTC 在哪一段使用

把「查询、播放、导出」分开看。查询结果主要是结构化状态和说明。预览接收的是可播放媒体。导出才负责生成正式文件。一个剪辑任务无需靠 WebRTC 回报进度。

**WebRTC** 是提供实时音视频等能力的一组技术和接口。此包的 `video-app.html` 有 `RTCPeerConnection`、`setRemoteDescription`、`createAnswer`、`onicecandidate` 和 `ontrack`。以支持卡片的多轨实时预览为例，可分三路理解。

1. **准备与控制。** `preview_video` 返回预览所需数据。宿主可读取 UI 资源，在隔离界面运行播放器。卡片调用 `video_card_player` 等操作控制打开、播放、拖动、暂停。
2. **信令。** 双方先交换怎样播放的描述。SDP offer 列出媒体等参数，卡片设置远端描述并生成 answer。ICE 候选提供可能的连接路径。信令可通过已有应用通信手段传输。WebSocket 是一种持续双向消息通道，和 WebRTC 是两个概念，不能仅凭代码中出现它就认定所有预览都经 WebSocket 传视频。
3. **媒体。** 连接协商成功后，播放器通过 ontrack 收到音视频轨，交给媒体元素播放。模型不会由此自动收到每帧图像。文件预览、导出物卡片也不一定走实时流。[WebRTC 信令与媒体](https://developer.mozilla.org/en-US/docs/Web/API/WebRTC_API/Signaling_and_video_calling) · [MCP Apps](https://modelcontextprotocol.io/extensions/apps/overview)

上次剪映报告了 5 个新转场和 3 处画中画。预览元数据对应 1080 × 1920、114.8 秒，宿主报告不支持 MCP Apps。已验证任务回执和预览准备，未在聊天中逐帧核实，也没有正式导出。

## 第二部分　Tool、Skill 与可观察边界

### 12　先区分六种信息

| 内容 | 形态与位置 | 谁在何时使用 |
|---|---|---|
| 初始化 instructions | 初始化响应中的文本 | 宿主在握手时取得服务级说明 |
| Tool 定义 | 名称、描述、inputSchema、元数据 | 宿主从 tools/list 发现，模型据此选择操作 |
| Tool 实现 | 注册表、handler、业务模块 | 外部模型选择工具后，由 Node 执行对应处理函数 |
| Skill | SKILL.md、参考文档和资产 | 宿主发现技能，外部 Agent 按需读取并依据它组织调用 |
| Resource | 可按 URI 读取的内容，当前目录主要为卡片 HTML | 支持的宿主读取并展示界面 |
| 剪映内部执行能力 | 原生应用或关联服务管理 | 通过任务受理与返回结果观察，无法从外部目录完整枚举 |

例如「接着改刚才的片子」这句话没有项目 ID。Skill 可以指导先恢复绑定。Tool 定义说明要传哪些参数。工具实现处理恢复和校验，最终由剪映侧找到正确工程。三者都和这一次操作有关，发挥的作用不同。

### 13　一个 Tool 到底是什么

Tool 是外部可按名字调用的一项能力。工具定义相当于接口契约。例如当前 `list_projects` 定义的要点如下。

```json
{
  "name":"list_projects",
  "inputSchema":{
    "type":"object",
    "properties":{
      "query":{"type":"string","maxLength":256},
      "kind":{"type":"string","enum":["editor","hub"]},
      "pageSize":{"type":"integer","minimum":1,"maximum":50,"default":20},
      "cursor":{"type":"string","maxLength":128}
    },
    "required":[],
    "additionalProperties":false
  }
}
```

JSON Schema 描述一份数据应当长什么样。这里允许不填筛选条件，pageSize 要是 1 到 50 的整数，额外键不被允许。草稿分页的 cursor 是字符串，任务进度的 cursor 是整数。名字相同并不意味着语义或类型相同。对 `submit_task` 还需看 `oneOf` 分支。editor 要 projectId，hub 要 workspaceId，不能只看最外层 required。[MCP 工具规范](https://modelcontextprotocol.io/specification/2025-11-25/server/tools)

**实现端如何找到函数？** 在 `shared-backend.mjs`，`createToolRegistry` 遍历工具分组，检查名称、重复项和 handler 是否存在。接到请求时通过工具名取注册项，检查参数和所需的客户端能力，调用 handler。有些工具可以提前在连接器内返回，有些要进入剪映。下面是示意代码，仅保留关键关系。

```js
const registry = new Map()
registry.set("submit_task", {
  spec: submitDefinition,
  handler: args => groups[args.kind].submit(args)
})
const entry = registry.get(message.params.name)
const args = message.params.arguments
validate(entry.spec.inputSchema, args)
const result = await entry.handler(args)
```

真实多轨链路可从文末链接顺着读。

```text
前端 dispatchRequest
→ 共享后端 dispatch
→ executeToolCall 按 params.name 查 registry
→ 根据 kind 选 groups.editor
→ submit_task handler 准备绑定、核对登录与会话
→ EditorBridge.submit 处理重复请求、素材、上下文和请求记录
→ pc.request 向剪映提交 POST /editor/task
→ editorTaskResult 对原生结果做筛选和转换
```

`list_projects` 走工程查询，`export_video` 有单独的导出逻辑。无需把每个操作都变成发给模型的自然语言。相反，添加转场、选镜头和做画中画在这个对外接口中没有各自的底层工具，外部通过任务意图让剪映完成。

### 14　全部 30 个工具

当前会话发现 27 个可供外部模型选择的剪映工具。本机目录另有 3 个仅 App 可见。名称依据本次实际返回，分类为了方便学习。[可搜索的完整参数与说明](./剪映%20MCP%20通信演示与工具查询.html)

| 分类 | 工具 | 作用 |
|---|---|---|
| 工程 | `list_projects` | 按名称、场景、分页查询工程 |
| 工程 | `create_project` | 创建空白草稿 |
| 工程 | `open_project` | 打开指定工程 |
| 工程 | `get_jianying_state` | 查询客户端和工程状态，必要时可唤起客户端 |
| 工程 | `find_nodes` | 查询绑定的 Hub 画布节点，不能当作通用时间线读取接口 |
| 会话 | `get_agent_sessions` | 查询剪映会话、恢复绑定、读取上下文版本 |
| 会话 | `switch_agent_session` | 经明确选择切换并调整绑定 |
| 窗口 | `set_assistant` | 展开或收起助手面板 |
| 窗口 | `set_editor_window_layout` | 调整多轨窗口布局 |
| 任务 | `submit_task` | 向已有会话提交创作目标 |
| 任务 | `create_and_submit_task` | 新建工程并进入制作流程 |
| 任务 | `open_and_submit_task` | 打开已有工程并进入制作流程 |
| 任务 | `resume_open_and_submit_task` | Hub 画布就绪后用 resumeToken 续接 |
| 任务 | `get_task` | 取任务状态、增量事件、结果与下一步 |
| 任务 | `cancel_task` | 根据明确的停止要求取消原任务 |
| 任务 | `respond_interaction` | 回传用户选择或确认，可供模型和 App 使用 |
| 交付 | `preview_video` | 准备视频预览 |
| 交付 | `export_video` | 正式导出，按场景支持视频或其他产物 |
| 交付 | `preview_export_artifact` | 展示音频、字幕、GIF 或 MOV 等导出物 |
| 客户端 | `get_jianying_installation` | 查询安装状态 |
| 客户端 | `install_jianying` | 按条件触发安装或修复流程 |
| 客户端 | `get_jianying_login_state` | 按卡片查询登录或新人礼相关状态 |
| 客户端 | `show_client_install` | 展示安装卡片 |
| 客户端 | `show_client_update` | 展示升级卡片 |
| 交互 | `show_task_interaction` | 展示原任务的交互卡片 |
| 支持 | `claim_invite_reward` | 邀请、查询进度或领奖 |
| 支持 | `get_deeplink` | 获取或打开帮助、客服入口 |
| 仅 App | `video_card_action` | 从预览卡打开工程、导出弹窗或全屏等 |
| 仅 App | `video_card_player` | 预览播放器会话与播放控制 |
| 仅 App | `interaction_card_action` | 从交互卡刷新、跟进或回传操作 |

区分 30 和 27 的关键是 `_meta.ui.visibility`。3 项明确只含 `app`。支持卡片与否还影响宿主能否展示这里的 UI。工具数量和内部编辑引擎功能数量没有固定比例。

### 15　Skill 如何安装、读取和使用

剪映官方[安装指南](https://jianying.com/jianying-pc-mcp.md)将 STDIO 注册和 Skill 安装列为两个步骤。本机的剪映配套技能为一个 `jianying-create`，其压缩包单独分发，安装后有 1 个入口、6 个参考文档和 2 张图片。这个 Skill 以 Markdown 为主。其他项目的 Skill 也可以附程序脚本。

| 本机文件 | 负责什么 |
|---|---|
| [SKILL.md](</Users/mufan/.agents/skills/jianying-create/SKILL.md>) | 开头 YAML 描述技能名称、场景与展示信息，正文给出使用流程、任务路由和回执处理 |
| [routing-and-recipes.md](</Users/mufan/.agents/skills/jianying-create/references/routing-and-recipes.md>) | 工程类型选择、制作流程、素材分批 |
| [session-and-window.md](</Users/mufan/.agents/skills/jianying-create/references/session-and-window.md>) | 对话绑定、项目切换、窗口处理 |
| [interactions-and-cards.md](</Users/mufan/.agents/skills/jianying-create/references/interactions-and-cards.md>) | 任务交互、确认、卡片处理 |
| [preview-and-export.md](</Users/mufan/.agents/skills/jianying-create/references/preview-and-export.md>) | 成片预览、导出和异常处理 |
| [install-upgrade-and-support.md](</Users/mufan/.agents/skills/jianying-create/references/install-upgrade-and-support.md>) | 安装、升级、反馈 |
| [safety-and-compliance.md](</Users/mufan/.agents/skills/jianying-create/references/safety-and-compliance.md>) | 创作合规和素材使用边界 |
| assets 内的 icon.png 与 doubao-jianying-feedback-qr.png | 技能图标、反馈二维码 |

本会话中宿主提供可用 Skill 的名称、路径等信息，外部 Agent 需要时读取文件，再按场景读取参考文档。没有名为 `jianying-create` 的 MCP Tool，也没有在每次调用中发送整个 SKILL.md 的步骤。宿主对工具发现、筛选和说明载入的策略可以不同。

**按同一套工具走三条不同的路。**

- 用户说「列一下最近草稿」。读技能路由后调用 `list_projects` 即可。不要把目录发现的 tools/list 和工程查询的 list_projects 搞混。
- 用户说「接着改刚才的片子」。查绑定会话，读取 contextVersion，走 `submit_task → get_task → preview_video`。具体顺序服从回执和交互状态。
- 用户说「新建画布做故事片」。可走 `create_and_submit_task` 的 hub 分支，按返回的浏览器动作打开画布，拿 resumeToken 续接，再按任务查询。Hub 的页面上下文与多轨工程不同。

**还有一层很容易漏掉的文字。** 发布包的 `buildEditorTaskPrompt` 会检查通道，legacy 和 studio 可以在目标前加不同的执行或包装指引。外部 Skill、初始化 instructions、工具 description 和 JS 拼接出来的任务文字可以同时存在。一段文字能影响行为，并不证明它是剪映内部的某个 Skill 文件。

### 16　4 个 UI 资源

| 目录里的 URI | 对应界面 |
|---|---|
| `ui://jianying/exported-video/v1` | 视频预览卡 |
| `ui://jianying/export-artifact/v1` | 导出物展示 |
| `ui://jianying/task-interaction/v1` | 用户交互 |
| `ui://jianying/client-update/v1` | 安装或升级卡 |

宿主可根据工具元数据中的 resourceUri 找到界面资源，用 `resources/read` 取内容。应用 UI 可在宿主支持下发起卡片专用操作。URI 是资源标识，不能直接当做可在普通浏览器打开的公网网址。

### 17　下载 npm 包后到底能看到什么

| 内容 | 能否在这个 npm 包里看到 |
|---|---|
| MCP 消息读取、内部 TCP、原生 HTTP 调用 | 能。主要在 server.mjs 和 shared-backend.mjs |
| 当前工具名称、描述、参数与可见性 | 能。mcp-catalog.json 和运行时注册逻辑 |
| 部分原生调用前的 prompt 拼接、回执过滤、错误处理 | 能。看 buildEditorTaskPrompt、editorTaskResult 等 |
| 浏览器网关与卡片界面代码 | 能。可见打包后的 JS 与 HTML，有一些经过压缩 |
| 外部 jianying-create 的完整 Markdown | 这套安装里另从 Skill 压缩包取得 |
| 原生编辑器引擎、全部内部模型与工具源码、内部所有提示词 | 外部 npm 包没有提供这些内容 |

可读的 JS 是发布制品，可能已合并模块、压缩或变换标识符。无法因此认定拿到了原始工程、构建脚本、测试、历史或开源授权。见[包内许可声明](</Users/mufan/.npm/_npx/326911970ab8032d/node_modules/@capcut/jianying-mcp/LICENSE>)。

### 18　抓包能看到剪映内部 Agent 的 Tool 和 Skill 吗

先问一个判定问题。**目标信息曾经以什么形式经过你正在观察的边界？** 如果它只在某个进程自己的内存中出现，或只在云上的另一个服务之间传递，本机任何网络抓包都无法直接还原它。

| 观察对象 | 最多可能获得什么 | 无法单靠它证明什么 |
|---|---|---|
| 普通网卡抓包 | 经过所选接口的网络流量 | STDIO 管道里的 MCP 内容，或一定覆盖本机回环 |
| 本机回环 TCP | 在具备权限、流量确实经过该接口且应用内容可读时，可能观察到外部连接器封装 | 剪映内部有哪些全部函数或 Skill |
| 原生桥 HTTP | 外部提交字段、加工后的目标、任务状态和返回事件 | 剪映如何把请求继续组织成完整的模型上下文 |
| 客户端与云服务之间的加密连接 | 一般可见部分连接元数据、流量规模和时间 | 仅凭密文得出 prompt、工具 schema、完整正文 |
| 自己获授权查看的应用日志、工具回执 | 已记录的步骤、状态或显式工具名 | 没有被记录的调用及完整实现 |

假设在合法可读的接口里看到 `添加转场`，能证明存在这条步骤说明。若明确看见工具名和一组参数，能说明这次接口传递了这组信息。若拿到完整工具目录，也只能说明该目录在这个版本、该会话和权限下暴露了什么。即便看到完整提示文本，也可能是运行时拼接的，不能直接还原原文件、路径和全部 Skill。

可先利用官方目录、公开回执和本机日志做对照。研究时只处理自己有权查看的数据，分享记录前移除凭据、设备与账户标识、工程路径和素材正文。本讲义没有拦截加密会话或采集内部凭据。[Wireshark 捕获说明](https://www.wireshark.org/docs/wsug_html_chunked/ChCapCaptureFilterSection.html) · [TLS 1.3](https://www.rfc-editor.org/rfc/rfc8446.html)

### 19　按代码阅读的最短路径

行号针对本机 0.8.111，更新后可按函数名重新搜索。建议先读多轨 editor 路径，再看 Hub。

| 阅读问题 | 位置 |
|---|---|
| 怎样按行收消息、返回原 id | [stdin](</Users/mufan/.npm/_npx/326911970ab8032d/node_modules/@capcut/jianying-mcp/runtime/server.mjs#L10361>)、[dispatchRequest 调用](</Users/mufan/.npm/_npx/326911970ab8032d/node_modules/@capcut/jianying-mcp/runtime/server.mjs#L10432>)、[stdout](</Users/mufan/.npm/_npx/326911970ab8032d/node_modules/@capcut/jianying-mcp/runtime/server.mjs#L10074>) |
| 为什么只查目录很快 | [静态响应](</Users/mufan/.npm/_npx/326911970ab8032d/node_modules/@capcut/jianying-mcp/runtime/server.mjs#L8097>)、[目录](</Users/mufan/.npm/_npx/326911970ab8032d/node_modules/@capcut/jianying-mcp/runtime/mcp-catalog.json>) |
| 两个 Node 进程怎样通信 | [分帧](</Users/mufan/.npm/_npx/326911970ab8032d/node_modules/@capcut/jianying-mcp/runtime/server.mjs#L5357>)、[join](</Users/mufan/.npm/_npx/326911970ab8032d/node_modules/@capcut/jianying-mcp/runtime/server.mjs#L7127>)、[服务端校验](</Users/mufan/.npm/_npx/326911970ab8032d/node_modules/@capcut/jianying-mcp/runtime/server.mjs#L6827>)、[分派和返回](</Users/mufan/.npm/_npx/326911970ab8032d/node_modules/@capcut/jianying-mcp/runtime/server.mjs#L6916>)、[动态端口](</Users/mufan/.npm/_npx/326911970ab8032d/node_modules/@capcut/jianying-mcp/runtime/server.mjs#L6951>) |
| 为什么能共享又能隔离 | [npmHostScopeId](</Users/mufan/.npm/_npx/326911970ab8032d/node_modules/@capcut/jianying-mcp/runtime/server.mjs#L9770>)、[后端启动](</Users/mufan/.npm/_npx/326911970ab8032d/node_modules/@capcut/jianying-mcp/runtime/server.mjs#L7608>) |
| Tool 如何变成 JS 调用 | [注册表](</Users/mufan/.npm/_npx/326911970ab8032d/node_modules/@capcut/jianying-mcp/runtime/shared-backend.mjs#L7289>)、[组装](</Users/mufan/.npm/_npx/326911970ab8032d/node_modules/@capcut/jianying-mcp/runtime/shared-backend.mjs#L25284>)、[查表执行](</Users/mufan/.npm/_npx/326911970ab8032d/node_modules/@capcut/jianying-mcp/runtime/shared-backend.mjs#L25456>)、[场景分派](</Users/mufan/.npm/_npx/326911970ab8032d/node_modules/@capcut/jianying-mcp/runtime/shared-backend.mjs#L19676>)、[editor handlers](</Users/mufan/.npm/_npx/326911970ab8032d/node_modules/@capcut/jianying-mcp/runtime/shared-backend.mjs#L16881>) |
| 原生客户端在哪里 | [本机地址](</Users/mufan/.npm/_npx/326911970ab8032d/node_modules/@capcut/jianying-mcp/runtime/shared-backend.mjs#L17942>)、[fetch](</Users/mufan/.npm/_npx/326911970ab8032d/node_modules/@capcut/jianying-mcp/runtime/shared-backend.mjs#L17988>)、[兼容握手](</Users/mufan/.npm/_npx/326911970ab8032d/node_modules/@capcut/jianying-mcp/runtime/shared-backend.mjs#L17819>)、[HTTP 请求](</Users/mufan/.npm/_npx/326911970ab8032d/node_modules/@capcut/jianying-mcp/runtime/shared-backend.mjs#L18174>) |
| 哪些内容真的送到了剪映 | [准备 prompt](</Users/mufan/.npm/_npx/326911970ab8032d/node_modules/@capcut/jianying-mcp/runtime/shared-backend.mjs#L18815>)、[提交](</Users/mufan/.npm/_npx/326911970ab8032d/node_modules/@capcut/jianying-mcp/runtime/shared-backend.mjs#L19211>)、[原生 POST](</Users/mufan/.npm/_npx/326911970ab8032d/node_modules/@capcut/jianying-mcp/runtime/shared-backend.mjs#L19261>) |
| 哪些内容带回外部 | [进度建议](</Users/mufan/.npm/_npx/326911970ab8032d/node_modules/@capcut/jianying-mcp/runtime/shared-backend.mjs#L4573>)、[结果筛选](</Users/mufan/.npm/_npx/326911970ab8032d/node_modules/@capcut/jianying-mcp/runtime/shared-backend.mjs#L18827>)、[查任务和过滤事件](</Users/mufan/.npm/_npx/326911970ab8032d/node_modules/@capcut/jianying-mcp/runtime/shared-backend.mjs#L19288>) |
| 卡片和模型的区别 | [应用专用工具](</Users/mufan/.npm/_npx/326911970ab8032d/node_modules/@capcut/jianying-mcp/runtime/shared-backend.mjs#L11134>)、[资源分派](</Users/mufan/.npm/_npx/326911970ab8032d/node_modules/@capcut/jianying-mcp/runtime/shared-backend.mjs#L25354>)、[播放器](</Users/mufan/.npm/_npx/326911970ab8032d/node_modules/@capcut/jianying-mcp/runtime/video-app.html>)，搜索 RTCPeerConnection、ontrack、video_card_player |

**自测**　为什么 30 个工具可列出，剪映仍可能未就绪？为什么 HTTP 返回 200，仍不能说剪辑完成？为什么发任务的进程退出后，另一个进程却可以接着查询？为什么看到了画中画步骤，工具目录里却没有画中画接口？能从第 4、9、10、14 节分别找到依据，就能把协议、连接器和原生执行三个层次分清楚。

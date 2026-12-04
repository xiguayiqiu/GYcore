# 更新日志

所有重要变更记录在此文件，格式基于 [Keep a Changelog](https://keepachangelog.com/zh-CN/1.1.0/)。


## [1.5.1-beta] - 2026-12-04

### 新增 SSH 管理

- 侧栏新增「SSH 管理」入口，桌面与移动端同一套界面，分「连接 / 密钥 / 终端」三个页签
- 连接配置增删改查：卡片列表支持搜索、按最近使用排序、编辑与删除；认证方式覆盖密码 / 私钥 / Agent；新建和编辑都能先「测试连接」再保存
- 密钥管理：应用内生成 ed25519 与 RSA（可选位数），支持粘贴或选择文件导入私钥 / 公钥，可改名与注释、删除；列表显示 SHA256 指纹和是否含私钥
- SSH 终端双向透传（不开放本地端口），随布局变化实时调整行列；活跃会话列表显示连接状态、可断开、可直接进终端或执行快捷命令；连接后自动识别远端系统并缓存，卡片按发行版显示图标
- 连接与密钥保存在本机用户配置目录；列表和详情一律不回传密码，私钥不出本地
- 设置 → SSH 客户端新增默认端口 / 默认用户名 / 默认认证方式 / 默认超时，新建连接自动继承
- 中英文文案全量补齐

### 修复

- **手机上看终端内容，长按就能选中并复制**：长按文字会高亮选中，松手后选区上方浮出「复制 / 粘贴 / 全选 / 取消」小工具条；选区两端有小圆点，按住拖动可以精确调整范围。长按空白处同样会弹出工具条，方便直接粘贴
- **容器终端和本机终端里长按选字之前不生效**：现在本机、容器、SSH 三种终端表现一致
- **修改已保存的 SSH 连接后，保存和测试连接点了没反应**：编辑时不用再重新输密码（留空就是沿用原来的密码），保存和测试连接都能正常执行；有必填项没填时会自动跳到那一栏并给出提示
- **内置 Skill 商城打不开**：商城链接已修正，现在可以正常打开并加载技能列表
- 修复一个会导致新版本无法打包的问题

## [1.5-beta] - 2026-12-02

### 上下文记忆模块重构，多模型差异化适配

- 完整实现三大核心子模块：上下文计算（`calculator.go`）、上下文压缩（`compressor.go`）、上下文记忆（`memory.go`），各模块低耦合可扩展，后续新增大模型只需在模型特性表追加一行
- 内置 13 类主流大模型（qwen / deepseek / glm / kimi / openai / anthropic / google / bytedance / tencent / meta / mistral 全系列）的官方窗口参数表，精准覆盖 8K 到 10M 各类 token 容量；支持 `long` / `1m` / `2m` / `10m` 后缀自动上 upscale 至百万级窗口
- 实现 4 种差异化 tokenizer（CJK 混合 / Claude cl100k / LLaMA bpe / 默认按字符估算），不同模型自动走各自编码规则，估算精度统一提升
- 新增 80% 阈值自动压缩触发：当前上下文占用达到模型最大窗口的 80% 时自动触发压缩 + 持久化记录，不再依赖原先预算（budget）比较
- 新增三平台记忆文件路径自动适配：Linux `/home/$USER/.config/GYcore/memory/progress.md`、Android `/sdcard/GYcore/memory/progress.md`、Windows `C:\Users\[用户]\GYcore\memory\progress.md`，目录不存在时自动创建
- 记忆文件结构化写入三类核心信息：当前执行的任务内容、未完成待办任务列表、已完成任务清单，Markdown 格式易读易解析
- 压缩后自动生成衔接 Prompt，引导大模型读取 progress.md 完整承接历史上下文，无感知继续执行未完成任务
- `contextmanager.go` 重构为 thin wrapper，原有全部导出 API（`GetContextUsage` / `CompressTurns` / `estimateTokens` / `effectiveWindow` 等）完全保持不变，`llmservice.go` / `agentservice.go` 等调用方零改动
- 单元测试 14 个全通过（含 `-race` detector），覆盖模型特性表查找、差异化 token 估算、阈值触发、滑动/摘要/自动三种压缩策略、孤儿 tool 消息清理、记忆文件读写、压缩后衔接 Prompt 全场景
- **Bug 修复**：前端上下文占用栏无论切换任何模型都固定显示 64K 的根因修复。原因为 `settingsservice.go` 保存设置时优先信任前端传入的 `ContextWindow` 静态值，且 `llmservice.go` / `agentservice.go` 中所有 `GetContextUsage` / `CompressTurns` / `budgetForContext` 调用均未传入模型名、直接使用 `cfg.ContextWindow` 静态值；本次修复：(1) `settingsservice.go` 保存时改为**模型推断优先**——只要能从模型名推断出窗口就覆盖旧值，永远与当前模型对齐；(2) `contextmanager.go` 新增 `effectiveWindowForModel` / `budgetForContextForModel` 模型感知版本；(3) `llmservice.go` 全部 5 处、`agentservice.go` 全部 4 处调用点统一改为走 `GetContextUsageForModel` / `CompressTurnsForModel`，window 参数传 0 让特性表自动驱动。修复后 deepseek-chat=64K、claude-3-opus=200K、gpt-4o=128K、qwen-max=128K 等各模型窗口精准匹配官方值，编译通过、全量单元测试通过、race detector 无警告

### 全新多Agent架构，渗透测试全面提速

#### 总体架构图

```mermaid
graph TB
    subgraph Main[main.go - Wails 应用入口]
        ORCH[multi_agent.Orchestrator]
        MAIN_DEP[server.NewMultiAgentRuntimeDeps]
    end

    subgraph Bridge[适配层 server/multi_agent_adapter.go]
        AD_LLM[llmRuntimeAdapter]
        AD_EXEC[execRuntimeAdapter]
    end

    subgraph Legacy[旧架构 - server/missionservice.go]
        LLMSVC[llmStream.ChatStream]
        EXEC[exec / ExecStreaming]
    end

    subgraph Core[核心包 server/multi_agent - 15 个源文件]
        EB[EventBus - 消息路由中枢]
        REG[AgentRegistry - 工厂创建]
        LC[AgentLifecycleManager - 状态机]
        RM[RetryManager - 重试/降级]
        WS[Workspace - 跨OS路径映射]
    end

    subgraph Agents[五类核心 Agent]
        TA[TaskAnalyst<br/>仅拆解]
        TD[TaskDispatcher<br/>仅路由]
        WK[WorkerAgent<br/>专项执行]
        OB[ObserverAgent<br/>全局监控]
        RA[ReportAgent<br/>聚合报告]
    end

    subgraph Workers[13 类专项 Worker]
        direction LR
        W1[NetworkScan]
        W2[PortScan]
        W3[WebAnalyst]
        W4[VulnAssess]
        W5[ReverseEng]
        W6[PassCrack]
        W7[WiFiAudit]
        W8[BT/IoT/Mobile/Cloud...]
    end

    subgraph Executor[执行器层]
        LEX[LLMBackedExecutor<br/>多轮 LLM + 工具调用]
        Demo[DemoExecutors<br/>端口扫描/Web分析/漏洞评估]
    end

    subgraph Report[子任务报告路径]
        Linux["Linux: /tmp/GYcore/work/[任务名]/小任务总结/xxx.md"]
        Win["Windows: C:\\User\\[当前用户]\\.GYcore\\work\\[任务名]\\小任务总结\\xxx.md"]
        And["Android: /sdcard/GYcore/work/[任务名]/小任务总结/xxx.md"]
    end

    ORCH -->|SetDeps| MAIN_DEP
    MAIN_DEP --> AD_LLM
    MAIN_DEP --> AD_EXEC
    AD_LLM --> LLMSVC
    AD_EXEC --> EXEC

    ORCH --> EB
    ORCH --> REG
    ORCH --> LC
    ORCH --> RM

    EB --> TA
    EB --> TD
    EB --> OB
    EB --> RA
    EB --> WK

    TA -->|MsgRouteTask| TD
    TD -->|MsgExecuteTask| WK
    WK -->|MsgObserveStatus| OB
    OB -->|MsgTaskProgress| TA
    OB -->|MsgTaskComplete| RA
    RA -->|写总报告| Report

    WK --> Workers
    WK --> LEX
    WK --> Demo
    LEX -->|LLM 驱动| LLMSVC
    LEX -->|工具执行| EXEC
    LEX -->|writeSubTaskReport| Report

    style Main fill:#4a90d9,color:#fff
    style Bridge fill:#9d5bd0,color:#fff
    style Legacy fill:#888,color:#eee
    style Core fill:#2ecc71,color:#fff
    style Agents fill:#e74c3c,color:#fff
    style Workers fill:#f39c12,color:#fff
    style Executor fill:#1abc9c,color:#fff
    style Report fill:#34495e,color:#ecf0f1
```

#### 子任务执行流程

```mermaid
sequenceDiagram
    participant U as 用户/前端
    participant O as Orchestrator
    participant TA as TaskAnalyst
    participant TD as TaskDispatcher
    participant WK as WorkerAgent
    participant LLM as LLMBackedExecutor
    participant EB as EventBus
    participant OB as ObserverAgent
    participant RA as ReportAgent

    U->>O: SubmitTask(rawTask)
    O->>EB: Publish MsgAnalyzeTask
    EB->>TA: 路由到 TaskAnalyst
    TA->>TA: 启发式拆解 → AnalyzedTask(SubTask清单 + TaskScope)
    TA->>EB: Publish MsgRouteTask
    EB->>TD: 路由到 TaskDispatcher
    TD->>TD: 能力匹配 + 负载均衡 + 懒创建 Worker
    loop 每个 SubTask
        TD->>EB: Publish MsgExecuteTask
        EB->>WK: 路由到对应 WorkerAgent
        WK->>WK: 状态 Running
        WK->>LLM: Execute(subTask, scope, workspace)
        loop 多轮执行 (最多 5 步)
            LLM->>LLM: 构造 system + user prompt
            LLM->>LLM: ChatStream 多轮对话
            alt 模型输出 <tool>...</tool>
                LLM->>LLM: 解析工具命令
                LLM->>LLM: Exec(command, timeout)
                LLM->>LLM: 将 stdout/stderr 喂回 LLM
            end
            LLM->>LLM: 从正文提取 Findings
        end
        LLM-->>WK: WorkerResult(Content + Findings)
        WK->>WK: writeSubTaskReport(ws, subTask, result)
        Note over WK: 写入固定路径 Markdown
        WK->>EB: Publish MsgTaskProgress (进度100%)
        WK->>EB: Publish MsgObserveStatus (主动唤醒)
        WK->>WK: SleepAfterCompletion(ctx) 自动休眠
        EB->>OB: 路由
        OB->>OB: 更新快照 + 状态校验
    end
    OB->>EB: Publish MsgTaskComplete (全量完成)
    EB->>RA: 路由到 ReportAgent
    RA->>RA: 聚合所有 /小任务总结/*.md
    RA->>RA: 生成完整渗透测试总报告
    RA-->>U: 返回总报告路径 + 摘要
```

#### 工作空间目录结构

```mermaid
graph TD
    subgraph Linux
        L1["/tmp/GYcore/work/[任务名称]/"]
        L2["  ├── scope.json"]
        L3["  ├── 小任务总结/"]
        L4["  │   ├── network_discovery-xxx.md"]
        L5["  │   ├── port_scan-xxx.md"]
        L6["  │   ├── vuln_assess-xxx.md"]
        L7["  │   └── ... (各 Worker 按 SubTaskID 独立)"]
        L8["  └── 总报告/"]
        L9["      └── full_report.md"]
    end

    subgraph Windows
        W1["C:\\User\\[当前用户]\\.GYcore\\work\\[任务名称]/"]
        W2["  └── (结构同 Linux)"]
    end

    subgraph Android
        A1["/sdcard/GYcore/work/[任务名称]/"]
        A2["  └── (结构同 Linux)"]
    end

    style Linux fill:#1a1a2e,color:#eee
    style Windows fill:#0078d4,color:#fff
    style Android fill:#3ddc84,color:#000
```

#### 职责边界一览

| Agent | 源码 | 唯一职责 | 绝对不做 |
|---|---|---|---|
| TaskAnalyst | `task_analyst.go` | 接收原始任务 → 输出 AnalyzedTask(SubTask清单 + TaskScope + 约束) | 不派活、不执行、不写报告 |
| TaskDispatcher | `task_dispatcher.go` | 接收拆解结果 → 按 WorkerType 懒创建 Worker → 路由 MsgExecuteTask | 不拆解、不执行、不决策 |
| WorkerAgent | `worker_agent.go` | 接收子任务 → LLMBackedExecutor 多轮执行 → 写 Markdown 报告 → 休眠 | 不拆解、不派活、不监控全局 |
| ObserverAgent | `observer_agent.go` | 收集 MsgTaskProgress → 维护状态快照 → 推送变更 | 不执行、不决策、不写报告 |
| ReportAgent | `report_agent.go` | 全量完成后 → 聚合所有子任务 Markdown → 生成总报告 | 不拆解、不派活、不执行 |

---
## [1.4-beta] - 2026-12-01

### 全新 Android 移动端支持

- 首次发布 Android 手机/平板版本，同一份安装包自动适配手机底部标签导航与平板左侧侧边栏，覆盖对话、自主任务、终端、DroidSpace、技能、网页抓取、报告、全量设置等全部核心功能
- Android 端启动流程新增「欢迎 → 许可声明 → 环境检查 → 完成」四步引导，强调仅限授权安全测试，必须勾选同意才能进入登录；欢迎页已同步到桌面端，登录前强制展示，不会再出现先看到登录页、登录完才跳到欢迎页的情况
- Android 端原生适配 Root 权限：支持 Magisk / KernelSU 授权管理，DroidSpaces 相关操作直接以 root 执行，无需 sudo 密码；桌面端保持原有的 sudo/密码提权流程不变
- Android 专属设置页签「检查要求」：逐项检查 Root 权限、DroidSpaces CLI 可用性与内核要求，给出通过 / 需提权 / 不满足 / 无法判定的具体原因；支持重新检查和重新查看欢迎页
- 设置弹窗在手机上改为全屏 + 顶部横向滚动标签，在平板上恢复 720px 居中弹窗；输入框字号放大到 16px，避免 WebView 聚焦时自动缩放
- APK 安装后应用名显示为「GYcore」，包名统一为 `com.yiqiu.gycore`
- 语音助手、全局快捷键、RPC 服务在 Android 上自动隐藏（前后端同时屏蔽），设置面板对应页签也不显示

### 重要新功能

- **多线程下载器**（网页抓取页新增页签）：大文件自动分段并发下载（最多 16 线程，默认 6），每段支持断点续传；进度实时显示速度与百分比；下载产物统一落在 `~/Downloads/GYcore`（Android 走公共下载目录），可在文件管理器直接找到
- **设置 → 关于（全平台）**：展示程序 Logo、名称、版本号（v1.4-beta）、构建时间、运行平台（Linux amd64 / Android arm64）、Go 运行时等信息；支持一键复制诊断信息便于反馈问题；底部附授权测试声明与开源组件说明
- **系统盘库升级**：自动扫描 DroidSpaces App 已安装的容器系统盘，按容器名 + 系统盘大小展示为卡片，可直接设为本次启动使用的系统盘；启动按钮旁新增下拉选择器，选定后持久化到配置
- **DroidSpaces 功能对齐 v7.2**：新增守护进程启停、容器重启、PID 显示、系统盘 init 路径自定义；容器名默认不带 `ds-` 前缀，更直观；已识别的旧前缀容器自动兼容
- **Makefile 一键打 APK**：`make android` 自动完成交叉编译 + Gradle 打包，产物 `bin/GYcore-android-arm64.apk`；`make all` 已包含 Android，工具链缺失时自动跳过并给出安装提示
- **外部 API 新增联网能力**：`agent.send` 接口增加可选参数 `webFetch`，外部脚本同样可以让 Agent 联网搜索和抓取网页
- **设置主题新增「跟随系统」**：在深色 / 浅色之外增加自动跟随系统主题选项，切换系统主题时应用实时响应（兼容 Android WebView），不用重启
- **Windows 平台彻底禁用 DroidSpaces**：后端不支持时前端自动隐藏所有入口，设置面板也不显示 DroidSpace 页签，完全消除不可用选项的干扰

### 渗透任务体验大升级

- **作战控制台重构**：从原来的折叠卡片改为「左侧任务列表 + 右侧主控制台」布局，执行流按「思考 / 命令 / 抓取 / 输出」四类分块展示，运行中的任务自动置顶；支持拖拽调整任务栏宽度
- **决策过程实时反馈**：命令气泡现在逐字生成，不用等整轮模型调用完毕才凭空出现；等待模型响应或格式重试时执行流里会显示灰色提示行，后台在忙一目了然
- **终于能看到模型的思考过程**：之前思考气泡一直停在「模型思考中...」占位文案，现在真实的思考内容会实时流式显示（四件根因叠加已全部修掉：前端非响应式 Map、后端不写快照、节流丢内容、任务收尾删空步骤）
- **任务跑完不再空等报告**：完成后会显示「正在生成最终报告...」提示，生成完毕自动展示完整报告（之前后端写 `success` 前端等 `completed` 对不上导致报告已生成却不显示）；任务收尾时结论型步骤会正确标记为成功，不再卡在 THINKING 状态
- **失败时智能终止而非烧光步数**：同一条命令连续失败 3 次且错误一致时提前终止，给出结论性总结（执行了多少步、成功多少步、最后一条命令、最后一次错误）；stdout 和 stderr 一并喂给模型，模型能读到真实报错并改写命令（之前完全丢弃 stderr，模型永远看不到 awk/grep/python 的报错，只能原样重试注定失败的命令）
- **用户输入弹窗终于能正常唤起**：模型需要密码、文件或补充内容时弹窗能正常弹出（根因有十层：后端丢输入、协程没重启、规划路径拼不进提示词、前端不唤起、密码写宿主机容器读不到、弹窗被事件清空、模型的密码请求被当废输出丢掉等，现已全部修复）；密码弹窗遮罩不响应误点，用户取消后同一请求不会反复弹出
- **停止当前命令终于生效**：前置步骤（工具链检测、依赖安装）也能被停止（之前负数下标根本没命中）；命令按进程组整体终止（TERM → 宽限 200ms → KILL），不再留孤儿进程继续跑；30 秒后不再自动解除停止能力
- **新建会话不再串台**：新会话立即成为当前会话，事件推送全部带上会话 ID，切换会话时自动拉取对应历史，旧会话的流式内容不会漏进新会话（之前后端只追加新会话不切当前指针，第一条消息直接写进了旧会话）
- **任务决策 JSON 多重容错**：模型输出里有裸双引号、正则转义 `\d`、多行中文分析等情况时也能正确解析，不会整段作废；被截断的 JSON（缺右括号）也能抢救出 thought / command / done 字段；工具标签混在决策里时能正确剥离

### 联网搜索修复

- 三个搜索引擎的 HTML 解析器全部修正：百度现在取真实容器的结果链接、搜狗改用正确的 `div.vrwrap` 选择器、360 取真实地址而非跳转链接
- 新增相关性过滤：只保留标题 / 链接命中查询关键词的结果，避免「扫描器」这种通用词搜出一堆无关页面
- 新增引擎回退：配置的引擎被降级（如 Bing 对冷门词返回填充内容）时自动换用搜狗 → 百度 → 360 → Bing → GitHub，多引擎结果去重合并
- 新增免密钥 GitHub 仓库搜索作为兜底引擎，代码 / 安全工具类检索命中率很高
- 搜索失败时明确告诉模型「搜索失败」，禁止它用记忆里的网址冒充结果（之前模型搜不到就自己编造 GitHub 搜索页 / Gitee 搜索页，用户看到的就是「搜完了但没有确切结果」）
- 搜索气泡现在标出实际使用的搜索引擎与结果条数，配置引擎被降级时一目了然

### Android 终端修复

- **终端文字不再被拉开**：打包了 JetBrains Mono 等宽字体（Regular / Bold / Italic 三份 woff2），Android 上再也不会因为找不到字体回退到比例字体导致字符错位；字体在终端打开前预加载完成，避免首屏先用回退字体排版
- **终端命令跑完提示符正常显示、光标不错位**：隐藏页签不再被强制 fit（宽高为 0 时 FitAddon 把列数钳到 2 列，每次切页签或键盘弹出都会往后台 shell 发一次「2 列」的 SIGWINCH，fish/readline 提示符被反复折腾坏）；只有活动会话才 fit，且尺寸真正变化时才通知 PTY resize
- **软键盘收起后终端不再留一块空白**：新增 ResizeObserver + visualViewport 监听，软键盘弹出 / 收起时自动重新布局；终端背景改为透明，重排前的瞬间不会闪黑边
- **长按终端菜单精简为复制 / 粘贴**：触屏模式下只保留这两个高频操作，点按区域放大到手指尺寸；通过捕获阶段拦截 xterm 的 contextmenu 冒泡，长按不再拉起软键盘
- **双指捏合缩放、单指上下滚动**：新增独立的触摸手势层，双指调整字号（6~48），单指滚动历史缓冲区带惯性衰减，轻点聚焦拉键盘；宿主节点加 `touch-action: none` 防止 WebView 抢手势
- **Android 默认打开本机 shell**：切到终端页签时自动打开 `/system/bin/sh`（有 Root 时走 root shell），不再默认进需要额外启动的容器；容器 shell 改为显式入口——终端栏的「+ 容器会话」按钮或 DroidSpace 面板的「打开 Shell」
- **本地终端点了就能拉起来**：探测逻辑改为 Android 系统路径 `/system/bin/sh`、`/system/bin/bash`、`/system/bin/mksh`，不再找不存在的 `/bin/bash`；Root 授权期间显示「正在打开本机终端...」提示，拿不到权限时退回应用权限的 shell 并在终端首行黄字说明可读写范围限于应用私有目录
- **Android 打开 DroidSpace shell 不再黑屏**：新增增量读取通道 `ReadSince`，解决 WebView 长轮询丢失请求头导致终端永远拿不到 PTY 输出的问题；6 秒无输出时提示可能在等 Root 授权或容器启动
- **Android 终端 Tab 栏正常显示和关闭**：Tab 栏不再被 `v-if` 完全隐藏，改为横向滚动适配；每个 Tab 都有关闭按钮（16x16px 触控友好尺寸），AppTerminal 对外暴露 `closeTab` 方法，可正常关闭会话

### Android DroidSpace 适配

- Android 上容器由 DroidSpaces App 创建和管理，GYcore 自动隐藏容器设置页签、CPU 核数上限、进程数上限、启动前重置、USB 直通、硬件设备节点透传等无法生效的选项；运行时锁定为 Droidspaces，设置 → DroidSpace 的相关开关在 Android 上不显示，只留一行说明
- Root 权限改为常驻 root shell：只弹一次 Magisk 授权框，之后所有 DroidSpaces 命令（容器启停、守护进程、CLI 执行、交互式 shell、系统盘导入导出）复用同一条 root shell；首次授权成功后 7 天内不再额外跑探测命令；命令写进 root shell 时自动补 `/data/local/Droidspaces/bin` 到 PATH
- 停止 / 重启容器终于生效：三层根因已全部修复——① droidspaces CLI 检测到守护进程会转交执行，守护进程卡死时 CLI 只打印一行「Connection to daemon failed」就等；② 容器没有 monitor 托管时 `stop` 打印 PID 后以 0 退出，进程原封不动；③ 重启走 stop + start，但按当前设置创建的容器和已有容器对不上。现在：停止后逐个复核状态，未停掉的先发 SIGTERM 再 SIGKILL 结束 init 进程，再跑 `scan` 清理元数据；代理失败时自动走 `DS_NO_PROXY=1` 直连重试；前端按钮显示「停止中... / 重启中...」
- Android 上点「GYscan 官网」等外链现在能正常打开：新增 `SystemService.OpenURL`，Android 通过 JNI 走 `Intent.ACTION_VIEW` 唤起系统浏览器，只放行 http / https / mailto / tel；移动端根组件额外拦截页面内所有 `target="_blank"` 链接（WebView 默认丢弃）
- DroidSpaces 面板在窄屏下不再横向滑动，按钮换行并放大到触控尺寸；容器卡片删除确认改为底部抽屉

### 设置与主题

- **最大 Token 数支持 0 = 无限制**：设置里填 0 时请求不再发送 `max_tokens` 参数，由服务端按模型自身输出上限处理（GLM-4.6 128K / DeepSeek 393216 等），不再触发「640000 → 400 → 夹紧 8192」的错误链路
- **max_tokens 超限兜底解析修好**：智谱 GLM 的中文错误体（「取值范围应为 [1, N]」「最大/上限 N」）能正确解析；bigmodel.cn / z.ai 解析不到数字时按供应商文档预设 65536；解析失败不再一刀切 8192——之前推理模型 8192 很容易把正文截没
- **DeepSeek 等大模型回复不再变成「（模型未返回内容）」**：`maxTokens` 配置（640000）跟着本地模型一起带过去，超过 DeepSeek 上限 393216 导致每次请求都 400。现在服务端拒绝时自动解析上限并夹紧重试，记住后不再重复踩坑；供应商拒绝的报错直接显示在聊天窗口
- **上下文压缩不再拆散 tool_calls**：压缩后清理没有对应调用的孤儿 tool 消息，避免供应商 400 错误
- **DroidSpace 容器名去掉 ds- 前缀**：默认从 `ds-default` 改为 `default`，设置里旧值加载时自动迁移，用户自己起的 `ds-xxx` 保持原样；已识别的旧前缀容器仍走 DroidSpace 通道

### 其它修复与改进

- 清除应用数据后欢迎页会重新显示：引导状态现在跟随应用私有目录一起清除（Android 即 `files/gycore/setup.json`，随「清除数据」一起消失），读取失败按需要引导处理（fail-closed）
- 欢迎页品牌标识改为程序 Logo（狐狸图标），34px 等比显示加暖橙投影，与右侧「GYcore / 授权安全测试平台」文字对齐
- 命令气泡里的红色 `exit -1` 改为中性色显示：这是容器里 `head` 等命令提前关闭管道导致 `podman exec` 被 SIGPIPE 终止，输出其实完整
- 大模型不会用联网工具：之前靠系统提示词里的伪协议 `<|tool_use|>` 教模型调 `web_fetch`，本地模型根本不吐这个标签。现在改为优先下发 OpenAI 兼容的原生 function calling（`tools` + `tool_calls`），模型拿到真正的函数签名就会正常发起调用；服务端不支持时自动去掉重试并回退到文本协议
- 推理模型把工具调用写进思考过程时无法识别：现在工具调用会同时从正文与思考过程里解析
- GLM 轻量模型自创调用标签导致搜索发不出去：glm-4-flash 发明了自己的 `<|web_search|>{...}<|/web_search|>` 标签，标准解析器只认 `<|tool_use|>` 成对标签。现在新增归一化逻辑，把自创标签统一转成标准格式
- 模型把联网工具当 shell 命令丢进容器：web_search / web_fetch 由 GYcore 宿主程序提供，容器里没有。现在提示词明确工具归属，非计划路径补上伪工具拦截，空参数也会被拦截并引导模型用对方式
- 模型把工具说明示例里的占位文字（`query="搜索关键词"`）原样当成查询词搜：现在示例改成真实检索词（`gyscan 官网`），服务端再加一道兜底
- 同一消息内多次联网的事件序号不再撞号：序号改为消息内全局递增
- 检索请求被意图分类器改写成 curl 命令：分类器现在知道 `web_search` / `web_fetch` 联网工具的存在，联网开启时丢弃 curl/wget/python-requests 这类取网页内容的命令
- 联网检索后模型「未返回内容」：工具循环没有留总结轮，模型一轮接一轮搜索把预算耗光后循环直接退出。现在工具轮之外固定追加一轮总结轮，保证任何情况下都能拿到正文
- 外部 API `agent.send` 也能触发联网搜索 / 抓取
- 面板轮询不再把 sudo 错误刷满日志：未授权时静默返回空列表，探测失败后 30 秒内不再重复调用
- sudo 密码错误提示现在同时识别中英文：中文（需要密码 / 请输入密码）与英文（a password is required / no password was provided）
- 系统盘操作只在路径落在 root 专属目录时才提示 sudo 密码，用户主目录下的文件直接放行
- Wails 绑定重新生成后不再报 TS2305 类型错误：改用官方 `wails:inject` 指令
- `s.agents` 为空时 token 统计不再触发 panic
- 渗透任务面板全面自适应宽高：去掉执行流与阶段面板的固定宽度上限，1920 宽屏下不再右侧空出约 390px
---

## [1.3-beta] - 2026-11-25

### 新增

- 外部 API 接口（RPC Server）：现在可以通过 HTTP 让外部脚本、Python / Go / C / Java 程序调用 GYcore 的全部能力——启动渗透任务、打开终端、执行容器命令都可以被外部程序自动操控，方便集成到自己的工作流里
- 实时事件推送：外部程序能实时接收到渗透任务进度、AI 思考过程、命令输出等更新，和桌面端界面同步
- 设置面板新增「RPC 服务」tab：一键开启 / 关闭、设置监听端口（默认 19090）、自动生成安全密钥、控制最大并发连接数
- 多会话支持：每个 Agent 下现在可以维护多条独立对话线程，切换不同话题互不干扰

### 修复

- 容器启动失败：之前通过 RPC 操控时容器不存在就直接报错，现在会自动创建并启动
- 界面闪烁：渗透任务面板在 AI 高速输出时偶尔出现瞬间空白或跳变，已通过三层节流彻底修复——无论是桌面端还是外部 API 调用，界面都保持稳定流畅
- 开关不对齐：设置里的几个开关（RPC 启用、光标闪烁等）之前样式没画出来，现在有完整的 toggle 开关动画效果，并且和文字标签水平居中对齐

### 改进

- 设置面板整体更美观：RPC 服务状态用了彩色徽章 + "测试中"标签，开关从裸 checkbox 升级为带动画的 toggle，各控件间距和对齐统一
- 安全默认值：RPC 密钥如果没填会自动生成一串随机字符，不用手动造
- 性能优化：高频事件在服务端合并后再推送，减少网络和前端负担
- 更新 Token 压缩算法
- 新增 Chat 聊天会话功能

---

## [1.1-beta] - 2026-11-21

### 新增

- USB 直通容器功能：设置面板一键扫描宿主机 USB 设备、勾选直通、保存后自动 bind-mount 到容器 `/dev/bus/usb`
- 支持 Linux（sysfs `/sys/bus/usb/devices` + `lsusb`）和 Windows（PowerShell `Get-PnpDevice -Class USB`）双平台扫描
- Windows 端扫描结果使用 `USB:VID:PID` 短格式路径，PowerShell 输出强制 UTF-8 编码并带 UTF-16 LE 自动降级转换

### 修复

- `parseLSUSB` 数组越界 panic：原字符串索引逻辑在某些 lsusb 输出上产生反向切片 `[58:18]`，改用正则 `ID\s+([0-9a-fA-F]{4}:[0-9a-fA-F]{4})\s+(.+)$` 安全提取
- `scanUSBSysfs` 过滤条件写反：`!strings.Contains(name, ":")` 实际跳过了所有真正的 USB 设备父节点，导致扫描结果为空。修复为跳过带冒号的 interface 节点和 `usb*` 根 hub
- 设置持久化丢失：`normalizeSettings()` 漏掉 `ContainerSettings.Devices` 字段，每次 Save 都重置为空数组，补上 `cleanStringList` 搬运
- 上下文自动压缩触发逻辑不一致：`preprocessTurns` 和 `CompressTurns` 内部用不同阈值判断，统一为 `budget` 计算
- `guessContextWindow` 无条件覆盖用户显式设置：改为 `else if`，用户设置优先
- 渗透 Agent 工具缺失自动安装：`ensureMissionTools` 仅在 `runPlan` 调用，普通 `run` 流程漏掉，修复为循环前也调用
- 上下文进度条三层硬截断：移除 `contextmanager.go` / `agentservice.go` / `ChatPanel.vue` 中 100% 硬截断，允许超额显示
- Windows 交叉编译 `.syso` 冲突：`wails3 build` 残留 `wails_windows_amd64.syso` 与 Makefile 生成的 `rsrc_windows_amd64.syso` 同时带 `.rsrc` section 导致 Go 链接报错，Makefile 在 `windows-resource` 开头清理 Wails 残留，`.gitignore` 增加 `*.syso`

### 改进

- 设置对话框默认 tab 从「终端」改为「常规」
- README 新增 USB 直通操作指南、三平台实现原理、独占警告与恢复方法
- Windows 资源版本号自动同步，Makefile / Taskfile / `build/config.yml` 版本统一为 `1.1-beta`

---

## [1.0-beta] - 2026-11-10

### 新增

- 跨平台桌面应用骨架（Linux / Windows / macOS），基于 Wails v3 + Vue 3 + Go
- AI Agent 对话与自主渗透双模式，流式展示 reasoning_content / thinking 字段
- Docker / Podman 容器双后端，Kali Rolling 工作容器自动构建
- 容器原生 PTY 终端（xterm.js），本地 shell 与容器 shell 双模式切换
- Skills 专家指令集管理面板：导入 / 导出 / 启停 / 排序 / 筛选
- 内置 2 个实战级 Skill：`sql_injection.md`（SQL 注入全流程）、`rustscan.md`（RustScan 从安装到实战）
- 安全边界：非 IT / 网络安全话题主动拒绝，命令输出和上下文按 token 截断
- 任务进度实时流式推送，暂停 / 接管终端 / 中断恢复
- 报告面板自动整理 findings、风险等级、修复建议，支持 Markdown / JSON 导出
- 模型预设（deepseek / qwen / glm / Ollama），一键切换本地与云端
- Wails bind 类型自动生成，前后端类型安全

### 已知限制

- 无 USB 直通功能（1.1-beta 补齐）
- Windows / macOS 容器网络能力受限（bridge / raw socket / 混杂模式）
- Agent 步数上限硬编码，后续可配置

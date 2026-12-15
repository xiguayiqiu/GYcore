# GYcore

<div align="center">

![GYcore Logo](./build/appicon.png)

</div>

<div align="center">

![Go](https://img.shields.io/badge/Go-1.26-00ADD8?logo=go&logoColor=white)
![Vue](https://img.shields.io/badge/Vue-3-42b883?logo=vue.js&logoColor=white)
![Wails](https://img.shields.io/badge/Wails-v3-11C1C7?style=flat-square)
![TypeScript](https://img.shields.io/badge/TypeScript-5-3178C6?logo=typescript&logoColor=white)
![Docker](https://img.shields.io/badge/Docker-容器运行-2496ED?logo=docker&logoColor=white)
![Platform](https://img.shields.io/badge/平台-Linux%20%7C%20Windows-555)
![License](https://img.shields.io/badge/License-Apache%202.0-D22122?logo=apache&logoColor=white)
![AI Agent](https://img.shields.io/badge/AI-Agent_渗透%20-ff6b35?style=flat-square)

</div>

> GYscan 团队的核心 AI 自动化渗透测试产品

GYcore 是一个跨平台（Linux / Windows）桌面应用，让 AI Agent 在容器里自主完成渗透测试。你只需要描述目标，剩下的由 Agent 去跑。

***

## 目录

- [与兄弟项目的关系](#与兄弟项目的关系)
- [核心特性](#核心特性)
- [多Agent架构](#多agent架构)
- [快速开始](#快速开始)
- [使用指南](#使用指南)
- [Skills 专家指令集](#skills-专家指令集)
- [运行环境说明](#运行环境说明)
- [开发者文档](#开发者文档)
- [开源协议](#开源协议)

***

## 与兄弟项目的关系

GYcore 是 GYscan 团队渗透产品线的**桌面主控端**。以下仓库同属 [github.com/xiguayiqiu](https://github.com/xiguayiqiu) 组织，围绕同一目标协同：

| 项目                                                 | 定位                       | 与 GYcore 的关系                                                |
| -------------------------------------------------- | ------------------------ | ----------------------------------------------------------- |
| **[GYcore](https://github.com/xiguayiqiu/GYcore)** | 跨平台桌面 AI 渗透平台（本仓库）       | —                                                           |
| **[GYscan](https://github.com/xiguayiqiu/GYscan)** | 命令行渗透引擎                  | GYcore 的 Agent 在容器中调用 GYscan 执行具体扫描，GYscan 专注模块与 payload 质量 |
| **[JYscan](https://github.com/xiguayiqiu/JYscan)** | 面向 Java 生态的专项 GYscan 移植版 | 作为 GYscan 的补充模块，GYcore 可按需下发到目标容器                           |
| **[GYhost](https://github.com/xiguayiqiu/GYhost)** | 本地安全分析工具                 | GYcore 的报告面板消费 GYhost 产出的结构化数据做图表渲染                         |
| **[YScrpt](https://github.com/xiguayiqiu/YScrpt)** | 自研渗透领域编程语言               | GYcore 的 Agent 可生成 YScrpt 脚本并在容器内执行，比原生 Bash 更适合自动化渗透场景     |

关系图：

```mermaid
graph TD
    subgraph 扫描引擎生态
        GYscan["GYscan<br/>命令行渗透引擎"]
        JYscan["JYscan<br/>Java 生态专项移植版"]
        GYscan -- "生态移植" --> JYscan
    end

    GYcore["GYcore<br/>桌面主控产品"]

    YScrpt["YScrpt<br/>渗透领域编程语言"]
    GYhost["GYhost<br/>本地安全分析工具"]

    Container["Docker / Podman<br/>gycore:latest (Kali Rolling)"]

    GYcore -- "调用 / 下发" --> GYscan
    GYcore -- "生成 & 执行" --> YScrpt
    GYhost -- "读取结构化结果" --> GYcore
    GYcore -- "执行环境" --> Container
```

***

## 核心特性

- **AI Agent 对话**：多 Agent 管理，每个 Agent 可绑定独立容器 / 模型 / 角色设定，思考过程流式实时展示
- **自主渗透任务**：Agent 规划 → 命令执行 → 结果观察 → 再规划，循环直到目标完成或触达步数上限；全部步骤可回放、可中断
- **代码审计 Agent**：内置第二个工作 Agent，把自主任务的目标从「在线资产」换成「一份源码」——静态分析、危险模式复核、依赖与密钥治理，全程只读不碰你的代码
- **任务插话**：任务跑着也能随时补充信息（真实目标地址、已知凭据、口径修正），内容即时送达 Agent 却不打断当前命令，Agent 随即改变渗透策略
- **额度不足自动等待**：模型账户欠费 / 配额超限时任务不再半路死掉，而是原地等待额度恢复并自动重试，等待期间照样能插话
- **界面内容随便复制**：命令输出、报告、思考过程、findings、Skill Prompt 全部可以直接框选复制，还能一键复制整段，不用再截图 OCR
- **容器原生终端**：基于 PTY 的 xterm.js 终端会话，支持本地 shell 和容器 shell 双模式；Agent 执行的每一条命令都在独立容器中，互不污染
- **容器生命周期管理**：Docker / Podman 双后端，镜像下拉、容器启停、capability 追加（`NET_RAW` / `NET_ADMIN`）、命名卷持久化
- **推理模型流式输出**：兼容 deepseek、qwen 等多种推理模型，`reasoning_content` / `thinking` 字段统一处理
- **跨平台桌面**：Linux (Waybar 图标自安装)、Windows (任务栏图标) 双端 UI 与打包
- **安全边界**：Agent 被限定在 IT / 网络安全领域，非技术话题主动拒绝；命令输出和上下文按 token 截断，避免推理循环失控
- **Skills 专家指令集**：可独立启停的专家级 Prompt 包——Nmap 扫描、Web 漏洞、AD 域渗透、密码爆破、Metasploit、渗透报告撰写等内置 6 个专家模式，可一键导入/导出/自定义

***

## 多Agent架构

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

    subgraph Workers[15 类专项 Worker]
        direction LR
        W1[NetworkScan]
        W2[PortScan]
        W3[WebAnalyst]
        W4[VulnAssess]
        W5[ReverseEng]
        W6[PassCrack]
        W7[WiFiAudit]
        W8[BT/IoT/Mobile/Cloud...]
        W9[CodeAudit]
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

## 快速开始

### 1. 下载 & 安装

从 [GitHub Releases](https://github.com/xiguayiqiu/GYcore/releases) 下载对应平台的压缩包，解压后直接运行：

| 平台 | 压缩包 | 说明 |
| --- | --- | --- |
| **Linux amd64** | `GYcore-linux-amd64.tar.xz` | 解压后二进制加执行权限直接运行：`chmod +x GYcore-linux-amd64 && ./GYcore-linux-amd64` |
| **Windows amd64** | `GYcore-windows-amd64.tar.xz` | 解压后双击 `GYcore-windows-amd64.exe` |
| **Windows arm64** | `GYcore-windows-arm64.tar.xz` | 解压后双击 `GYcore-windows-arm64.exe` |

> 压缩包内同时包含 `README.md`、`Developer.md`、`Skills/` 示例指令集、`gycontaniner/` 工作容器 Dockerfile 等完整配套文件。

### 2. 配置模型

首次启动会弹出设置对话框，填写以下两项：

| 配置项         | 说明                                                               |
| ----------- | ---------------------------------------------------------------- |
| **API 地址**  | 兼容 OpenAI 接口的 LLM API Endpoint（支持 deepseek、qwen、glm、本地 Ollama 等） |
| **API Key** | 对应供应商的 API 密钥                                                    |
| **模型**      | 具体模型名（如 `deepseek-reasoner`、`qwen-plus`、`ollama/qwen2.5`）        |

配置可随时通过右上角设置按钮修改。

#### 模型兼容性说明

GYcore 的 Agent 执行依赖 LLM 正确输出 JSON 决策和 `<|tool_use|>` 工具调用格式，不同模型对这套约定的遵循程度有差异：

| 模型 | 兼容性 | 说明 |
| ---- | ------ | ---- |
| GPT-4o / GPT-4o-mini / GPT-4 Turbo | 优秀 | 原生 function calling，输出稳定规范，中文指令遵循准确 |
| O3 / O1 / O1-mini (OpenAI Reasoning) | 优秀 | 深度推理模型，reasoning_content 字段自动映射，工具调用与普通 GPT 系列一致 |
| Gemini 2.0 Pro / 1.5 Pro / 1.5 Flash | 优秀 | 原生 tool calling 支持，JSON 格式输出规范，长上下文能力强 |
| deepseek-reasoner / deepseek-r1 | 优秀 | 原生支持 tool_call，reasoning_content 独立输出，格式稳定 |
| deepseek-chat / deepseek-flash | 优秀 | 指令遵循强，JSON 和工具调用格式正确 |
| qwen-plus / qwen-max / qwen-turbo | 良好 | 遵循规范，偶有 markdown 污染可自动修复 |
| Kimi (moonshot-v1-8k / 32k / 128k) | 良好 | Moonshot AI 出品，中文理解强，长上下文（128k）适合大任务；工具调用基本遵循规范 |
| MiniMAX (abab6.5s / 6.5c / 6.5t) | 良好 | 中文模型，对 JSON 和 tool_use 格式遵循良好，偶有格式偏差可自愈 |
| glm-4.6-air / glm-4.5-air | 良好 | **架构特殊**——thinking 里放完整推理和工具调用，content 只给精简回答。GYcore 已适配联合检测 thinking+content，工具调用可正常工作 |
| glm-4 / glm-4-plus / glm-4-flash | 良好 | 同上，thinking/content 分离 |
| 火山方舟 豆包（`/api/v3` 按量计费） | 良好 | OpenAI 兼容；模型填控制台模型 ID（如 `doubao-seed-2-1-pro-260915`）或推理接入点 ID（`ep-...`），可直接扫描模型 |
| 火山方舟 Agent Plan（`/api/plan/v3`） | 良好 | 必须使用套餐专属 API Key（与按量计费 Key 不通用）；套餐端点不提供 `/models`，模型需手动填写 |
| 本地 Ollama / Llama / Qwen2.5 | 中等 | 部分模型对中文长指令遵循较弱，JSON 输出偶有格式偏差，内置自愈层会自动修复 |

**火山方舟接入**：设置 → 配置模型 已内置「火山方舟（按量计费）」与「火山方舟 Agent Plan」两个预设。

- 按量计费：Base URL `https://ark.cn-beijing.volces.com/api/v3`，使用方舟 API Key，可用「扫描模型」拉取账号可见模型。
- Agent Plan：Base URL `https://ark.cn-beijing.volces.com/api/plan/v3`，必须用**套餐专属 API Key**；套餐端点没有 `/models`，请手动填写套餐内模型名（如 `doubao-seed-2.1-pro`）。
- 若返回 `UnsupportedModel ... does not support the agent plan feature`，说明该模型不在当前套餐：换用套餐内模型，或改用按量计费端点。按量计费与 Agent Plan 的地址、Key 不能混用。

**关于智谱 GLM-4.6-air**：该模型采用 "thinking (reasoning) + content" 双通道输出架构。模型经常把完整的 `<|tool_use|>` JSON 写在 thinking 里，content 只输出自然语言描述。这不是模型"不理解工具"，而是它的思维链生成方式和其他模型不同。GYcore 已在 `streamDecisionWithTools` 中对 thinking 和 content 做了联合检测，无论模型把工具调用放在哪个通道都能正确捕获。如果在使用智谱模型时遇到工具不触发、不输出 JSON 决策等现象，日志中会看到 `tool_round=X 自然语言检测到 web_fetch 意图` 或 `非 JSON 决策，追加强制提示重试` 等自愈行为，属于正常适配流程。

### 3. 启动工作容器

GYcore 的 Agent 在 Docker / Podman 容器中执行命令。首次使用需要构建工作容器：

```bash
# Docker
docker build -t gycore:latest -f gycontaniner/docker/Dockerfile .

# Podman
podman build -t gycore:latest -f gycontaniner/podman/Containerfile .
```

> 容器基于 Kali Rolling，内置 `kali-linux-labs` + `kali-linux-default` 两个元包，覆盖 nmap、metasploit、sqlmap、nikto、nuclei、ffuf 等全套渗透工具。

### 4. USB 直通（可选）

渗透场景常需要操作宿主机上的 USB 硬件——Android 设备（ADB/MTP）、USB Zigbee 适配器、RTL-SDR 无线电接收器、硬件密钥、U 盘取证等。GYcore 支持把宿主机 USB 总线直通进工作容器，让容器内的 Agent 和工具能直接访问这些设备。

#### 操作步骤

1. 主界面 Rail 栏点 **⚙ 设置** → 进入 **容器设置** 区域
2. 点 **扫描宿主机设备**，GYcore 读取 `/sys/bus/usb/devices` 枚举所有已连接的 USB 设备
3. 勾选要直通的设备（如 OnePlus 手机、RTL-SDR 等），也可以手动在高级输入框里填 `/dev/bus/usb/XXX/YYY`
4. 点 **保存** → 回到主界面，右键容器 → **重建容器**

重建后容器启动时会追加 `-v /dev/bus/usb:/dev/bus/usb:rw` 把整个 USB 总线挂载进去，容器内执行 `ls /dev/bus/usb/`、`adb devices`、`rtl_test` 等就能看到直通的硬件。

#### 实现原理

| 平台 | 机制 | 说明 |
| --- | --- | --- |
| **Linux** | 原生 bind mount | `-v /dev/bus/usb:/dev/bus/usb:rw` 直接把宿主机 USB 设备节点暴露到容器，零额外依赖 |
| **Windows** | usbipd-win | 需先安装 [dorssel/usbipd-win](https://github.com/dorssel/usbipd-win)，设备通过 USB/IP 协议转发到 WSL2 内的容器 |

#### 独占警告

**USB 直通是独占的**——一旦容器挂载了 `/dev/bus/usb`，宿主机本身将无法再访问这些 USB 设备。表现为：

- Android 手机：宿主机的 `adb devices` 看不到设备，MTP 文件传输断开
- RTL-SDR：宿主机的 SDR#、GQRX 无法打开设备
- U 盘：宿主机文件管理器里自动卸载

这是 Linux USB 子系统的标准行为，不是 bug。恢复方法：

1. 在容器设置里取消勾选这些 USB 设备 → 保存
2. **重建容器**（必须重建，已运行的容器配置不会热更新）
3. 容器重建后不再占用 USB 总线，宿主机立刻恢复访问

如果只是临时用一下，也可以直接停止容器（右键 → 停止），宿主机同样能立即拿回 USB 设备。

### 5. 开始第一个任务

在主界面左侧点击 **＋** 新建 Agent，选择刚才构建的容器，在右侧输入你的目标描述：

```
扫描 192.168.1.0/24，识别所有存活主机和开放端口，对发现的 Web 服务做漏洞检测
```

Agent 会自主规划步骤、调用工具、观察结果、循环推进。你可以随时暂停、接管终端、或在对话中追问。

***

## 使用指南

### 创建 Agent

每个 Agent 是一条独立的渗透管线：

| 字段             | 说明                           |
| -------------- | ---------------------------- |
| **名称**         | Agent 标识，如 `内网渗透-1`          |
| **容器**         | 绑定的 Docker / Podman 容器       |
| **模型**         | 对话与推理使用的 LLM                 |
| **角色设定**       | 可选，给 Agent 一个专业定位（如"资深红队队员"） |
| **工作模式**       | 渗透测试（默认）或代码审计，决定自主任务跑在哪套场景上 |
| **启用的 Skills** | 勾选要启用的专家指令集，任务启动时自动注入        |

### 工作模式：渗透测试 vs 代码审计

GYcore 内置两个工作 Agent，它们的差别不在能力，而在**自主任务的目标是什么**：

| 内置 Agent | 工作模式 | 自主任务面对的对象 | 典型产出 |
| --- | --- | --- | --- |
| **智能渗透** | `pentest` | 在线资产（域名 / IP / 主机） | 渗透测试报告：资产画像 + 漏洞清单 + 攻击链 |
| **代码审计** | `audit` | 一份源码（仓库 / 代码目录） | 代码审计报告：缺陷清单（文件:行号）+ 整改建议 |

代码审计模式下，任务提示词会整体切换到审计场景：

- **场景引导**从「远程渗透 / 本地渗透」换成「代码审计模式 · 容器 / 宿主机」，并明确审计对象是 `/workspace`（容器）或任务目标里给出的路径（宿主机）；
- **工作指引**从漏洞分层覆盖换成审计动作清单——代码测绘 → 危险模式 grep → semgrep / bandit / gosec 等静态分析 → trivy / osv-scanner 依赖扫描 → gitleaks 密钥扫描 → 逐条复核；
- **阶段决策树**换成审计五阶段：代码测绘 → 危险面初筛 → 逐条复核 → 依赖与密钥 → 报告汇总；
- **发现格式**固定为 `AUD-001` 编号，每条必须带「文件路径:行号 + 真实代码片段 + CVSS 3.1 + 关联 CVE」，工具告警原文不算证据；
- **最终报告**换成代码审计报告模板（缺陷明细 / 依赖与密钥 / 疑似问题 / 五类必查覆盖度说明）。

审计纪律是硬约束，写在提示词里：

- **只读**：不改被审计代码，不执行 `git commit / push / checkout`；
- **不执行仓库构建脚本、测试脚本与 Makefile 目标**——它们可能外联或带破坏性副作用；
- **不做网络扫描**：审计对象是源码，不是在线资产；
- **必须复核到行号**：无法确认数据流的疑似问题单独归入「疑似问题」，不写进漏洞清单。

> 自定义 Agent 也可以选工作模式：新建 Agent 时在「工作模式」里选「代码审计」，该 Agent 起的自主任务就按审计场景执行。

### 对话 vs 自主任务

- **对话模式**：直接在聊天区提问，Agent 回答但不执行容器命令
- **自主任务**：点击 **"▶ 开始任务"** 按钮，Agent 进入循环执行状态——thought（思考）→ command（执行）→ observation（观察）→ 下一轮 thought，直到任务完成或达到步数上限

### 复制界面内容

界面里显示的一切文字——命令输出、思考过程、报告、漏洞清单、Skill Prompt、设置项——**都可以直接框选复制**：

- **框选 + Ctrl/Cmd + C**：常规操作，选中什么复制什么；
- **浮层复制按钮**：框选后选区旁会出现一个「复制选中内容」按钮，点一下就复制，不用记快捷键（桌面端 WebView 的 Ctrl+C 在非编辑页面不保证生效，这个按钮是兜底）；
- **整段复制按钮**：报告、Skill Prompt、对话消息、SSH 密钥等长文本旁边有专门的复制按钮，一键复制完整内容。

> Android / 触屏设备长按选区会弹出系统自带的「复制」菜单，与桌面端一致。

### 任务插话（执行中补充信息）

任务执行过程中，控制台底部常驻**插话输入框**，随时可以给 Agent 补充信息：

```
目标真实地址是 10.0.0.5，优先扫 22 端口
已知 admin 账号，口令在 /tmp/pw.txt
别再扫全端口了，只看 80/443
```

插话的语义：

| 特性 | 说明 |
| --- | --- |
| **不打断任务** | 当前正在执行的命令照常跑完，不取消、不重置任何进度 |
| **即时送达** | 内容排队后在**下一次模型决策前**注入对话上下文，Agent 当场就能改策略 |
| **送达可见** | 输入框下方列出每条插话，标注「待送达 / 已送达」；「已送达」表示模型已经读到 |
| **暂停也能插话** | 任务暂停时同样可以先补充信息，恢复后第一轮决策就会带上 |

> 典型用法：Agent 扫错网段时立刻纠正；拿到新线索（比如某个后台路径）时提前告知，省掉一整轮盲目试探。

> Android 移动端同样可用：连通控制台后插话面板固定在键盘上方，输入框采用 16px 字号（避免 WebView 聚焦放大页面）、发送按钮 44px 触控高度，软键盘的回车直接发送，输入法组词确认不会被误发送。

### 额度不足时的等待与续跑

模型账户欠费或配额超限时，GYcore **不会**把任务判死，而是原地等待并自动重试：

- 按指数退避等待（15s → 30s → 60s → …，单次最长 5 分钟），最多重试 8 次，累计约 18 分钟；
- 等待期间任务状态仍是「运行中」，顶部横幅显示倒计时，**插话照常可用**；
- 额度一恢复，任务自动接上之前的进度继续跑，不需要重建；
- 重试预算用尽仍无额度时，任务停在当前子任务并保留进度，充值后点任务头部的 **「继续任务」** 即可从断点接着执行（后续子任务不会被白白跳过）。

### 终端

- **本地 shell**：宿主系统的终端，适合 git、文件管理等操作
- **容器 shell**：工作容器内的 PTY 终端，Agent 执行的每一条渗透命令都在这里
- 两者可通过顶部 Tab 切换，Agent 执行时的终端输出会实时推送到对应面板

### 报告

任务完成后，Agent 会自动整理 findings、风险等级、修复建议到报告面板，可导出为 Markdown / JSON。

***

## Skills 专家指令集

Skills 是 GYcore 的核心差异化能力——每个 skill 是一段经过实战打磨的 Prompt，定义某个渗透场景下的完整工作方法。

仓库的 [`Skills/`](./Skills) 目录自带 **2 个实战级示例 skill**，每个都是完整的「从装到用」工作流，可直接复制到 GYcore 的 Skill 导入面板使用：

| Skill 文件 | 适用场景 |
| --- | --- |
| [`sql_injection.md`](./Skills/sql_injection.md) | SQL 注入全流程：手工注入、时间盲注、错误注入、sqlmap 自动化、WAF 绕过 |
| [`rustscan.md`](./Skills/rustscan.md) | RustScan 从安装到实战：多平台安装脚本、快速端口发现、Nmap 服务版本联动、UDP 补扫、批量网段扫描、漏洞枚举衔接 |

> 这两个是**可直接使用的真实 skill**，不是占位符——在 GYcore 里点「导入 SKILL.md」选它们就能立刻跑。想写自己的？看下面「创建自定义 Skill」。

### 管理面板

主界面 Rail 栏点击 **Skills** 图标进入管理面板：

| 操作              | 说明                                    |
| --------------- | ------------------------------------- |
| **启用/禁用**       | 每个 skill 右侧的橘红色 toggle switch，即时生效    |
| **排序**          | 上移/下移箭头按钮，控制 skills 在 Agent 上下文中的出现顺序 |
| **筛选**          | 顶部 chip 一键切换「全部 / 已启用 / 已禁用」          |
| **详情查看**        | 点击卡片查看完整的 Prompt 指令集                  |
| **导入 SKILL.md** | 从 Markdown 文件导入新 skill（格式不对会被拒绝）      |
| **导出 .md**      | 详情弹窗 footer 按钮，下载为标准格式的 Markdown 文件   |

### 创建自定义 Skill

两种 Markdown 格式任选其一：

**格式 A：YAML front matter（推荐）**

```yaml
---
name: my_custom_skill
desc: 一句话描述这个 skill 做什么
tags: [tag1, tag2]
prompt: |
  这里写完整的 Prompt 指令集。
  每行以两个空格开头。
  可以写多行、分步骤、列举工具和参数。
---
```

**格式 B：`##`** **标题分隔（批量）**

```markdown
## Skill 名称

Prompt 内容……

## 另一个 Skill

Prompt 内容……
```

导入后立即生效，可随时启停。

### Skills 如何影响 Agent

任务启动时，GYcore 会把所有**已启用** skills 的完整内容注入到 LLM 的 system prompt 里。但**是否参考、参考哪个、怎么用**完全由 LLM 自主决策——不会强制调用。你可以在任务日志里看到类似：

```
[SKILLS] 注入 3 个已启用 skills 到 LLM 上下文
```

> 想了解 Skills 后端实现、Markdown 解析流程、ID 生成算法、上下文注入细节？参阅 [Developer.md → Skills 实现细节](./Developer.md#skills-实现细节)。

***

## 运行环境说明

> **最佳运行环境：Kali Linux / Parrot OS / BlackArch 实体机**
>
> GYcore 桌面端本身跨平台，但核心工作——容器内自主渗透——依赖原生 Linux 的完整工具链与网络能力。

| 发行版            | 特点                              | 与 GYcore 容器兼容性                         |
| -------------- | ------------------------------- | -------------------------------------- |
| **Kali Linux** | Nmap 官方所属，渗透工具链最成熟，文档最全         | 容器基于 `kalilinux/kali-rolling`，与宿主机完全同源 |
| **Parrot OS**  | 轻量，侧重隐私与匿名（AnonSurf），自带大量隐私工具   | Debian 兼容，容器可直接复用 Kali 元包              |
| **BlackArch**  | Arch Linux 基础，包数量最多（2800+），滚动更新 | Arch 系，容器用 Kali 元包即可，宿主机工具可直接下发        |

虚拟机或 WSL2 环境常遇到网桥、网卡混杂模式、VPN 路由穿透、原生 raw socket 抓包等问题，日常开发测试可以，**生产级渗透任务务必在实体机上运行**。

***

## 开发者文档

源码编译、架构解读、Service 实现、打包发布等开发相关内容请查阅 [Developer.md](./Developer.md)。

***

## 开源协议

本项目基于 [Apache License 2.0](./LICENSE) 开源。

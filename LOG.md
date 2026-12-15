# 更新日志

所有重要变更记录在此文件，格式基于 [Keep a Changelog](https://keepachangelog.com/zh-CN/1.1.0/)。

## [1.5.4-beta] - 2026-12-15

### 渗透任务修复（工具检测误判停止 / 拆解模式步骤重复 / 提权自动弹窗）

- 修复**每次工具检测都显示「命令已被用户手动停止」且 exit -1**：`ensureMissionTools` 重构时把 `detectCancel()` 放在了 `aborted()` 判断之前，而 `aborted()` 正是用 `detectCtx.Err() == context.Canceled` 判断用户是否手动停止 —— 顺序颠倒导致判定恒为真，每次检测都被记成 stopped（exit -1）并直接跳过缺失工具安装。现在先判断取消状态，再收尾取消上下文；并用 `detectActive` 标记检测阶段已结束，避免后续安装循环里的 `aborted()` 误判
- 修复**任务拆解模式步骤重复（一份步骤变成两份）**：`flattenPlanSteps` 在第三轮遍历 `mission.Steps` 判重时只认 `PlanIdx == -1` 的条目，而计划步骤带着 `PlanIdx >= 0`，永远匹配不上，于是每次展开都往 `mission.Steps` 里再追加一份旧的计划步骤快照。现在按 `(PlanIdx, Index)` 去重，`mission.Steps` 里 PlanIdx>=0 的旧快照直接跳过，只保留负下标前置步骤、计划步骤与真正的直连步骤
- 新增**需要 root 权限时自动弹窗索要 sudo 密码**（`server/mission_sudo_prompt.go`）：提示词里虽要求模型用 need_input 请求 sudo 密码，但模型并不总是遵守。现在命令执行失败且输出明确指向权限不足时（`sudo: a password is required` / `requires root privileges` / `systemctl` 等特权命令报 `Permission denied` / `Operation not permitted` 等），直接暂停任务、设置「sudo 授权密码」输入请求并发出 `mission:need-input` 事件，前端弹窗出现；用户提交后密码落盘为 0600 文件，恢复执行时提示词给出 `cat <文件> | sudo -S <命令>` 用法
  - 仅对非 root 且 sudo 需要密码的环境触发：探测 `id -u`（root 跳过）、`command -v sudo`（没有 sudo 跳过）、`sudo -n true`（免密跳过）
  - 远程目标返回里的 "permission denied" 不会误触发：只有明确 sudo/root 提示、或本地特权命令（systemctl/mount/docker/nmap 等）失败才判定
  - 单任务最多自动弹窗 2 次（`SudoPromptCount`），已有待处理输入/分支时不覆盖
  - 覆盖直连模式与拆解模式两条执行路径
- 新增回归测试 `server/mission_bugfix_test.go`：工具检测不再被标记为 stopped、拆解/直连步骤去重、提权需求识别（含不误判远程 403/普通失败）、sudo 探测分支（非 root/root/无 sudo/免密）、自动暂停并发出 `mission:need-input`、root 环境不弹窗

### 工具选择层重构（统一注册表 + 能力矩阵 + 弹性安装 + 卡住换工具）

- 新增**统一工具注册表** `server/tool_registry.go`：把「工具选择」从固定清单升级为可推理的能力矩阵。每个工具条目带正确包名（与可执行名分开）、能力标签、技术栈垂直标签、阶段标签、替代工具集与专业用法提示，全表 120+ 条目
- 修掉一批**包名 ≠ 可执行名**导致的装错工具问题（这是任务反复卡住的直接原因之一）：
  - Kali 上 apt 包 `httpx` 是 python3-httpx（HTTPie 客户端），ProjectDiscovery 的 httpx 真实包名与可执行名都是 `httpx-toolkit`。旧实现装完 `httpx` 后 Agent 执行 `httpx -l hosts.txt` 会被当成 HTTP 请求发出，产出无效输出，于是反复重试同一招。现在语义链里的 `httpx` 会被解析到 `httpx-toolkit`
  - `msfconsole` → 包名 `metasploit-framework`；`impacket` → `python3-impacket`；`ldapsearch` → `ldap-utils`；`proxychains` → `proxychains4`；`pip3` → `python3-pip`；`strings`/`readelf` → `binutils`；`bloodhound` 命令行采集器规范名为 `bloodhound-python`（apt 的 bloodhound 是 GUI）
  - 一批「已弃用 / 已改名」的认知修正：`crackmapexec` 已弃用并更名为 `netexec`（改用 `netexec` 条目）；`linpeas`/`linenum`/`pspy` 登记为脚本类工具，回验时按 `linpeas.sh` 等真实可执行名匹配
- 新增**弹性安装器** `server/tool_install.go`：修掉「一次 apt-get 装全部 = 全有全无」的致命问题。旧实现把全部缺失工具拼成一条 `apt-get install -y $MISSING_PKGS`，apt 会先解析所有包名，任一包名不存在（工具名来自 LLM 语义链与联网调研，混入 meterpreter / les.sh 这类非包名是必然的）整条命令就失败、一个都装不上，随后 Agent 拿到 command not found 只能反复重试
  - 改为**逐工具独立安装**，一个包名错误不影响其它工具；每个工具按 `InstallMethods` 依次尝试 apt / pip / go / cargo / gem / git / script，全部失败才判定该工具失败
  - 安装后**回验可执行文件**（`command -v`），避免「装成功但命令名不同」的假就绪
  - 所有包名/工具名做严格白名单校验（`sanitizeToolArg`）后再拼 shell，堵住 LLM 输出工具名带来的命令注入风险
  - 安装结果写回工具画像（`InstallFailures`），后续轮次 Agent 直接看到「这个装不上、请换用替代工具」
  - 工具检测从「每个工具一次 exec」压缩为**一次批量检测**（`buildBatchToolCheckCommand`）
- **安装器改为发行版感知**（`server/tool_install.go`）：安装前探测发行版家族与实际可用的包管理器，按结果生成安装命令，不再写死 apt：
  - Arch：`pacman -S --noconfirm --needed`，官方仓库没有时依次用 AUR 助手 `yay` / `paru` 兜底（`yay` 以 root 运行会直接报错，失败后继续试 `paru`）
  - RHEL 系：`dnf install -y`（无 dnf 退回 `yum`）
  - Alpine：`apk add --no-cache`
  - Debian 系：`apt-get install -y --no-install-recommends`（无 apt-get 退回 `apt`）
  - Windows：`winget install`（注册表登记了精确 ID 的用 `--id ... --exact`，否则 `--name`），退回 `choco` / `scoop`
  - macOS：`brew install`
  - 探测方式：一条命令读取 `/etc/os-release`（回退 `/usr/lib/os-release`、`/etc/issue`）解析 `ID` / `ID_LIKE` / `NAME`，同时探测 `apt-get apt dpkg dnf yum rpm apk pacman yay paru brew` 是否存在；os-release 缺失时按可用命令反推家族（Windows 用 `where winget/choco/scoop`）
  - 注册表新增 `DistroPackages` 按发行版覆盖包名：`pip3`（Arch `python-pip` / Alpine `py3-pip`）、`python3`（Arch `python`）、`ldapsearch`（Arch `openldap` / RHEL·Alpine `openldap-clients`）、`proxychains`（Arch·RHEL·Alpine `proxychains-ng`）、`impacket`（Arch `impacket`）、`httpx-toolkit`（Arch `httpx`）、`msfconsole`（Arch `metasploit`）、`nmap`/`git`/`curl` 的 winget 精确 ID
  - `go` / `cargo` 工具链的自动引导也按发行版取包名（Debian `golang-go`/`cargo`、RHEL `golang`/`cargo`、Alpine `go`/`cargo`、Arch `go`/`rust`）
  - 安装日志与报告输出探测到的发行版/包管理器（如 `alpine/apk`）；索引刷新按家族执行（apt-get update / dnf makecache / apk update / pacman -Sy / brew update）
  - 顺带修掉 pip 安装命令里 `--break-system-packages` 被工具名白名单误拒、导致 Debian 上 pip 安装失败的问题（新增 `sanitizeFlags` 单独校验 flag）
- 新增**能力矩阵选择器** `server/tool_select.go`：任务目标 → 能力需求 → 候选工具集合，按「能力匹配 × 技术栈匹配 × 阶段匹配 × 可用性 × 现代度」排序，每个候选附替代工具。提示词里不再是写死的一条工具链，而是「首选 + 备选 + 替代路线」三层候选矩阵，并注入工具升级规则
- 新增**技术栈指纹识别** `server/tool_fingerprint.go`：从侦察输出（HTTP 头、nmap 结果、页面内容）识别 Java / PHP / .NET / Node / Python / WordPress / CMS / Windows / Linux / AD / K8s / Docker / Cloud / API / Mobile / Database / ICS 等技术栈，带权重与端口弱信号、证据输出
  - 每轮执行后根据已有输出重新识别（`refreshMissionVerticals`），识别到新技术栈就把对应专项工具补进候选：**Java** 目标补 log4j-scan / shiroExploit / marshalsec / ysoserial / commix，**API** 目标补 kiterunner / jwt_tool / swaggercli，**AD 域**补 netexec / impacket / certipy-ad / ldapsearch，**Windows** 补 winpeas / goss。旧实现工具链在开工前按任务类型定死，侦察结果出来后不会调整，只能拿通用扫描器硬打
- 新增**卡住时的工具升级** `server/tool_escalation.go`：卡住恢复从「只改目标」升级为「换工具」。从执行轨迹识别失败或空产出的工具（含「命令跑了但输出为空」与重复空转），从注册表取同能力的替代工具注入重规划提示词与下一轮执行上下文，明确要求「换一条技术路线、禁止原样重跑失败命令」；已失败工具按子任务维度记入 `Escalations` 并写入全局 `FailedTools`，不再被推荐（子任务维度隔离，避免 A 子任务的失败误伤 B 子任务）
- **拆解模式的执行轮次此前完全看不到工具画像**：旧实现只在拆解提示词和直连系统提示词里注入过工具画像，真正决定用什么工具的每轮执行提示词里没有。现已在 `planTaskSystemPrompt` 注入工具候选矩阵 + 该子任务的工具升级建议
- **决策管线的环境就绪判定改为对齐真实候选链**：旧实现只查 `resolveBaseToolSet` 的 5 个基础工具（nmap/python3/curl/wget），无论 nuclei/httpx/ffuf 是否存在都会报 `tools_ready`（置信度 0.95），Agent 带着缺失工具开工后卡在 command not found。现在管线直接用「语义推荐 + 能力矩阵候选 + 基础工具集」判定，并改为一次批量检测
- **联网调研的闭集词典被打开**：`securityToolLookup` 改为从注册表派生（新工具进注册表即被识别）；调研文本里词形像工具（带 `_ - . +` 或数字）但未收录的名字会作为候选提示给 Agent（`ResearchedExtraTools`），只提示不自动安装，避免用未知包名去 apt 硬装
- 接入 **GYscan 兄弟引擎**：按 `Client/internal/cli` 实际注册的子命令登记 40+ 个 `gyscan <sub>` 模块（poc / exp / webfp / waf / fu / dirscan / api / xss / xxe / php / trivy / lynis / goss / userenum 等），工具条目用 `Name=gyscan-xxx` + `Command=gyscan xxx` 分离标识与可执行命令（避免命令名带空格过不了校验）；GYscan 二进制不存在时不会推荐其模块，避免 Agent 去执行不存在的命令
- 接入 **MCP 通道**：接了 MCP 服务时把 MCP 通道作为候选纳入工具矩阵（逆向、漏洞情报、资产/云平台查询走 MCP 而非 shell 硬凑）；未接 MCP 时不出现
- 新增 40 项单元测试 `server/tool_layer_test.go`：覆盖包名错位回归、注册表唯一性与替代集完整性、技术栈指纹识别（Java/AD/API/不误判）、垂直专项工具排序优先、已排除工具不出现、GYscan 模块二进制门控、工具名注入拒绝、批量检测命令、安装失败隔离、安装后回验、多方式回退、失败工具识别、替代工具建议、提示词注入链路（拆解轮次 / 直连 / 升级建议按子任务隔离），以及发行版/包管理器探测（Kali/Ubuntu/Rocky/CentOS/Alpine/Arch/Manjaro/Windows）、各发行版安装命令与包名覆盖、Arch 的 pacman→yay 兜底、Alpine 环境不使用 apt、pip flag 保留

## [1.5.3-beta] - 2026-12-10

### Android ABox 运行时

- 设置 → 常规 → 容器运行时新增 **ABox**（仅 Android）：直接消费 Abox App 管理的 abox 实例，GYcore 不提供 ABox 管理页；选中后与 DroidSpaces、Podman/Docker 互斥
- 渗透任务、Agent 与终端命令通道按 `abox-<别名>` 路由到 `abox exec`，abox 实例会并入任务面板的容器选择器
- 实例已停止时按 meta.json 记录（rootfs、网络、共享目录、DNS、用户、自启命令）自动 `abox start` 恢复；实例不存在时提示先在 Abox App 创建
- ABox 实例的创建 / 停止 / 删除仍归 Abox App，GYcore 对这些操作返回明确的不支持提示
- ABox 运行时下 Agent 的默认容器自动取第一个可用 abox 实例，不再回落到 DroidSpaces 的 `default`
- 修复常规设置里选定 ABox 后保存又被回落成 Droidspaces：后端运行时白名单补上 `abox`，并移除已废弃的 `chroot`
- 旧配置里的 `chroot` 不再报错：Android 自动迁移到 Droidspaces，桌面迁移到自动探测
- Android 端固定竖屏（Manifest + MainActivity 双重设置），不再随设备旋转成横屏
- 渗透任务的容器刷新改为可见反馈：刷新按钮带加载态，列表为空或读取失败时明确弹出原因（如 Root 未授权、ABox 实例未启动）
- 修复 ABox 列表在 APatch 上固定 EOF：其 su 不支持常驻 stdin shell，ABox 查询改用一次性 `su -c`；`abox ps` 输出加 JSON 哨兵，避免 Root 管理器横幅干扰解析。移动端容器轮询同步从 3 秒放宽到 15 秒，避免频繁拉起 su

### 渗透任务启动弹窗卡顿

- 修复「智能模式下点启动后弹窗卡很久」：`StartSmart` 以前在任务建好之前同步跑语义分析、决策管线、联网调研与环境工具探测（PC 实测 9s + 6s，各阶段上限 60s，Android 更久）。现在启动调用只做参数校验与任务注册，立即返回并进入「规划中」，四项分析挪到任务自己的 goroutine 里完成后再定型执行模式
- 分析期间可以正常停止任务：ctx 一断就不再拉起执行，任务保持 `stopped` 且不会产生步骤（PC 端 70s 窗口实测）
- 拆分模式的拆解本身要几十秒（PC 实测计划就绪 37s），执行流「AI 正在规划任务…」后面追加已等待秒数，避免静态文案看起来像卡死
- 启动入口统一到 `registerMission` + `launchMission`：所有模式共用「注册」与「拉起」两步，后续新增入口不会再把耗时写回弹窗路径

### 渗透任务后台程序（GUI / 常驻 CLI）

- 执行层新增自动后台化：末尾带 `&` 的命令，以及 burpsuite / zap / wireshark / firefox / chrome / msfconsole 交互模式 / responder / `nc -l` / `tcpdump -i` / `python -m http.server` / `ssh -L|-R|-D` 等常驻工具，会改写为 detached 启动，输出写入日志文件，步骤立即返回并继续后续测试
- 后台化覆盖全平台执行目标：Linux / macOS 宿主机、Windows 宿主机（PowerShell `Start-Process` + 临时批处理，日志与退出码落 `%TEMP%`）、Android 宿主机（`/data/local/tmp` 或应用私有目录），以及 docker / podman / DroidSpace / ABox 容器；封装脚本不含换行，可直接走 Android 常驻 root shell 的按行下发
- 修复「写了 & 仍然卡到超时」的根因：后台子进程继承的 stdout/stderr 管道不再被执行层等待；脱离优先 `setsid`（换会话，不受启动进程组被杀影响），缺失时退回 `nohup` / 普通后台
- 步骤结果输出 `[后台任务已启动] job / pid / 日志 / 退出码文件 / 运行状态`，并按平台给出查看与停止方式（POSIX `tail`+`kill`，Windows `Get-Content`+`taskkill /T`）；每轮决策上下文自动列出仍在运行的后台任务
- 程序启动即失败（命令不存在等）会把真实退出码回喂给模型，避免把失败当成「已后台运行」；Agent 聊天中的命令通道同样接入
- Android 实测：`su -c` 一次性通道下启动的后台进程在会话结束后仍存活，PID 与日志可复核

### Android Chroot 运行时彻底移除

- 设置 → 常规 → 容器运行时的 **Chroot** 选项、移动端「Chroot 管理」入口、容器选择器里的 `chroot-*` 路由全部删除
- Chroot 的 Go 服务、rootfs 导入 / 导出后台任务、文件浏览器、启动脚本预览、实例日志、独立网络空间与内置 pasta 一并移除
- BusyBox 模块入口随 Chroot 页面删除；内置 busybox-ndk 安装包、pasta 资产与对应构建目标（`make busybox-asset`、`scripts/build-pasta.sh`）同步清理，APK 不再携带这两份资产
- 终端与任务命令通道只保留 DroidSpace / ABox；历史 `chroot` 终端会话不再恢复

### 渗透任务文件工具（read / write）

- 新增内建 `read` / `write` 工具：模型读写文件不再需要 `cat` / `heredoc` / `tee` / `echo` 拼转义；宿主机走 Go 文件 IO，容器内走 base64 分块管道（48KB/块，单次上限 1MB），路径统一 shellQuote
- `read`：`path` + 可选 `offset` / `limit`（1 基，默认 2000 行、上限 5000）；文本直接返回，二进制回前 4KB 的 base64，超过 256KB 或 6 万字符截断并说明；文件不存在/目标是目录会明确报错
- `read` / `write` 都支持分段：`read` 用 `offset` / `limit`（1 基，默认 2000 行、上限 5000）翻页，截断时直接给出下一段 `offset`；`numbered=true` 每行带行号，便于精确编辑
- `write` 三种模式：整文件覆盖 / `append=true` 追加 / 按行区间编辑（`start_line`–`end_line` 用 `content` 替换，`content` 为空表示删除，`end_line=start_line-1` 表示插入）；编辑后回显带行号的邻近片段；宿主机覆盖写改成「临时文件 + rename」并保留原权限
- `write` 自动创建父目录，单次上限 1MB；兼容 `read_file` / `write_file` 旧别名与 `<|read|>` 自创标签
- 提示词里原先写了并不存在的 `read_file` / `write_file`，已改为 `read` / `write` 并补参数说明与调用示例；日志新增 `[FILE] read/write path（container=…，n 字节）`，失败带原因

### MCP 支持（仅桌面端）

- 新增 **MCP 页面**：配置外部 MCP 服务（stdio 子进程 / Streamable HTTP 两种传输），支持启停、测试连接、工具清单查看、单工具试调用与全局参数（空闲回收、调用超时、连接超时、输出上限）；配置落 `~/.config/gycore/mcp.json`（0600，目录 0700）
- 自研最小 MCP 客户端，**不引入任何新依赖**：JSON-RPC 2.0 + `initialize` / `tools/list`（含游标分页）/ `tools/call`，stdio 按行分帧，HTTP 同时支持 JSON 与 SSE 响应并维持 `Mcp-Session-Id`；协议错误、HTTP 状态码与服务端 `isError` 都如实回喂给模型
- 渗透任务支持 **skills + MCP 组合**：任务启动时连接已启用的服务（skills 里声明过的优先并绑定说明写进 prompt），把工具以 `mcp__<服务>__<工具>` 名字同时注册为原生 function calling 声明和 `<|tool_use|>` 文本协议说明；拆解阶段与执行阶段（直连循环与计划循环两条路径）都能看到 MCP 段
- skills 新增 `mcpServers` 字段（Markdown 里写 `mcp: [a, b]` 也能导入，页面可勾选绑定），声明的服务停用后不会进入任务
- 连接策略：懒启动 + 空闲 300s 回收 + 连续失败 3 次熔断（需手动「测试连接」重新激活），退出应用时统一回收，不留孤儿进程
- 移动端不创建 MCP 服务、不显示导航入口；任务里的 MCP 注入在服务为空时整体跳过，Android 行为完全不变
- 顺手补上既有缺口：计划（子任务）路径此前没有注入 skills 上下文，现在与直连路径一致
- 工具多的服务不再全量挂给模型：按任务目标与 skills 做词面排序，直接挂载前 32 个，其余用 `mcp_list_tools` 检索后 `mcp_call` 执行（实测 285 个工具的服务也能覆盖长尾）；工具声明总数从 285 降到 36，模型挑得动
- skills 上下文加预算：单个 skill 6000 字、合计 40000 字，超出只列名字并提示精简；日志改为 `[SKILLS] 注入 x/y 个 skills（n 字）`，不再每轮刷一行相同的计数
- MCP 段移到 skills 之前注入，并新增 `[MCP] 工具面就绪 … 挂载=n/m` 与每次 `[MCP] 调用成功/失败` 日志；提示词明确逆向、情报、资产类任务必须实际调用 MCP 取证
- 工具选择改为「按当前子任务」重排：同一任务里不同步骤挂载不同的 32 个工具（function calling 声明与 prompt 同步），直连模式按任务目标 + 最近一步思考排序；新增单步提示块附在 user turn 末尾（离指令更近，避免被 3 万字 skills 淹没）
- 拆解阶段新增规则：适合 MCP 能力的子任务（逆向、漏洞情报、资产/云平台查询）必须在 tips 写明「先 mcp_list_tools 检索，再 mcp_call 调用」，acceptance 要求记录工具证据；新增 `[MCP] 注入 n 个工具到 prompt` 日志与 `[SKILLS]` 对称
- 修复熔断语义：工具业务错误（未知工具、参数不合 schema）只回喂给模型，不再计入连续失败；进程崩溃后下一次调用自动拉起新进程（PC 实测 6s 内完成任务级 MCP 调用闭环）
- Windows 下停止 stdio 型 MCP 服务改用 `taskkill /T /F` 结束整棵进程树，避免 npx 留下的 node 子进程成孤儿
- 修复 MCP 编辑弹窗保存时会把「已停用」服务重新启用的前端 bug
- skills 与 MCP 改为**按需注入**：skills 每轮只给「目录（一行一个）+ 与本步相关的 1–2 个完整指令」（12 个实测 3.2 万字 → 4.5–7.2k 字），其余通过新增的 `use_skill` 工具按需展开，展开过的在本任务后续轮次保持可见；MCP 工具按本步相关性精选（上限 12，相关度 0 不挂），无关步骤只保留 `mcp_list_tools` / `mcp_call` 两个元工具
- MCP system 段从 32 行工具清单压成 4 行「怎么检索、怎么调用」；工具清单改由单步提示（≤6 个名字）与 function calling 声明承载。实测声明体积 48.8 KB（285 工具全量）→ 4.7 KB（相关步骤）/ 2.3 KB（无关步骤）
- 日志改为可核对的注入量：`[SKILLS] 目录=n 展开=m（x 字）`、`[MCP] 系统段 x 字（不列清单，可检索 n 个）`、`[MCP] 工具声明 k 个（本轮直接 a / 元工具 b / 联网 2 / use_skill c）`；「可检索总量」不再被写成注入量

## [1.5.2-beta] - 2026-12-05

### Android Chroot 运行时

- 新增 **Chroot 容器运行时**：不依赖任何第三方后端，直接用设备自带的 `chroot` / `unshare` / `mount` / `nsenter` 把一个 rootfs 目录当容器跑，需要 Root（Magisk / KernelSU）授权。移动端「更多」菜单新增「Chroot 管理」入口
- **rootfs 系统管理**：支持从共享存储导入 tar / tar.gz / tgz 压缩包（解压进应用的 rootfs 库），也支持把已解压目录按原位置登记、不做二次拷贝；支持导出为 tar.gz、删除时可选连带删目录（库外目录只解除登记）。导入导出都在应用内完成，带真实字节进度与取消语义，解包会拦掉路径穿越条目并跳过设备节点
- **Chroot 启动页**：网络二选一——「共享宿主机网络」直接用手机的网卡与端口空间；「独立网络空间」用 `unshare -n` 建 netns，再由 pasta 或 slirp4netns 出网并做 TCP/UDP 端口映射（宿主机端口 → 容器端口）。可勾选共享 Android 存储，把 `/storage/emulated/0` 一类的目录挂进容器指定挂载点
- 每个实例的监督进程都在**自己的挂载命名空间**里做绑定挂载，容器停止后 `/dev`、`/proc`、共享存储的挂载自动消失，不会污染宿主的挂载表
- 容器终端接入现有终端标签页：通过 `nsenter` 附加到实例的命名空间，与容器共享同一份挂载与网络视图；设备上没有 `nsenter` 时退回直接 `chroot` 并给出说明。Agent / 自主任务的命令通道同样按 chroot 路由
- 设置 → 常规 → 容器运行时新增 **Chroot** 选项（仅 Android 可选）：选中后自动关闭 DroidSpaces，与 Podman/Docker 互斥；Android 不再把运行时强行锁死为 Droidspaces
- Chroot 页面额外提供**启动脚本预览**与**启动日志**：设备上挂载或网络出问题时，可以直接把脚本复制到终端里复现，不必猜后端做了什么
- 移动端新增应用内文件浏览器：Android 的 WebView 没有原生文件对话框，改为直接浏览共享存储与公共下载目录并点选导入源，rootfs 样式的目录会被标记出来
- 中英文文案全量补齐

### 内置 BusyBox 模块一键安装

- busybox-ndk Magisk 模块（已汉化的安装脚本，含全部架构二进制）作为资源内置到 Android 构建，Chroot 页面的环境区新增「BusyBox 模块」卡片：显示 Root 方案、安装状态与版本、内置包大小，支持一键安装 / 释放安装包 / 卸载
- 支持 **KernelSU 系**（KernelSU / KernelSU-Next / SukiSU，走 `ksud module install`）、**APatch**（`apd module install`）与**传统 Magisk**（含 Magisk Delta / Kitsune，走 `magisk --install-module`）：按候选路径探测各家管理器，并要求跑出版本输出才算命中，避免残留的同名二进制把方案认错
- 判定顺序为 ksud → apd → magisk；整轮探测用一条 root 命令完成，不会连着弹好几个授权框
- 命令行安装失败（或只找到 su、没有模块管理器）时，自动把安装包释放到 `/storage/emulated/0/Download/GYcore`，界面给出具体路径与手动刷入步骤，装完回来点刷新即可复查
- 卸载：KernelSU / APatch 走各自的 `module uninstall`，Magisk 没有卸模块的命令行入口，改为删除模块目录（等价于管理器里点删除）；**不会**对 magisk 调用 `--uninstall`——那是卸载 Magisk 本体，测试里专门锁住了这一条
- 模块装完需重启才在 `/system` 里完全生效，界面与结果信息都如实标注；同时会读取模块目录里的 `disable` / `remove` 标记，禁用与待移除状态分别提示

### 已知限制

- Chroot 容器不做 PID 命名空间隔离，容器内 `ps` 能看到宿主进程；需要完整隔离时仍然用 DroidSpaces
- 独立网络空间依赖设备上有 pasta 或 slirp4netns（含 DroidSpaces 附带的 `/data/local/Droidspaces/bin`），没有这些工具时只能共享宿主网络
- 解包由应用完成，rootfs 内的文件属主是 GYcore 的运行用户而非 root；uid/gid 与设备节点不做还原
- 内置 BusyBox 安装包让 Android 的 `libwails.so` 增加约 9.5MB（39MB → 49MB，已实测）；该包由 `make busybox-asset` 从 `busybox-ndk/` 现生成，不需要提交进仓库

### 内置 pasta 覆盖全部 Android 架构

- Chroot 的「独立网络空间」不再依赖设备恰好装了 pasta / slirp4netns：应用直接内置静态 pasta，覆盖 `arm64-v8a` / `armeabi-v7a` / `x86_64` / `x86` 四档（`scripts/build-pasta.sh` 还支持 mips / mips64）
- 构建产物强制校验机器类型与静态链接：曾经出现过四个「不同架构」其实是同一份 arm64 文件的情况，现在不匹配就直接构建失败，不会把错架构的二进制交出去
- 运行时按设备架构选候选并**依次降级**（arm64 失败退 arm、x86_64 失败退 x86），而且必须真跑通 `pasta --version` 才算可用 —— 旧内核上静态二进制可能直接 ENOEXEC，只看文件存在会骗人
- 释放分两步：应用先写到自己私有目录，再由 root 复制到 `/data/local/tmp/gycore/pasta`；文件名始终保持 `pasta`，因为 passt 是按 `argv[0]` 决定工作模式的
- 旧设备兼容：交叉编译一律取各架构最低公共指令集（armv7-a + vfp、i686 generic，不开 NEON/AVX2），静态 glibc 要求内核 >= 3.2（覆盖 Android 4.4 及以后）；启动前探测 TUN 节点（`/dev/net/tun` / `/dev/tun` / `/dev/misc/tun`），没有就明确报错而不是让容器静默无网
- Chroot 页面环境区新增「内置 pasta」状态行：已就位（架构）/ 未内置 / 未能执行，并显示尝试顺序与 TUN 路径；`./scripts/build-pasta.sh` 会把源码 tarball 缓存到 `~/.cache/gycore-pasta`，重复构建不依赖网络
- 许可证：passt 为 GPL-2.0-or-later，来源与重建方式记录在 `asset/pasta/SOURCE.txt` 与 `MANIFEST`

### 导入 / 导出进度进通知栏

- Chroot 的 rootfs 导入 / 导出现在会在 Android 通知栏显示进度条，应用退到后台、锁屏后照样更新
- 实现走「Go 写进度文件 + Java 前台服务轮询」，不是 JS 逐次推送：Wails v3.0.0 的 Go→Java 桥是包内私有的（外部包调不到 `androidBridgeVoidIntString`），而 JS 驱动在 WebView 被挂起时正好停更——那偏偏是需要看通知的时候。前端只负责在任务出现时把服务拉起、全部结束时收掉
- 复用已有的 `WailsForegroundService`（它本来就用于保住后台 goroutine），新增进度条与 1 秒轮询；通道设为静音低打扰，进度跳变不响
- 任务结束通知用独立 ID：前台通知会随 `stopSelf()` 被系统一起移除，用它显示「已完成 / 失败」用户根本来不及看
- 进度文件写入按 600ms 节流，状态变化立即写；文件超过 30 秒没更新就判定任务已消失，收掉通知而不是卡在假数字上
- Android 13+ 首次会请求 `POST_NOTIFICATIONS` 授权（沿用服务启动路径里已有的请求逻辑）

### 导入 rootfs 改用系统文件管理器

- 「浏览…」现在调起 Android 原生文档选择器（SAF `ACTION_OPEN_DOCUMENT`），符合手机上选文件的习惯，且不需要存储权限就能读到用户选中的文件
- 同时保留「在存储中浏览」入口：Wails 的 Android 选择器只能返回 content URI 的本地副本（先整份复制进应用缓存），几个 GB 的压缩包会多一次完整拷贝；它也不支持选目录，已解压的 rootfs 只能走应用内浏览
- 解压结束后自动删除那份缓存副本，不在设备上留双份；预检失败（如同名待覆盖）时保留副本，用户可以直接重试而不必重新复制一遍

### 修复

- **Chroot 页面无法上下滚动**：移动端外壳的 `.m-pane` 是 `overflow: hidden`，滚动必须由页面自己承担；Chroot 面板之前没有建滚动容器，内容一多就被裁掉。现在面板自身是「定高 + `overflow-y: auto`」的容器，直接子元素禁止被压缩（自动最小尺寸会把卡片挤成 0 高），并限定只允许纵向手势
- **BusyBox 安装 / 卸载看不到过程**：改为独立 root 进程执行并逐行回传输出（常驻 root shell 是串行的，几十秒的刷模块命令会把其它面板一起堵死），界面对应弹出实时日志窗，能看到管理器命令、逐行刷入输出、退出码与复查结论；日志同时缓存在后端，关掉再打开仍可回看
- **BusyBox 日志窗一直「暂无日志输出」**：日志行被发到了 `busybox:status`，而界面监听的是 `busybox:log`，事件名不一致导致一条都收不到（构建与单测全绿，只有真机看得到）。现在拆成 `emitTo`，并补了锁死事件名的单测；操作结束后界面还会以后端缓冲再拉一次，事件万一漏掉也不会留白
- **独立网络空间报「设备上没找到 pasta / slirp4netns」**：两处原因。一是授予 Root 后只重置了 droidspaces 的探测缓存，Chroot 的工具缓存还留着「授权前扫不到」的结论（/data/local/* 应用无权限 stat），最长 5 分钟内一直误报——现在授权状态变化会一并清空工具缓存，未向 root 问过路的探测结果只缓存 15 秒；二是 root 侧探测只跑 `command -v`，只看 PATH，用户自己放的二进制（含 Termux 的 `usr/bin`）永远扫不到——现在改由 root 逐个 stat 候选目录，并新增「网络助手路径」可手工指定绝对路径，填错时在挂载前就明确失败并写进日志
- **端口映射的删除按钮被挤出屏幕**：`number` 输入框有约 20 字符的固有宽度，行内没有 `min-width: 0` 与弹性基准，窄屏上整行超出视口。现在允许换行并给定弹性宽度；端口输入框也不再一上来显示 `0`（改用可空模型，占位符能看到）
- **Chroot 页面顶栏那条缝在标题上方**：根因是面板写了 `padding-top: 10px` —— sticky 元素被限制在内容盒内，内容盒顶比滚动区顶低多少，滚动时就有多高的一条透明带，后面的卡片正好从那儿穿过去。改为顶部内距归 0、留白由标题栏自己的 padding 提供（与 DroidSpace 面板一致），标题栏同时用负 margin 铺满左右内边距并改成不透明底色 + 底部分隔线，两侧不再漏内容
- **Chroot 标题栏中间那段说明文字删掉**：窄屏上「Chroot 管理」和副标题各自折成两行，把顶栏顶高、内容更挤；只保留图标 + 标题，标题禁止折行
- **rootfs 库目录路径看不见**：路径文字色错用了 `--ink-3`（那是「输入/悬浮底」的背景色，#1f2531），在深色面板上几乎没有对比度。改为文字专用色 `--muted`
- **应用内文件浏览被压在导入弹窗下面**：三个弹窗共用同一个 `z-index`，同层级下由 DOM 顺序决定谁在上面，而浏览抽屉排在导入 / 导出之前，于是从弹窗里点「在存储中浏览」时它被压在下面、只露出半截。改为给它显式的更高层级（弹窗 80 → 选择器 86 → 提示条 90），不再依赖 DOM 顺序
- **应用内浏览现在能直接选中目录**：Android 的 SAF 不允许选目录（返回 document-tree URI 而非路径），登记已解压 rootfs 只能走这条路径，但抽屉此前只能「进入」目录不能「选中」。底部增加统一的「用当前目录」：导出时作为目标目录，导入时作为 rootfs 目录并回填名称
- **启动页与其它页签边界不统一**：系统 / 实例页签是「区块 → 标题栏 → 卡片」两级边界，启动页却是「区块 → 裸表单字段」，顶部环境与 BusyBox 两块又是第三种写法，同一页里三种留白和描边。现在统一成一套语法：每个区块都有标题栏，内容一律装进卡片（启动页拆成「系统与命名 / 网络 / 端口映射 / 存储共享」四张卡片），操作按钮统一走卡片底部的按钮行。配套调整：卡片名占满剩余宽度使徽章与按钮靠右对齐、按钮文字禁止折行（窄屏上「安装 BusyBox」被拆成两行会顶高卡片）、删掉不再使用的容器样式
- **导入 / 导出 rootfs 改成后台任务**：原来是同步调用，绑定方法要等解压完成才返回。几个 GB 的包会占住调用线程几分钟，表现为进度条不动、点了像没反应、切到别的页签回来看不出还在不在跑、也无法取消。现在提交任务立即返回，实际工作在 goroutine 里：进度条挂到页面顶层（任何页签都可见，不再只在「系统」页里），事件推送 + 1.2 秒轮询双通道所以页面重挂载后仍能接上，并带取消入口（协作式，在 tar 条目边界生效，取消后清掉半成品）。任务表保留最近 20 条，运行中的永不被淘汰
- **点「开始导入」像没反应**：同一根因的另一面。现在 (1) 打开系统文件选择器时立刻提示「正在把文件复制进应用缓存，大文件需要等一会儿」——这一步发生在 Java 层，原本全程没有任何反馈；(2) 路径可读性、同名需要覆盖、目标被运行中实例占用这些预检在提交时就报错，不会静默返回；(3) 提交成功马上有提示与顶部任务条
- **导入完成后 rootfs 目录是空的**：不少发行版的压缩包带一层顶层目录（`kali-arm64/bin/...`），而校验只看解包目录本身，判定「不像 rootfs」后会把刚解出来的内容整包删掉——表现就是导入完目录空空如也。现在解包后自动往下定位真正的根（外层只有一个目录时也认），登记的路径指向那个内层根，架构 / shell / 占用统计也都按它来；确实不是 rootfs 才删除，且错误信息里列出包内顶层条目，能一眼看出是选错了文件还是格式不支持。目录导入同样走这套定位
- **xz / bzip2 导入的通知栏进度一直转圈**：进度改成按已读压缩字节计算时，是把压缩包用管道喂给设备上的 `tar -xf -`，但 tar 只在拿到普通文件时才探测魔数、从标准输入读不会 —— GNU tar 直接报「归档被压缩。使用 -J 选项」并以非零退出，于是每次都是管道形式失败、退回文件参数形式（那一步拿不到字节数），确定进度从来没真正生效过。现在按魔数识别 gzip / bzip2 / xz / zstd 并显式带上 `-z` / `-j` / `-J` / `--zstd`，管道一次跑通，百分比随解压真实递增；不支持从标准输入读的 toybox 仍退回文件参数形式，进度降级为阶段，取消不会被这个退回吞掉
- **导入「成功」后 rootfs 目录里只剩 `bin`**：解包中途停下时，旧校验只看「有没有 bin」，而 tar 条目按字母序排、第一个顶层目录恰好就是 bin，于是半成品被登记成一个正常 rootfs，界面上看不出任何异常。现在解压结果要求至少三个顶层目录（发行版实际有十几个），不够就报出目录里有什么、清掉半成品且不登记；同时按已读压缩字节数确认包真的见底了，堵住设备 tar「停下来但退出码 0」这种骗过错误检查的情况
- **xz / bzip2 包在设备上必然报失败**：导入跑在应用进程里，没有 mknod 权限，而发行版包几乎都带 `/dev/null` 这类节点，tar 解到它们一定报错并以非零退出 —— 报错的是几个节点，不是整包，旧逻辑却因此把几百 MB 的成果整包删掉。现在整包读完且顶层目录数达到六个以上时接受这个退出码（这些节点本来由启动时的 bind mount 提供），也不再为此把压缩包解第二遍
- **点导入应用直接崩（logcat 定位为 `ForegroundServiceDidNotStartInTimeException`）**：根因在通知服务，不在导入逻辑。`WailsForegroundService.onStartCommand` 没有同步调用 `startForeground()`，而是等第一次轮询回调时再决定；当任务已经结束时（导入很快完成或很快失败），那条路径只调 `stopForeground()` / `stopSelf()`，等于从头到尾没进过前台 —— 系统 5 秒后抛出「startForegroundService() did not then call Service.startForeground()」，直接把进程带走。现在 `onStartCommand` 第一件事就是同步进前台，再决定要不要轮询；`startForeground` 被 ROM 拒绝时标记 `foregroundRefused`、退化为普通通知并返回 `START_NOT_STICKY`，不再反复重启去撞同一个异常
- 同一处顺带补掉两个连带问题：`foregroundRefused` 以前一旦置位就永不复位，上次被拒会让后续正常启动也永久失效（现在每次启动重新判定）；系统用空 Intent 重启服务时会留下一条永不消失的「Running in the background」通知，只能去设置里强停（现在按「先进前台 → 收掉 → 自杀」的顺序处理，顺序反了同样会触发上面那个异常）
- **后台任务的 panic 兜底**：上一轮把导入改成 goroutine 时是裸跑的、没有 recover，goroutine 里的 panic 会连带整个进程消失且不留线索（绑定方法调用原本有 Wails 的 per-call recover，改成后台后那层保护没了）。这次 logcat 里没有 Go panic，所以它不是本次崩溃原因，但这个缺口本身是真实的：现在任务统一走 `runTaskGuarded`，panic 转成任务错误并带上调用栈摘要，界面与通知都能看到
- 通知服务侧同样补齐了崩溃防线：轮询跑在主线程，任何未捕获异常都会杀掉应用进程，现在整段兜住并连续失败 3 次就收掉通知；`java.nio.file.Files.readAllBytes`（API 26）与 `stopForeground(int)`（API 24）在 minSdk 21 上会直接 `NoSuchMethodError`，分别换成流式读取与版本分支；`startForeground` 抛 `ForegroundServiceStartNotAllowedException` 时退化为普通通知而不是崩溃
- **启动后满屏 `/bin/bash: line 1: sleep: command not found`**：容器里的常驻循环沿用了宿主的 PATH。Android 的 PATH 指向 `/system/bin`、`/vendor/bin`，chroot 之后这些目录在容器根里并不存在，于是容器内只剩 shell 内置命令可用；而 `sleep` 找不到时那个 `while :; do sleep 3600; done` 不是停下，是满速空转并逐轮报错，CPU 也被吃干。现在常驻脚本先导出分发版自己的 PATH，`sleep` 仍然不可用就以 `NO_SLEEP_IN_CONTAINER` 明确退出（启动日志里能直接看到这一行），不再空转；容器终端同时改为登录 shell（`-l`，与容器内执行命令的 `-lc` 一致），PATH 交给分发版自己的 `/etc/profile`
- **导入没有通知栏进度**：两处原因分开处理。一是进度回调只按 1MB 阈值上报，几 MB 的小包整趟只回调两三次，而通知服务每秒轮询一次，很可能从「暂无进度」直接跳到「已完成」——现在比例每动 2% 也上报一次，大包仍按 1MB；二是原生通知桥或进度文件路径任一缺失时前端是静默 return 的，手机上与「正常但没有进度」完全看不出差别，环境区因此新增「通知栏进度」状态行，分别标出「原生通知桥不可用」与「进度文件路径获取失败」
- **启动失败只显示 `GYCORE_CHROOT_UP`**：两层原因。一来界面取的是日志片段而不是失败原因（`firstNonEmptyText(tail, err)` 里日志把真正的错误整个顶掉），而那个就绪标记本来就是成功时才会写进日志的，于是成功在望的启动报出一句没人看得懂的哨兵；现在内部标记与 pid 行统一由 `chrootUserVisibleLog` 过滤掉，失败原因优先，并补了锁住这条的单测。二来是慢设备上的竞态：拉起监督进程的那条命令固定 `sleep 3` 后读一次 pid 文件，而 `INNER=` 要等挂载全部做完才落盘，读早了就把已经起来的容器判成「容器主进程没有起来」。现在监督进程单独后台拉起，pid 与日志改用多次短命令轮询回读（300ms 一次、最多 25 秒，日志里出现就绪或失败标记立即停止），既不会在串行的常驻 root shell 里长睡堵住其它面板，也不会再抢跑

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

| Agent          | 源码                   | 唯一职责                                                 | 绝对不做          |
| -------------- | -------------------- | ---------------------------------------------------- | ------------- |
| TaskAnalyst    | `task_analyst.go`    | 接收原始任务 → 输出 AnalyzedTask(SubTask清单 + TaskScope + 约束) | 不派活、不执行、不写报告  |
| TaskDispatcher | `task_dispatcher.go` | 接收拆解结果 → 按 WorkerType 懒创建 Worker → 路由 MsgExecuteTask | 不拆解、不执行、不决策   |
| WorkerAgent    | `worker_agent.go`    | 接收子任务 → LLMBackedExecutor 多轮执行 → 写 Markdown 报告 → 休眠  | 不拆解、不派活、不监控全局 |
| ObserverAgent  | `observer_agent.go`  | 收集 MsgTaskProgress → 维护状态快照 → 推送变更                   | 不执行、不决策、不写报告  |
| ReportAgent    | `report_agent.go`    | 全量完成后 → 聚合所有子任务 Markdown → 生成总报告                     | 不拆解、不派活、不执行   |

***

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
- **双指捏合缩放、单指上下滚动**：新增独立的触摸手势层，双指调整字号（6\~48），单指滚动历史缓冲区带惯性衰减，轻点聚焦拉键盘；宿主节点加 `touch-action: none` 防止 WebView 抢手势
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
- **max\_tokens 超限兜底解析修好**：智谱 GLM 的中文错误体（「取值范围应为 \[1, N]」「最大/上限 N」）能正确解析；bigmodel.cn / z.ai 解析不到数字时按供应商文档预设 65536；解析失败不再一刀切 8192——之前推理模型 8192 很容易把正文截没
- **DeepSeek 等大模型回复不再变成「（模型未返回内容）」**：`maxTokens` 配置（640000）跟着本地模型一起带过去，超过 DeepSeek 上限 393216 导致每次请求都 400。现在服务端拒绝时自动解析上限并夹紧重试，记住后不再重复踩坑；供应商拒绝的报错直接显示在聊天窗口
- **上下文压缩不再拆散 tool\_calls**：压缩后清理没有对应调用的孤儿 tool 消息，避免供应商 400 错误
- **DroidSpace 容器名去掉 ds- 前缀**：默认从 `ds-default` 改为 `default`，设置里旧值加载时自动迁移，用户自己起的 `ds-xxx` 保持原样；已识别的旧前缀容器仍走 DroidSpace 通道

### 其它修复与改进

- 清除应用数据后欢迎页会重新显示：引导状态现在跟随应用私有目录一起清除（Android 即 `files/gycore/setup.json`，随「清除数据」一起消失），读取失败按需要引导处理（fail-closed）
- 欢迎页品牌标识改为程序 Logo（狐狸图标），34px 等比显示加暖橙投影，与右侧「GYcore / 授权安全测试平台」文字对齐
- 命令气泡里的红色 `exit -1` 改为中性色显示：这是容器里 `head` 等命令提前关闭管道导致 `podman exec` 被 SIGPIPE 终止，输出其实完整
- 大模型不会用联网工具：之前靠系统提示词里的伪协议 `<|tool_use|>` 教模型调 `web_fetch`，本地模型根本不吐这个标签。现在改为优先下发 OpenAI 兼容的原生 function calling（`tools` + `tool_calls`），模型拿到真正的函数签名就会正常发起调用；服务端不支持时自动去掉重试并回退到文本协议
- 推理模型把工具调用写进思考过程时无法识别：现在工具调用会同时从正文与思考过程里解析
- GLM 轻量模型自创调用标签导致搜索发不出去：glm-4-flash 发明了自己的 `<|web_search|>{...}<|/web_search|>` 标签，标准解析器只认 `<|tool_use|>` 成对标签。现在新增归一化逻辑，把自创标签统一转成标准格式
- 模型把联网工具当 shell 命令丢进容器：web\_search / web\_fetch 由 GYcore 宿主程序提供，容器里没有。现在提示词明确工具归属，非计划路径补上伪工具拦截，空参数也会被拦截并引导模型用对方式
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

***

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

***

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

***

## [1.0-beta] - 2026-11-10

### 新增

- 跨平台桌面应用骨架（Linux / Windows / macOS），基于 Wails v3 + Vue 3 + Go
- AI Agent 对话与自主渗透双模式，流式展示 reasoning\_content / thinking 字段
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


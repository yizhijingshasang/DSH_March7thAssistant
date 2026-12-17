# M7A 外部 LLM Agent 桥接设计（DSH 优先）

- 日期：2026-12-17
- 状态：草稿，待评审
- 范围：March7thAssistant（下称 M7A）源码改造；首期只支持 DeepSeek Harness（下称 DSH）作为外部 agent

## 1. 意图与背景

M7A 是《崩坏：星穹铁道》的自动化助手，核心是“界面状态机 + 模板/OCR/YOLO 识别 + 固定动作脚本”的反射式操作。游戏版本更新导致按键/界面位置变化、出现未见过的情况时，脚本会识别失败或直接报错，需要等作者更新素材。

用户手上有多套账号，希望进一步做带明确目标的复杂操作，这需要 LLM 长期专注地思考、观察和操作。把大模型内嵌进 M7A 需要补齐一整套 agent 能力，不划算；因此采用“脑干 + 大脑”的分工：

- **脑干（M7A 现有脚本）**：默认情况下继续按固定脚本运行，低 token、低延迟、行为确定。
- **大脑（外部 DSH agent）**：通过桥接获得感知与完整操作能力，在需要时介入、接管，或新增/修改点击脚本；平时不参与。

本次已确定的方向：

1. 基于 March7thAssistant 源码修改，不重写项目。
2. 外部 agent 通过桥接接入，不做内嵌 LLM。
3. 桥接形态采用“本机长驻服务 + MCP 适配”（方案 B），不做纯文件桥或纯 CLI 桥。
4. 首期只支持 DSH，但内部协议不绑定 MCP，给后续其他 agent/前端留余地。

## 2. 目标、非目标、反目标

### 目标

- 默认行为不变：不接 agent、不开监督时，M7A 的运行方式、失败行为、GUI/CLI 用法与现在一致。
- 感知：外部 agent 能取得完整的当前感知快照（截图、OCR、界面状态、任务/步骤、控制权状态、最近日志与动作历史）。
- 操作：agent 能在持有控制权时执行 M7A 已有输入能力（点击、移动、拖拽、视角转动、按键、输入文本、滚动）以及复用状态机导航。
- 介入：在界面未知、导航失败、任务步骤失败/异常等“脑干处理不了”的节点，监督模式下脚本停住等待 agent 决策；agent 可接管、处理、交还并让脚本重试/跳过/继续/停止。
- 学习：agent 能检查并修改界面的点击脚本（新增/覆盖 `screens.json` 条目、动作、模板图），修改实时生效并可跨运行保留、可回退。
- 完整链路只通过 DSH 的 MCP 工具完成；M7A 已有 `m7a` CLI 能力保持可用。

### 非目标（首期不做）

- 不内嵌 LLM，不实现内嵌 agent loop。
- 不支持 DSH 以外的 agent 前端（不提供 CLI 适配层、不做 Web UI 控制台）；内部协议保持可扩展。
- 不实现 MCP resources/prompts/subscriptions；不依赖 DSH 的资源订阅能力。
- 不新增游戏任务逻辑，不改多账号轮流的业务流程。
- 不做模板自动更新、自动发现新界面；只提供 agent 驱动的新增/修改。
- 不改打包发布流程（首期在源码运行模式下跑通；安装包接入留待后续）。

### 反目标

- 不能让无人值守运行因为 agent 不在/掉线/没响应而无限挂起。
- 不能让 agent 的输入与脚本输入并发竞态。
- 不能原地覆盖项目自带素材或 `assets/config/screens.json`。
- 不能破坏现有暂停/继续/停止（GUI 与 `--control`）语义。
- 不能把桥接端口暴露到非本机网络，也不能把任意 eval 暴露成远程能力。

## 3. 约束与事实依据

- 项目 Python 3.12–3.14；测试用 pytest，已有 `tests/test_module`、`tests/test_tasks` 等分层。
- 自动化状态是进程内单例：`module.automation.automation.auto`、`module.screen.screen.screen`。因此桥接内核必须运行在实际操控游戏的进程里（`main.py` 启动的任务进程），不能是一个独立进程远程臆测状态。
- 界面状态机定义在 `assets/config/screens.json`（桌面 58 个界面 / 111 条动作；触屏 `assets/touch_720/screens.json` 23 个 / 35 条，其中 6 个带 `text_fallback`）。每个界面的 `actions_list` 是 Python 表达式字符串，由 `Screen.perform_operations` 通过 `eval` 执行，命名空间含 `auto`、`screen`、`time`、`cfg`、`__builtins__`。
- 输入后端由 `module/config/platform.py` 抽象（local/background/cloud/adb/webkit/playcover/touch_720），`auto` 上的输入方法已统一经过 `pause_guard` 与输入时限检查。
- 运行记录已存在：`utils/runs.py` 在 `logs/runs/` 写下 `<run_id>.log/.json/.control`，包含状态、步骤、错误、错误截图等，文档明确说明面向脚本、计划任务与 AI Agent。
- 暂停/继续/停止通过 `utils/pause.py` 的文件协议协作式卡点实现；动作入口有 `pause_guard`，`pause_ctl.checkpoint()` 会阻塞或抛出 `RunStopRequested`。
- 用户数据目录可写（`--status` 可拿到 `data_dir`、`config_file`、`logs_dir`、`runs_dir`）；安装包资源目录在 macOS 等平台可能是只读的，所以可写内容必须放用户数据目录。
- DSH 的 MCP 客户端（`@deepseek-ai/dsh-mcp-client`）已确认能力：支持 `stdio` 与 `streamable-http` 两种传输；工具在模型侧名为 `mcp__<serverName>__<tool>`；支持 MCP image 内容块进入对话；单次 `tools/call` 默认超时 60 秒（可配置）；不支持资源订阅；连接断开有自动重连；stdio 方式会在正式服务进程前先起一个探测进程；服务端 instructions 会进入系统提示词。
- 参考：`/home/jingsha/.nvm/versions/node/v24.21.0/lib/node_modules/@deepseek-ai/dsh/node_modules/@deepseek-ai/dsh-mcp-client/README.md`；DSH 文档 skill 的 `references/mcp-bundle.md`。

## 4. 方案选择

考虑过三种桥的形态：

1. **文件桥**：运行进程把快照写到目录，agent 轮询文件并写命令文件。任何能读写文件的 agent 都能用，但延迟高、轮询拼状态麻烦、图像与事件表达笨重。
2. **本机长驻服务桥 + MCP 适配（已选）**：运行进程内起本机桥接内核，外部 MCP stdio 适配进程把工具调用转发进来。工具调用同步、截图可作为图片直接返回、可复用 DSH 现成 MCP 客户端，内部协议不绑定 MCP。代价是多一层进程间通信与仲裁设计。
3. **纯 CLI 子命令桥**：`m7a observe` / `m7a act`，agent 全靠 bash 连续调用。实现最轻，但每步起进程、状态得全量落盘，长期循环体验差。

选 2，且首期只做 DSH 的 MCP stdio 入口。

## 5. 详细设计

### 5.1 总体结构

```
游戏窗口 / 云游戏 / ADB
        ↕ 截图 / 输入（现有后端）
M7A 任务进程（main.py）
  ├─ 反射层：tasks → screen 状态机 → auto（现有逻辑）
  ├─ 桥接内核（本机回环 TCP / JSON 行协议）
  │    ├─ 感知快照（独立采集，不污染脚本缓存）
  │    ├─ 控制权仲裁（auto / supervised / takeover / waiting）
  │    ├─ 升级钩子（界面未知 / 导航失败 / 步骤失败 / 显式上报）
  │    └─ 覆盖层存储（agent 写的 screens / 模板图）
  └─ 现有 logs/runs 运行记录、暂停/停止协议
        ↕ 本机回环 + 每次运行随机 token
MCP stdio 适配进程（DSH 通过配置启动）
        ↕ MCP（mcp__m7a__* 工具，图片内容块）
DSH agent（大脑，含 bash 与现有 m7a CLI 能力）
```

进程与内核宿主：

- **任务进程**（`main.py` 的一次运行）：跑反射脚本并托管桥接内核，升级钩子发生在这里。
- **空闲宿主**（没有任务运行时）：由 MCP 适配进程按需拉起的常驻进程，初始化同一套 M7A 自动化运行时（当前 backend）并托管同一份桥接内核，供 agent 在标题页/登录页等没有任务在跑的场景操作（见 5.10）。
- **MCP 适配进程**：DSH 通过配置启动的 stdio 服务，决定当前把工具调用转发给任务内核还是空闲宿主内核。任务运行期间只有任务进程发输入，空闲宿主保持休眠不抢键鼠。

### 5.2 桥接内核（任务进程或空闲宿主内）

- 启停：任务进程里的内核随运行生命周期创建与关闭；空闲宿主的生命周期由适配进程管理（有 DSH 会话且没有任务时可驻留，任务开始时让出输入权）。是否启用由配置项控制（建议配置键暂定 `agent_bridge_enable`），也允许通过 MCP 启动任务时强制开启；默认建议关闭，未开启时对普通用户零影响。多账号轮流时父进程只做编排，真正执行任务的子进程才启动内核。
- 发现与鉴权：内核只监听 `127.0.0.1` 的随机端口，把 `{run_id, pid, port, token, protocol_version, started_at}` 写入运行目录下的发现文件（如 `logs/runs/<run_id>.bridge.json`，空闲宿主用单独的发现文件如 `logs/runs/idle.bridge.json`），退出或下次运行清理；token 为每次进程启动随机生成。发现文件只由持有游戏操控的进程写；适配进程读取运行目录下的发现文件，并以运行锁 `active.json` 与进程存活状态判断当前应连接哪个内核。
- 通信：回环 TCP 上按行分隔的 JSON 请求/响应（`{id, method, params}` / `{id, ok, result|error}`），首包带 token 握手。选 TCP 是因为 Windows/macOS/Linux 行为一致，不依赖 Unix domain socket。
- 所有请求串行进入内核调度；会改动游戏画面/输入的操作必须持有控制权（见 5.4）；会在运行日志里记录 bridge 的每次动作、升级、决策与脚本补丁。
- 内核供 MCP 适配与未来其他前端共用同一套协议；协议带版本号。

### 5.3 MCP stdio 适配进程

- 独立入口，建议 `python -m module.bridge.mcp_server`（后续可收进 `m7a`），由 DSH 通过 `@deepseek-ai/dsh-mcp-client` 的 `transport: stdio` 启动。
- 适配进程常驻 DSH 会话：从运行目录的发现文件找到当前活跃的任务内核或空闲宿主内核并连接。运行开始/结束时自动切换目标并发出 `target_changed`；任务写文件而空闲宿主存在时优先任务内核。若两者都没有且配置允许，在需要感知/操作时按需拉起空闲宿主；不允许拉起或拉起失败时，返回明确的“当前没有运行中的任务”，而不是连接失败。
- 安装与数据目录选择：适配进程通过启动参数（如 `--root <M7A 源码或安装目录>`、可选 `--data-dir <数据目录>`）显式绑定到一个 M7A；未给 `--data-dir` 时沿用 M7A 自身的默认数据目录解析（与 `m7a --status` 一致）。多安装、多数据目录不自动猜测，交给 DSH 的 bundle 配置里写死。
- 启动/控制任务由适配进程调用 M7A 现有 CLI/运行入口完成（或先留给 agent 用 bash 调 `m7a`；但为满足“完全操作”，首期应提供 `start_run` 与 `control_run` 两个工具包装现有能力）。`start_run` 走与命令行用户相同的入口（源码 `python main.py ...`，安装版 `m7a`），默认带 `--after-finish None --non-interactive` 并启用桥接，遵守现有运行锁（已有任务在跑时返回 busy 错误）；不经过 GUI 的任务入口。Windows 的提权/移交沿用 `m7a` 现有行为。
- DSH 侧交付一个 configuration-only bundle（`package.json` + `cordis.patch.yml`），`serverName` 用 `m7a`，工具名即 `mcp__m7a__<tool>`。安装/启用该 bundle 属于修改用户 DSH profile，需要单独征得用户同意后执行。
- 注意 DSH 单次工具调用默认 60 秒超时：适配进程里所有阻塞等待必须小于这个上限（见 5.6 的 `wait_for_event`），不能设计成一次调用等几分钟。

### 5.4 控制权与监督模型

两个独立维度：

- **监督（supervised）**：是否在升级事件处停住等 agent。默认关闭。可由 agent 对当前运行开启/关闭（MCP `start_run` 带监督参数，或对已有运行调用 `supervise`），也可由以后的任务/配置默认开启。未开启时钩子只记录、不阻塞，完全走现有行为。
- **控制权（lease）**：谁可以发输入。默认 `auto` 归脚本；agent 必须先 `takeover` 拿到租约才能调用 `act` / `navigate`，否则工具明确报错提示先接管。

对内状态（conceptual）：`auto`（脚本运行中）→ `supervised`（脚本运行中，升级会等待）→ `waiting`（脚本停在某个升级点等 agent 决策）→ `takeover`（脚本停在安全卡点、agent 持有输入权）。

接管与交还：

- `takeover`：内核向脚本线程发出停住请求（复用现有 `pause_guard`/`pause_ctl.checkpoint()` 的卡点思路，但由桥接仲裁器单独管理，不占用 GUI 的 `--control` 控制文件）。安全卡点是现有 `pause_ctl.checkpoint()` 调用点，并给缺少卡点的长等待/轮询循环（如 `wait_for_screen_change`、`find_element` 重试睡眠、截图重试等）补一个轻量的桥接卡点查询。若脚本在短时间内到不了卡点（例如正在 OCR、推理或后台输入内部），`takeover` 立即返回 `pending` 而不是干等；脚本到达卡点后内核发出 `takeover_granted` 事件，agent 通过 `wait_for_event` 得知后再操作。`act`/`navigate` 在租约未 `granted` 前明确报错。等待期间再次 `takeover` 返回同一请求状态；`release` 在 `pending` 时取消请求。
- `release`：agent 交还控制权并给出结果指令。若脚本停在某个升级点，决策必须属于该升级类型允许的集合（见 5.6）；若只是主动接管（没有待处理的升级），交还语义等于“恢复”：脚本从停住处继续（与现有暂停/恢复一致，中途画面被改过时依赖脚本自己的重试/超时逻辑纠错，日志给出提示）。升级点是更干净的交接边界，处理完后的语义明确。
- 与 GUI 暂停的边界：若 GUI 的暂停正在生效（用户手动控制游戏），桥接拒绝授予租约并让 `act` 报冲突错误，避免 agent 与用户抢键鼠；`stop` 永远优先，会取消挂起的停住请求、释放租约并走现有退出路径。
- 脚本线程停住期间，agent 可以多次 `observe` 与 `act`，不需要每次重新接管。

失效保护：

- 升级等待有超时（默认值可配，例如 300 秒）；超时或适配进程断开时，按**未监督时的原有行为**继续（原来的抛错/跳过/失败继续逻辑），绝不永久挂起。
- agent 持有租约但连接断开/心跳失联超过阈值时，自动释放租约并恢复脚本（与现有暂停恢复一样提示可能出现未预期状态）；`stop` 指令永远优先，会中断等待与租约，走现有 `RunStopRequested` 退出路径。
- GUI 的暂停/继续与桥接租约都要尊重 `pause_ctl`；停止优先于两者。

### 5.5 感知（LLM 能“看到”什么）

感知快照由内核采集，包含：

- 运行上下文：`run_id`、任务与当前步骤、账号/后端/输入形态（control backend、UI profile）、当前时间戳。
- 控制状态：当前模式（auto/supervised/takeover/waiting）、持有租约者、待处理升级事件（id、类型、消息、超时剩余）。
- 界面状态：`screen.current_screen`（id/名称）、匹配阈值；`screen_map` 中以当前界面为起点的可用转移（下一步能去哪些界面）。
- 画面：最新完整帧（PIL Image 尺寸、`screenshot_pos`、缩放因子、帧序号/时间戳），以及可直接作为 MCP image 内容块返回的 PNG 字节。
- OCR：可选，`auto.ocr_result` 同格式的 `[(box, (text, confidence)), ...]`，并给出归一化坐标与像素坐标。
- 最近动作历史：脚本与 agent 最近的点击/按键/导航操作及结果（内核记录），用于 agent 理解“刚才发生了什么”。
- 最近日志尾部：当前运行日志最后 N 行（来自现有 logger/运行日志）。

两条硬要求：

1. **感知不能污染脚本状态**：脚本可能依赖 `auto.screenshot`、`auto.ocr_result` 等缓存。桥接采集应走独立采集路径（例如直接调用底层截图/OCR 得到局部对象），不要覆盖脚本正在使用的单例字段；若底层截图通道无法并发，则通过仲裁在脚本停住或安全点采集，并在返回元数据里带上帧序号。
2. **坐标约定明确**：返回给 agent 的帧附带分辨率与变换信息；对 agent 的坐标输入统一使用“相对返回帧的归一化坐标 (0..1)”，内核按帧元数据换算到游戏窗口坐标后交给现有 `auto` 方法；输出结果同时给出归一化与像素位置。具体换算复用 `auto.take_screenshot` / `calculate_crop_with_pos` 的现有约定，实现前需要核对各后端（本地/触屏/云游戏/ADB）的 `screenshot_pos`、`screenshot_scale_factor` 与输入坐标系是否一致。

具体工具面（名称可微调，能力与语义以此为准）：

| 工具                                 | 作用                                                                                                                                                                                                                                                                                                                                                                                 |
| ------------------------------------ | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| `get_state`                          | 返回不含画面的状态快照：运行/任务/步骤、模式、当前界面、待处理升级、最近动作与日志摘要。开销小，适合轮询。                                                                                                                                                                                                                                                                           |
| `observe`                            | 取最新画面（可选是否附图、是否含 OCR、可选裁剪区域），返回图片内容块 + 界面/坐标元数据。                                                                                                                                                                                                                                                                                             |
| `get_logs`                           | 读取当前运行日志尾部 N 行。                                                                                                                                                                                                                                                                                                                                                          |
| `get_screens`                        | 读取合并覆盖层后的界面状态机（可带参数只取某个界面）：转移、动作、文字回退、模板路径。                                                                                                                                                                                                                                                                                               |
| `wait_for_event`                     | 长轮询下一个高信号事件，timeout 上限 ≤ 50 秒（低于 DSH 的 60 秒工具超时）。事件类型：`escalation_opened`、`escalation_resolved`、控制状态变化（含 `takeover_granted`、租约释放、GUI 暂停/恢复/停止）、`run_finished`、`target_changed`（任务内核与空闲宿主之间切换）。任务/步骤切换不单独发事件，通过 `get_state` 读。没有可连接目标时立即返回对应状态而不是等满超时；无事件返回空。 |
| `supervise`                          | 对当前运行开启或关闭监督（是否在升级点阻塞等待 agent）。                                                                                                                                                                                                                                                                                                                             |
| `takeover`                           | 请求脚本在下一个安全卡点停住并取得控制权；短时间停住则返回 `granted` 与快照，否则返回 `pending`，之后通过 `wait_for_event` 等 `takeover_granted`。                                                                                                                                                                                                                                   |
| `release`                            | 交还控制权；有升级点时带该升级允许的决策（retry/fail/skip/stop），没有升级点时即恢复脚本。                                                                                                                                                                                                                                                                                           |
| `act`                                | 持有租约时执行一组结构化动作：点击（归一化/元素）、移动、相对移动（视角转动）、拖拽、按键（含长按）、文本输入、滚动、等待、点击文字/模板。按顺序执行，返回每步结果与执行后状态。                                                                                                                                                                                                     |
| `navigate`                           | 持有租约时调用现有状态机导航到指定界面 id（复用 `screen.change_to` 及路径查找）。                                                                                                                                                                                                                                                                                                    |
| `patch_screen`                       | 新增/覆盖界面条目或转移的动作（写覆盖层，实时生效）。                                                                                                                                                                                                                                                                                                                                |
| `save_template`                      | 从最近一次观测帧裁剪一块区域保存为覆盖层模板图，返回可被界面条目引用的路径。                                                                                                                                                                                                                                                                                                         |
| `list_overrides` / `revert_override` | 查看或回退覆盖层中的界面修改。                                                                                                                                                                                                                                                                                                                                                       |
| `start_run`                          | 通过现有任务入口启动一次任务（可带任务名、账号、是否监督），返回 run_id。                                                                                                                                                                                                                                                                                                            |
| `control_run`                        | 包装现有控制，只暴露 pause / resume / stop，作用于当前运行；不暴露轮流的 skip（避免与 `release(skip)` 混淆，需要时 agent 可继续用现有 CLI `--control ... skip`）。                                                                                                                                                                                                                   |

注：`start_run`/`control_run` 实际由适配进程处理（内核不在运行中时也可用），其余由内核处理。

### 5.6 升级触发点（脑干何时叫大脑）

首期钩子放在“脚本明确处理不了”的位置，而不是每次找元素失败都打扰：

1. **界面未知**：`Screen.get_current_screen` 重试耗尽、在 `ensure_current_screen_is_clean` 抛出“无法识别当前游戏界面”之前（也包括触屏模式下退出确认弹窗等现有兜底都失败之后）。
2. **导航失败**：`find_shortest_path` 无路径，以及 `wait_for_screen_change` 的重试/超时操作/`on_timeout` 都耗尽、`log_and_raise` 之前。
3. **步骤失败**：`tasks/base/task_steps.py` 的 `run_steps` 捕获到某步失败（普通异常或返回 False）时；这是唯一的步骤级阻塞升级点。
4. **顶层未处理异常（仅通知）**：`main.py` 捕获未处理异常、写运行记录与错误截图之前只记录升级事件，不阻塞、不提供重试（栈正在展开），随后走原有错误处理退出。
5. **显式上报**：给任务脚本预留一个显式调用（例如 `bridge.escalate(kind, detail)`），方便以后在“逻辑上不确定但没抛错”的地方主动叫 agent；首期不需要改造现有任务去调用。

不纳入首期自动升级的点：单次 `find_element` 返回 None（任务脚本里到处都是分支，会形成噪音）；每次界面切换成功；每次步骤成功。这些通过 agent 主动 `observe` / `wait_for_event` 或将来按需加埋点解决。

升级处理流程：

```
脚本到达升级点
  → supervised 关闭：记录事件（不阻塞），继续原有行为
  → supervised 开启：生成升级事件（含快照与上下文），脚本线程停在安全处，等待决策或超时
      → agent 通过 wait_for_event 收到事件 / 通过 get_state 看到
      → agent 可 observe 后直接 release(允许的决策)，或 takeover 手动处理后再 release
      → 超时/断开：按原有行为继续（原来的 raise / skip）
```

按升级类型区分的决策语义（钩子都做成“包住调用并依据返回值继续”，不依赖在异常栈展开中途恢复）：

| 升级类型                                                                  | 阻塞等待 | 允许的决策                | 语义                                                                                                                  |
| ------------------------------------------------------------------------- | -------- | ------------------------- | --------------------------------------------------------------------------------------------------------------------- |
| `unknown_screen`（界面识别耗尽，`ensure_current_screen_is_clean` 抛错前） | 是       | `retry` / `fail`          | `retry`：重新执行当前画面识别（agent 通常先接管把画面带回可识别界面）；`fail`：走原有 RuntimeError 路径。             |
| `navigation_failure`（无路径或切换超时，`log_and_raise` 抛错前）          | 是       | `retry` / `fail`          | `retry`：重新识别当前界面并按目标重新规划、重试导航（重试计数重置）；`fail`：走原有 `log_and_raise`。                 |
| `step_failure`（`run_steps` 捕获步骤失败时）                              | 是       | `retry` / `skip` / `stop` | `retry`：重跑该步骤的动作；`skip`：沿用现有失败处理（记错、截图、尝试回主界面、继续后续步骤）；`stop`：结束本次运行。 |
| `unhandled_exception`（`main.py` 顶层）                                   | 否       | —                         | 只发事件，原有错误处理照常退出。                                                                                      |

同一条失败链只阻塞一次：内层升级（界面/导航）已由 agent 决定 `fail` 后，外层 `run_steps` 不再为同一次失败重复弹出 `step_failure`；实现用上下文标记（例如 contextvar 记录本次失败已被桥接处理）来避免重复打扰。`step_failure` 的 `skip` 之后如果回主界面失败触发 `GameRecoveryError`，按现有致命错误路径退出，不再另起升级。

### 5.7 脚本修改与持久化（大脑改脑干）

- 覆盖层按 UI profile 隔离，放在用户数据目录下：`data_dir/llm_overrides/<ui_profile>/`（桌面与 `touch_720` 的界面 id 大量重名、模板与坐标不同，不能共用一份）：`screens.json` 存界面/动作覆盖，`images/` 存 agent 生成/裁剪的模板图，`history/` 或带时间戳备份存修改历史。同一数据目录下各账号共享同一 profile 的覆盖层；`get_screens`/`patch_screen` 作用于当前运行所用的 profile。
- 加载：`Screen` 读取基础 `screens.json`（桌面或触屏 profile）后，按界面 id 合并覆盖层：新增界面直接加入；已有界面可覆盖 `actions`、`image_path`、`image_crop`、`image_mask`、`text_fallback` 等字段。模板路径解析需支持覆盖层目录（不能写死为资源目录相对路径）。
- 实时生效：`patch_screen` 成功后调用现有 `screen.reload_profile()` 一类重载逻辑，后续导航使用新定义；当前正在执行的导航是否立即采用新动作由实现按安全点决定，至少在下一跳生效。
- **动作安全**：基础配置的 `actions_list` 是 eval 字符串，不适合让 agent 直接产出。覆盖层中 agent 写的动作使用结构化动作对象（例如 `{type: "click", target: ...}`、`{type: "press_key", key: "esc"}`、`{type: "wait", seconds: 1}` 等），由新的执行器解释并调用现有 `auto`/`screen` 方法；保留基础配置的字符串 eval 兼容。结构化动作要做 schema 校验、类型白名单、步数与超时上限，执行结果可回执，失败可按现有导航逻辑判定为未成功。
- 能力等价：结构化动作至少覆盖现有 111 条动作用到的主要能力（点击坐标、点击文字/模板、按键、等待、调用 `screen.click_screen` 等）；具体清单实现前需要扫一遍 `screens.json` 的 `actions_list` 归纳。
- 持久化与回退：覆盖层修改带备份与日志；`revert_override` 可删除单项覆盖恢复基础定义；基础仓库素材永远不被原地改写。
- 版本更新后的场景：游戏更新使旧模板失效时，agent 可以 `observe` 看新画面、`save_template` 裁新模板、`patch_screen` 覆盖失效的界面/动作，而不需要等上游发版；覆盖层随用户数据目录保留。

### 5.8 可靠性、安全与审计

- **对现有路径零回归**：桥接关闭、启动失败、连接断开、超时，都不改变原有行为；钩子用 try/except 包住，桥接异常只记日志，不影响脚本。
- **超时**：所有等待（升级决策、租约心跳、适配请求）都有上限；MCP 工具调用本身受 DSH 60 秒超时约束，阻塞等待设计在 50 秒以内，长监督通过 agent 循环调用 `wait_for_event` 实现。
- **仲裁**：同一时刻只有一个输入主体；脚本线程在安全卡点停住后才发租约；`navigate` 与脚本导航互斥。
- **安全**：只监听回环地址；随机 token 握手；协议写操作有租约校验；agent 产生的动作走结构化白名单，不开放任意 eval 接口。agent 本身在用户机器上有 bash 权限，桥接不额外扩大主机权限，但避免把游戏输入能力无认证地暴露给其他本机进程。
- **审计**：桥接动作与决策写入运行日志/运行记录，便于事后看“agent 在场时做了什么”；补丁文件可 diff。
- **停止优先**：任何 `stop`（现有控制文件或 MCP `control_run`）都使脚本等待和 agent 租约终止，走现有退出与清理路径。

### 5.9 代码落点（初步）

- 新增 `module/bridge/`：协议与序列化、桥接内核、租约与监督仲裁、感知快照、动作历史、结构化动作执行、覆盖层读写、MCP stdio 适配入口与工具定义。
- `main.py`：运行生命周期内启停内核；未处理异常路径的升级钩子；必要时提供入口参数/配置开关。
- 空闲宿主入口（新进程入口，与 MCP 适配配合）：初始化自动化运行时、托管同一内核、按需拉起/退出，任务运行时让出输入权。
- `module/screen/screen.py`：未知界面/导航超时的升级钩子；覆盖层合并与重载；结构化动作执行（同时保留字符串动作兼容）；路径解析支持覆盖层模板。
- `module/automation/automation.py`：提供不污染脚本缓存的感知采集入口；必要时记录动作历史；输入仍复用现有 `auto` 方法。
- `tasks/base/task_steps.py`：步骤失败升级钩子与决策语义（retry/skip/continue/stop）。
- `module/config`、`assets/config/config.example.yaml`：新增桥接开关等少量配置项（如有）。
- DSH 侧：一个 configuration-only bundle 目录（`package.json`、`cordis.patch.yml`，serverName `m7a`），以及给 agent 的使用说明/skill（说明监督循环、坐标约定、先 takeover 再操作、补丁安全边界等）。是否安装进用户 profile 需用户确认。
- 测试：`tests/test_bridge/` 下用假的 `auto`/`screen`/截图源验证协议、租约、升级决策、超时回退、覆盖层合并与结构化动作；尽量不依赖真实游戏窗口。

### 5.10 多账号切换（首期口径）

多账号轮流不作为桥接的特殊编排能力，而是 agent 在标题/登录页上的一段普通操作：

- 一个账号处理完、回到标题/登录页后，agent 用 `observe` 看画面，用 `act` 点「登出」（确认选中「退出并保留登录记录」）、在展开的登录记录列表里点下一个已记住的账号、再点「进入游戏」。
- 哪些账号已经处理、哪些还没处理由 agent 自己记录（对话上下文、记忆或自己的笔记）；桥接不维护账号清单，也不定义跨账号的租约或“跳过账号”语义。M7A 自带的账号轮流、`--account` 与登录界面切换逻辑保持不动，用户想用仍可以用。
- 因为切换动作发生在两次任务运行之间，桥接必须能在没有任务运行时工作：适配进程按需拉起空闲宿主（同一数据目录、同一 backend），由它托管内核并复用现有截图/输入能力。任务运行期间适配进程只连任务内核，空闲宿主不抢输入。
- 登录界面不在 `screens.json` 状态机里时，agent 直接用截图、OCR 与归一化坐标操作即可，不需要先把登录页加进状态机；确认切号所需的信息（如已处理的账号）由 agent 自己维护。

### 5.11 建议实现顺序

1. 内核 + 空闲宿主 + MCP 适配 + 发现/鉴权 + `get_state`/`observe`/`act`/`takeover`/`release` + `start_run`/`control_run`（先让 DSH 能看、能动、能管任务，并能在任务间隙操作登录页）。
2. 升级钩子 + supervised 模式 + `wait_for_event`（大脑能被自动叫醒）。
3. 覆盖层、结构化动作、`get_screens`/`patch_screen`/`save_template`/`revert_override`（大脑能改脑干）。

## 6. 留给实现的问题

- 各输入后端（本地、后台、触屏、云游戏、ADB）下截图坐标到输入坐标的精确换算，以及“独立采集不污染脚本缓存”的具体实现路径。
- 结构化动作 schema 的具体字段、覆盖现有 screens.json 动作所需的能力清单。
- 安全卡点与租约仲裁接入 `pause_ctl`/`pause_guard` 的最小改法，确保不破坏现有暂停/恢复/停止与输入时限。
- 配置键命名与默认值、升级超时/心跳默认值。
- MCP 工具的最终参数 schema 与返回结构（尤其是图片内容块 + 文本 JSON 的组合方式）。
- DSH bundle 的放置与安装方式（源码目录内提供，安装由用户确认）。

# 外部 LLM Agent 桥接实现计划（DSH 优先）

> **For agentic workers:** REQUIRED SUB-SKILL: Use subagent-driven-development (recommended) or executing-plans to implement this plan task-by-task. Steps use checkbox (`- [ ]`) syntax for tracking.

**Goal:** 为 March7thAssistant 增加本机桥接内核与 DSH 的 MCP stdio 入口，让外部 agent 能感知游戏与任务状态、在需要时接管输入并修改界面点击脚本，而默认反射脚本行为保持不变。

**Architecture:** 在任务进程或无任务时的空闲宿主进程内运行同一个桥接内核（回环 TCP JSON 行协议 + 每次运行随机 token），内核负责感知快照、控制权仲裁、升级等待与脚本覆盖层；一个常驻的 MCP stdio 适配进程按发现文件在任务内核与空闲宿主之间路由，向 DSH 暴露 `mcp__m7a__*` 工具。

**Tech Stack:** Python 3.12–3.14（仓库既有依赖，不新增第三方库）、pytest、Pillow、现有 `auto`/`screen` 自动化层、DSH `@deepseek-ai/dsh-mcp-client`（stdio）。

**Spec:** `docs/superpowers/specs/2026-12-17-llm-bridge-design.md`

## Global Constraints

- 不新增第三方依赖；MCP stdio 采用手写的 JSON-RPC 2.0 最小实现，协议版本从 `2025-11-25`、`2025-06-18`、`2025-03-26`、`2024-11-05`、`2024-10-07` 中协商（客户端请求版本不在列表时返回 `2025-11-25`）。
- 每个任务预算 ≤ 1 小时；如果一个任务实现中发现超出，先完成可测试的纵向切片并在下一任务继续，不要把它做成一小时以上的大任务。
- 实际开发、测试与真机验证都在另一台 Windows 平台进行（本机 Linux 只用于准备和提交仓库）：测试统一使用仓库约定 `uv run pytest <file> -v`，开始前按 `CONTRIBUTING.md` 准备 `uv` 并执行 `uv sync --group dev`；在 PowerShell 里设置 `$env:PYTHONWARNDEFAULTENCODING=1` 可提前发现漏写编码。文本文件读写必须显式指定 `encoding="utf-8"`（CI 把 `EncodingWarning` 当错误）。
- 桥接相关模块尽量把真实键鼠/截图等平台相关能力通过注入或延迟导入隔离，便于用 Fake/Mock 写单元测试；验收以 Windows 平台上的测试和实机结果为准。
- 桥接默认关闭：配置键 `agent_bridge_enable: false`（位于 `assets/config/config.example.yaml`）；环境变量 `M7A_AGENT_BRIDGE=1` 可开启；`M7A_AGENT_SUPERVISED=1` 使开启后的运行默认处于监督模式。普通用户不开启时行为与现在完全一致。
- 桥接只监听 `127.0.0.1`，协议 `PROTOCOL_VERSION = 1`，连接首包携带随机 token；不通过桥接暴露任意 `eval` 表达式，agent 产出的动作只走结构化动作白名单。
- 覆盖层只写入用户数据目录的 `llm_overrides/<ui_profile>/`（`screens.json`、`images/`、`history/`）；永远不修改 `assets/config/screens.json`、`assets/touch_720/screens.json` 或基础素材。
- MCP 工具单次调用受 DSH 默认 60 秒超时限制：`wait_for_event` 的 `timeout_seconds` 上限 50 秒；所有阻塞等待都必须可被停止/断连打断；升级等待默认 300 秒，超时按未监督的原有行为回退。
- 现有暂停/继续/停止（`utils/pause.py`、GUI 与 `--control`）语义必须保持；`stop` 永远优先；脚本与 agent 的输入不能并发。
- 日志与面向用户/agent 的错误信息使用简体中文；异常码、工具名和代码标识符保持英文。
- 每个任务只 `git add` 本任务列出的文件（不要提交 3rdparty 子模块状态），并按步骤提交。

## Review Focus

1. **脚本与 agent 同时发输入**：任一时刻只能有一个输入主体；没有租约时 `act`/`navigate` 必须被明确拒绝，脚本必须停在安全卡点后租约才生效。测试归 Task 4、Task 15。
2. **暂停/停止/断连打断桥接等待**：停止、适配进程断开或超时发生时，停在升级/接管等待里的脚本必须在短时间内恢复或退出，不能永久挂起。测试归 Task 5、Task 12。
3. **目标进程消失**：任务结束或空闲宿主退出时，适配层的调用/等待要给出明确的“无活跃目标”或 `run_finished`，不能返回陈旧结果或反复重试卡死。测试归 Task 5、Task 6、Task 19。
4. **坏补丁/错 profile 破坏基础脚本**：覆盖层 JSON 损坏、动作校验不通过、桌面与触屏 profile 混用，都不能让基础 `screens.json` 失效或写穿到另一 profile。测试归 Task 10、Task 11。
5. **截图缩放与窗口偏移导致点击错位**：高分辨率缩放（`screenshot_scale_factor != 1`）、非全屏窗口偏移、裁剪观测帧时，归一化坐标必须换算回正确的窗口坐标。测试归 Task 7、Task 8。

---

### Task 1: 桥接协议基础（protocol.py）

**Estimate:** 25 分钟

**Files:**
- Create: `module/bridge/__init__.py`
- Create: `module/bridge/protocol.py`
- Test: `tests/test_bridge/__init__.py`, `tests/test_bridge/test_protocol.py`

**Interfaces:**
- Consumes: 无
- Produces: `PROTOCOL_VERSION = 1`；`BridgeError(code: str, message: str)`（属性 `.code` / `.message`）；`encode_message(payload: dict) -> bytes`；`decode_message(line: bytes) -> dict`；`ok_response(request_id: int, result) -> dict`；`error_response(request_id: int, code: str, message: str) -> dict`。协议信封：`{"id": int, "ok": true, "result": ...}` / `{"id": int, "ok": false, "error": {"code": str, "message": str}}`；行分隔 JSON，UTF-8。

- [ ] **Step 1: Write failing tests** `tests/test_bridge/test_protocol.py`

```python
import pytest
from module.bridge.protocol import (BridgeError, PROTOCOL_VERSION, decode_message,
    encode_message, error_response, ok_response)

def test_roundtrip_unicode_json_line():
    raw = encode_message({"method": "x", "params": {"text": "崩坏：星穹铁道"}})
    assert raw.endswith(b"\n") and b"\n" not in raw[:-1]
    assert decode_message(raw) == {"method": "x", "params": {"text": "崩坏：星穹铁道"}}

def test_bad_message_raises_bridge_error():
    with pytest.raises(BridgeError) as exc:
        decode_message(b"not json\n")
    assert exc.value.code == "bad_message"

def test_response_shapes():
    assert ok_response(3, {"a": 1}) == {"id": 3, "ok": True, "result": {"a": 1}}
    assert error_response(4, "bad", "失败") == {"id": 4, "ok": False, "error": {"code": "bad", "message": "失败"}}

def test_protocol_version_is_one(): assert PROTOCOL_VERSION == 1
```

- [ ] **Step 2: Run test to verify it fails**
Run: `uv run pytest tests/test_bridge/test_protocol.py -v`
Expected: FAIL（模块不存在）

- [ ] **Step 3: Implement `module/bridge/protocol.py` and empty `module/bridge/__init__.py`**
实现上述接口；`decode_message` 只接受 JSON 对象（否则抛 `BridgeError("bad_message", ...)`）；`encode_message` 用 `json.dumps(..., ensure_ascii=False, separators=(",", ":"))` 加换行。

- [ ] **Step 4: Run tests to verify pass**
Run: `uv run pytest tests/test_bridge/test_protocol.py -v`  Expected: PASS

- [ ] **Step 5: Commit**
```bash
git add module/bridge/__init__.py module/bridge/protocol.py tests/test_bridge/__init__.py tests/test_bridge/test_protocol.py
git commit -m "feat(bridge): add bridge protocol primitives"
```

### Task 2: 发现文件与目标选择（discovery.py）

**Estimate:** 25 分钟

**Files:**
- Create: `module/bridge/discovery.py`
- Test: `tests/test_bridge/test_discovery.py`

**Interfaces:**
- Consumes: `protocol.PROTOCOL_VERSION`、`utils.runs.is_process_alive(pid, create_time=None)`
- Produces: `@dataclass(frozen=True) class DiscoveryRecord(run_id: str, pid: int, port: int, token: str, kind: str = "task", started_at: float = 0.0, protocol_version: int = PROTOCOL_VERSION, pid_create_time: float | None = None)`（`to_dict()/from_dict()`）；`discovery_path(runs_dir, name) -> Path`（`<name>.bridge.json`）；`write_discovery(runs_dir, record) -> Path`（原子替换、UTF-8）；`read_discovery(path) -> DiscoveryRecord | None`；`remove_discovery(path) -> None`；`scan_discoveries(runs_dir) -> list[DiscoveryRecord]`（只保留活进程）；`select_discovery(runs_dir, active_run_id: str | None = None) -> DiscoveryRecord | None`（优先级：匹配 `active_run_id` 的活 task → 最新的活 task → 最新的活 host）。

- [ ] **Step 1: Write failing tests** `tests/test_bridge/test_discovery.py`

```python
import os
from module.bridge import discovery
from module.bridge.discovery import (DiscoveryRecord, discovery_path, read_discovery,
    remove_discovery, scan_discoveries, select_discovery, write_discovery)

def test_write_read_remove(tmp_path):
    rec = DiscoveryRecord(run_id="run-a", pid=os.getpid(), port=1234, token="t", kind="task", started_at=10.0)
    path = write_discovery(tmp_path, rec)
    assert path.name == "run-a.bridge.json" and read_discovery(path) == rec
    remove_discovery(path)
    assert not path.exists()

def test_scan_filters_dead_and_select_priority(tmp_path, monkeypatch):
    alive = {11, 22, 33}
    monkeypatch.setattr(discovery, "is_process_alive", lambda pid, create_time=None: pid in alive)
    task_old = DiscoveryRecord("run-old", 11, 1, "a", "task", 1.0)
    task_new = DiscoveryRecord("run-new", 22, 2, "b", "task", 2.0)
    host = DiscoveryRecord("idle", 33, 3, "c", "host", 3.0)
    dead = DiscoveryRecord("run-dead", 99, 4, "d", "task", 9.0)
    for rec in (task_old, task_new, host, dead):
        write_discovery(tmp_path, rec)
    assert {r.run_id for r in scan_discoveries(tmp_path)} == {"run-old", "run-new", "idle"}
    assert select_discovery(tmp_path).run_id == "run-new"
    assert select_discovery(tmp_path, active_run_id="run-old").run_id == "run-old"
    remove_discovery(discovery_path(tmp_path, "run-new"))
    remove_discovery(discovery_path(tmp_path, "run-old"))
    assert select_discovery(tmp_path).run_id == "idle"

def test_missing_or_corrupt_file_returns_none(tmp_path):
    bad = tmp_path / "x.bridge.json"; bad.write_text("{", encoding="utf-8")
    assert read_discovery(bad) is None
    assert select_discovery(tmp_path / "empty") is None
```

- [ ] **Step 2: Run failing** `uv run pytest tests/test_bridge/test_discovery.py -v`

- [ ] **Step 3: Implement `module/bridge/discovery.py`**
原子写用同目录临时文件 + `os.replace`；`from_dict` 校验必填字段与类型，非法返回 `None`；`scan_discoveries` 对每个 `*.bridge.json` 读取并过滤 `is_process_alive`。

- [ ] **Step 4: Run pass** `uv run pytest tests/test_bridge/test_discovery.py -v`

- [ ] **Step 5: Commit** `git add module/bridge/discovery.py tests/test_bridge/test_discovery.py && git commit -m "feat(bridge): add discovery records and target selection"`

### Task 3: 事件总线（events.py）

**Estimate:** 15 分钟

**Files:**
- Create: `module/bridge/events.py`
- Test: `tests/test_bridge/test_events.py`

**Interfaces:**
- Produces: `class EventBus(max_history: int = 200)`，方法 `publish(kind: str, payload: dict | None = None) -> dict`（事件 `{"id": int, "kind": str, "payload": dict, "at": float}`，id 从 1 单调递增），`since(after_id: int) -> list[dict]`，`wait_after(after_id: int, timeout: float) -> dict | None`，属性 `latest_id -> int`。

- [ ] **Step 1: Failing tests** `tests/test_bridge/test_events.py`
```python
import threading, time
from module.bridge.events import EventBus

def test_publish_since_wait():
    bus = EventBus()
    first = bus.publish("a")
    second = bus.publish("b", {"x": 1})
    assert (first["id"], second["id"]) == (1, 2) and bus.latest_id == 2
    assert [e["id"] for e in bus.since(1)] == [2]
    assert bus.wait_after(2, 0.01) is None
    threading.Timer(0.05, lambda: bus.publish("c")).start()
    assert bus.wait_after(2, 1.0)["kind"] == "c"
```

- [ ] **Step 2: Run failing** `uv run pytest tests/test_bridge/test_events.py -v`
- [ ] **Step 3: Implement `module/bridge/events.py`** 用 `threading.Condition` + `collections.deque(maxlen=max_history)`。
- [ ] **Step 4: Run pass** `uv run pytest tests/test_bridge/test_events.py -v`
- [ ] **Step 5: Commit** `git add module/bridge/events.py tests/test_bridge/test_events.py && git commit -m "feat(bridge): add event bus for long polling"`

### Task 4: 控制权与租约仲裁（arbiter.py 控制部分）

**Estimate:** 45 分钟

**Files:**
- Create: `module/bridge/arbiter.py`
- Test: `tests/test_bridge/test_arbiter_control.py`

**Interfaces:**
- Consumes: `events.EventBus`、`protocol.BridgeError`
- Produces: 常量 `MODE_AUTO/MODE_SUPERVISED/MODE_WAITING/MODE_TAKEOVER`、`LEASE_NONE/LEASE_PENDING/LEASE_AGENT`；`class Arbiter(events, *, supervised=False, escalation_timeout=300.0, clock=time.monotonic, logger=None)`；属性 `mode`、`lease`、`escalation`（待处理升级 dict 或 None，本任务恒为 None）；方法 `set_supervised(enabled: bool) -> bool`（变化时发 `control_state` 事件）、`request_takeover() -> dict`（`{"status": "pending"|"granted"}`）、`checkpoint() -> None`（脚本线程安全卡点：无请求立即返回；有 pending 时置为 agent、发 `takeover_granted` 并阻塞直到 `release`/`abort_waits`；lease 已是 agent 时立即返回，供 agent 自身输入调用穿过 `pause_guard`）、`release(decision: str | None = None) -> dict`、`abort_waits() -> None`、`state() -> dict`（至少含 `mode`、`supervised`、`lease`、`escalation`）。本任务 `release` 仅处理租约：`pending` 时取消请求；`agent` 时清除租约并发 `lease_released`、唤醒脚本；无租约抛 `BridgeError("nothing_to_release", ...)`；`decision` 在无升级时必须为 `None`，否则抛 `BridgeError("invalid_decision", ...)`。

- [ ] **Step 1: Failing tests** `tests/test_bridge/test_arbiter_control.py`
```python
import threading, time
import pytest
from module.bridge.arbiter import Arbiter, LEASE_AGENT, LEASE_NONE, LEASE_PENDING, MODE_AUTO, MODE_SUPERVISED, MODE_TAKEOVER
from module.bridge.events import EventBus
from module.bridge.protocol import BridgeError

def wait_until(pred, timeout=2.0):
    end = time.monotonic() + timeout
    while time.monotonic() < end:
        if pred(): return True
        time.sleep(0.005)
    return False

def test_checkpoint_noop_and_supervision_event():
    bus = EventBus(); arb = Arbiter(bus)
    arb.checkpoint()  # 无请求不阻塞
    assert arb.mode == MODE_AUTO and arb.lease == LEASE_NONE
    assert arb.set_supervised(True) is True and arb.mode == MODE_SUPERVISED
    assert bus.since(0)[-1]["kind"] == "control_state"

def test_pending_takeover_grants_at_checkpoint_and_release_wakes_script():
    bus = EventBus(); arb = Arbiter(bus)
    assert arb.request_takeover() == {"status": "pending"} and arb.lease == LEASE_PENDING
    done = threading.Event()
    t = threading.Thread(target=lambda: (arb.checkpoint(), done.set()))
    t.start()
    assert wait_until(lambda: arb.lease == LEASE_AGENT and arb.mode == MODE_TAKEOVER)
    assert not done.is_set()
    assert [e["kind"] for e in bus.since(0)] == ["takeover_granted"]
    arb.checkpoint()  # agent 自己的输入调用直接通过
    assert not done.is_set()
    arb.release(); t.join(1.0)
    assert done.is_set() and arb.lease == LEASE_NONE
    with pytest.raises(BridgeError) as exc: arb.release()
    assert exc.value.code == "nothing_to_release"

def test_release_cancels_pending_and_abort_wakes_agent_wait():
    bus = EventBus(); arb = Arbiter(bus)
    arb.request_takeover(); arb.release()
    assert arb.lease == LEASE_NONE
    arb.request_takeover(); done = threading.Event()
    t = threading.Thread(target=lambda: (arb.checkpoint(), done.set())); t.start()
    assert wait_until(lambda: arb.lease == LEASE_AGENT)
    arb.abort_waits(); t.join(1.0)
    assert done.is_set() and arb.lease == LEASE_NONE
```

- [ ] **Step 2: Run failing** `uv run pytest tests/test_bridge/test_arbiter_control.py -v`
- [ ] **Step 3: Implement control/lease part of `module/bridge/arbiter.py`** 用 `threading.Condition` 保护状态；`events.publish` 在锁内/外注意不要持锁调用可能阻塞的逻辑；`request_takeover` 在已有升级等待时（后续任务实现）直接授予租约，本任务先只处理无升级分支。
- [ ] **Step 4: Run pass** `uv run pytest tests/test_bridge/test_arbiter_control.py -v`
- [ ] **Step 5: Commit** `git add module/bridge/arbiter.py tests/test_bridge/test_arbiter_control.py && git commit -m "feat(bridge): add control lease arbiter"`

### Task 5: 升级监督与决策（arbiter.py 升级部分）

**Estimate:** 45 分钟

**Files:**
- Modify: `module/bridge/arbiter.py`
- Test: `tests/test_bridge/test_arbiter_escalation.py`

**Interfaces:**
- Consumes: Task 4 的 `Arbiter`
- Produces: `DECISIONS: dict[str, tuple[str, ...]] = {"unknown_screen": ("retry", "fail"), "navigation_failure": ("retry", "fail"), "step_failure": ("retry", "skip", "stop")}`；`Arbiter.escalate(kind: str, message: str, *, context: dict | None = None) -> str`：未监督时发 `escalation_opened`（payload 含 `blocking: False`）并立即返回 `"fallback"`；监督时生成升级 `{"id": str, "kind": str, "message": str, "allowed_decisions": list[str], "context": dict}`，发 `escalation_opened`（`blocking: True`），阻塞直到 `release(decision)` 或 `abort_waits()` 或（未持有租约时）超时；超时/中止返回 `"fallback"`。`release(decision)` 在有升级时必须给出允许决策（否则 `BridgeError("invalid_decision", ...)`），解决升级并发 `escalation_resolved`（payload 含 `escalation` 与 `decision`），同时释放租约（若有）。`escalate` 等待期间若租约被 agent 持有则不计超时。`abort_waits()` 将等待中的升级按 `"fallback"` 结束并清掉待处理请求/租约。

- [ ] **Step 1: Failing tests** `tests/test_bridge/test_arbiter_escalation.py`
```python
import threading, time
import pytest
from module.bridge.arbiter import Arbiter
from module.bridge.events import EventBus
from module.bridge.protocol import BridgeError

def wait_until(pred, timeout=2.0):
    end = time.monotonic() + timeout
    while time.monotonic() < end:
        if pred(): return True
        time.sleep(0.005)
    return False

def test_supervised_escalation_blocks_until_release_decision():
    bus = EventBus(); arb = Arbiter(bus, supervised=True)
    out = []
    t = threading.Thread(target=lambda: out.append(arb.escalate("unknown_screen", "未知界面", context={"screen": None})))
    t.start()
    assert wait_until(lambda: arb.escalation is not None)
    with pytest.raises(BridgeError) as exc: arb.release("continue")
    assert exc.value.code == "invalid_decision"
    arb.release("retry"); t.join(1.0)
    assert out == ["retry"] and arb.escalation is None
    kinds = [e["kind"] for e in bus.since(0)]
    assert kinds == ["escalation_opened", "escalation_resolved"]

def test_timeout_falls_back_but_not_while_agent_holds_lease():
    bus = EventBus(); arb = Arbiter(bus, supervised=True, escalation_timeout=0.05)
    assert arb.escalate("navigation_failure", "超时") == "fallback"
    out = []
    t = threading.Thread(target=lambda: out.append(arb.escalate("step_failure", "失败"))); t.start()
    assert wait_until(lambda: arb.escalation is not None)
    assert arb.request_takeover() == {"status": "granted"}
    time.sleep(0.15)
    assert t.is_alive() and not out
    arb.release("skip"); t.join(1.0)
    assert out == ["skip"]

def test_unsupervised_records_event_and_returns_fallback():
    bus = EventBus(); arb = Arbiter(bus)
    assert arb.escalate("step_failure", "失败") == "fallback"
    ev = bus.since(0)[0]
    assert ev["kind"] == "escalation_opened" and ev["payload"]["blocking"] is False

def test_abort_resolves_waiting_escalation():
    bus = EventBus(); arb = Arbiter(bus, supervised=True)
    out = []
    t = threading.Thread(target=lambda: out.append(arb.escalate("unknown_screen", "未知"))); t.start()
    assert wait_until(lambda: arb.escalation is not None)
    arb.abort_waits(); t.join(1.0)
    assert out == ["fallback"]
```

- [ ] **Step 2: Run failing** `uv run pytest tests/test_bridge/test_arbiter_escalation.py -v`
- [ ] **Step 3: Implement escalation part in `module/bridge/arbiter.py`** 等待循环用条件变量 + `clock()` 判超时；租约持有期间跳过超时判定；`request_takeover` 在存在升级时直接置 `LEASE_AGENT` 并发 `takeover_granted`。
- [ ] **Step 4: Run pass** `uv run pytest tests/test_bridge/test_arbiter_escalation.py -v` 并回归 Task 4 测试。
- [ ] **Step 5: Commit** `git add module/bridge/arbiter.py tests/test_bridge/test_arbiter_escalation.py && git commit -m "feat(bridge): add supervised escalation decisions"`

### Task 6: 回环 RPC 服务端与客户端（server.py / client.py）

**Estimate:** 45 分钟

**Files:**
- Create: `module/bridge/server.py`, `module/bridge/client.py`
- Test: `tests/test_bridge/test_server_client.py`

**Interfaces:**
- Consumes: `protocol` 的编码与错误类型
- Produces: `class BridgeServer(handler: Callable[[str, dict], Any], token: str, *, host="127.0.0.1", port=0, on_disconnect: Callable[[], None] | None = None)`，方法 `start() -> int`（返回实际监听端口，启动守护线程接收连接）、`stop() -> None`；握手：首行 `{"type": "auth", "token": str, "protocol_version": 1}`，成功回 `{"ok": true, "protocol_version": 1}`，失败回 `{"ok": false, "error": {"code": "auth_failed", "message": ...}}` 并断开；之后每行请求 `{"id": int, "method": str, "params": dict}`，响应走 `protocol.ok_response/error_response`；`BridgeError` 转成对应错误码，其它异常转 `internal_error`；认证连接关闭时调用 `on_disconnect`。`class BridgeClientError(BridgeError)`；`class BridgeClient(host, port, token, *, timeout=55.0)`，方法 `call(method: str, params: dict | None = None) -> Any`、`close()`、`__enter__/__exit__`。连接失败/超时/断开分别抛 `BridgeClientError` code `connection_failed`/`timeout`/`connection_closed`；远端错误保留 code 与 message。

- [ ] **Step 1: Failing tests** `tests/test_bridge/test_server_client.py`
```python
import threading, time
import pytest
from module.bridge.client import BridgeClient, BridgeClientError
from module.bridge.protocol import BridgeError
from module.bridge.server import BridgeServer

def test_roundtrip_and_handler_error():
    calls = []
    def handler(method, params):
        calls.append((method, params))
        if method == "boom": raise BridgeError("bad_input", "参数不对")
        return {"echo": params}
    server = BridgeServer(handler, token="secret"); port = server.start()
    try:
        with BridgeClient("127.0.0.1", port, "secret", timeout=2.0) as client:
            assert client.call("ping", {"x": 1}) == {"echo": {"x": 1}}
            with pytest.raises(BridgeClientError) as exc: client.call("boom")
            assert exc.value.code == "bad_input" and "参数不对" in exc.value.message
        assert calls == [("ping", {"x": 1}), ("boom", {})]
    finally: server.stop()

def test_wrong_token_rejected_and_disconnect_callback():
    closed = threading.Event()
    server = BridgeServer(lambda m, p: {}, token="secret", on_disconnect=closed.set)
    port = server.start()
    try:
        with pytest.raises(BridgeClientError) as exc:
            BridgeClient("127.0.0.1", port, "wrong", timeout=2.0).call("ping")
        assert exc.value.code == "auth_failed"
        client = BridgeClient("127.0.0.1", port, "secret", timeout=2.0)
        assert client.call("ping") == {}
        client.close()
        assert closed.wait(2.0)
    finally: server.stop()

def test_client_timeout():
    release = threading.Event()
    def slow(method, params): release.wait(2.0); return {}
    server = BridgeServer(slow, token="secret"); port = server.start()
    try:
        with pytest.raises(BridgeClientError) as exc:
            BridgeClient("127.0.0.1", port, "secret", timeout=0.1).call("ping")
        assert exc.value.code == "timeout"
    finally: release.set(); server.stop()
```

- [ ] **Step 2: Run failing** `uv run pytest tests/test_bridge/test_server_client.py -v`
- [ ] **Step 3: Implement `server.py` + `client.py`** 服务端用 `socketserver.ThreadingTCPServer` 或自写 `socket` 循环；每连接线程读行，先握手再循环；`stop()` 关闭监听并等待线程退出（daemon）；客户端 `socket.create_connection` + `makefile` 读写行。
- [ ] **Step 4: Run pass** `uv run pytest tests/test_bridge/test_server_client.py -v`
- [ ] **Step 5: Commit** `git add module/bridge/server.py module/bridge/client.py tests/test_bridge/test_server_client.py && git commit -m "feat(bridge): add loopback RPC server and client"`

### Task 7: 运行期门面：感知、坐标与上下文（runtime.py）

**Estimate:** 50 分钟

**Files:**
- Create: `module/bridge/runtime.py`
- Test: `tests/test_bridge/test_runtime_observation.py`

**Interfaces:**
- Consumes: 现有 `module.automation.automation.auto`、`module.screen.screen.screen`、`module.ocr.ocr.ocr`、`module.config`、`utils.paths`、`utils.runs`（全部延迟导入，允许测试注入替身）
- Produces: `@dataclass class FrameObservation(image: PIL.Image.Image, frame_id: int, captured_at: float, screenshot_pos: tuple[int,int,int,int], scale_factor: float, crop: tuple[float,float,float,float]=(0.0,0.0,1.0,1.0), full_size: tuple[int,int] | None = None)`（属性 `width`/`height`）；`@dataclass class OcrItem(text: str, confidence: float, box: list[float], norm_box: list[float], center: list[float], norm_center: list[float])`；`def norm_to_screen(norm: tuple[float,float], frame: FrameObservation) -> tuple[int,int]`：先把归一化坐标映射到完整帧，再按 `screenshot_pos[0] + full_px / scale_factor` 换算为窗口坐标；`class RuntimeFacade(*, auto_obj=None, screen_obj=None, ocr_func=None, frame_source=None, log_path=None, profile_name=None, data_dir=None, context_provider=None, logger=None)`，属性 `profile_name`、`data_dir`、`overlay_directory`（`Path(data_dir)/"llm_overrides"/profile_name`），方法 `capture_frame(crop=(0,0,1,1)) -> FrameObservation`、`perform_ocr(frame) -> list[OcrItem]`、`screen_state() -> dict`（`{"id", "name", "threshold"}`，未知界面时 id/name 为 None）、`screens(screen_id=None) -> dict | list`（`screen_map` 的深拷贝；指定 id 返回该条或 None）、`context() -> dict`（至少 `run_id`, `task`, `current_step`, `backend`, `profile`）、`logs_tail(lines=100) -> list[str]`、`reload_screens() -> None`（调用 `screen_obj.reload_profile()`）。`capture_frame` 默认采集不得覆盖脚本正在使用的 `auto.screenshot`/`auto.ocr_result`：本地后端优先调用 `Screenshot.take_screenshot(auto.window_title)`，非本地后端若无法独立采集则在下一次安全点或保存/恢复字段后采集（实现时注释说明）；测试通过注入 `frame_source` 与 `ocr_func` 验证。

- [ ] **Step 1: Failing tests** `tests/test_bridge/test_runtime_observation.py`
```python
from pathlib import Path
from PIL import Image
from module.bridge.runtime import FrameObservation, RuntimeFacade, norm_to_screen

class FakeScreen:
    current_screen = "main"
    class logger:
        @staticmethod
        def debug(msg): pass
    screen_map = {"main": {"name": "主界面", "actions": []}}
    def reload_profile(self): self.reloaded = True

def test_capture_frame_and_coordinates_with_scale_and_offset(tmp_path):
    img = Image.new("RGB", (1920, 1080))
    frame = FrameObservation(img, 1, 0.0, (100, 50, 1920, 1080), 0.5)
    assert norm_to_screen((0.5, 0.5), frame) == (2020, 1130)
    cropped = FrameObservation(Image.new("RGB", (960, 540)), 2, 0.0, (100, 50, 1920, 1080), 1.0, (0.25, 0.25, 0.5, 0.5), (1920, 1080))
    assert norm_to_screen((0.5, 0.5), cropped) == (1060, 590)

def test_observation_context_and_screen_state(tmp_path):
    log = tmp_path / "run.log"; log.write_text("a\nb\nc\n", encoding="utf-8")
    img = Image.new("RGB", (1280, 720))
    calls = []
    def frame_source(crop):
        calls.append(crop); return (img, (0, 0, 1280, 720), 1.0)
    facade = RuntimeFacade(screen_obj=FakeScreen(), frame_source=frame_source, ocr_func=lambda image: [(([0,0,10,10]), ("确定", 0.99))],
        log_path=log, profile_name="pc_1080", data_dir=tmp_path, context_provider=lambda: {"run_id": "r1", "task": "daily"})
    frame = facade.capture_frame()
    items = facade.perform_ocr(frame)
    assert frame.frame_id == 1 and items[0].text == "确定" and items[0].norm_center[0] > 0
    assert facade.screen_state() == {"id": "main", "name": "主界面", "threshold": 0}
    assert facade.screens("main")["name"] == "主界面" and facade.screens("missing") is None
    assert facade.context()["task"] == "daily" and facade.logs_tail(2) == ["b", "c"]
    assert facade.overlay_directory == tmp_path / "llm_overrides" / "pc_1080"
```

- [ ] **Step 2: Run failing** `uv run pytest tests/test_bridge/test_runtime_observation.py -v`
- [ ] **Step 3: Implement `module/bridge/runtime.py` 的观测/上下文部分** 默认依赖延迟导入；`frame_source(crop) -> (image, screenshot_pos, scale_factor)` 作为注入点；`perform_ocr` 把 OCR 结果转为 `OcrItem` 并同时给出像素/归一化坐标；`logs_tail` 优先读注入的 `log_path`，否则读当前 `RunSession` 的 `log_file` 或最新日志文件。
- [ ] **Step 4: Run pass** `uv run pytest tests/test_bridge/test_runtime_observation.py -v`
- [ ] **Step 5: Commit** `git add module/bridge/runtime.py tests/test_bridge/test_runtime_observation.py && git commit -m "feat(bridge): add runtime observation facade"`

### Task 8: 运行期门面：动作执行与动作历史（runtime.py）

**Estimate:** 45 分钟

**Files:**
- Modify: `module/bridge/runtime.py`
- Test: `tests/test_bridge/test_runtime_actions.py`

**Interfaces:**
- Consumes: Task 7 的 `RuntimeFacade`
- Produces: `RuntimeFacade` 的动作方法（全部返回 `bool`，`result is not False` 视为成功）：`click_point(x_norm, y_norm)`、`click_text(text, *, include=False, crop=(0,0,1,1), max_retries=1, retry_delay=1.0)`、`click_image(path, *, threshold=0.9, crop=(0,0,1,1), max_retries=1, retry_delay=1.0)`、`press_key(key, wait_time=0.2)`、`key_down(key)`、`key_up(key)`、`type_text(text, interval=0.1)`、`move_point(x_norm, y_norm)`、`move_relative(dx, dy)`（走 `auto.input_handler.mouse_move_relative`）、`drag_points(start_norm, end_norm, duration=0.5, end_pause=0.0, repeats=1)`、`scroll(count, direction=-1)`、`wait(seconds)`、`navigate(screen_id)`（调用 `screen.change_to(screen_id)`，返回 True；异常向上抛）；历史记录 `record_action(kind: str, detail: dict, ok: bool | None = None) -> None`（保留最近 50 条，线程安全，元素含 `at`, `kind`, `detail`, `ok`）与 `recent_actions(limit=20) -> list[dict]`。`click_point` 使用最近一次 `capture_frame` 的帧元数据（没有则先采集一帧）并调用 `auto.click_element_with_pos(((x, y), (x, y)), action="click")`；每个动作成功后写入历史。

- [ ] **Step 1: Failing tests** `tests/test_bridge/test_runtime_actions.py`
```python
from types import SimpleNamespace
from PIL import Image
from module.bridge.runtime import RuntimeFacade

class FakeHandler:
    def __init__(self): self.relative = []
    def mouse_move_relative(self, dx, dy=0): self.relative.append((dx, dy)); return True

class FakeAuto:
    def __init__(self):
        self.calls = []; self.input_handler = FakeHandler()
        self.window_title = "StarRail"
    def click_element_with_pos(self, coords, action="click", **kw): self.calls.append(("click_pos", coords)); return True
    def click_element(self, target, find_type, **kw): self.calls.append(("click", target, find_type, kw)); return True
    def press_key(self, key, wait_time=0.2): self.calls.append(("key", key)); return True
    def press_key_down(self, key): self.calls.append(("down", key))
    def press_key_up(self, key): self.calls.append(("up", key))
    def secretly_write(self, text, interval=0.1): self.calls.append(("write", text)); return True
    def move_mouse(self, point, **kw): self.calls.append(("move", point)); return True
    def drag_mouse(self, start, end, duration=0.5, end_pause=0.0, repeats=1, **kw): self.calls.append(("drag", start, end)); return True
    def mouse_scroll(self, count, direction=-1): self.calls.append(("scroll", count, direction))

class FakeScreen:
    def change_to(self, id): self.target = id

def test_actions_use_converted_coordinates_and_record_history():
    img = Image.new("RGB", (1920, 1080))
    auto = FakeAuto(); screen = FakeScreen()
    facade = RuntimeFacade(auto_obj=auto, screen_obj=screen, frame_source=lambda crop: (img, (100, 50, 1920, 1080), 1.0), ocr_func=lambda image: [])
    facade.capture_frame()
    assert facade.click_point(0.5, 0.5) is True
    assert auto.calls[0] == ("click_pos", ((1060, 590), (1060, 590)))
    assert facade.click_text("确定", include=True) is True
    assert auto.calls[-1][0:2] == ("click", "确定") and auto.calls[-1][3]["include"] is True
    assert facade.click_image("a.png", threshold=0.88) is True
    assert facade.press_key("esc") is True and facade.press_key_down("m") is not False
    assert facade.press_key_up("m") is not False and facade.type_text("abc") is True
    assert facade.click_point(0.1, 0.2) is True and auto.calls.count(("move", None)) == 0
    assert facade.move_relative(12, -3) is True and auto.input_handler.relative == [(12, -3)]
    assert facade.drag_points((0.1, 0.1), (0.2, 0.2)) is True
    assert facade.scroll(2) is True and facade.wait(0.01) is True
    assert facade.navigate("menu") is True and screen.target == "menu"
    assert len(facade.recent_actions(5)) == 5 and facade.recent_actions(1)[0]["kind"]

def test_false_result_is_failure():
    auto = FakeAuto(); auto.press_key = lambda *a, **k: False
    facade = RuntimeFacade(auto_obj=auto, screen_obj=FakeScreen(), frame_source=lambda crop: (Image.new("RGB", (10, 10)), (0,0,10,10), 1.0), ocr_func=lambda image: [])
    assert facade.press_key("esc") is False
```

- [ ] **Step 2: Run failing** `uv run pytest tests/test_bridge/test_runtime_actions.py -v`
- [ ] **Step 3: Implement action methods in `module/bridge/runtime.py`** 每个动作 `record_action`；`type_text` 走 `secretly_write`；`navigate` 记录前后 screen；动作异常上抛由上层处理，不在 façade 里吞掉。
- [ ] **Step 4: Run pass** `uv run pytest tests/test_bridge/test_runtime_actions.py -v`
- [ ] **Step 5: Commit** `git add module/bridge/runtime.py tests/test_bridge/test_runtime_actions.py && git commit -m "feat(bridge): add runtime action facade"`

### Task 9: 结构化动作校验与执行（actions.py）

**Estimate:** 40 分钟

**Files:**
- Create: `module/bridge/actions.py`
- Test: `tests/test_bridge/test_actions.py`

**Interfaces:**
- Consumes: `protocol.BridgeError`；`runtime.RuntimeFacade` 动作方法
- Produces: `MAX_ACTIONS = 50`；`validate_action(action: object) -> dict`；`execute_action(runtime, action: dict) -> dict`（`{"type": str, "ok": bool, "detail": ...}`）；`execute_actions(runtime, actions: list, *, max_actions: int = MAX_ACTIONS) -> list[dict]`（先整体校验，按顺序执行，遇首个 `ok=False` 停止并返回已执行结果）。支持的类型：`click_point`（`x`,`y` ∈ [0,1]）、`click_text`（`text`，可选 `include`,`crop`,`max_retries`,`retry_delay`）、`click_image`（`path`，可选 `threshold`,`crop`,`max_retries`,`retry_delay`）、`press_key`（`key`，可选 `wait`）、`key_down`（`key`）、`key_up`（`key`）、`type_text`（`text`，可选 `interval`）、`move_point`（`x`,`y`）、`move_relative`（`dx`,`dy` 整数）、`drag_point`（`start` 与 `end` 为 `[x,y]`，可选 `duration`,`end_pause`,`repeats`）、`scroll`（`count` 正整数，可选 `direction`）、`wait`（`seconds` ∈ [0,30]）。未知类型/缺字段/类型错误/越界抛 `BridgeError("invalid_action", ...)`；`validate_action` 拒绝多余未知字段。

- [ ] **Step 1: Failing tests** `tests/test_bridge/test_actions.py`
```python
import pytest
from module.bridge.actions import execute_action, execute_actions, validate_action
from module.bridge.protocol import BridgeError

class FakeRuntime:
    def __init__(self): self.calls = []
    def click_point(self, x, y): self.calls.append(("click_point", x, y)); return True
    def click_text(self, text, **kw): self.calls.append(("click_text", text, kw)); return True
    def click_image(self, path, **kw): self.calls.append(("click_image", path, kw)); return True
    def press_key(self, key, wait_time=0.2): self.calls.append(("press_key", key, wait_time)); return True
    def key_down(self, key): self.calls.append(("key_down", key)); return True
    def key_up(self, key): self.calls.append(("key_up", key)); return True
    def type_text(self, text, interval=0.1): self.calls.append(("type_text", text, interval)); return True
    def move_point(self, x, y): self.calls.append(("move_point", x, y)); return True
    def move_relative(self, dx, dy): self.calls.append(("move_relative", dx, dy)); return True
    def drag_points(self, start, end, duration=0.5, end_pause=0.0, repeats=1): self.calls.append(("drag", start, end)); return True
    def scroll(self, count, direction=-1): self.calls.append(("scroll", count, direction)); return True
    def wait(self, seconds): self.calls.append(("wait", seconds)); return True

def test_validate_and_execute_all_types():
    actions = [
        {"type": "click_point", "x": 0.25, "y": 0.5},
        {"type": "click_text", "text": "确定", "include": True},
        {"type": "click_image", "path": "a.png", "threshold": 0.88},
        {"type": "press_key", "key": "esc", "wait": 0.1},
        {"type": "key_down", "key": "m"}, {"type": "key_up", "key": "m"},
        {"type": "type_text", "text": "abc"},
        {"type": "move_point", "x": 0.1, "y": 0.2},
        {"type": "move_relative", "dx": 10, "dy": -2},
        {"type": "drag_point", "start": [0.1, 0.1], "end": [0.2, 0.2]},
        {"type": "scroll", "count": 2},
        {"type": "wait", "seconds": 0.1},
    ]
    runtime = FakeRuntime()
    results = execute_actions(runtime, actions)
    assert all(r["ok"] for r in results) and len(results) == len(actions)
    assert runtime.calls[0] == ("click_point", 0.25, 0.5)
    assert runtime.calls[1][0] == "click_text" and runtime.calls[1][2]["include"] is True
    assert runtime.calls[3] == ("press_key", "esc", 0.1)

@pytest.mark.parametrize("bad", [
    {}, {"type": "nope"}, {"type": "click_point", "x": 2, "y": 0},
    {"type": "click_text", "text": "x", "extra": 1}, {"type": "wait", "seconds": -1},
])
def test_invalid_actions_rejected(bad):
    with pytest.raises(BridgeError) as exc: validate_action(bad)
    assert exc.value.code == "invalid_action"

def test_stops_after_first_failure_and_limits_count():
    runtime = FakeRuntime()
    runtime.click_point = lambda x, y: False
    results = execute_actions(runtime, [{"type": "click_point", "x": 0, "y": 0}, {"type": "press_key", "key": "esc"}])
    assert len(results) == 1 and results[0]["ok"] is False
    with pytest.raises(BridgeError):
        execute_actions(runtime, [{"type": "wait", "seconds": 0}] * 51)
```

- [ ] **Step 2: Run failing** `uv run pytest tests/test_bridge/test_actions.py -v`
- [ ] **Step 3: Implement `module/bridge/actions.py`** 用 `ACTION_SPECS` 表驱动字段校验；执行时调用对应参数名的 runtime 方法（`drag_point` 调 `drag_points`）；捕获异常记录 `detail` 并返回 `ok=False`。
- [ ] **Step 4: Run pass** `uv run pytest tests/test_bridge/test_actions.py -v`
- [ ] **Step 5: Commit** `git add module/bridge/actions.py tests/test_bridge/test_actions.py && git commit -m "feat(bridge): add structured action validation and execution"`

### Task 10: 覆盖层存储（overlay.py）

**Estimate:** 45 分钟

**Files:**
- Create: `module/bridge/overlay.py`
- Test: `tests/test_bridge/test_overlay.py`

**Interfaces:**
- Consumes: `protocol.BridgeError`、`actions.validate_action`；Pillow
- Produces: `overlay_dir(data_dir, profile_name) -> Path`（`Path(data_dir)/"llm_overrides"/profile_name`）；`validate_screen_entry(entry: dict) -> dict`（必须有非空 `id`、`name`、字符串 `image_path`、`actions` 为非空 list；每个 action 必须有字符串 `target_screen` 与 list `actions_list`，列表元素只能是字符串或通过 `validate_action` 的 dict；保留 `image_crop`/`image_mask`/`text_fallback`/`actions_list_on_timeout`；不合法抛 `BridgeError("invalid_screen", ...)`）；`class ScreenOverlay(directory: Path)`，方法 `load() -> dict[str, dict]`（损坏/不存在返回 `{}` 并记日志）、`merge(base_screens: list[dict]) -> list[dict]`（按 `id` 更新已有字段或追加新条目）、`save_screen(entry: dict) -> dict`（校验；写 `screens.json` 前把旧文件备份到 `history/<YYYYmmdd-HHMMSS>.json`；原子替换）、`remove_screen(screen_id: str) -> bool`、`list_screen_ids() -> list[str]`、`save_template(image: Image.Image, crop: tuple[float,float,float,float], name: str | None = None) -> str`（裁剪归一化区域保存为 `images/<safe>.png`，返回绝对路径字符串；裁剪越界/空图/非法名称抛 `BridgeError("invalid_template", ...)`，只允许 `[A-Za-z0-9_-]` 名称）。

- [ ] **Step 1: Failing tests** `tests/test_bridge/test_overlay.py`
```python
import json
from PIL import Image
import pytest
from module.bridge.overlay import ScreenOverlay, overlay_dir, validate_screen_entry
from module.bridge.protocol import BridgeError

def base_screens():
    return [{"id": "main", "name": "主界面", "image_path": "main.png",
             "actions": [{"target_screen": "menu", "actions_list": ["auto.press_key('esc')"]}]}]

def test_merge_save_backup_revert_and_profile_isolation(tmp_path):
    pc = overlay_dir(tmp_path, "pc_1080"); touch = overlay_dir(tmp_path, "touch_720")
    assert pc != touch and pc.name == "pc_1080"
    overlay = ScreenOverlay(pc)
    entry = {"id": "main", "name": "主界面", "image_path": "main.png",
             "actions": [{"target_screen": "menu", "actions_list": [{"type": "press_key", "key": "esc"}]}]}
    overlay.save_screen(entry)
    merged = overlay.merge(base_screens())
    assert merged[0]["actions"][0]["actions_list"][0]["type"] == "press_key"
    entry["name"] = "主界面2"; overlay.save_screen(entry)
    assert len(list((pc / "history").glob("*.json"))) == 1
    assert ScreenOverlay(touch).load() == {}
    assert overlay.remove_screen("main") is True
    assert overlay.merge(base_screens())[0]["actions"][0]["actions_list"] == ["auto.press_key('esc')"]

def test_validation_and_template_and_corrupt_file(tmp_path):
    overlay = ScreenOverlay(overlay_dir(tmp_path, "pc_1080"))
    with pytest.raises(BridgeError) as exc: validate_screen_entry({"id": "x"})
    assert exc.value.code == "invalid_screen"
    with pytest.raises(BridgeError): validate_screen_entry({**base_screens()[0], "actions": [{"target_screen": "x", "actions_list": [{"type": "bad"}]}]})
    path = overlay.save_template(Image.new("RGB", (100, 100), "red"), (0.1, 0.1, 0.5, 0.5), "btn-1")
    assert path.endswith("btn-1.png") and Image.open(path).size == (50, 50)
    for bad_name in ("../x", "a b", ""):
        with pytest.raises(BridgeError): overlay.save_template(Image.new("RGB", (10, 10)), (0, 0, 1, 1), bad_name)
    (overlay.directory / "screens.json").write_text("{", encoding="utf-8")
    assert overlay.load() == {}
```

- [ ] **Step 2: Run failing** `uv run pytest tests/test_bridge/test_overlay.py -v`
- [ ] **Step 3: Implement `module/bridge/overlay.py`** 备份文件时间戳可用 `datetime.now().strftime("%Y%m%d-%H%M%S-%f")` 避免同秒覆盖；模板名称未给时用内容哈希；所有读写显式 `encoding="utf-8"`。
- [ ] **Step 4: Run pass** `uv run pytest tests/test_bridge/test_overlay.py -v`
- [ ] **Step 5: Commit** `git add module/bridge/overlay.py tests/test_bridge/test_overlay.py && git commit -m "feat(bridge): add profile-scoped screen overlay store"`

### Task 11: Screen 接入覆盖层与结构化动作

**Estimate:** 50 分钟

**Files:**
- Modify: `module/screen/screen.py`（`__init__` 增加关键字参数 `overlay_dir=None`；`_load_screens_from_config` 内合并覆盖层；`perform_operations` 支持 dict 动作）
- Test: `tests/test_bridge/test_screen_integration.py`

**Interfaces:**
- Consumes: Task 9 `actions.execute_action`、Task 10 `overlay.ScreenOverlay/overlay_dir`、Task 7 `runtime.RuntimeFacade`
- Produces: `Screen.__init__(self, config_path=None, logger=None, overlay_dir=None)`；`self.overlay_dir`（传入则用，否则首次加载时取 `overlay_dir(paths.data_dir(), get_ui_profile(cfg).name)`）；`_load_screens_from_config` 先读基础 JSON 再 `ScreenOverlay(dir).merge(...)`，覆盖层损坏不影响基础加载；`perform_operations(operations)`：字符串项保留原 `eval` 路径；dict 项用 `RuntimeFacade(auto_obj=auto, screen_obj=self)`（可替换为注入属性 `self._bridge_runtime` 若存在）与 `execute_action` 执行，`result["ok"]` 为 False 时按原逻辑令 `succeeded=False`。

- [ ] **Step 1: Failing tests** `tests/test_bridge/test_screen_integration.py`
```python
import json
from types import SimpleNamespace
from unittest.mock import MagicMock
from module.screen.screen import Screen

def write_base(tmp_path, screens):
    path = tmp_path / "screens.json"
    path.write_text(json.dumps(screens, ensure_ascii=False), encoding="utf-8")
    return path

def test_overlay_merge_runs_and_corrupt_overlay_keeps_base(tmp_path):
    base = write_base(tmp_path, [{"id": "main", "name": "主界面", "image_path": "main.png",
        "actions": [{"target_screen": "menu", "actions_list": ["auto.press_key('esc')"]}]}])
    overlay = tmp_path / "overlay"; overlay.mkdir()
    (overlay / "screens.json").write_text(json.dumps([{"id": "main", "name": "主界面",
        "image_path": "main.png", "actions": [{"target_screen": "menu", "actions_list": ["auto.press_key('m')"]}]}]), encoding="utf-8")
    screen = Screen(str(base), logger=MagicMock(), overlay_dir=overlay)
    assert screen.screen_map["main"]["actions"][0]["actions_list"] == ["auto.press_key('m')"]
    (overlay / "screens.json").write_text("{", encoding="utf-8")
    screen2 = Screen(str(base), logger=MagicMock(), overlay_dir=overlay)
    assert screen2.screen_map["main"]["actions"][0]["actions_list"] == ["auto.press_key('esc')"]

def test_perform_operations_structured_and_legacy(tmp_path, monkeypatch):
    from module.screen import screen as screen_module
    base = write_base(tmp_path, [{"id": "main", "name": "主界面", "image_path": "main.png", "actions": []}])
    screen = Screen(str(base), logger=MagicMock(), overlay_dir=tmp_path / "none")
    fake_auto = SimpleNamespace(press_key=MagicMock(return_value=True))
    monkeypatch.setattr(screen_module, "auto", fake_auto)
    assert screen.perform_operations([{"type": "press_key", "key": "esc"}]) is True
    fake_auto.press_key.assert_called_once_with("esc", wait_time=0.2)
    assert screen.perform_operations(["auto.press_key('m')"]) is True
    assert fake_auto.press_key.call_count == 2
```

- [ ] **Step 2: Run failing** `uv run pytest tests/test_bridge/test_screen_integration.py -v`
- [ ] **Step 3: Implement changes in `module/screen/screen.py`** 延迟导入 bridge 模块避免启动开销；`perform_operations` 中 dict 动作不进入 eval；保持原有异常传播（`AdbError`, `InputInterrupted`, `TouchProfileInputError`, `ProfileAssetNotFoundError`）。
- [ ] **Step 4: Run pass** `uv run pytest tests/test_bridge/test_screen_integration.py tests/test_module/test_screen.py tests/test_module/test_screen_navigation.py -v`
- [ ] **Step 5: Commit** `git add module/screen/screen.py tests/test_bridge/test_screen_integration.py && git commit -m "feat(screen): load bridge overlay and run structured actions"`

### Task 12: 桥接钩子注册与暂停卡点集成（hooks.py / pause.py）

**Estimate:** 45 分钟

**Files:**
- Create: `module/bridge/hooks.py`
- Modify: `utils/pause.py`（`PauseController` 增加 `add_checkpoint_hook(callback)`、`add_stop_hook(callback)`；`checkpoint()` 在任何状态下先调用 checkpoint hooks；`_apply_command(COMMAND_STOP)` 与 `stop()` 调用 stop hooks）
- Test: `tests/test_bridge/test_hooks.py`

**Interfaces:**
- Consumes: `arbiter.Arbiter`（通过 kernel 对象访问 `kernel.arbiter`、`kernel.runtime`、`kernel.record_event`）、`utils.pause.pause_ctl`、`contextvars`
- Produces: `hooks.set_kernel(kernel) -> None`（首次调用时向 `pause_ctl` 注册 `on_checkpoint=hooks.checkpoint` 与 `on_stop=hooks.abort_waits`，幂等；只设置当前 kernel 全局引用）、`get_kernel()`、`clear_kernel()`；`hooks.checkpoint() -> None`（有 kernel 时调 `kernel.arbiter.checkpoint()`）；`hooks.escalate(kind, message, *, context=None) -> str`（无 kernel 返回 `"fallback"`；`kind` 属于 `unknown_screen`/`navigation_failure` 时调用 `mark_handled()`；转发 `kernel.arbiter.escalate(...)`）；`hooks.notify_exception(error: BaseException) -> None`（有 kernel 时发事件 `run_error`，payload 含 `type`、`message`，绝不抛异常）；`hooks.begin_step()`、`hooks.mark_handled()`、`hooks.consume_handled() -> bool`（contextvar 去重标记）；`hooks.record_script_action(name, args, result) -> None`（有 kernel 时调 `kernel.runtime.record_action("script." + name, {"args": ...}, ok=result is not False)`，对 `secretly_write`/`secretly_press_key` 的参数脱敏）；`hooks.wrap_action(name, method) -> Callable`（返回包装函数，调用后转发 `record_script_action`）。`hooks.abort_waits()` 调 `kernel.arbiter.abort_waits()`。

- [ ] **Step 1: Failing tests** `tests/test_bridge/test_hooks.py`
```python
from types import SimpleNamespace
from unittest.mock import MagicMock
from module.bridge import hooks
from utils.pause import PauseController, COMMAND_STOP

class FakeArbiter:
    def __init__(self): self.calls = []; self.aborted = 0
    def checkpoint(self): self.calls.append("checkpoint")
    def escalate(self, kind, message, context=None): self.calls.append((kind, message, context)); return "retry"
    def abort_waits(self): self.aborted += 1

def test_pause_hooks_fire_even_when_pause_disabled_and_stop_aborts(tmp_path):
    controller = PauseController(); seen = []
    controller.add_checkpoint_hook(lambda: seen.append("cp"))
    controller.add_stop_hook(lambda: seen.append("stop"))
    controller.checkpoint()
    assert seen == ["cp"]
    controller._apply_command(COMMAND_STOP)
    assert seen == ["cp", "stop"] and controller.stop_requested

def test_set_kernel_checkpoint_escalate_and_dedupe(monkeypatch):
    kernel = SimpleNamespace(arbiter=FakeArbiter(), runtime=SimpleNamespace(record_action=MagicMock()))
    monkeypatch.setattr(hooks, "pause_ctl", SimpleNamespace(add_checkpoint_hook=MagicMock(), add_stop_hook=MagicMock()))
    hooks.set_kernel(kernel)
    hooks.checkpoint(); hooks.checkpoint()
    assert kernel.arbiter.calls.count("checkpoint") == 2
    hooks.begin_step()
    assert hooks.escalate("unknown_screen", "未知", context={"a": 1}) == "retry"
    assert hooks.consume_handled() is True and hooks.consume_handled() is False
    hooks.escalate("step_failure", "失败")
    assert hooks.consume_handled() is False
    fn = hooks.wrap_action("mouse_click", lambda x, y: False)
    assert fn(1, 2) is False
    kernel.runtime.record_action.assert_called()
    hooks.clear_kernel()

def test_notify_exception_publishes_kind_and_never_raises():
    kernel = SimpleNamespace(arbiter=FakeArbiter(), runtime=SimpleNamespace(record_action=MagicMock()), notify_error=MagicMock())
    hooks.set_kernel(kernel)
    hooks.notify_exception(RuntimeError("boom"))
    assert kernel.arbiter.aborted == 0
    hooks.clear_kernel()
    hooks.notify_exception(RuntimeError("no kernel"))
```

- [ ] **Step 2: Run failing** `uv run pytest tests/test_bridge/test_hooks.py -v`
- [ ] **Step 3: Implement `module/bridge/hooks.py` and modify `utils/pause.py`** `hooks.py` 在模块级 `from utils.pause import pause_ctl`（`utils/pause.py` 不反向导入 hooks，无循环）；`set_kernel` 首次调用时向 `pause_ctl` 注册 checkpoint/stop 两个 hook（幂等）；`PauseController.checkpoint()` 把 hooks 调用放在 `_enabled` 判断之前；`_apply_command(COMMAND_STOP)` 设置 `_stop_requested` 后立即调用 stop hooks，`stop()` 也触发一次（hook 自身幂等）。`notify_exception` 在 kernel 存在且 `getattr(kernel, "notify_error", None)` 可调用时调用 `kernel.notify_error(error)`，否则用 `kernel.events.publish("run_error", {"type": type(error).__name__, "message": str(error)})`，整体 try/except 包裹。
- [ ] **Step 4: Run pass** `uv run pytest tests/test_bridge/test_hooks.py tests/test_module/test_automation_pause.py -v`
- [ ] **Step 5: Commit** `git add module/bridge/hooks.py utils/pause.py tests/test_bridge/test_hooks.py && git commit -m "feat(bridge): add hook registry and pause checkpoints"`

### Task 13: Screen 升级钩子（未知界面 / 导航失败）

**Estimate:** 45 分钟

**Files:**
- Modify: `module/screen/screen.py`
- Test: `tests/test_bridge/test_screen_escalation.py`

**Interfaces:**
- Consumes: `module.bridge.hooks.escalate`
- Produces: `ensure_current_screen_is_clean(autotry=True)` 在 `get_current_screen` 失败时循环询问 `hooks.escalate("unknown_screen", "无法识别当前游戏界面", context={"current_screen": self.current_screen})`：返回 `"retry"` 则重新调用 `get_current_screen(autotry=autotry)`；否则 `log_and_raise` 保持原行为。`change_to(target_screen, ...)` 在 `find_shortest_path` 返回空时调用 `hooks.escalate("navigation_failure", message, context={"current": self.current_screen, "target": target_screen})`：`"retry"` 则重新 `ensure_current_screen_is_clean(autotry=autotry)` 并重算路径（保留原弹窗处理逻辑）；否则 `log_and_raise`。`wait_for_screen_change(...)` 在超时操作与 `on_timeout` 都失败、即将 `log_and_raise` 前调用 `hooks.escalate("navigation_failure", ...)`：`"retry"` 则调用 `self.change_to(next_screen, max_recursion=max_recursion, autotry=autotry, on_timeout=on_timeout)` 并返回；否则原 `log_and_raise`。`hooks.escalate` 返回 `"fallback"` 时走原路径。

- [ ] **Step 1: Failing tests** `tests/test_bridge/test_screen_escalation.py`
```python
from unittest.mock import MagicMock
import pytest
from module.screen.screen import Screen
def make_screen():
    s = Screen.__new__(Screen); s.logger = MagicMock(); s.current_screen = "main"; s.current_screen_threshold = 0
    s.screen_map = {"main": {"name": "主界面", "image_path": "main.png", "actions": []},
                    "menu": {"name": "菜单", "image_path": "menu.png", "actions": []}}
    s.wait_screen_change_time = 0; s.lock = MagicMock()
    return s

def test_unknown_screen_retry_then_success(monkeypatch):
    s = make_screen()
    s.get_current_screen = MagicMock(side_effect=[False, True])
    monkeypatch.setattr("module.screen.screen.hooks.escalate", lambda *a, **k: "retry")
    s.log_and_raise = MagicMock(side_effect=AssertionError("should not raise"))
    s.ensure_current_screen_is_clean()
    assert s.get_current_screen.call_count == 2

def test_unknown_screen_fail_uses_existing_raise(monkeypatch):
    s = make_screen(); s.get_current_screen = MagicMock(return_value=False)
    monkeypatch.setattr("module.screen.screen.hooks.escalate", lambda *a, **k: "fail")
    s.log_and_raise = MagicMock(side_effect=RuntimeError("无法识别当前游戏界面"))
    with pytest.raises(RuntimeError): s.ensure_current_screen_is_clean()
    assert s.log_and_raise.called

def test_navigation_no_path_retry(monkeypatch):
    s = make_screen()
    s.ensure_current_screen_is_clean = MagicMock()
    calls = [None, ["main", "menu"]]
    s.find_shortest_path = MagicMock(side_effect=lambda a, b: calls.pop(0))
    s._navigate_through_path = MagicMock()
    monkeypatch.setattr("module.screen.screen.get_ui_profile", lambda cfg: type("P", (), {"name": "pc_1080"})())
    monkeypatch.setattr("module.screen.screen.hooks.escalate", lambda *a, **k: "retry")
    s.change_to("menu")
    assert s.find_shortest_path.call_count == 2 and s._navigate_through_path.called
```

- [ ] **Step 2: Run failing** `uv run pytest tests/test_bridge/test_screen_escalation.py -v`
- [ ] **Step 3: Implement hooks in `module/screen/screen.py`** 顶部延迟导入或模块级 `from module.bridge import hooks`（`hooks` 很轻）；保持 `change_to` 触屏弹窗预算与 `_navigate_through_path` 原有行为；注意 `change_to` 的 retry 循环不要无限递归（用循环而非递归，由 agent 决定重试）。
- [ ] **Step 4: Run pass** `uv run pytest tests/test_bridge/test_screen_escalation.py -v`
- [ ] **Step 5: Commit** `git add module/screen/screen.py tests/test_bridge/test_screen_escalation.py && git commit -m "feat(screen): escalate unknown screens and navigation failures"`

### Task 14: 步骤失败升级与顶层异常通知（task_steps.py / main.py / hooks.py）

**Estimate:** 45 分钟

**Files:**
- Modify: `tasks/base/task_steps.py`（`run_steps` 支持 retry/skip/stop 与去重）
- Modify: `main.py`（顶层异常处理中调用 `hooks.notify_exception`）
- Test: `tests/test_bridge/test_step_escalation.py`

**Interfaces:**
- Consumes: `module.bridge.hooks`（`begin_step`, `escalate`, `consume_handled`, `notify_exception`）、`utils.pause.RunStopRequested`
- Produces: `run_steps(steps, on_step=None)` 每次尝试步骤动作前调用 `hooks.begin_step()`；若动作返回 False 或抛普通异常（非 `FATAL_GAME_ERRORS`、非 `RunStopRequested`）：若 `hooks.consume_handled()` 为 True 则跳过本次 `step_failure` 升级，直接按失败处理；否则调用 `hooks.escalate("step_failure", f"{name}失败：{error}", context={"step": name})`：`"retry"` 重新执行该步骤动作；`"stop"` 抛出 `RunStopRequested()`；`"skip"`/`"fallback"` 走原有失败处理（记录、保存截图、尝试回主界面后继续后续步骤）。`on_step` 每步的 started 只报一次，最终 succeeded/failed 只报一次。`hooks.notify_exception` 由 `main.py` 外层 `except Exception as e` 分支在写错误日志/保存截图前以 try/except 包裹调用。

- [ ] **Step 1: Failing tests** `tests/test_bridge/test_step_escalation.py`
```python
import pytest
from unittest.mock import MagicMock
from module.bridge import hooks
from tasks.base import task_steps
from utils.pause import RunStopRequested

def setup_fakes(monkeypatch):
    fake_screen = MagicMock(); fake_screen.change_to.return_value = True
    monkeypatch.setattr(task_steps, "screen", fake_screen)
    monkeypatch.setattr(task_steps, "save_error_screenshot", MagicMock())
    monkeypatch.setattr(task_steps, "raise_if_cloud_floating_ball", MagicMock())
    monkeypatch.setattr(task_steps, "failure_screenshot_marker", MagicMock(return_value=0))
    monkeypatch.setattr(task_steps, "log", MagicMock())
    return fake_screen

def test_step_failure_retry_then_success(monkeypatch):
    setup_fakes(monkeypatch)
    monkeypatch.setattr(hooks, "begin_step", MagicMock())
    monkeypatch.setattr(hooks, "consume_handled", MagicMock(return_value=False))
    decisions = iter(["retry"]); monkeypatch.setattr(hooks, "escalate", MagicMock(side_effect=lambda *a, **k: next(decisions)))
    calls = []
    def flaky(): calls.append(1); return len(calls) > 1
    assert task_steps.run_steps([("步骤", flaky)]) is True
    assert len(calls) == 2 and hooks.escalate.call_count == 1

def test_step_failure_skip_continues_and_stop_raises(monkeypatch):
    setup_fakes(monkeypatch)
    monkeypatch.setattr(hooks, "begin_step", MagicMock()); monkeypatch.setattr(hooks, "consume_handled", MagicMock(return_value=False))
    monkeypatch.setattr(hooks, "escalate", MagicMock(return_value="skip"))
    later = MagicMock(return_value=True)
    assert task_steps.run_steps([("坏步骤", lambda: (_ for _ in ()).throw(RuntimeError("x"))), ("好步骤", later)]) is False
    assert later.called
    monkeypatch.setattr(hooks, "escalate", MagicMock(return_value="stop"))
    with pytest.raises(RunStopRequested):
        task_steps.run_steps([("坏步骤", lambda: (_ for _ in ()).throw(RuntimeError("x")))])

def test_handled_inner_escalation_suppresses_outer_step_escalation(monkeypatch):
    setup_fakes(monkeypatch)
    monkeypatch.setattr(hooks, "begin_step", MagicMock())
    monkeypatch.setattr(hooks, "consume_handled", MagicMock(return_value=True))
    escalate = MagicMock(); monkeypatch.setattr(hooks, "escalate", escalate)
    assert task_steps.run_steps([("坏步骤", lambda: (_ for _ in ()).throw(RuntimeError("x")))]) is False
    escalate.assert_not_called()
```

- [ ] **Step 2: Run failing** `uv run pytest tests/test_bridge/test_step_escalation.py -v`
- [ ] **Step 3: Implement changes** 重构 `run_steps` 单步执行为内部循环；注意 `RunStopRequested` 是 `BaseException`，现有 `except Exception` 不会吞它；`on_step` 回调异常保持原样。`main.py` 在 `except Exception as e:` 分支里 `log.error(...)` 之前调用 `hooks.notify_exception(e)`（自身 try/except 包住）。`hooks.notify_exception` 在 Task 12 基础上调用 `kernel.runtime` 或 `kernel.notify_error`（Task 15 提供）。
- [ ] **Step 4: Run pass** `uv run pytest tests/test_bridge/test_step_escalation.py -v`
- [ ] **Step 5: Commit** `git add tasks/base/task_steps.py main.py tests/test_bridge/test_step_escalation.py && git commit -m "feat(bridge): escalate step failures and notify top-level errors"`

### Task 15: 桥接内核核心 RPC（kernel.py）

**Estimate:** 50 分钟

**Files:**
- Create: `module/bridge/kernel.py`
- Test: `tests/test_bridge/test_kernel_core.py`

**Interfaces:**
- Consumes: `events.EventBus`、`arbiter.Arbiter`、`server.BridgeServer`、`client.BridgeClient`、`discovery`、`runtime.RuntimeFacade`、`actions.execute_actions`、`overlay.ScreenOverlay`
- Produces: `class BridgeKernel(runtime, *, run_id=None, kind="task", supervised=False, escalation_timeout=300.0, logger=None, overlay=None)`；属性 `runtime`, `events`, `arbiter`, `run_id`, `kind`；方法 `record_action(kind, detail, ok=None)`（转发 runtime）、`notify_error(error: BaseException)`（发 `run_error` 事件，payload 含 `type`/`message`）、`notify_run_finished(status="finished")`（发 `run_finished` 事件）、`start_server(runs_dir: Path, name: str | None = None) -> DiscoveryRecord`（token 用 `secrets.token_urlsafe(32)`，`discovery_name = name or run_id or "idle"`，`on_disconnect=self._on_disconnect`）、`stop_server()`（停止服务、删除发现文件）、`_on_disconnect()`（调用 `arbiter.abort_waits()`）、`handle(method: str, params: dict | None = None) -> Any` 分发以下 RPC：
  - `get_state()` -> `{"run_id", "kind", "state": arbiter.state(), "screen": runtime.screen_state(), "context": runtime.context(), "actions": runtime.recent_actions(20)}`
  - `observe(params)` -> 调 `capture_frame(crop=params.get("crop"))`，保存 `self._last_frame`；`include_image` 默认 True → `image_png_b64`；`include_ocr` 默认 False → `ocr` 列表（`dataclasses.asdict`）；返回 `{"state": get_state(), "frame": {...width,height,frame_id,captured_at,crop,full_size,screenshot_pos,scale_factor}, "ocr": ... | None, "image_png_b64": ... | None}`
  - `act(params)` -> 要求 `arbiter.lease == "agent"` 且 `not runtime.is_gui_paused()`（否则 `BridgeError("not_takeover"|"gui_paused", ...)`）；执行 `actions.execute_actions(runtime, params.get("actions", []))`；返回 `{"results": results, "state": get_state()}`
  - `navigate(params)` -> 同样要求租约/GUI 未暂停；调用 `runtime.navigate(params["screen_id"])`；返回 `{"screen_id": ..., "state": get_state()}`
  - `takeover(params)` -> 若 `runtime.is_gui_paused()` 抛 `BridgeError("gui_paused", ...)`；最后 `status = arbiter.request_takeover()["status"]`；若 granted 附带 `observation = observe({"include_image": params.get("include_image", True)})`；返回 `{"status", "state": get_state(), "observation": ... | None}`
  - `release(params)` -> `decision = params.get("decision")`；`arbiter.release(decision)`；返回 `{"state": get_state()}`
  - `supervise(params)` -> `arbiter.set_supervised(bool(params.get("enabled")))`；返回 `get_state()`
  - `wait_for_event(params)` -> `timeout = max(0.0, min(float(params.get("timeout_seconds", 30)), 50.0))`；`after_id = params.get("after_event_id")`，若 None 用内部 `self._event_cursor`；调 `events.wait_after(after_id, timeout)`；若拿到事件更新 `_event_cursor = event["id"]`；返回 `{"event": event | None, "state": get_state()}`
  - `get_logs(params)` -> `{"lines": runtime.logs_tail(int(params.get("lines", 100)))}`
  - `get_screens(params)` -> `{"screens": runtime.screens(params.get("screen_id"))}`（`screens` 任务 16 处理覆盖层时保持合并后数据）。`RuntimeFacade` 需补 `is_gui_paused()`（延迟导入 `utils.pause.pause_ctl` 返回 `bool(pause_ctl.is_paused())`）与 `notify` 相关无需；测试可注入。

- [ ] **Step 1: Failing tests** `tests/test_bridge/test_kernel_core.py`
```python
import base64, io, threading, time
import pytest
from PIL import Image
from module.bridge.client import BridgeClient
from module.bridge.kernel import BridgeKernel
from module.bridge.protocol import BridgeError
from module.bridge.runtime import FrameObservation

class FakeRuntime:
    def __init__(self):
        self.recorded = []; self.calls = []; self.paused = False
        self._frame = FrameObservation(Image.new("RGB", (100, 50), "white"), 1, 0.0, (0, 0, 100, 50), 1.0)
    profile_name = "pc_1080"; data_dir = None
    def capture_frame(self, crop=(0,0,1,1)): return self._frame
    def perform_ocr(self, frame): return []
    def screen_state(self): return {"id": "main", "name": "主界面", "threshold": 1.0}
    def context(self): return {"run_id": "r1", "task": "daily"}
    def logs_tail(self, lines=100): return ["line"]
    def recent_actions(self, limit=20): return list(self.recorded)[-limit:]
    def record_action(self, kind, detail, ok=None): self.recorded.append({"kind": kind, "detail": detail, "ok": ok})
    def is_gui_paused(self): return self.paused
    def press_key(self, key, wait_time=0.2): self.calls.append(("key", key)); return True
    def screens(self, screen_id=None): return {"main": {"name": "主界面"}} if screen_id is None else {"name": "主界面"}
    def navigate(self, screen_id): self.calls.append(("nav", screen_id)); return True
    def reload_screens(self): pass

def test_observe_act_lease_and_server_roundtrip(tmp_path):
    runtime = FakeRuntime(); kernel = BridgeKernel(runtime, run_id="run-1")
    record = kernel.start_server(tmp_path)
    try:
        client = BridgeClient("127.0.0.1", record.port, record.token, timeout=3.0)
        state = client.call("get_state")
        assert state["run_id"] == "run-1" and state["state"]["mode"] == "auto"
        obs = client.call("observe", {"include_ocr": False})
        assert Image.open(io.BytesIO(base64.b64decode(obs["image_png_b64"]) )).size == (100, 50)
        with pytest.raises(Exception): client.call("act", {"actions": [{"type": "press_key", "key": "esc"}]})
        assert client.call("takeover", {})['status'] == 'pending'
        done = threading.Event()
        script = threading.Thread(target=lambda: (kernel.arbiter.checkpoint(), done.set())); script.start()
        deadline = time.monotonic() + 2
        while kernel.arbiter.lease != "agent" and time.monotonic() < deadline: time.sleep(0.01)
        res = client.call("act", {"actions": [{"type": "press_key", "key": "esc"}]})
        assert res["results"][0]["ok"] is True and runtime.calls == [("key", "esc")]
        client.call("release", {})
        assert done.wait(1.0)
        client.close()
    finally:
        kernel.stop_server()
    assert not (tmp_path / "run-1.bridge.json").exists()
```

- [ ] **Step 2: Run failing** `uv run pytest tests/test_bridge/test_kernel_core.py -v`
- [ ] **Step 3: Implement `module/bridge/kernel.py`（并给 `RuntimeFacade` 补 `is_gui_paused()`）** `BridgeKernel.__init__` 若 `overlay is None` 用 `runtime.overlay_directory` 构造 `ScreenOverlay`（Task 10）；`handle` 用方法映射表，未知方法抛 `BridgeError("unknown_method", ...)`；`observe` 用 `io.BytesIO` 保存 PNG；`start_server` 写发现记录 `kind=self.kind`, `run_id=self.run_id or "idle"`, `pid=os.getpid()`, `pid_create_time=utils.runs.process_create_time(os.getpid())`, `started_at=time.time()`。
- [ ] **Step 4: Run pass** `uv run pytest tests/test_bridge/test_kernel_core.py -v`
- [ ] **Step 5: Commit** `git add module/bridge/kernel.py module/bridge/runtime.py tests/test_bridge/test_kernel_core.py && git commit -m "feat(bridge): add kernel RPC core"`

### Task 16: 内核脚本工具（get_screens / patch_screen / save_template / overrides）

**Estimate:** 45 分钟

**Files:**
- Modify: `module/bridge/kernel.py`（补 RPC 方法与 overlay 调用）
- Test: `tests/test_bridge/test_kernel_scripts.py`

**Interfaces:**
- Consumes: Task 10 `ScreenOverlay`/`validate_screen_entry`、Task 15 `BridgeKernel`
- Produces: `handle` 新增分发：
  - `get_screens(params)` -> `{"screens": runtime.screens(params.get("screen_id"))}`
  - `patch_screen(params)` -> 取 `params["screen"]`，`self.overlay.save_screen(entry)` 后 `runtime.reload_screens()`，返回 `{"screen_id": entry["id"], "screens": runtime.screens(entry["id"])}`
  - `save_template(params)` -> 若 `self._last_frame is None` 先 `observe({})`；解析 `crop`（默认 `[0,0,1,1]`）为 4 元组；`self.overlay.save_template(frame.image, crop, params.get("name"))`；返回 `{"path": path, "width": ..., "height": ...}`
  - `list_overrides()` -> `{"directory": str(self.overlay.directory), "screen_ids": self.overlay.list_screen_ids()}`
  - `revert_override(params)` -> `screen_id = params["screen_id"]`；`reverted = self.overlay.remove_screen(screen_id)`；`runtime.reload_screens()`；返回 `{"screen_id": screen_id, "reverted": reverted}`。

- [ ] **Step 1: Failing tests** `tests/test_bridge/test_kernel_scripts.py`
```python
from PIL import Image
from module.bridge.kernel import BridgeKernel
from module.bridge.protocol import BridgeError
from module.bridge.runtime import FrameObservation
import pytest

class Runtime:
    def __init__(self, tmp_path):
        self.reloaded = 0; self.data_dir = tmp_path; self.profile_name = "pc_1080"
        self._frame = FrameObservation(Image.new("RGB", (100, 100)), 1, 0.0, (0, 0, 100, 100), 1.0)
        self._screens = {"main": {"name": "主界面"}}
    def capture_frame(self, crop=(0,0,1,1)): return self._frame
    def perform_ocr(self, frame): return []
    def screen_state(self): return {"id": "main", "name": "主界面", "threshold": 1.0}
    def context(self): return {"run_id": "r"}
    def logs_tail(self, lines=100): return []
    def recent_actions(self, limit=20): return []
    def record_action(self, kind, detail, ok=None): pass
    def is_gui_paused(self): return False
    def screens(self, screen_id=None): return self._screens if screen_id is None else self._screens.get(screen_id)
    def reload_screens(self): self.reloaded += 1

def test_patch_template_list_revert(tmp_path):
    runtime = Runtime(tmp_path); kernel = BridgeKernel(runtime, run_id="run-1")
    kernel.handle("observe", {"include_image": False})
    entry = {"id": "main", "name": "主界面", "image_path": "main.png",
             "actions": [{"target_screen": "menu", "actions_list": [{"type": "press_key", "key": "esc"}]}]}
    res = kernel.handle("patch_screen", {"screen": entry})
    assert res["screen_id"] == "main" and runtime.reloaded == 1
    assert kernel.handle("list_overrides")["screen_ids"] == ["main"]
    with pytest.raises(BridgeError) as exc: kernel.handle("patch_screen", {"screen": {"id": "x"}})
    assert exc.value.code == "invalid_screen"
    tmpl = kernel.handle("save_template", {"crop": [0.1, 0.1, 0.5, 0.5], "name": "btn"})
    assert tmpl["width"] == 50 and tmpl["height"] == 50 and tmpl["path"].endswith("btn.png")
    assert kernel.handle("revert_override", {"screen_id": "main"})["reverted"] is True
    assert kernel.handle("list_overrides")["screen_ids"] == []
```

- [ ] **Step 2: Run failing** `uv run pytest tests/test_bridge/test_kernel_scripts.py -v`
- [ ] **Step 3: Implement overlay-backed methods in `module/bridge/kernel.py`** 需保证 Task 15 的 `get_screens` 也走 `runtime.screens`（合并覆盖层由 Screen 负责，空闲宿主/测试替身自行保证）；`patch_screen` 失败时不重载；`save_template` 返回尺寸用裁剪后的像素尺寸计算（`round(w*full_width)` 等）。
- [ ] **Step 4: Run pass** `uv run pytest tests/test_bridge/test_kernel_scripts.py -v`
- [ ] **Step 5: Commit** `git add module/bridge/kernel.py tests/test_bridge/test_kernel_scripts.py && git commit -m "feat(bridge): expose screen patch and template tools"`

### Task 17: 运行生命周期接入与脚本动作记录（session.py / main.py / automation.py / config）

**Estimate:** 50 分钟

**Files:**
- Create: `module/bridge/session.py`
- Modify: `main.py`（在 `main()` 中启动/收尾任务桥接；顶层异常通知在 Task 14 已加）
- Modify: `module/automation/automation.py`（`_init_input` 中用 `hooks.wrap_action` 包装输入方法）
- Modify: `assets/config/config.example.yaml`（追加 `agent_bridge_enable: false` 注释）
- Test: `tests/test_bridge/test_session.py`

**Interfaces:**
- Consumes: `kernel.BridgeKernel`、`runtime.RuntimeFacade`、`hooks`、`utils.paths`、`utils.runs`、`module.config.cfg`
- Produces: `session.bridge_enabled(cfg_obj=None) -> bool`（配置有效或 `os.environ.get("M7A_AGENT_BRIDGE", "").lower() in {"1","true","yes"}`）；`session.supervised_requested() -> bool`（`M7A_AGENT_SUPERVISED` 同上判断）；`session.start_task_bridge(run_session, *, supervised=None, runtime=None, logger=None) -> BridgeKernel | None`（未启用返回 None；否则构造 `RuntimeFacade()`、`BridgeKernel(runtime, run_id=run_session.run_id, kind="task", supervised=... )`，`start_server(paths.runs_dir(), name=run_session.run_id)`，`hooks.set_kernel(kernel)` 并返回）；`session.finish_task_bridge(kernel, *, status="finished") -> None`（`kernel.notify_run_finished(status)` 后 `kernel.stop_server()`、`hooks.clear_kernel()`，全部 try/except 包住）。`main.main()` 用 `kernel = session.start_task_bridge(run_session)` 包裹现有 `try: ... finally: game.renew_login...` 的执行，`finally` 中调用 `session.finish_task_bridge(kernel)`；`main()` 返回 False 或抛异常时也执行。`Automation._init_input` 构造 `method = pause_guard(...)` 后，对 `_INPUT_METHODS` 中的方法再套 `hooks.wrap_action(name, method)`。

- [ ] **Step 1: Failing tests** `tests/test_bridge/test_session.py`
```python
import os
from types import SimpleNamespace
from unittest.mock import MagicMock
from module.bridge import session, hooks

def test_bridge_enabled_from_env_and_config(monkeypatch):
    cfg = SimpleNamespace(get_value=MagicMock(return_value=False))
    monkeypatch.delenv("M7A_AGENT_BRIDGE", raising=False)
    assert session.bridge_enabled(cfg) is False
    monkeypatch.setenv("M7A_AGENT_BRIDGE", "1")
    assert session.bridge_enabled(cfg) is True
    monkeypatch.setenv("M7A_AGENT_SUPERVISED", "true")
    assert session.supervised_requested() is True

def test_start_and_finish_task_bridge(tmp_path, monkeypatch):
    runtime = SimpleNamespace(overlay_directory=tmp_path / "ov", recent_actions=lambda limit=20: [], record_action=MagicMock())
    monkeypatch.setattr(session, "RuntimeFacade", lambda: runtime)
    monkeypatch.setattr(session, "paths", SimpleNamespace(runs_dir=lambda: str(tmp_path)))
    monkeypatch.setattr(session.hooks, "set_kernel", MagicMock())
    monkeypatch.setattr(session.hooks, "clear_kernel", MagicMock())
    rs = SimpleNamespace(run_id="run-1")
    kernel = session.start_task_bridge(rs, supervised=True)
    assert kernel is not None and kernel.supervised is True
    assert (tmp_path / "run-1.bridge.json").is_file()
    session.finish_task_bridge(kernel)
    assert not (tmp_path / "run-1.bridge.json").exists()
    assert session.hooks.clear_kernel.called
```

- [ ] **Step 2: Run failing** `uv run pytest tests/test_bridge/test_session.py -v`
- [ ] **Step 3: Implement session helpers and edits** `main()` 注意 `finally` 中 `finish_task_bridge` 放在原有 `game.renew_login` 之前或之后都可，但无论任务成功/失败/停止/异常都要执行；`config.example.yaml` 末尾 `shared_state_claim: null` 之前加一行注释与键；`automation._init_input` 里导入 `from module.bridge import hooks` 放函数内避免循环；`hooks.wrap_action` 对 `secretly_write` 脱敏。补测试：读取 `assets/config/config.example.yaml` 断言 `agent_bridge_enable is False`。
- [ ] **Step 4: Run pass** `uv run pytest tests/test_bridge/test_session.py tests/test_module/test_no_run_immediately.py tests/test_module/test_config.py -v`
- [ ] **Step 5: Commit** `git add module/bridge/session.py main.py module/automation/automation.py assets/config/config.example.yaml tests/test_bridge/test_session.py && git commit -m "feat(bridge): start task bridge in run lifecycle"`

### Task 18: 空闲宿主进程（idle_host.py）

**Estimate:** 40 分钟

**Files:**
- Create: `module/bridge/idle_host.py`
- Test: `tests/test_bridge/test_idle_host.py`

**Interfaces:**
- Consumes: `session.start_task_bridge` 或直接 `BridgeKernel`、`runtime.RuntimeFacade`、`paths`、`client.BridgeClient`
- Produces: `def run_idle_host(runtime, *, runs_dir: Path, supervised: bool = False, stop_event: threading.Event | None = None, ready: threading.Event | None = None, logger=None) -> None`（构造 `BridgeKernel(runtime, run_id="idle", kind="host", supervised=supervised)`，`start_server(runs_dir, name="idle")`，设 `ready`，阻塞等待 `stop_event`（None 时等待 `threading.Event()`），退出时 `stop_server()`）；`def build_parser() -> argparse.ArgumentParser`（`--root`、`--data-dir` 可选）；`def main(argv=None) -> int`（初始化路径/日志/运行时后运行 `run_idle_host`，捕获 KeyboardInterrupt/信号后返回 0）。入口以 `python -m module.bridge.idle_host` 运行；由 manager 设置 cwd/root 与 `M7A_SESSION_LAYOUT`/`M7A_AGENT_BRIDGE`。

- [ ] **Step 1: Failing tests** `tests/test_bridge/test_idle_host.py`
```python
import threading, time
from pathlib import Path
from module.bridge import idle_host
from module.bridge.client import BridgeClient
from module.bridge.discovery import read_discovery, discovery_path
from module.bridge.runtime import FrameObservation
from PIL import Image

class FakeRuntime:
    profile_name = "pc_1080"; data_dir = Path("/tmp/x")
    def capture_frame(self, crop=(0,0,1,1)): return FrameObservation(Image.new("RGB", (10, 10)), 1, 0.0, (0,0,10,10), 1.0)
    def perform_ocr(self, frame): return []
    def screen_state(self): return {"id": None, "name": None, "threshold": 0}
    def context(self): return {}
    def logs_tail(self, lines=100): return []
    def recent_actions(self, limit=20): return []
    def record_action(self, *a, **k): pass
    def is_gui_paused(self): return False
    def screens(self, screen_id=None): return {}
    def reload_screens(self): pass

def test_idle_host_registers_serves_and_cleans_up(tmp_path):
    stop = threading.Event(); ready = threading.Event()
    t = threading.Thread(target=idle_host.run_idle_host, kwargs={"runtime": FakeRuntime(), "runs_dir": tmp_path, "stop_event": stop, "ready": ready})
    t.start(); assert ready.wait(2.0)
    record = read_discovery(discovery_path(tmp_path, "idle"))
    assert record is not None and record.kind == "host"
    client = BridgeClient("127.0.0.1", record.port, record.token, timeout=2.0)
    assert client.call("get_state")["kind"] == "host"
    client.close(); stop.set(); t.join(2.0)
    assert not discovery_path(tmp_path, "idle").exists()
```

- [ ] **Step 2: Run failing** `uv run pytest tests/test_bridge/test_idle_host.py -v`
- [ ] **Step 3: Implement `module/bridge/idle_host.py`** `run_idle_host` 里 `try/finally` 确保 `stop_server()`；`main` 的信号处理只用于退出循环；初始化 M7A 运行时按 `module.config` / `module.automation` / `module.screen` 延迟导入（环境已由 manager 配好）。
- [ ] **Step 4: Run pass** `uv run pytest tests/test_bridge/test_idle_host.py -v`
- [ ] **Step 5: Commit** `git add module/bridge/idle_host.py tests/test_bridge/test_idle_host.py && git commit -m "feat(bridge): add idle host process"`

### Task 19: 适配层路由与空闲宿主生命周期（manager.py）

**Estimate:** 45 分钟

**Files:**
- Create: `module/bridge/manager.py`
- Test: `tests/test_bridge/test_manager_routing.py`

**Interfaces:**
- Consumes: `discovery.select_discovery/write/read`、`client.BridgeClient`、`server.BridgeServer`（测试/集成）、`utils.paths`、`utils.runs.is_process_alive`
- Produces: `class BridgeManager(root: Path, data_dir: Path | None = None, *, python_executable: str | None = None, popen: Callable = subprocess.Popen, clock=time.monotonic)`：计算 `self.layout = paths.select(Path(root).resolve(), str(data_dir) if data_dir else None)`，`self.runs_dir = Path(self.layout.path("logs")) / "runs"`；`self.root`；方法 `select_target() -> DiscoveryRecord | None`（用 `utils.runs.read_active_run` 读 `runs_dir/active.json` 的 run_id 作为 `active_run_id`）；`ensure_idle_host(*, timeout=10.0) -> DiscoveryRecord`（已有目标直接返回；否则若缓存子进程仍存活则等待发现文件出现；否则按 `python_executable or sys.executable` 启动 `-m module.bridge.idle_host --root <root>`，cwd=root，env 含 `M7A_SESSION_LAYOUT`、`M7A_AGENT_BRIDGE=1`，stdout/stderr=DEVNULL，等待 `select_target()` 返回 host 记录，超时抛 `BridgeError("idle_host_failed", ...)`）；`stop_idle_host() -> None`（terminate/wait 自己启动的子进程，清理缓存）；`route_call(method: str, params: dict | None = None, *, timeout: float = 55.0, allow_idle: bool = True) -> Any`（优先任务内核；无目标时 `ensure_idle_host`；用缓存 `BridgeClient`；连接/调用失败清除缓存、重新 `select_target` 后重试一次，仍失败抛 `BridgeError("target_unavailable", ...)`，参数错误保留原 `BridgeError` code）。

- [ ] **Step 1: Failing tests** `tests/test_bridge/test_manager_routing.py`
```python
import os, threading
from pathlib import Path
from module.bridge import manager as manager_module
from module.bridge.manager import BridgeManager
from module.bridge.discovery import DiscoveryRecord, write_discovery
from module.bridge.server import BridgeServer

def test_prefers_task_and_routes_to_server(tmp_path, monkeypatch):
    root = tmp_path / "m7a"; root.mkdir(); data = tmp_path / "data"
    mgr = BridgeManager(root, data)
    mgr.runs_dir.mkdir(parents=True, exist_ok=True)
    server = BridgeServer(lambda m, p: {"method": m, "params": p}, token="tok"); port = server.start()
    try:
        rec = DiscoveryRecord("run-1", os.getpid(), port, "tok", "task", 10.0)
        write_discovery(mgr.runs_dir, rec)
        assert mgr.select_target().run_id == "run-1"
        assert mgr.route_call("ping", {"a": 1}) == {"method": "ping", "params": {"a": 1}}
    finally: server.stop()

def test_lazy_idle_host_spawn_and_stop(tmp_path, monkeypatch):
    root = tmp_path / "m7a"; root.mkdir(); data = tmp_path / "data"
    runs = data / "logs" / "runs"; runs.mkdir(parents=True)
    server = None
    class FakePopen:
        def __init__(self, argv, **kw): self.argv = argv; self.kw = kw; self.pid = os.getpid(); self.terminated = False; FakePopen.instance = self
        def terminate(self): self.terminated = True
        def wait(self, timeout=None): return 0
        def poll(self): return None if not self.terminated else 0
    def fake_popen(argv, **kw):
        nonlocal server
        server = BridgeServer(lambda m, p: {"ok": 1}, token="tok"); port = server.start()
        write_discovery(runs, DiscoveryRecord("idle", os.getpid(), port, "tok", "host", 1.0))
        return FakePopen(argv, **kw)
    mgr = BridgeManager(root, data, popen=fake_popen)
    try:
        assert mgr.route_call("ping") == {"ok": 1}
        assert FakePopen.instance.argv[1:] == ["-m", "module.bridge.idle_host", "--root", str(root.resolve())]
        assert FakePopen.instance.kw["env"]["M7A_AGENT_BRIDGE"] == "1"
        mgr.stop_idle_host()
        assert FakePopen.instance.terminated is True
    finally:
        if server: server.stop()
```

- [ ] **Step 2: Run failing** `uv run pytest tests/test_bridge/test_manager_routing.py -v`
- [ ] **Step 3: Implement routing/idle lifecycle in `module/bridge/manager.py`** `BridgeManager` 初始化时按需创建 `runs_dir` 不主动建目录（测试里 `mgr.runs_dir.mkdir`）；`select_target` 处理 `active.json` 缺失；`route_call` 对 `BridgeError` 中 code 为 `not_takeover`/`invalid_action` 等业务错误原样抛出，只对 `connection_failed`/`connection_closed`/`timeout` 重试一次。
- [ ] **Step 4: Run pass** `uv run pytest tests/test_bridge/test_manager_routing.py -v`
- [ ] **Step 5: Commit** `git add module/bridge/manager.py tests/test_bridge/test_manager_routing.py && git commit -m "feat(bridge): route calls between task kernel and idle host"`

### Task 20: 适配层启动与控制任务（start_run / control_run）

**Estimate:** 45 分钟

**Files:**
- Modify: `module/bridge/manager.py`
- Test: `tests/test_bridge/test_manager_run.py`

**Interfaces:**
- Consumes: Task 19 `BridgeManager`、`utils.runs.new_run_id`、`utils.pause.write_command/read_state`、`utils.runs.is_process_alive`
- Produces: `BridgeManager.start_run(task: str | None = None, *, account: str | None = None, supervised: bool = True) -> dict`：先 `stop_idle_host()`；`run_id = new_run_id()`；argv 为 `[python_executable, "main.py"] + ([task] if task else []) + ["--after-finish", "None", "--non-interactive", "--run-id", run_id] + (["--account", account] if account else [])`；env 继承当前环境并设置 `M7A_SESSION_LAYOUT=self.layout.serialize()`、`M7A_AGENT_BRIDGE=1`，`supervised=True` 时设置 `M7A_AGENT_SUPERVISED=1`；cwd=`str(root)`，stdin/out/err=`subprocess.DEVNULL`；用 `self._popen` 启动；返回 `{"run_id": run_id, "task": task, "supervised": supervised, "pid": getattr(process, "pid", None)}`。`BridgeManager.control_run(action: str, *, wait_seconds: float = 5.0) -> dict`：只接受 `pause`/`resume`/`stop`，否则 `BridgeError("invalid_action", ...)`；读取 `runs_dir/active.json` 与 `<run_id>.json` 拿 `control_file`，不存在或进程已死抛 `BridgeError("no_active_run", ...)`；用 `write_command` 写入命令，轮询 `read_state` 至回执或超时，返回 `{"run_id", "action", "state", "acknowledged"}`（`acknowledged` 规则：pause 接受 paused/pausing，resume 接受 running，stop 接受 stopping）。

- [ ] **Step 1: Failing tests** `tests/test_bridge/test_manager_run.py`
```python
import json, os
from module.bridge.manager import BridgeManager
from module.bridge.protocol import BridgeError
import pytest

class FakePopen:
    def __init__(self, argv, **kw): self.argv = argv; self.kw = kw; self.pid = 4321; FakePopen.last = self
    def terminate(self): pass
    def wait(self, timeout=None): return 0
    def poll(self): return None

def test_start_run_builds_command_and_flags(tmp_path, monkeypatch):
    root = tmp_path / "m7a"; root.mkdir(); data = tmp_path / "data"
    mgr = BridgeManager(root, data, popen=lambda argv, **kw: FakePopen(argv, **kw))
    res = mgr.start_run("daily", account="1001", supervised=True)
    proc = FakePopen.last
    assert res["run_id"] and proc.argv[1:] == ["main.py", "daily", "--after-finish", "None", "--non-interactive", "--run-id", res["run_id"], "--account", "1001"]
    assert proc.kw["env"]["M7A_AGENT_BRIDGE"] == "1" and proc.kw["env"]["M7A_AGENT_SUPERVISED"] == "1"
    assert proc.kw["cwd"] == str(root.resolve())

def test_control_run_rejects_and_writes_command(tmp_path):
    root = tmp_path / "m7a"; root.mkdir(); data = tmp_path / "data"
    mgr = BridgeManager(root, data); mgr.runs_dir.mkdir(parents=True)
    with pytest.raises(BridgeError) as exc: mgr.control_run("skip")
    assert exc.value.code == "invalid_action"
    with pytest.raises(BridgeError) as exc: mgr.control_run("pause", wait_seconds=0.05)
    assert exc.value.code == "no_active_run"
    run_id = "20261217-120000-abcd"; control = str(mgr.runs_dir / f"{run_id}.control")
    (mgr.runs_dir / "active.json").write_text(json.dumps({"run_id": run_id, "pid": os.getpid()}), encoding="utf-8")
    (mgr.runs_dir / f"{run_id}.json").write_text(json.dumps({"run_id": run_id, "control_file": control}), encoding="utf-8")
    res = mgr.control_run("pause", wait_seconds=0.05)
    assert res["run_id"] == run_id and json.loads(open(control, encoding="utf-8").read())["command"] == "pause"
```

- [ ] **Step 2: Run failing** `uv run pytest tests/test_bridge/test_manager_run.py -v`
- [ ] **Step 3: Implement start_run/control_run in `module/bridge/manager.py`** 确保 `start_run` 里 `run_id` 通过 `from utils.runs import new_run_id`（支持 monkeypatch）；`control_run` 读 `active.json` 时兼容 `pid_create_time`，用 `is_process_alive` 判断；写命令后轮询 `read_state` 间隔 0.05 秒。
- [ ] **Step 4: Run pass** `uv run pytest tests/test_bridge/test_manager_run.py -v`
- [ ] **Step 5: Commit** `git add module/bridge/manager.py tests/test_bridge/test_manager_run.py && git commit -m "feat(bridge): add task start and control wrappers"`

### Task 21: MCP 工具定义与结果格式化（mcp_tools.py）

**Estimate:** 50 分钟

**Files:**
- Create: `module/bridge/mcp_tools.py`
- Test: `tests/test_bridge/test_mcp_tools.py`

**Interfaces:**
- Consumes: `manager.BridgeManager`、`protocol.BridgeError`
- Produces: `TOOL_DEFINITIONS: list[dict]`，每个工具 `{"name", "description", "inputSchema"}`，工具名恰好为：`get_state`, `observe`, `get_logs`, `get_screens`, `wait_for_event`, `supervise`, `takeover`, `release`, `act`, `navigate`, `patch_screen`, `save_template`, `list_overrides`, `revert_override`, `start_run`, `control_run`。各工具 `inputSchema` 为 JSON Schema 对象，必填字段与设计一致（`observe` 可选 `include_image`,`include_ocr`,`crop`；`wait_for_event` 可选 `timeout_seconds`,`after_event_id`；`release` 可选 `decision` 枚举 retry/fail/skip/stop；`act` 必填 `actions` 数组；`patch_screen` 必填 `screen` 对象；`start_run` 可选 `task`,`account`,`supervised`；`control_run` 必填 `action` 枚举 pause/resume/stop）。`class ToolRouter(manager)`：`list_tools() -> list[dict]`；`call_tool(name: str, arguments: dict) -> dict` 返回 MCP CallToolResult：`{"content": [...], "isError": bool}`。路由：`start_run` → `manager.start_run(**arguments)`；`control_run` → `manager.control_run(arguments["action"])`；其余 → `manager.route_call(method, params)`，其中 `observe`/`takeover` 结果里的 `image_png_b64` 取出变成 `{"type": "image", "data": b64, "mimeType": "image/png"}`，其余字段用 `json.dumps(result, ensure_ascii=False)` 作为 `{"type": "text", "text": ...}` 文本块（保持原顺序：文本块在前、图片块在后或按约定固定顺序）；`get_state` 等返回单个文本 JSON 块。`BridgeError` 转 `{"content": [{"type": "text", "text": f"{code}: {message}"}], "isError": True}`；未知工具名同样返回 `isError: True`。

- [ ] **Step 1: Failing tests** `tests/test_bridge/test_mcp_tools.py`
```python
import json
from module.bridge.mcp_tools import TOOL_DEFINITIONS, ToolRouter
from module.bridge.protocol import BridgeError

class FakeManager:
    def __init__(self): self.calls = []; self.run = None
    def route_call(self, method, params=None, **kw):
        self.calls.append((method, params))
        if method == "observe": return {"state": {"mode": "auto"}, "image_png_b64": "QUJD", "frame": {"width": 10}}
        if method == "get_state": return {"run_id": "r1"}
        if method == "release": raise BridgeError("invalid_decision", "不允许")
        return {"ok": True}
    def start_run(self, **kw): self.run = kw; return {"run_id": "new"}
    def control_run(self, action, **kw): self.run = action; return {"acknowledged": True}

def test_definitions_and_routing():
    names = {d["name"] for d in TOOL_DEFINITIONS}
    assert names == {"get_state","observe","get_logs","get_screens","wait_for_event","supervise","takeover","release","act","navigate","patch_screen","save_template","list_overrides","revert_override","start_run","control_run"}
    assert all(d["inputSchema"]["type"] == "object" for d in TOOL_DEFINITIONS)
    router = ToolRouter(FakeManager()); mgr = router.manager
    res = router.call_tool("get_state", {})
    assert res["isError"] is False and json.loads(res["content"][0]["text"])["run_id"] == "r1"
    obs = router.call_tool("observe", {"include_image": True})
    assert any(b["type"] == "image" and b["data"] == "QUJD" for b in obs["content"])
    assert any(b["type"] == "text" and "image_png_b64" not in b["text"] for b in obs["content"])
    err = router.call_tool("release", {"decision": "skipp"})
    assert err["isError"] is True and "invalid_decision" in err["content"][0]["text"]
    assert router.call_tool("unknown", {})["isError"] is True
    router.call_tool("start_run", {"task": "daily"}); assert mgr.run == {"task": "daily"} or mgr.run.get("task") == "daily"
    router.call_tool("control_run", {"action": "pause"}); assert mgr.run == "pause"
```

- [ ] **Step 2: Run failing** `uv run pytest tests/test_bridge/test_mcp_tools.py -v`
- [ ] **Step 3: Implement `module/bridge/mcp_tools.py`** 工具描述用简体中文写清楚关键约定（先 takeover 再 act、坐标归一化、wait_for_event 上限 50 秒、覆盖层只写用户数据目录、`start_run` 默认 `--after-finish None`）；`act` 的 `actions` 参数 schema 使用宽松对象数组（校验交给内核 `actions.validate_action`）。
- [ ] **Step 4: Run pass** `uv run pytest tests/test_bridge/test_mcp_tools.py -v`
- [ ] **Step 5: Commit** `git add module/bridge/mcp_tools.py tests/test_bridge/test_mcp_tools.py && git commit -m "feat(bridge): add MCP tool definitions and router"`

### Task 22: MCP stdio 服务入口（mcp_server.py）

**Estimate:** 45 分钟

**Files:**
- Create: `module/bridge/mcp_server.py`
- Test: `tests/test_bridge/test_mcp_server.py`

**Interfaces:**
- Consumes: `mcp_tools.ToolRouter`、`manager.BridgeManager`
- Produces: `SUPPORTED_PROTOCOL_VERSIONS = ("2025-11-25", "2025-06-18", "2025-03-26", "2024-11-05", "2024-10-07")`；`negotiate_protocol_version(requested: str | None) -> str`；`class McpStdioServer(router, *, instructions: str = INSTRUCTIONS)`，方法 `handle_message(message: dict) -> dict | None`（请求返响应，通知返 None）、`serve(stdin, stdout) -> None`（逐行读 JSON；解析失败/未知方法返回 JSON-RPC error `-32700`/`-32601`；写回每行 `json.dumps(..., ensure_ascii=False) + "\n"` 并 flush）。消息处理：`initialize` 请求 → result `{"protocolVersion": negotiated, "capabilities": {"tools": {}}, "serverInfo": {"name": "m7a-bridge", "version": "1.0.0"}, "instructions": INSTRUCTIONS}`；通知 `notifications/initialized` 忽略；`ping` → `{}`；`tools/list` → `{"tools": router.list_tools()}`；`tools/call` → params `{name, arguments}` → `router.call_tool(name, arguments or {})` 作为 result。`INSTRUCTIONS` 为简体中文说明（监督流程：`wait_for_event` 循环→看事件→`observe`→处理→`release` 或 `takeover`+`act`+`release`；账号切换在登录页用 `act` 单步操作；补丁先 `get_screens` 再 `patch_screen`）。`def main(argv=None) -> int`：解析 `--root`、`--data-dir`，构造 `BridgeManager`、`ToolRouter`、`McpStdioServer` 并对 `sys.stdin`/`sys.stdout` 调 `serve`；所有日志写 `sys.stderr`。

- [ ] **Step 1: Failing tests** `tests/test_bridge/test_mcp_server.py`
```python
import io, json
from module.bridge.mcp_server import McpStdioServer, negotiate_protocol_version

class Router:
    def list_tools(self): return [{"name": "get_state", "description": "状态", "inputSchema": {"type": "object"}}]
    def call_tool(self, name, arguments):
        if name == "get_state": return {"content": [{"type": "text", "text": json.dumps(arguments)}], "isError": False}
        return {"content": [{"type": "text", "text": "unknown"}], "isError": True}

def test_handshake_list_call_and_errors():
    inp = io.StringIO("\n".join(json.dumps(m) for m in [
        {"jsonrpc": "2.0", "id": 1, "method": "initialize", "params": {"protocolVersion": "2026-07-28", "capabilities": {}, "clientInfo": {"name": "t", "version": "1"}}},
        {"jsonrpc": "2.0", "method": "notifications/initialized"},
        {"jsonrpc": "2.0", "id": 2, "method": "tools/list"},
        {"jsonrpc": "2.0", "id": 3, "method": "tools/call", "params": {"name": "get_state", "arguments": {"x": 1}}},
        {"jsonrpc": "2.0", "id": 4, "method": "nope"},
    ]) + "\n")
    out = io.StringIO(); McpStdioServer(Router()).serve(inp, out)
    responses = [json.loads(line) for line in out.getvalue().splitlines()]
    assert responses[0]["id"] == 1 and responses[0]["result"]["protocolVersion"] == "2025-11-25"
    assert responses[0]["result"]["capabilities"] == {"tools": {}} and responses[0]["result"]["instructions"]
    assert responses[1]["id"] == 2 and responses[1]["result"]["tools"][0]["name"] == "get_state"
    assert responses[2]["id"] == 3 and json.loads(responses[2]["result"]["content"][0]["text"]) == {"x": 1}
    assert responses[3]["id"] == 4 and responses[3]["error"]["code"] == -32601

def test_protocol_negotiation():
    assert negotiate_protocol_version("2024-11-05") == "2024-11-05"
    assert negotiate_protocol_version("2026-07-28") == "2025-11-25"
    assert negotiate_protocol_version(None) == "2025-11-25"
```

- [ ] **Step 2: Run failing** `uv run pytest tests/test_bridge/test_mcp_server.py -v`
- [ ] **Step 3: Implement `module/bridge/mcp_server.py`** 全部日志走 `logging.getLogger("March7thAssistant")`/stderr，绝不向 stdout 打印非协议内容；`serv()` 解析到 EOF 返回；`initialize` 后的客户端请求都要正常处理（不强制要求先 initialized）；批量请求不在首期支持。
- [ ] **Step 4: Run pass** `uv run pytest tests/test_bridge/test_mcp_server.py -v`
- [ ] **Step 5: Commit** `git add module/bridge/mcp_server.py tests/test_bridge/test_mcp_server.py && git commit -m "feat(bridge): add MCP stdio server entry"`

### Task 23: DSH 配置包与使用说明（bundle + docs）

**Estimate:** 35 分钟

**Files:**
- Create: `integrations/dsh/m7a-bridge/package.json`
- Create: `integrations/dsh/m7a-bridge/cordis.patch.yml`
- Create: `integrations/dsh/m7a-bridge/README.md`
- Create: `docs/agent-bridge.md`
- Test: `tests/test_bridge/test_dsh_bundle.py`

**Interfaces:**
- Consumes: DSH `@deepseek-ai/dsh-mcp-client` 的配置字段（`serverName`, `transport`, `command`, `args`, `cwd`, `failOnStartupError`）
- Produces: 一个 configuration-only DSH bundle：`package.json` 包含 `name`（如 `"@local/m7a-bridge"`）、`version`、`private: true`、`dsh.bundle.patch: "./cordis.patch.yml"`；`cordis.patch.yml` 插入 `@deepseek-ai/dsh-mcp-client`，`serverName: m7a`，`transport: stdio`，`command` 与 `args`（`-m module.bridge.mcp_server --root <M7A 路径> --data-dir <数据目录>`）为占位符并在 README 说明替换，`cwd` 指向 M7A 根目录，`failOnStartupError: false`；README 说明如何把 bundle 装入/启用进 DSH（需要用户确认，本任务只交付文件与说明，不修改用户 profile）；`docs/agent-bridge.md` 说明架构、协议、工具列表、监督循环示例、坐标约定、账号切换操作步骤与覆盖层位置/回退方式。

- [ ] **Step 1: Failing test** `tests/test_bridge/test_dsh_bundle.py`
```python
import json
from pathlib import Path
from ruamel.yaml import YAML
ROOT = Path(__file__).resolve().parents[2]

def test_bundle_manifest_and_patch():
    bundle = ROOT / "integrations/dsh/m7a-bridge"
    pkg = json.loads((bundle / "package.json").read_text(encoding="utf-8"))
    assert pkg["private"] is True and pkg["dsh"]["bundle"]["patch"] == "./cordis.patch.yml"
    patch = YAML(typ="safe").load((bundle / "cordis.patch.yml").read_text(encoding="utf-8"))
    entry = patch[0]["insert"][0]
    assert entry["name"] == "@deepseek-ai/dsh-mcp-client"
    cfg = entry["config"]
    assert cfg["serverName"] == "m7a" and cfg["transport"] == "stdio" and cfg["failOnStartupError"] is False
    assert cfg["args"][:3] == ["-m", "module.bridge.mcp_server", "--root"]
    for name in ("README.md",): assert (bundle / name).is_file()
    assert (ROOT / "docs/agent-bridge.md").is_file()
```

- [ ] **Step 2: Run failing** `uv run pytest tests/test_bridge/test_dsh_bundle.py -v`
- [ ] **Step 3: Create bundle files and docs** `cordis.patch.yml` 的 `command` 用占位符（如 `/path/to/python`），`--root` 后为 `/path/to/March7thAssistant`，`--data-dir` 后为 `/path/to/userdata`；README 明确这是“修改用户 DSH profile 前需用户确认”的操作，并说明 Windows/Linux 路径差异；`docs/agent-bridge.md` 里给出监督循环的伪代码和全部工具说明。
- [ ] **Step 4: Run pass** `uv run pytest tests/test_bridge/test_dsh_bundle.py -v`
- [ ] **Step 5: Commit** `git add integrations/dsh/m7a-bridge docs/agent-bridge.md tests/test_bridge/test_dsh_bundle.py && git commit -m "docs(bridge): add DSH bundle template and usage guide"`

### Task 24: 端到端冒烟与相关测试回归

**Estimate:** 30 分钟

**Files:**
- Create: `tests/test_bridge/test_smoke.py`

**Interfaces:**
- Consumes: 前面所有模块
- Produces: 一个通过真实 `BridgeKernel` + `BridgeServer`/`BridgeClient` + `ToolRouter`（manager 指向该内核发现文件）的端到端测试：监督开启后脚本线程在 `hooks.escalate` 阻塞，工具 `wait_for_event` 收到 `escalation_opened`，`observe` 拿到图片，`takeover`→`act`→`release("retry")` 让脚本线程返回 `retry`；`finish` 后调用 `stop_server` 不再有发现文件。

- [ ] **Step 1: Write `tests/test_bridge/test_smoke.py`** 复用 Task 15/18 的 FakeRuntime；`hooks.set_kernel(kernel)`；manager 用临时 `data_dir`，把 discovery 写入 manager 的 `runs_dir`；`router = ToolRouter(manager)`；断言上述流程；测试末尾 `hooks.clear_kernel()`。
- [ ] **Step 2: Run failing**（若前面接口有遗漏会在这里暴露）`uv run pytest tests/test_bridge/test_smoke.py -v`
- [ ] **Step 3: 修复暴露出的接口问题（仅限相关文件）** 常见问题：`runtime` 缺少 `is_gui_paused`/`overlay_directory`；`Wait` 事件游标导致先收到旧事件；manager `select_target` 因进程存活判断拿不到测试内核（测试里用当前 pid）。
- [ ] **Step 4: 运行相关测试集**
Run: `uv run pytest tests/test_bridge tests/test_module/test_screen.py tests/test_module/test_screen_navigation.py tests/test_module/test_automation_pause.py tests/test_module/test_config.py tests/test_tasks/test_touch_drag_and_nav.py -v`
Expected: 全部 PASS；若改动 `module/screen/screen.py`、`tasks/base/task_steps.py`、`main.py` 后有既有测试失败，按既有行为修正实现，不修改测试期望。
- [ ] **Step 5: Commit** `git add tests/test_bridge/test_smoke.py && git commit -m "test(bridge): add end-to-end supervision smoke test"`
- [ ] **Step 6: Windows 实机冒烟** 在上述自动化测试通过后，在 Windows 上补跑并记录：真实游戏窗口下的 `observe` 截图/OCR 坐标、`act`/`navigate` 输入、`patch_screen` 覆盖层、空闲宿主跨进程登录页操作、DSH bundle 触发 `start_run`；结果写入 `docs/agent-bridge.md` 的验证章节。

## Self-Review 备注

- 设计文档的每个章节都有对应任务：协议/发现/事件/仲裁（Task 1–6）、感知快照与坐标（Task 7）、动作（Task 8–9）、覆盖层（Task 10–11, 16）、钩子与升级点（Task 12–14）、内核（Task 15–16）、主流程与空闲宿主/管理（Task 17–20）、MCP/DSH（Task 21–23）、端到端（Task 24）。
- 设计里的 `list_overrides`/`revert_override`、`supervise`、`get_logs`、`get_screens`、`control_run` 都已在工具定义与内核/管理器接口里出现；`wait_for_event` 的 `run_finished`/`target_changed` 事件由内核 `notify_run_finished` 与适配层发现文件切换自然产生，Task 19/20 的 manager 在目标消失时抛 `target_unavailable`，MCP 层按错误返回。
- 未在每个任务重复写 `base` 命令 `uv run pytest`，但每个任务 Step 4 都列出对应测试文件和期望；每个任务独立可提交、可测试。
- 平台分工：后续开发、自动化测试与真机验证都在 Windows 平台进行；本机 Linux 不再作为开发环境。

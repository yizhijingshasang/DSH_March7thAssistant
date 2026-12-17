<div align="center">
  <h1 align="center">
    <img src="./assets/screenshot/March7th.png" width="200">
    <br/>
    DSH_March7thAssistant
  </h1>
  <p><strong>让 Agent 辅助三月七小助手，把托管做得更智能</strong></p>
</div>

---

本项目基于 [moesnow/March7thAssistant](https://github.com/moesnow/March7thAssistant)（三月七小助手）开发，保留其现有的游戏日常托管能力，并尝试把「固定脚本」和「外部 Agent」结合起来：

- **脑干反射**：固定任务脚本继续负责常规流程，低 token、响应快、默认行为不变。
- **大脑介入**：外部 Agent 在需要时感知游戏画面、任务状态和脚本运行情况，处理失败、未知界面、多账号切换等情况，并可以接管输入、临时修正界面点击脚本。
- **可回退**：没有 Agent 接入、Agent 超时或断连时，自动回到小助手原本的处理方式。

首期接入 DeepSeek Harness（DSH），通过同一进程内的桥接内核与本机 MCP 适配层提供感知和控制能力。

## 当前状态

方案设计已经确认，实现计划已拆分为 24 个任务（每个任务预计不超过 1 小时），后续在 Windows 平台开发：

- [设计文档](docs/superpowers/specs/2026-12-17-llm-bridge-design.md)
- [实现计划](docs/superpowers/plans/2026-12-17-llm-bridge.md)

目前尚未开始代码实现，现有小助手功能与上游保持一致。

## 目标能力

- **主动感知**：向 Agent 提供当前界面、截图/OCR、任务上下文、日志尾部与最近动作记录。
- **安全接管**：Agent 通过租约取得输入控制权；暂停、停止和脚本安全卡点仍然优先，脚本与 Agent 不会同时发送输入。
- **按需介入**：只在未知界面、导航失败、步骤失败等升级点唤醒 Agent；未监督或等待超时则沿用原行为。
- **脚本修正**：Agent 可以修改用户数据目录中的覆盖层界面脚本和模板素材，不修改仓库里的基础素材，并可按 UI profile 隔离与回退。
- **多账号切换**：在任务间隙通过空闲宿主操作登录/标题页，把换号当作普通的界面操作交给 Agent。
- **统一入口**：通过 `mcp__m7a__*` 工具完成观察、接管、操作、脚本修正与任务启停控制。

## 继承自上游的能力

三月七小助手原有的日常、周常、清体力、模拟宇宙、差分宇宙、多账号轮流、云·星穹铁道、消息推送、自动启动与关机等功能仍然保留。完整使用说明请参考上游仓库：

- [上游项目主页](https://github.com/moesnow/March7thAssistant)
- [使用教程](https://m7a.top/docs/#/assets/docs/Tutorial)
- [FAQ](https://m7a.top/docs/#/assets/docs/FAQ)

## 开发环境

后续开发、测试和实机验证在 Windows 平台进行，需要 Python 3.12 至 3.14。

```powershell
git clone --recurse-submodules https://github.com/yizhijingshasang/DSH_March7thAssistant.git
cd DSH_March7thAssistant
uv sync --group dev
uv run pytest
```

设计文档和实现计划位于 `docs/superpowers/`，其中列出了每个任务需要修改的文件、测试与验证命令。

## 与上游的关系

本仓库是三月七小助手的独立 fork，遵循上游的 GPL-3.0 许可证，并保留原项目作者与贡献者的署名。上游的功能、安装包与教程仍以 [moesnow/March7thAssistant](https://github.com/moesnow/March7thAssistant) 为准。

感谢 March7thAssistant 及其依赖的所有开源项目与贡献者。

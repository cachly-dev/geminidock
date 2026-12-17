# 跨宿主与子代理共享记忆任务书配方 (Cross-Agent Shared Memory Brief)

如 [`MAIN-USE.md`](../MAIN-USE.md) 所述，`Gemini.app`（v1.153+）在 Task 模式下通常服务端 `enableLocalMcpDirectTools=false`，因此 **Task 子代理不会直接调用第三方本地 MCP 工具**。

当你在 **Claude Code / Codex / Cursor / Antigravity** 等宿主中使用跨工具记忆 MCP（例如开源的 [`@cachly-dev/mcp-server`](https://github.com/cachly-dev/cachly-mcp) 或其他项目知识库 MCP）时，推荐采用 **「宿主检索注入 -> GeminiDock 后台执行 -> 宿主沉淀经验」** 的三步桥接法：

---

## 三步工作流

1. **派活前（宿主 Agent）**：宿主调用记忆 MCP（如 `smart_recall`）拉取与目标模块相关的历史踩坑与项目约定（约 150-250 tokens），填入下方任务书的 `## 历史踩坑与项目约定` 小节。
2. **后台执行（GeminiDock 子代理）**：通过 `gemini-app-run --dir <项目目录> --brief /tmp/gemini-brief.md`（或 `gemini-app` MCP 的 `dispatch` 工具）后台投递任务，子代理无需外网第三方 MCP 即可零偏差执行并输出 `.gemini-task/<id>/result.md`。
3. **回收后（宿主 Agent）**：宿主读取 `result.md`，仅在验收命令全部通过（`DONE`）后，将新发现的根因或架构决策写回共享记忆 MCP（如 `learn_from_attempts`），供下一次 Claude Code / Cursor / GeminiDock 会话直接复用。

---

## 带历史记忆槽位的任务书模板 (`/tmp/gemini-brief.md`)

```markdown
# 任务目标
一句话说明本次要实现、修复或重构的问题与预期行为。

## 历史踩坑与项目约定（由宿主从共享记忆 MCP 检索填入）
- [示例] 金额取整统一使用 `ROUND_HALF_EVEN`，避免 `.5` 边界出现 1 分钱偏差。
- [示例] Shell 变量紧跟中文字符时必须加花括号 `${VAR}`，否则 CI UTF-8 检查会失败。

## 修改范围与约束
- **允许修改**：`src/module_a.py`、`tests/test_module_a.py`
- **禁止修改**：`config/prod.yaml`、锁文件与无关模块
- **网络与凭据**：禁止执行 `git push`、发布脚本或读取敏感凭据

## 验收标准
1. 在本地运行并通过全部测试：
   ```bash
   python3 -m unittest tests/test_module_a.py
   ```
2. 在 `result.md` 中列出：改动文件清单、根因/关键决策（供宿主写回共享记忆）、以及验收命令实测输出。
3. 全部通过后，在 `result.md` 最后一行单独写 `DONE`。
```

---

## 可选：在宿主中同时接入 `gemini-app` 与共享记忆 MCP（以 Claude Code 为例）

```bash
# 1. 接入 GeminiDock 后台子代理 MCP
bash scripts/setup-agent.sh --agent claude

# 2. （可选）在宿主侧接入开源跨 Agent 记忆 MCP（如 cachly-mcp）
claude mcp add -s user cachly -- npx -y @cachly-dev/mcp-server
```

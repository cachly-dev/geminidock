# GeminiDock (`hejingzhouai/geminidock`) - Claude Code Guide

## Architecture & Core Invariants

- **Zero third-party Python dependencies**: `gemini-app-run`, `mcp_server.py`, `run_status.py`, and `colab_mcp_bridge.py` must run cleanly on stock macOS `/usr/bin/python3` (Python 3.9+) as well as Homebrew Python 3.10+.
- **True background `AXUIElement` automation (`ax_helper.swift`)**: Never reintroduce `AXRaise`, `activate`, or `ConnectedFolderNSMenu` popups, and never touch the user's foreground focus, mouse, keyboard, or clipboard.
- **Bash 3.2 & UTF-8 shell safety**: Every shell script in `./*.sh` and `scripts/*.sh` must pass `bash -n` and brace variables immediately before non-ASCII characters (write `${VAR}` instead of `$VAR` before Chinese text, enforced in `.github/workflows/ci.yml`).
- **Host vs. Subagent MCP boundary (`MAIN-USE.md`)**: Because `Gemini.app` Task mode currently keeps `enableLocalMcpDirectTools=false` on many accounts, external network/keychain commands and third-party MCP calls belong in the host agent (Claude Code, Codex, Cursor, Antigravity), while `Gemini.app` handles background coding, tests, and built-in `google:search` / `google:browse`.

## Verification Commands (from `.github/workflows/ci.yml`)

```bash
# 1. Shell syntax check
for s in install.sh setup-mcp.sh setup-colab.sh uninstall.sh scripts/setup-agent.sh scripts/doctor.sh; do
  bash -n "$s"
done

# 2. Unit tests
python3 -m unittest test_colab_mcp_bridge.py test_gemini_app_run.py test_mcp_server.py

# 3. Installer & host setup dry-runs
bash install.sh --dry-run
bash setup-mcp.sh --dry-run
bash setup-colab.sh --dry-run
bash scripts/setup-agent.sh --agent claude --dry-run
```

## Key Docs

- Host setup & `desktop-commander` gateway: [`MAIN-USE.md`](MAIN-USE.md)
- Detailed MCP & network architecture: [`docs/network-mcp.md`](docs/network-mcp.md)
- CLI & MCP tool reference (`dispatch`, `followup`, `status`): [`docs/reference.md`](docs/reference.md)
- Brief template & host config snippets: [`examples/`](examples/)

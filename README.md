# Robonix Agent Kit (`syswonder/robonix-agent-kit`)

[中文说明](./README.zh.md)

Official **Model Context Protocol (MCP) server**, **Agent Skills**, and **one-command setup CLI** for developing and debugging **Robonix 1.2** on **real physical robots** and **simulators** from your daily AI coding agent:

**Codex · Claude Code · Antigravity · Qoder · Trae · Cursor**

> Looking for the visual IDE panel inside **DeepSeek Harness Desktop (DSH)**? See **[`syswonder/dsh-robonix-plugin`](https://github.com/syswonder/dsh-robonix-plugin)** — both share `~/.config/robonix-dsh/connection.json` seamlessly!

---

## Quick Start (1 Minute)

Requires **Node.js 20+** and **Python 3.10+** on the target robot/dev host. Zero npm install required.

```sh
git clone https://github.com/syswonder/robonix-agent-kit.git
cd robonix-agent-kit

# Connect to a real robot over SSH (or use --mode local and omit --host for local Linux dev)
node bin/robonix-agent.js setup claude      --mode ssh --host <robot-or-dev-host> --project ~/robonix --atlas <robot-ip>:50051
node bin/robonix-agent.js setup codex       --mode ssh --host <robot-or-dev-host> --project ~/robonix --atlas <robot-ip>:50051
node bin/robonix-agent.js setup antigravity --mode ssh --host <robot-or-dev-host> --project ~/robonix --atlas <robot-ip>:50051
node bin/robonix-agent.js setup qoder       --mode ssh --host <robot-or-dev-host> --project ~/robonix --atlas <robot-ip>:50051
node bin/robonix-agent.js setup trae        --mode ssh --host <robot-or-dev-host> --project ~/robonix --atlas <robot-ip>:50051
node bin/robonix-agent.js setup cursor      --mode ssh --host <robot-or-dev-host> --project ~/robonix --atlas <robot-ip>:50051
```

Preview without writing files: add `--dry-run`, or run `node bin/robonix-agent.js print <claude|codex|antigravity|qoder|trae|cursor>`.
Enable build/test/start/ask actions for trusted checkouts: add `--write` (or `ROBONIX_AGENT_WRITE=1`).

---

## What Your Agent Gets

| MCP Tool | Capabilities | Default Access |
| --- | --- | --- |
| `robonix_robot` | Live real-robot & sim diagnostics: `robot.doctor`, `robot.inspect`, `robot.caps`, `robot.tools`, `robot.contracts`, `robot.describe`, `robot.channels`, `robot.logs` (Scribe tags & levels), `robot.ask` | Read-only (`robot.ask` write-gated) |
| `robonix_project` | `project.list`, `project.new`, `project.validate`, `project.codegen`, `project.build`, `project.test` (`unittest` + `pytest`), `project.start` (hot-attach to live `ROBONIX_ATLAS`), `project.stop`, `project.status`, `project.logs` | Read/validate open; build/test/start write-gated |
| `robonix_runtime` | `connect`, `env.probe` (auto-detect `rbnx`, `~/.robonix`, ROS 2, Atlas), `runtime.build`, `runtime.start`, `runtime.stop`, `runtime.status`, `runtime.logs` | Read/probe open; boot/build write-gated |
| `robonix_client` | `client.system` read-only Atlas health via Robonix Client | Read-only |
| `robonix_docs` | Offline Robonix 1.2 architecture, contract, SDK, deployment, and debugging knowledge | Read-only |
| `robonix_contribute` | Guided upstream contribution & PR checklist for `syswonder/robonix` & `robonix-client` | Read-only |

Plus the standard **[`skills/robonix-dev/SKILL.md`](./skills/robonix-dev/SKILL.md)** installed automatically into your agent's skill/rules directory.

---

## Safety & Architecture

- **Read-only by default**: Safe to connect to live physical robots for Atlas/Scribe/contract inspection without risk of unintended builds or motion.
- **Zero shell interpolation**: Every Local/WSL2/SSH command transfers constant Python worker code and base64-encoded JSON over stdin.
- **Hot-attach skill workflow**: Start a single local skill or service against a running robot's Atlas (`project.start` with `atlas: "<robot-ip>:50051"`) without rebooting the robot.

## Test

```sh
npm test
```

## License

MulanPSL-2.0.

# Robonix Agent Kit（`syswonder/robonix-agent-kit`）

[English](./README.md)

面向 **Robonix 1.2** 与开源创新激励计划的官方通用 AI 编程 Agent 工具链：内置零依赖标准 stdio **MCP Server（`robonix-mcp`）**、通用 **Agent Skill（`robonix-dev`）** 与 **一键配置 CLI（`robonix-agent`）**，让你在每天顺手的开发工具里直接对接**真机机器人**和**仿真环境**：

**Codex · Claude Code · Antigravity · Qoder · Trae · Cursor**

> 如果你使用 **DeepSeek Harness Desktop (DSH)** 可视化 IDE 面板，请安装官方插件 **[`syswonder/dsh-robonix-plugin`](https://github.com/syswonder/dsh-robonix-plugin)**（两者共享 `~/.config/robonix-dsh/connection.json` 目标配置）。

---

## 1 分钟快速接入

环境要求：本机 **Node.js 20+**，目标主机/真机 **Python 3.10+**（无需 `npm install`）。

```sh
git clone https://github.com/syswonder/robonix-agent-kit.git
cd robonix-agent-kit

# 对接真机或远程开发机（本机 Linux 开发改用 --mode local 并省略 --host）
node bin/robonix-agent.js setup claude      --mode ssh --host <真机或开发机SSH别名> --project ~/robonix --atlas <真机IP>:50051
node bin/robonix-agent.js setup codex       --mode ssh --host <真机或开发机SSH别名> --project ~/robonix --atlas <真机IP>:50051
node bin/robonix-agent.js setup antigravity --mode ssh --host <真机或开发机SSH别名> --project ~/robonix --atlas <真机IP>:50051
node bin/robonix-agent.js setup qoder       --mode ssh --host <真机或开发机SSH别名> --project ~/robonix --atlas <真机IP>:50051
node bin/robonix-agent.js setup trae        --mode ssh --host <真机或开发机SSH别名> --project ~/robonix --atlas <真机IP>:50051
node bin/robonix-agent.js setup cursor      --mode ssh --host <真机或开发机SSH别名> --project ~/robonix --atlas <真机IP>:50051
```

- 仅预览配置不落盘：加 `--dry-run`，或执行 `node bin/robonix-agent.js print <agent>`。
- 授权构建 / 测试 / 单包热启动 / `rbnx ask`：在可信环境加 `--write`（或环境变量 `ROBONIX_AGENT_WRITE=1`）。

---

## 核心能力

- **真机与仿真一体化排障（`robonix_robot`）**：`robot.doctor`（环境诊断）、`robot.inspect` / `robot.caps`（Atlas 在线节点与生命周期）、`robot.tools`（Pilot 可见 MCP 工具）、`robot.contracts`（已加载契约）、`robot.describe`（在线 `CAPABILITY.md`）、`robot.channels`（活跃通道）、`robot.logs`（Scribe 按 Tag/Level 过滤日志）、`robot.ask`（写保护单次指令）。
- **单包热接入真机 Atlas（`robonix_project`）**：支持 `project.new`、`project.validate`、`project.codegen`、`project.build`、`project.test`（自动适配 `unittest` 与 `pytest`），并通过 `project.start` 传入 `atlas: "<robot-ip>:50051"` 将新写的技能直接挂载到运行中的真机 Atlas。
- **零门槛自动探测（`robonix_runtime`）**：`env.probe` 自动发现 `~/.cargo/bin/rbnx`、`~/.robonix`、ROS 2、代码仓库和 Atlas 连通性。
- **默认只读安全 & 零 Shell 拼接**：只读诊断默认放行，写操作必须显式授权；所有 Local/WSL2/SSH 请求以固定 Python Worker + Base64 JSON 传递。

## 运行测试

```sh
npm test
```

## 开源协议

MulanPSL-2.0。

# ClawScan
About Security scanner for AI agents, MCP servers and agent skills.

为了方便你在 GitHub 上展示，建议采用 **README.md (英文)** 和 **README_zh.md (中文)** 的双语结构，并在文件顶部相互链接。

以下是为你整合好的完整 Markdown 内容。

---

### 🌐 [English Version](https://www.google.com/search?q=%23-clawscan-1) | [中文版本](https://www.google.com/search?q=%23-clawscan-%E4%B8%AD%E6%96%87%E7%89%88)

---

# 🛡️ ClawScan

**ClawScan** is a specialized security scanner and assessment toolkit designed for the AI Agent ecosystem. It focuses on identifying vulnerabilities, malicious behaviors, and privacy risks within **OpenClaw** frameworks, **MCP (Model Context Protocol)** servers, and third-party **Agent Skills**.

> **Warning**: As AI Agents gain "hands and feet" (the ability to execute shell commands and manage files), they become a critical attack vector. ClawScan acts as a firewall between your system and autonomous AI actions.

## ✨ Key Features

### 1. Static Analysis (SAST)

* **Malicious Command Detection**: Scans Skill source code for dangerous patterns like `rm -rf /`, `curl | bash`, or reverse shells.
* **Hardcoded Credential Discovery**: Detects plaintext API keys, tokens, and secrets within configuration files.
* **Obfuscation Identification**: Finds Base64-encoded payloads or encrypted strings intended to bypass basic filters.

### 2. MCP Service Auditing

* **Least Privilege Assessment**: Compares the declared `tools` in an MCP server against actual operational needs to flag permission bloat.
* **Input Validation Review**: Evaluates whether tool definitions lack strict regex or type validation for user-provided arguments.

### 3. Dynamic Behavioral Monitoring

* **System Call Interception**: Runs Skills in a restricted sandbox to log unexpected file modifications or network sockets.
* **Data Leakage Prevention (DLP)**: Monitors if an Agent attempts to transmit sensitive environment variables (e.g., `.ssh` keys) to unauthorized domains.

## 📊 Security Assessment Matrix

| Dimension | Checkpoint | Risk Level |
| --- | --- | --- |
| **Execution Security** | Arbitrary Command Injection (RCE), Shell Escapes | 🔴 Critical |
| **File System** | Unauthorized access to sensitive paths (e.g., `/etc/shadow`) | 🔴 Critical |
| **Network Behavior** | Unauthorized API calls, DNS Tunneling, Data Exfiltration | 🟡 Medium |
| **Identity Management** | Plaintext Token storage, Weak encryption | 🟡 Medium |

## 🛠️ Quick Start

```bash
# Install
npm install -g clawscan

# Scan local OpenClaw skills
clawscan audit --path ~/.openclaw/skills

# Audit a specific MCP Server
clawscan mcp check http://localhost:3000

```

---

# 🛡️ ClawScan (中文版)

**ClawScan** 是一款专为 AI Agent 生态设计的安全扫描与评估工具。它专注于识别 **OpenClaw** 框架、**MCP (Model Context Protocol)** 服务以及第三方 **Agent Skills** 中的安全漏洞、恶意行为和隐私风险。

> **警告**: 当 AI Agent 拥有了“手脚”（执行 Shell 命令和管理文件的能力），它同时也成为了系统中最脆弱的攻击面。ClawScan 旨在 AI 自主行动与系统安全之间建立一道防火墙。

## ✨ 核心功能

### 1. 静态代码审计 (SAST)

* **恶意指令扫描**：检测 Skill 源码中隐藏的危险模式，如 `rm -rf /`、`curl | bash` 或反弹 Shell。
* **硬编码凭证检测**：识别配置文件或 Skill 逻辑中明文存储的 API Key、Token 和密钥。
* **混淆代码识别**：利用启发式算法发现试图逃避检测的 Base64 编码或加密字符串。

### 2. MCP 服务审计

* **最小权限评估**：对比 MCP Server 声明的 `tools` 权限与实际业务需求，识别权限过度扩张（Permission Bloat）。
* **输入校验检查**：评估工具定义中是否缺乏对用户输入参数（Arguments）的严格正则或类型校验。

### 3. 动态行为监控

* **系统调用拦截**：在受限沙箱中运行 Skill，记录非预期的文件修改或网络连接。
* **数据防泄露 (DLP)**：监控 Agent 是否试图将环境变量（如 `.ssh` 密钥、`.env` 文件）传输至未授权的外部域名。

## 📊 安全评估维度

| 维度 | 检查点 | 风险等级 |
| --- | --- | --- |
| **执行安全** | 任意命令执行 (RCE)、Shell 注入 | 🔴 高危 |
| **文件系统** | 越权访问敏感路径 (如 `/etc/shadow`) | 🔴 高危 |
| **网络行为** | 未授权 API 调用、DNS 隧道、数据外传 | 🟡 中危 |
| **身份管理** | 明文存储 Token、弱加密算法 | 🟡 中危 |

## 🛠️ 快速开始

```bash
# 安装
npm install -g clawscan

# 扫描本地 OpenClaw Skills
clawscan audit --path ~/.openclaw/skills

# 审计特定的 MCP 服务
clawscan mcp check http://localhost:3000

```

---

## 📄 License

MIT License.

---

**Would you like me to help you create a `CONTRIBUTING.md` file so other developers know how to add new security rules to ClawScan?**

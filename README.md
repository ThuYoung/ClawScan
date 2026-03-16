<div align="center">
  <h1>ClawScan 🦞</h1>
  <p><b>Security scanner for AI agents, MCP servers, and agent skills.</b></p>
  <p>
    <a href="#-english">English</a> | <a href="#-中文版">简体中文</a>
  </p>
</div>

<p align="center">
  <img src="https://img.shields.io/badge/FULLY%20ASYNC-E3B544?style=for-the-badge&logoColor=white" />
  <img src="https://img.shields.io/badge/SECURITY%20AUDIT-2374BB?style=for-the-badge&logoColor=white" />
  <img src="https://img.shields.io/badge/MCP%20SUPPORTED-67BD45?style=for-the-badge&logoColor=white" />
  <img src="https://img.shields.io/badge/AUTO%20DETECTION-EE8449?style=for-the-badge&logoColor=white" />
</p>

<p align="center">
  <img src="https://img.shields.io/badge/OpenClaw-Framework-lightgrey?style=flat-square" />
  <img src="https://img.shields.io/badge/Skills-Scanner-purple?style=flat-square" />
  <img src="https://img.shields.io/badge/License-Apache--2.0-green?style=flat-square" />
</p>

---

## 🌐 English

### Introduction
**ClawScan** is a cutting-edge security evaluation tool designed for the AI Agent era. It specializes in auditing **OpenClaw** frameworks, **MCP (Model Context Protocol)** servers, and **Agent Skills** to ensure that "agents with hands" don't compromise your system.

### ✨ Core Capabilities
* **Static Analysis (SAST):** Scans skill source code for `rm -rf`, reverse shells, and obfuscated backdoors.
* **Permission Profiling:** Evaluates if an MCP server is requesting excessive privileges (Over-permissioning).
* **Data Leakage Prevention:** Detects if an agent attempts to exfiltrate `.env`, `.ssh`, or private keys.

### 📊 Security Matrix
| Category | Threat Type | Severity |
| :--- | :--- | :--- |
| **Execution** | Shell Injection / RCE | 🔴 Critical |
| **Privacy** | Sensitive File Access | 🔴 Critical |
| **Network** | Unauthorized Data Exfiltration | 🟡 Medium |

---

## 🛡️ 中文版

### 项目简介
**ClawScan** 是一款专为 AI Agent 时代打造的安全评估工具。它专注于审计 **OpenClaw** 框架、**MCP (Model Context Protocol)** 服务以及 **Agent Skills**，确保那些“拥有系统权限”的智能体不会对你的主机造成威胁。

### ✨ 核心功能
* **静态代码审计 (SAST)：** 扫描 Skill 源码中的 `rm -rf`、反弹 Shell 以及隐蔽的后门代码。
* **权限画像评估：** 识别 MCP 服务是否申请了超出业务范围的过度权限。
* **隐私防泄露：** 监测 Agent 是否试图读取并外传 `.env`、`.ssh` 或私钥等敏感文件。

### 📊 安全评估维度
| 维度 | 威胁类型 | 风险等级 |
| :--- | :--- | :--- |
| **执行安全** | Shell 注入 / 远程命令执行 | 🔴 高危 |
| **隐私保护** | 敏感文件非法访问 | 🔴 高危 |
| **网络行为** | 未经授权的数据外传 | 🟡 中危 |

---

## 🚀 Quick Start / 快速开始

```bash
# Install ClawScan
npm install -g clawscan

# Scan your skills directory / 扫描 Skill 目录
clawscan audit ./path/to/your/skills

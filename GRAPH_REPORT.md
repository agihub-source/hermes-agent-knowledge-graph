# Hermes Agent: Self-Improving AI Agent

**GitHub**: https://github.com/NousResearch/hermes-agent
**文档**: https://hermes-agent.nousresearch.com
**作者**: NousResearch
**生成时间**: 2026-04-09

---

## 摘要

Hermes Agent 是一个**自我改进的 AI Agent**，由 NousResearch 开发。核心特点是内置学习循环——从经验中创建技能，在使用中改进，持久化知识，搜索历史对话，构建用户模型。支持 13+ 消息平台，200+ 模型，可在 $5 VPS 或集群上运行。

---

## 知识图谱摘要

- **节点**: 36
- **边**: 41
- **社区**: 6

---

## God Nodes (最高度数节点)

| 节点 | 度数 | 类型 |
|------|------|------|
| Hermes Agent | 18 | 系统 |
| agent/ | 14 | 模块 |
| hermes_cli | 12 | 模块 |
| gateway/ | 10 | 模块 |
| MemoryManager | 8 | 类 |

---

## 核心架构

```
┌─────────────────────────────────────────────────────┐
│                    Hermes Agent                      │
│  ┌─────────────────────────────────────────────┐   │
│  │            Self-Improvement Loop             │   │
│  │  Learn → Create Skills → Improve → Persist   │   │
│  └─────────────────────────────────────────────┘   │
└─────────────────────────────────────────────────────┘
                          │
          ┌───────────────┼───────────────┐
          ▼               ▼               ▼
┌─────────────┐  ┌─────────────┐  ┌─────────────┐
│  hermes_cli │  │   agent/    │  │   gateway/  │
│  CLI 接口   │  │  Agent 核心 │  │  消息网关   │
└─────────────┘  └─────────────┘  └─────────────┘
          │               │               │
          │               ▼               ▼
          │    ┌──────────────────────────────────┐
          │    │         13+ Platforms            │
          │    │ Telegram, Discord, Slack, 飞书... │
          │    └──────────────────────────────────┘
          │
          ▼
┌─────────────────────────────────────────────────────┐
│              200+ Models via OpenRouter              │
│  Nous Portal, OpenAI, Anthropic, Custom Endpoint    │
└─────────────────────────────────────────────────────┘
```

---

## 社区 (Communities)

### 🔵 Core Architecture

**核心架构**

| 组件 | 说明 |
|------|------|
| Hermes Agent | 主系统 |
| hermes_cli | CLI 接口 |
| agent/ | Agent 核心 |
| Self-Improvement Loop | 自我改进循环 |
| Multi-Model Support | 多模型支持 |

---

### 🟢 Agent Components

**Agent 组件**

| 组件 | 说明 |
|------|------|
| MemoryManager | 记忆管理 |
| ContextCompressor | 上下文压缩 |
| SkillUtils | 技能工具 |
| CredentialPool | 凭证池 |
| PromptBuilder | 提示构建 |
| AuxiliaryClient | 辅助客户端 |

---

### 🟠 Messaging Gateway

**消息网关**

| 组件 | 说明 |
|------|------|
| GatewayRunner | 网关运行器 |
| SessionManager | 会话管理 |
| CronScheduler | 定时任务 |

---

### 🟣 Message Platforms

**13+ 消息平台**

| 平台 | 适配器 |
|------|--------|
| Telegram | TelegramAdapter |
| Discord | DiscordAdapter |
| Slack | SlackAdapter |
| WhatsApp | WhatsAppAdapter |
| Signal | SignalAdapter |
| 飞书 | FeishuAdapter |
| 钉钉 | DingTalkAdapter |
| 企业微信 | WeComAdapter |
| Matrix | MatrixAdapter |
| Mattermost | MattermostAdapter |
| Email | EmailAdapter |
| SMS | SMSAdapter |
| Home Assistant | HomeAssistantAdapter |

---

### 🔴 Model Providers

**模型提供者**

| Provider | 说明 |
|----------|------|
| OpenRouter | 200+ 模型聚合 |
| Nous Portal | Nous 官方门户 |
| Custom Endpoint | 自定义端点 (百炼等) |

---

### 🟡 Tool System

**工具系统**

| 工具 | 说明 |
|------|------|
| BashTool | Shell 命令执行 |
| ReadTool | 文件读取 |
| WriteTool | 文件写入 |
| WebTool | Web 搜索 |
| TavilySearch | Tavily API |

---

## 关键关系

| 源 | 关系 | 目标 |
|----|------|------|
| Hermes Agent | enables | Self-Improvement Loop |
| agent/ | uses | MemoryManager |
| agent/ | uses | ContextCompressor |
| gateway/ | connects | 13+ Platforms |
| Self-Improvement | triggers | Skill Auto-Creation |
| Multi-Model | via | OpenRouter |

---

## 核心特性

### 1. 自我改进循环

```
1. Learn from experience
2. Create skills from patterns
3. Improve skills during use
4. Persist knowledge across sessions
5. Build user model over time
```

### 2. 多平台支持

- 单一 Gateway 进程连接所有平台
- 跨平台对话连续性
- 语音备忘录转录

### 3. 定时任务

- 内置 Cron 调度器
- 自然语言定义任务
- 任意平台交付

### 4. 技能系统

- 自动创建技能
- 使用中改进
- 跨会话持久化

---

## 使用命令

### CLI 命令

| 命令 | 说明 |
|------|------|
| `hermes` | 启动 CLI |
| `hermes chat` | CLI 聊天 |
| `hermes gateway start` | 启动 Gateway |
| `hermes gateway status` | 查看 Gateway 状态 |
| `hermes model` | 切换模型 |
| `hermes status` | 查看状态 |

### 消息平台命令

| 命令 | 说明 |
|------|------|
| `/new` | 新会话 |
| `/sethome` | 设置 home channel |
| `/status` | 显示状态 |
| `/model [model]` | 切换模型 |
| `/usage` | Token 使用量 |
| `/cron add` | 添加定时任务 |
| `/skills` | 技能管理 |
| `/yolo` | 跳过审批 |

---

## 配置文件

| 文件 | 说明 |
|------|------|
| `~/.hermes/.env` | 环境变量 |
| `~/.hermes/config.yaml` | 主配置 |
| `~/.hermes/auth.json` | 认证信息 |
| `~/.hermes/sessions/` | 会话存储 |

---

## 与 OpenClaw 对比

| 特性 | Hermes Agent | OpenClaw |
|------|--------------|----------|
| **自我改进** | ✅ 内置循环 | ❌ 无 |
| **技能自动创建** | ✅ | ❌ |
| **多平台** | ✅ 13+ | ⚠️ 需插件 |
| **定时任务** | ✅ 内置 | ⚠️ 外部 cron |
| **记忆系统** | ✅ 完整 | ⚠️ 基础 |
| **子代理** | ✅ | ❌ |
| **模型支持** | ✅ 200+ | ⚠️ 有限 |
| **微信个人号** | ❌ | ✅ |

---

## 参考文档

- 官网: https://hermes-agent.nousresearch.com
- GitHub: https://github.com/NousResearch/hermes-agent
- Discord: https://discord.gg/NousResearch

---

*Generated by knowledge graph analysis*
# 从零到一：myclaw 是如何一行一行写出来的

> 一个跨平台个人 AI 助手的诞生记——架构设计、核心原理与实现细节全解析

---

## 前言

大家好，我是 baoliang，一个在深圳南山写代码的开发者。今天想跟大家分享我的开源项目 **myclaw**——一个基于 Go 语言的个人 AI 助手，它可以运行在任何操作系统、任何平台上，通过 Telegram、飞书、企业微信、WhatsApp 甚至浏览器 WebUI 与你对话。

项目地址：`github.com/stellarlinkco/myclaw`

这篇文章不是一个使用教程，而是一篇**创建过程的复盘**——我会带你从第一行代码开始，讲清楚每一个模块为什么这样设计、怎样一步步搭建起来的。

---

## 一、起点：一个想法

我一直想要一个**真正属于自己的 AI 助手**——不是在网页上聊天，而是能嵌入到我日常使用的各种通讯工具中，能定时执行任务，能记住上下文，还能通过简单的文件编辑来扩展能力。

核心需求很明确：
1. **多渠道接入**：我用 Telegram、飞书、企业微信，都要能用
2. **记忆能力**：跨会话记住重要信息
3. **定时任务**：自动执行一些周期性工作
4. **可扩展**：不改代码就能增加新能力
5. **轻量部署**：单个二进制文件或 Docker 即可运行

带着这些需求，我选择了 Go 语言，因为它天然适合这类并发服务——goroutine 和 channel 就是为消息传递而生的。

---

## 二、技术选型：站在巨人肩膀上

### 核心框架：agentsdk-go

myclaw 的 AI 能力构建在 `agentsdk-go`（`github.com/cexll/agentsdk-go`）之上。这是一个实现了 **ReAct 循环**（Reason + Act）的 Agent 运行时框架，支持 Anthropic 和 OpenAI 模型。

为什么选它？因为它把 Agent 的核心逻辑——思考、调用工具、观察结果、再思考——封装得很干净，我只需要关注上层的编排和渠道对接。

### 关键依赖一览

```go
// go.mod 核心依赖
github.com/cexll/agentsdk-go v0.9.1        // Agent 运行时
github.com/spf13/cobra v1.10.2              // CLI 框架
github.com/go-telegram-bot-api/telegram-bot-api/v5  // Telegram
go.mau.fi/whatsmeow                         // WhatsApp（纯 Go）
github.com/coder/websocket v1.8.14          // WebSocket
github.com/robfig/cron/v3 v3.0.1            // 定时任务
modernc.org/sqlite                           // 纯 Go SQLite（无 CGO）
```

这里有一个重要的选择：WhatsApp 的库 `whatsmeow` 配合 `modernc.org/sqlite`——这是**纯 Go 实现的 SQLite**，不依赖 CGO。这意味着我可以轻松交叉编译到任何平台，一个 `make package-all` 就能生成 darwin/arm64、linux/amd64、linux/arm64 三个平台的二进制文件。

---

## 三、项目结构：清晰的分层

```
myclaw/
├── cmd/myclaw/main.go          # 入口：CLI 命令定义
├── internal/
│   ├── bus/                     # 消息总线
│   │   ├── bus.go               # MessageBus 核心实现
│   │   └── events.go            # 消息结构体定义
│   ├── channel/                 # 渠道实现
│   │   ├── base.go              # Channel 接口 + 基类
│   │   ├── manager.go           # 渠道管理器
│   │   ├── telegram.go          # Telegram 渠道
│   │   ├── feishu.go            # 飞书渠道
│   │   ├── wecom.go             # 企业微信渠道
│   │   ├── whatsapp.go          # WhatsApp 渠道
│   │   └── webui.go             # Web UI 渠道
│   ├── config/                  # 配置管理
│   ├── cron/                    # 定时任务
│   ├── gateway/                 # 网关编排器
│   ├── heartbeat/               # 心跳服务
│   ├── memory/                  # 记忆系统
│   └── skills/                  # 技能加载器
├── workspace/                   # 默认工作区（提示词、技能）
├── Makefile                     # 构建自动化
├── Dockerfile                   # 容器化
└── docker-compose.yml           # 编排部署
```

所有业务代码都在 `internal/` 下，这是 Go 的惯例——表示这些包不对外暴露，只供项目内部使用。

---

## 四、第一行代码：入口与 CLI

一切从 `cmd/myclaw/main.go` 开始。我用 `cobra` 构建了命令行界面：

```go
// 核心命令
myclaw agent             // 交互式 REPL 模式
myclaw agent -m "问题"   // 单次问答模式
myclaw gateway           // 启动完整网关服务
myclaw onboard           // 初始化配置和工作区
myclaw status            // 查看系统状态
myclaw skills list       // 查看已加载的技能
```

**设计原则**：CLI 是用户的第一个接触点，必须简洁。`agent` 命令用于开发调试，`gateway` 才是生产模式。

入口做了几件关键的事：

1. **加载配置**：从 `~/.myclaw/config.json` 读取，环境变量可以覆盖
2. **构建系统提示词**：拼接 `AGENTS.md`（行为指南）+ `SOUL.md`（个性设定）+ 记忆上下文
3. **加载技能**：从 `SKILL.md` 文件中读取技能定义
4. **创建运行时**：实例化 `agentsdk-go` 的 `api.Runtime`

```go
// Runtime 接口抽象——为了可测试性
type Runtime interface {
    Run(ctx context.Context, req api.Request) (*api.Response, error)
    Close()
}
```

这个 `Runtime` 接口是我早期就做出的一个决定：**不直接依赖具体实现，而是面向接口编程**。这样在写测试时可以轻松 mock 掉整个 AI 运行时。

---

## 五、核心枢纽：消息总线（Message Bus）

这是整个系统最关键的设计决策。

### 为什么需要消息总线？

如果没有消息总线，每个渠道都要直接调用 Agent 运行时，再把结果发回去。这样渠道和运行时就紧耦合了，加一个新渠道就要改运行时的代码。

我的做法是引入一个中间层：

```go
type MessageBus struct {
    Inbound  chan InboundMessage    // 所有渠道的消息汇入这里
    Outbound chan OutboundMessage   // AI 的回复从这里分发出去

    mu   sync.RWMutex
    subs map[string][]func(OutboundMessage)  // 订阅者按渠道名注册
}
```

**工作流程**：

```
Telegram ──┐                          ┌── Telegram
飞书     ──┤── Inbound ── Agent ── Outbound ──┤── 飞书
企微     ──┤     (chan)   Runtime   (chan)     ├── 企微
WhatsApp ──┤                                  ├── WhatsApp
WebUI    ──┘                                  └── WebUI
```

每个渠道只需要做两件事：
1. 收到用户消息 → 放入 `Inbound` channel
2. 注册一个回调函数，当 `Outbound` 有属于自己的消息时被调用

消息结构体支持多模态：

```go
type InboundMessage struct {
    Channel       string
    SenderID      string
    ChatID        string
    Content       string
    ContentBlocks []ContentBlock  // 图片、文档等
    Timestamp     time.Time
    Metadata      map[string]string
}
```

`SessionKey()` 方法返回 `channel:chatID`，确保不同聊天会话的上下文互相隔离。

**为什么用 buffered channel？** 默认 buffer 大小 100。这样即使 Agent 处理慢，渠道也不会被阻塞。如果缓冲区满了（极端情况），发送方会阻塞，形成自然的背压（backpressure）。

---

## 六、渠道实现：统一接口，各自精彩

### 接口设计

所有渠道都实现同一个接口：

```go
type Channel interface {
    Name() string
    Start(ctx context.Context) error
    Stop() error
    Send(msg bus.OutboundMessage) error
}
```

加上一个 `BaseChannel` 基类，提供公共功能（名称、总线引用、白名单检查）。

### Telegram：最简单的起点

Telegram 是我第一个实现的渠道，也是最简单的——使用 `telegram-bot-api` 库做长轮询（long polling）：

- 支持文本、图片（下载后 base64 编码）、文档
- 回复时自动分块（4000 字符限制）
- 支持 HTTP 代理（方便国内使用）

### 飞书（Feishu/Lark）：Webhook 模式

飞书走的是 Webhook 回调模式，需要启动一个 HTTP 服务器：

- 实现了 `tenant_access_token` 的缓存和自动刷新
- 支持加密消息和签名验证
- 图片通过飞书开放平台 API 下载，10MB 大小限制

### 企业微信（WeCom）：最复杂的加密

企业微信是实现难度最大的渠道，因为它要求完整的加解密流程：

- **AES-256-CBC 加密/解密**：从零实现，包含 PKCS7 填充
- **SHA-1 签名验证**：回调认证
- **消息去重缓存**：5 分钟 TTL，防止重放攻击
- **回复 URL 缓存**：1 小时 TTL，用于响应路由
- **指数退避重试**：网络不稳定时自动重试

这部分代码量最大，但也是最有成就感的——完全按照企微的安全规范从头实现，没有依赖第三方封装库。

### WhatsApp：纯 Go 的挑战

WhatsApp 使用 `whatsmeow` 库（非官方 WhatsApp Web API）：

- 设备信息存储在 SQLite 中（`modernc.org/sqlite`，纯 Go）
- 首次登录需要扫描终端中显示的二维码（`qrterminal` 库）
- 支持图片消息，MIME 类型自动检测

选择纯 Go SQLite 的原因：**零 CGO 依赖 = 完美的交叉编译**。一次 `make package-all` 就能产出三个平台的二进制文件。

### WebUI：嵌入式前端

最后是 Web UI，使用 Go 1.16+ 的 `go:embed` 特性：

```go
//go:embed static
var staticFiles embed.FS
```

HTML/CSS/JS 被编译进二进制文件，无需额外部署静态资源。WebSocket 提供实时通信，支持暗色模式和响应式设计。

### 渠道管理器

`ChannelManager` 负责注册和管理所有渠道：

- 构造时根据配置注册已启用的渠道
- 每个渠道自动订阅总线的出站消息
- `StartAll()` 并发启动所有渠道（用 `WaitGroup` + 错误收集）
- `StopAll()` 顺序关闭，某个失败不影响其他

---

## 七、网关：编排一切

`Gateway` 是生产模式的核心，它把所有组件编排在一起：

```go
type Gateway struct {
    cfg      *config.Config
    bus      *bus.MessageBus
    runtime  Runtime
    channels *channel.ChannelManager
    cron     *cron.Service
    hb       *heartbeat.Service
    mem      *memory.MemoryStore
}
```

`Gateway.Run(ctx)` 的启动流程：

1. 创建 Agent 运行时（`DefaultRuntimeFactory`）
2. 初始化消息总线（buffer 大小 100）
3. 创建渠道管理器，注册所有已启用的渠道
4. 启动定时任务服务和心跳服务
5. 在 goroutine 中启动 `bus.DispatchOutbound(ctx)`——出站消息分发
6. 启动 `processLoop(ctx)`——主事件循环
7. 监听 OS 信号（SIGINT/SIGTERM）优雅关闭

**主事件循环** `processLoop` 非常简洁：

```
for {
    select {
    case msg := <-bus.Inbound:
        response := runAgent(msg.Content, msg.ContentBlocks)
        bus.Outbound <- OutboundMessage{
            Channel: msg.Channel,
            ChatID:  msg.ChatID,
            Content: response,
        }
    case <-ctx.Done():
        return
    }
}
```

从入站 channel 读取消息 → 调用 Agent → 把结果放入出站 channel。渠道无关，逻辑清晰。

---

## 八、记忆系统：让 AI 记住你

这是 myclaw 区别于简单聊天机器人的关键特性。

### 双层架构

```
memory/
├── MEMORY.md              # 长期记忆：持久化的重要信息
├── 2026-03-05.md          # 今日日志
├── 2026-03-04.md          # 昨日日志
└── ...                    # 更多历史日志
```

1. **长期记忆**（`MEMORY.md`）：存储跨会话的重要事实，整体读写
2. **每日日志**（`YYYY-MM-DD.md`）：追加写入（append-only），按日期分文件

### 上下文注入

每次 Agent 调用时，系统提示词会自动包含记忆上下文：

```go
func (m *MemoryStore) GetMemoryContext() string {
    // 读取长期记忆
    longTerm := m.ReadLongTerm()
    // 读取最近 7 天日志
    recent := m.GetRecentMemories(7)
    // 组装成格式化文本
    return fmt.Sprintf("# Long-term Memory\n%s\n\n# Recent Journal\n%s", longTerm, recent)
}
```

**为什么用文件而不是数据库？** 因为 Markdown 文件是人类可读可编辑的。你可以直接打开 `MEMORY.md`，手动修改 AI 的记忆。简单、透明、可控。

---

## 九、定时任务：三种调度模式

`internal/cron/` 实现了灵活的定时任务系统：

### 三种调度类型

| 类型 | 说明 | 示例 |
|------|------|------|
| `cron` | 标准 cron 表达式 | `0 9 * * *`（每天 9 点） |
| `every` | 间隔执行（毫秒） | `3600000`（每小时） |
| `at` | 一次性定时（Unix 时间戳） | `1709654400000` |

### 持久化

任务定义保存为 JSON 文件，服务重启后自动恢复。一次性任务（`at` 类型）执行后自动删除。

### 工作原理

```go
func (s *Service) Start(ctx context.Context) {
    s.loadJobs()                    // 从 JSON 文件加载
    s.scheduler = cron.New()        // robfig/cron 调度器
    // 注册 cron 类型任务到调度器
    // 启动 tickLoop 处理 every 和 at 类型
    go s.tickLoop(ctx)              // 每秒检查一次
}
```

任务执行时调用 `OnJob` 回调——网关将其设置为调用 Agent 运行时，这意味着定时任务可以让 AI 做任何事。

---

## 十、心跳：用 Markdown 定义自主行为

这是我最喜欢的设计之一：

```go
// 每 30 分钟触发一次
// 读取 HEARTBEAT.md 的内容作为提示词发送给 Agent
```

用户只需编辑 `workspace/HEARTBEAT.md`，就能定义 AI 的自主行为。比如：

```markdown
检查我的服务器状态，如果有异常就通过 Telegram 通知我。
顺便看看今天有没有什么重要的日程提醒。
```

**没有硬编码的后台逻辑**——一切都是通过提示词驱动的。改文件就改行为，零代码。

---

## 十一、技能系统：YAML + Markdown = 无限扩展

技能是 myclaw 的扩展机制。每个技能就是一个目录下的 `SKILL.md` 文件：

```markdown
---
name: weather-check
description: 查询天气信息
keywords:
  - 天气
  - weather
  - 温度
---

你是一个天气查询助手。当用户询问天气时，使用相关工具查询并返回结果。
请用简洁友好的语言回复。
```

YAML frontmatter 定义元数据（名称、描述、关键词），Markdown 正文定义技能的提示词。关键词用于自动匹配——当用户输入包含关键词时，对应技能会被激活。

**为什么不用代码定义技能？** 因为大多数"技能"本质上是**提示词工程**。用 Markdown 文件定义，任何人都能创建和分享技能，不需要写 Go 代码。

---

## 十二、配置：分层覆盖

配置采用三层覆盖策略：

```
默认值 → config.json → 环境变量
```

```json
{
  "agent": {
    "model": "claude-sonnet-4-5-20250929",
    "maxTokens": 8192,
    "temperature": 0.7,
    "maxToolIterations": 20
  },
  "provider": {
    "type": "anthropic",
    "apiKey": "sk-..."
  },
  "channels": {
    "telegram": { "enabled": true, "token": "..." },
    "feishu": { "enabled": false },
    "wecom": { "enabled": false },
    "whatsapp": { "enabled": false },
    "webui": { "enabled": true }
  }
}
```

环境变量优先级链：`MYCLAW_API_KEY` > `ANTHROPIC_API_KEY` > `ANTHROPIC_AUTH_TOKEN`

这样设计的好处：本地开发用 JSON 文件方便调试，生产环境用环境变量注入敏感信息（API Key 等），两者互不干扰。

---

## 十三、部署：三种方式

### 1. 本地二进制

```bash
make build          # 编译
make setup          # 交互式配置
./myclaw gateway    # 启动
```

### 2. Docker

```dockerfile
FROM golang:1.24-alpine AS builder
RUN go build -trimpath -ldflags="-s -w" -o myclaw ./cmd/myclaw

FROM alpine:latest
COPY --from=builder /app/myclaw /usr/local/bin/
CMD ["myclaw", "gateway"]
```

### 3. Docker Compose（推荐生产使用）

```yaml
services:
  myclaw:
    build: .
    ports:
      - "18790:18790"   # WebUI / Gateway
      - "9876:9876"     # 飞书 Webhook
      - "9886:9886"     # 企微回调
    volumes:
      - ~/.myclaw:/root/.myclaw
```

可选启用 `cloudflared` 隧道，免去公网端口映射的麻烦。

---

## 十四、可测试性：接口驱动的设计

从第一天起我就坚持的原则：**每个外部依赖都有对应的接口**。

- `Runtime` 接口 → mock 掉整个 AI 运行时
- `TelegramBot` 接口 → mock Telegram API
- 每个渠道都有 `_test.go` 文件
- `signalChan` 字段允许在测试中注入 OS 信号

```bash
make test           # 运行所有测试
make test-race      # 竞态检测
make test-cover     # 覆盖率报告
```

---

## 十五、回顾与思考

### 最满意的设计

1. **消息总线**：一个简单的 pub/sub 模式，彻底解耦了 Agent 和渠道
2. **文件即配置**：AGENTS.md、SOUL.md、MEMORY.md、HEARTBEAT.md、SKILL.md——全是 Markdown，人类友好
3. **纯 Go 无 CGO**：零外部依赖，完美交叉编译

### 踩过的坑

1. **企微加密**：AES-256-CBC + PKCS7 调试了很久，官方文档的示例和实际行为有出入
2. **WhatsApp 设备状态**：`whatsmeow` 的设备存储需要 SQLite，选择纯 Go 实现避免了 CGO 的坑
3. **SDK 文本丢失**：发现 agentsdk-go 在存在 ContentBlocks 时会丢弃文本提示词，写了一个 merge workaround

### 数据

- 代码量：约 5000 行 Go 代码（不含测试）
- 依赖：9 个直接依赖，68 个间接依赖
- 构建产物：单个二进制文件，约 30MB（带 `-s -w` 优化后更小）
- 支持平台：macOS (ARM64)、Linux (AMD64/ARM64)

---

## 结语

myclaw 的核心理念很简单：**用最少的代码做最多的事，用文件替代配置界面，用接口替代硬编码**。

整个项目从构思到第一个可用版本，核心就是把握住了两个关键抽象：

1. **消息总线**把多渠道问题变成了单渠道问题
2. **文件驱动**把需要写代码的扩展变成了编辑 Markdown

如果你也想构建自己的 AI 助手，希望这篇文章能给你一些启发。欢迎 Star、Fork，也欢迎提 Issue 和 PR。

---

*作者：baoliang | 项目：github.com/stellarlinkco/myclaw | 协议：MIT*

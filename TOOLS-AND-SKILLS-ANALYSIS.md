# OpenClaw 工具与 Skill 体系分析

## 用一句话概括

OpenClaw 里**工具（Tool）和技能（Skill）是两套不同的东西**。工具是 AI 能直接调用的"手"（比如读文件、执行命令、搜索网页），Skill 是写给 AI 看的"操作手册"（比如怎么用 GitHub CLI 提 PR、怎么控制智能灯泡）。Skill 本身不是工具，但它会教 AI 怎么组合使用工具来完成一件事。

---

## 一、工具和 Skill 的区别

这是理解整个体系的关键。打个比方：

- **工具** = 你手里的螺丝刀、锤子、电钻（AI 可以直接使用）
- **Skill** = 一份"怎么组装宜家家具"的说明书（告诉 AI 用哪些工具、按什么步骤操作）

具体区别：

| | 工具（Tool） | 技能（Skill） |
|---|---|---|
| **是什么** | AI 可以直接调用的函数 | 一份 Markdown 操作手册 |
| **在哪里** | `src/agents/tools/` 代码里 | `skills/` 目录下的 SKILL.md |
| **怎么用** | AI 直接调用，传参数，拿结果 | AI 先用 `read` 工具读手册，再按手册操作 |
| **总数** | 约 20 个 | 52 个 |
| **例子** | `exec`（执行命令）、`read`（读文件） | "怎么用 GitHub CLI" 、"怎么控制 Hue 灯泡" |

**所以答案是：不是所有 AI 能用的东西都做成了 Skill。** 基础工具是硬编码在代码里的，Skill 是建立在这些工具之上的"教程"。

### AI 能直接调用的工具清单

这些是"底层能力"，不需要 Skill 就能用：

| 工具 | 功能 |
|------|------|
| `read` | 读取文件 |
| `write` | 创建/覆盖文件 |
| `edit` | 精确编辑文件 |
| `exec` | 执行 Shell 命令 |
| `process` | 管理后台进程 |
| `grep` | 搜索文件内容 |
| `find` | 按名称查找文件 |
| `ls` | 列出目录内容 |
| `apply_patch` | 应用多文件补丁 |
| `web_search` | 网页搜索（Brave API） |
| `web_fetch` | 抓取网页内容 |
| `browser` | 控制浏览器 |
| `canvas` | 在节点上展示 HTML 内容 |
| `nodes` | 发现和控制配对的设备节点 |
| `cron` | 管理定时任务和提醒 |
| `message` | 发送消息到各种渠道 |
| `gateway` | 重启/更新 OpenClaw 网关 |
| `sessions_list` | 列出其他会话 |
| `sessions_history` | 获取会话历史 |
| `sessions_send` | 给其他会话发消息 |
| `sessions_spawn` | 启动子 Agent |
| `session_status` | 查看会话状态 |
| `memory_search` | 搜索记忆 |
| `memory_get` | 读取记忆片段 |
| `image` | 用视觉模型分析图片 |
| `tts` | 文字转语音 |
| `agents_list` | 列出可用的 Agent |

这些工具由 `src/agents/pi-tools.ts` 统一注册，每次 Agent 运行时都可用（受权限策略控制）。

---

## 二、Skill 有没有分类和层级

**项目里没有正式的分类体系或层级结构。** 所有 52 个 Skill 都是平级的，放在 `skills/` 目录下，每个一个文件夹，互不依赖。

但从功能上看，可以自然地归类。我把 52 个 Skill 按用途分成了以下几大类：

### 分类总览

```
52 个 Skill
 ├─ 通讯与消息（7 个）
 ├─ 生产力与笔记（8 个）
 ├─ 开发者工具（6 个）
 ├─ AI 与内容生成（6 个）
 ├─ 智能家居与硬件（5 个）
 ├─ 音乐与媒体（5 个）
 ├─ 信息获取（5 个）
 ├─ 系统与运维（4 个）
 ├─ 生活服务（3 个）
 └─ 平台与生态（3 个）
```

---

## 三、全部 52 个 Skill 详细清单

### 通讯与消息

| Skill | 功能 | 需要什么 |
|-------|------|----------|
| **discord** 🎮 | 控制 Discord：发消息、回应、投票、管理频道、社群管理 | 网关配置 |
| **slack** 💬 | 控制 Slack：发消息、回应、钉消息、管理 emoji | 网关配置 |
| **bluebubbles** 🫧 | 通过 BlueBubbles 收发 iMessage | 网关配置 |
| **imsg** 📨 | macOS 上的 iMessage/SMS 命令行：查看、发送、监听 | `imsg` 命令，仅 macOS |
| **wacli** 📱 | WhatsApp 命令行：给别人发消息、搜索聊天记录 | `wacli` 命令 |
| **himalaya** 📧 | IMAP/SMTP 邮件管理：收发邮件、搜索、管理文件夹 | `himalaya` 命令 |
| **voice-call** 📞 | 通过 Twilio/Telnyx 等发起语音电话 | voice-call 插件 |

### 生产力与笔记

| Skill | 功能 | 需要什么 |
|-------|------|----------|
| **apple-notes** 📝 | 管理 macOS 备忘录：创建、搜索、编辑、导出 | `memo` 命令，仅 macOS |
| **apple-reminders** ⏰ | 管理 macOS 提醒事项：添加、完成、按日期筛选 | `remindctl` 命令，仅 macOS |
| **bear-notes** 🐻 | 管理 Bear 笔记：创建、搜索、标签管理 | `grizzly` 命令，仅 macOS |
| **obsidian** 💎 | 管理 Obsidian 笔记库：搜索、创建、移动、自动更新链接 | `obsidian-cli` 命令 |
| **notion** 📝 | Notion API 操作：页面、数据库、内容块管理 | `NOTION_API_KEY` |
| **things-mac** ✅ | 管理 Things 3 待办事项：添加、搜索、标签、截止日期 | `things` 命令，仅 macOS |
| **trello** 📋 | Trello 看板管理：卡片、列表、评论、归档 | `TRELLO_API_KEY` + `TRELLO_TOKEN` |
| **gog** 🎮 | Google Workspace 全套：Gmail、日历、云盘、通讯录、表格 | `gog` 命令 + OAuth |

### 开发者工具

| Skill | 功能 | 需要什么 |
|-------|------|----------|
| **github** 🐙 | GitHub 操作：PR、Issue、CI/CD、API 查询 | `gh` 命令 |
| **coding-agent** 🧩 | 在后台运行 Claude Code、Codex、Pi 等编程 Agent | 至少一个编程 Agent CLI |
| **tmux** 🧵 | 用 tmux 控制交互式命令行程序（发按键、读输出） | `tmux` 命令 |
| **session-logs** 📜 | 搜索和分析 AI 自己的历史会话日志 | `jq` + `rg` 命令 |
| **mcporter** 📦 | 管理和调用 MCP 服务器/工具 | `mcporter` 命令 |
| **skill-creator** | 教 AI 如何创建新的 Skill（Skill 的 Skill） | 无需安装 |

### AI 与内容生成

| Skill | 功能 | 需要什么 |
|-------|------|----------|
| **gemini** ♊️ | Gemini CLI：一次性问答、总结、内容生成 | `gemini` 命令 |
| **oracle** 🧿 | Oracle CLI：带文件捆绑的 AI 问答 | `oracle` 命令 |
| **nano-banana-pro** 🍌 | 用 Gemini 生成或编辑图片，支持多图合成 | `uv` + `GEMINI_API_KEY` |
| **openai-image-gen** 🖼️ | 用 OpenAI API 批量生成图片 + 画廊页面 | `python3` + `OPENAI_API_KEY` |
| **nano-pdf** 📄 | 用自然语言指令编辑 PDF | `nano-pdf` 命令 |
| **gifgrep** 🧲 | 搜索 GIF 图（Tenor/Giphy）、下载、提取帧 | `gifgrep` 命令 |

### 智能家居与硬件

| Skill | 功能 | 需要什么 |
|-------|------|----------|
| **openhue** 💡 | 控制 Philips Hue 灯泡：亮度、颜色、场景 | `openhue` 命令 |
| **eightctl** 🎛️ | 控制 Eight Sleep 智能床垫：温度、闹钟、日程 | `eightctl` + 账号密码 |
| **camsnap** 📸 | 从 RTSP/ONVIF 摄像头抓取画面和视频片段 | `camsnap` + `ffmpeg` |
| **canvas** | 在 OpenClaw 配对设备上展示 HTML 内容 | Canvas 服务器配置 |
| **peekaboo** 👀 | macOS UI 自动化：截屏、点击、拖拽、打字、菜单操作 | `peekaboo` 命令，仅 macOS |

### 音乐与媒体

| Skill | 功能 | 需要什么 |
|-------|------|----------|
| **sonoscli** 🔊 | 控制 Sonos 音箱：播放、音量、分组、收藏 | `sonos` 命令 |
| **blucli** 🫐 | 控制 BluOS/NAD 播放器：播放、分组、TuneIn | `blu` 命令 |
| **spotify-player** 🎵 | Spotify 控制：搜索、播放、设备管理 | `spogo` 或 `spotify_player` |
| **video-frames** 🎞️ | 用 ffmpeg 从视频中提取帧或片段 | `ffmpeg` 命令 |
| **songsee** 🌊 | 从音频生成频谱图和可视化面板 | `songsee` 命令 |

### 信息获取

| Skill | 功能 | 需要什么 |
|-------|------|----------|
| **weather** 🌤️ | 查天气和预报（免费，不需要 API Key） | `curl` 命令 |
| **summarize** 🧾 | 总结 URL、YouTube 视频、本地文件的内容 | `summarize` 命令 |
| **goplaces** 📍 | 用 Google Places API 搜索地点 | `goplaces` + API Key |
| **local-places** 📍 | 通过本地代理搜索附近餐厅、咖啡馆等 | `uv` + API Key |
| **blogwatcher** 📰 | 监控博客和 RSS 订阅源的更新 | `blogwatcher` 命令 |

### 系统与运维

| Skill | 功能 | 需要什么 |
|-------|------|----------|
| **healthcheck** | 主机安全审计和加固：防火墙、SSH、更新检查 | 无需安装 |
| **1password** 🔐 | 用 1Password CLI 管理密码和密钥 | `op` 命令 |
| **model-usage** 📊 | 查看 AI 模型用量和成本统计 | `codexbar` 命令，仅 macOS |
| **openai-whisper** 🎙️ | 本地语音转文字（离线，无需 API Key） | `whisper` 命令 |

### 语音合成

| Skill | 功能 | 需要什么 |
|-------|------|----------|
| **sag** 🗣️ | ElevenLabs 文字转语音，支持情绪控制 | `sag` + `ELEVENLABS_API_KEY` |
| **openai-whisper-api** ☁️ | 通过 OpenAI API 转录音频 | `OPENAI_API_KEY` |
| **sherpa-onnx-tts** 🗣️ | 完全离线的文字转语音 | sherpa-onnx 运行时 + 模型 |

### 生活服务

| Skill | 功能 | 需要什么 |
|-------|------|----------|
| **food-order** 🥡 | Foodora 外卖重新下单 + 跟踪配送状态 | `ordercli` 命令 |
| **ordercli** 🛵 | 查看外卖订单历史、跟踪活跃订单 | `ordercli` 命令 |
| **clawhub** | 从 clawhub.com 搜索、安装、更新 Skill | `clawhub` 命令 |

---

## 四、Skill 的特殊标记

有些 Skill 有特殊的行为配置：

### `always: true` — 总是加载

不管条件是否满足都会出现在 Skill 列表里。比如 `canvas` 这类核心功能。

### `disable-model-invocation: true` — AI 不会自动使用

这类 Skill 不出现在 system prompt 的 Skill 列表里，AI 不会主动去读它。只能通过用户输入 `/skillname` 手动触发。适合那些不希望 AI 擅自使用的敏感操作。

### `user-invocable: false` — 不能用斜杠命令调用

这类 Skill 只出现在 AI 的 Skill 列表里供 AI 参考，但用户不能用 `/skillname` 手动触发。

### `command-dispatch: tool` — 斜杠命令直接转发给工具

用户输入 `/skillname 参数` 时，不经过 AI，直接把参数转发给指定的工具执行。适合确定性操作（不需要 AI 思考，直接干）。

---

## 五、Skill 的过滤条件统计

| 过滤条件 | 数量 | 举例 |
|----------|------|------|
| 需要特定命令行工具 | 47 个 | github 需要 `gh`，weather 需要 `curl` |
| 需要环境变量/API Key | 22 个 | notion 需要 `NOTION_API_KEY` |
| 仅限 macOS | 7 个 | apple-notes、peekaboo、things-mac |
| 需要网关配置 | 3 个 | discord、slack、bluebubbles |
| 无任何外部依赖 | 2 个 | healthcheck、skill-creator |

这意味着大多数 Skill 都有"门槛"——你的系统上没装对应的命令行工具，这个 Skill 就不会出现在 AI 的可用列表里。这是 Skill 过滤机制自动处理的。

---

## 六、总结

```
OpenClaw 的能力体系
│
├─ 工具层（Tool）—— 约 20 个，硬编码在代码里
│  ├─ 文件操作：read、write、edit、grep、find、ls
│  ├─ 命令执行：exec、process
│  ├─ 网络访问：web_search、web_fetch、browser
│  ├─ 通信路由：message、sessions_send、sessions_spawn
│  ├─ 记忆系统：memory_search、memory_get
│  └─ 其他：cron、canvas、nodes、gateway、image、tts
│
└─ 技能层（Skill）—— 52 个，SKILL.md 操作手册
   ├─ 教 AI 怎么用外部命令行工具（github、obsidian、tmux...）
   ├─ 教 AI 怎么调用外部 API（notion、trello、openai-image-gen...）
   ├─ 教 AI 怎么控制硬件设备（openhue、sonoscli、camsnap...）
   └─ 教 AI 怎么完成特定工作流程（food-order、healthcheck...）
```

**关键理解**：Skill 不是工具的替代品，而是工具的"使用指南"。AI 最终干活靠的还是底层的 `exec`、`read`、`write` 等工具，Skill 告诉它"遇到这种需求时，用这些工具按这个步骤来操作"。

# OpenClaw Skill 系统：加载与上下文工程分析

## 用一句话概括

OpenClaw 的 Skill 系统就像一个**图书馆**：system prompt 里放的是**书目索引**（名称 + 简介 + 书架位置），AI 模型拿到索引后，根据用户的问题自己决定要不要去"借书"（用 `read` 工具读取 SKILL.md 全文）。读完之后书的内容就留在了"桌面上"（对话历史里），但如果桌面堆满了（上下文太长触发压缩），早期借的书可能会被收走，下次用的时候需要重新去借。

---

## 一、Skill 是什么

Skill 就是一份写给 AI 的"操作手册"。每个 Skill 是一个文件夹，里面有一个 `SKILL.md` 文件。

以图片生成 Skill 为例：

```markdown
---
name: nano-banana-pro
description: Generate or edit images via Gemini 3 Pro Image
metadata: {"openclaw": {"requires": {"env": ["GEMINI_API_KEY"]}}}
---

# 使用步骤

1. 先确认用户要生成还是编辑图片
2. 调用 Gemini API ...
3. 返回结果 ...
```

上半部分（`---` 之间）是**元信息**，告诉系统这个 Skill 叫什么、干什么、需要什么条件。下半部分是**具体指令**，告诉 AI 一步步怎么做。

---

## 二、Skill 从哪里来

系统会从 **4 个地方**搜集 Skill，如果同名就按优先级覆盖：

```
优先级：低 ────────────────────────────────────→ 高

插件/额外目录    内置 Skill（约 52 个）    ~/.openclaw/skills/    <工作目录>/skills/
  (plugin)         (bundled)              (managed)              (workspace)
```

你在工作目录下放的 Skill 优先级最高，可以用来覆盖内置的同名 Skill。

---

## 三、哪些 Skill 能进入上下文

不是所有 Skill 都会被加载。系统会**逐个检查**，不符合条件的直接过滤掉：

```
Skill 被手动禁用了？ ──→ 排除
不在白名单里？       ──→ 排除
操作系统不对？       ──→ 排除（比如 macOS 专用的 Skill 在 Linux 上不加载）
标记了 always？      ──→ 直接通过，不再检查后续条件
缺少必需的命令行工具？──→ 排除（比如需要 ffmpeg 但系统没装）
缺少必需的环境变量？  ──→ 排除（比如需要 API Key 但没配置）
缺少必需的配置项？   ──→ 排除
```

通过检查的 Skill 才有资格进入上下文。

---

## 四、Skill 怎么被放进上下文

这是最核心的部分。分两步走：

### 第一步：把"书目索引"写进 System Prompt

系统会把所有合格 Skill 整理成一份 **XML 格式的列表**，塞进 system prompt 里：

```xml
<available_skills>
  <skill>
    <name>summarize</name>
    <description>Summarize URLs, files, and YouTube videos</description>
    <location>/path/to/skills/summarize/SKILL.md</location>
  </skill>
  <skill>
    <name>gemini</name>
    <description>Use Gemini CLI for coding and Google search</description>
    <location>/path/to/skills/gemini/SKILL.md</location>
  </skill>
</available_skills>
```

注意：这里只有**名字、一句话描述、文件路径**，没有 SKILL.md 的正文内容。这样做是为了省 token——如果 52 个 Skill 的全文都塞进去，system prompt 会爆炸。

同时，system prompt 还会给模型一段指令：

> 回复之前，先扫一遍可用 Skill 列表。如果明确有一个 Skill 适用，就用 `read` 工具去读它的 SKILL.md，然后按照里面的指引操作。如果没有适用的，就不要读任何 SKILL.md。**一次最多只读一个 Skill。**

### 第二步：AI 自己决定要不要"借书"

收到用户消息后，AI 会：

1. 看一眼 Skill 列表里的描述
2. 判断"用户的问题和哪个 Skill 相关？"
3. 如果找到匹配的 → 用 `read` 工具去读那个 SKILL.md 的完整内容
4. 读到内容后按照里面的步骤执行

如果没有匹配的 Skill，AI 就跳过这步，直接用自己的能力回答。

---

## 五、Skill 列表放在 System Prompt 的哪个位置

完整的 system prompt 有大约 25 个段落，Skill 列表在**第 6 个位置**：

```
 1. 身份声明         "你是 OpenClaw 的个人助理"
 2. 可用工具列表      read、write、exec、browser 等
 3. 工具调用风格      什么时候该解释、什么时候直接调用
 4. 安全准则          别搞破坏、别绕过限制
 5. CLI 速查          常用命令
 ★ 6. Skill 列表     【XML 列表在这里】
 7. 记忆检索          怎么搜记忆文件
 8. 自动更新          怎么更新 OpenClaw
 9. 模型别名          模型简称对照表
10. 工作目录          当前工作路径
    ... 后面还有十几个段落 ...
```

为什么放在这个位置？因为它在"工具列表"和"安全准则"之后、其他业务逻辑之前——确保 AI 在开始思考怎么回答之前，就已经知道"我有哪些 Skill 可以用"。

另外，**子 agent（subagent）不会看到 Skill 列表**。主 agent 派出去干活的子 agent 用的是精简版 system prompt，里面不包含 Skills 段落，这样可以节省上下文空间。

---

## 六、Skill 内容会一直留在上下文里吗

**不会。** 这里需要区分两个东西：

| 内容 | 会一直在吗 | 在哪里 |
|------|-----------|--------|
| Skill **索引列表**（名字+描述+路径） | 会 | 每次都在 system prompt 里 |
| Skill **完整内容**（SKILL.md 正文） | 不一定 | 在对话历史里，可能被清理 |

具体的生命周期是这样的：

```
用户第 1 轮问了个关于图片生成的问题
  → AI 发现 "nano-banana-pro" Skill 匹配
  → AI 调用 read 工具读取 SKILL.md
  → SKILL.md 全文作为"工具调用结果"进入对话历史
  → AI 按照里面的步骤生成图片

用户第 2 轮继续问图片相关的问题
  → 对话历史里还有上一轮读的 SKILL.md 内容
  → AI 可以直接参考，不用再读一次

... 聊了很多轮之后，对话太长了 ...

系统触发 Compaction（上下文压缩）
  → 早期的对话内容被压缩或删除
  → 之前读过的 SKILL.md 内容可能被清理掉了

用户第 N 轮又问了图片相关的问题
  → Skill 索引列表还在 system prompt 里（永远在）
  → 但 SKILL.md 的全文已经不在对话历史里了
  → AI 需要重新调用 read 工具去读一次
```

简单来说：**索引永远在，正文按需借、用完可能被收走、下次再借**。

---

## 七、Skill 列表本身会更新吗

会。系统用了一套**版本号 + 缓存**机制来管理 Skill 列表：

### 缓存怎么工作

每个会话（session）第一次运行时，系统会构建一个 Skill 列表快照（SkillSnapshot），并记住一个版本号。后续每一轮对话开始前：

```
当前磁盘上的版本号 vs 缓存的版本号
  → 一样 → 直接用缓存（省去重新扫描磁盘的开销）
  → 不一样 → 重新构建快照（说明有 Skill 文件发生了变化）
```

### 什么时候版本号会变

- **你修改了某个 SKILL.md 文件** → 文件监听器检测到变化 → 版本号 +1
- **你新增或删除了一个 Skill 文件夹** → 同上
- **新的远程 macOS 节点连接上了** → 版本号 +1（因为可能带来新的可用 Skill）

文件监听有 250ms 的防抖，避免频繁保存时反复触发。

---

## 八、用户输入 /skill 命令时发生了什么

用户可以用 `/skillname 参数` 的格式主动调用 Skill。有两种处理方式：

### 方式一：直接转发给工具（跳过 AI）

如果 Skill 配置了 `command-dispatch: tool`，系统直接把参数传给指定工具，**不经过 AI 模型**。这适合确定性操作，比如一个固定流程的部署命令。

### 方式二：改写消息让 AI 处理（默认）

大多数情况下，用户输入 `/summarize https://example.com` 会被改写成类似这样的消息发给 AI：

> 使用 "summarize" 这个 Skill 来处理这个请求。
> 用户输入：https://example.com

AI 收到后会去读 summarize 的 SKILL.md，然后按指引操作。

---

## 九、环境变量怎么处理

很多 Skill 需要 API Key 等环境变量。OpenClaw 的处理方式是**临时注入、用完恢复**：

```
AI 开始处理用户消息
  → 把 Skill 需要的 API Key 等写入 process.env
  → AI 执行任务（可以通过 exec 工具使用这些环境变量）
  → 处理完毕
  → 把 process.env 恢复成原来的样子
```

这样不同会话之间的环境变量互不干扰。

---

## 十、总结：设计上的巧妙之处

| 做法 | 为什么这么做 |
|------|-------------|
| System prompt 里只放索引，不放全文 | 52 个 Skill 全文会撑爆上下文，索引很小 |
| AI 自己决定要不要读、读哪个 | 按需加载，大多数请求不需要任何 Skill |
| 一次最多读一个 Skill | 防止上下文膨胀 |
| Session 级别缓存 + 版本号 | 不用每一轮都重新扫描磁盘上的 Skill 文件 |
| 文件监听自动刷新 | 改了 Skill 文件后不用重启，下一轮自动生效 |
| 子 agent 不加载 Skill | 子 agent 干的是具体活，不需要 Skill 索引占空间 |
| 环境变量用完就恢复 | 不同 Skill 的 API Key 互不干扰 |

---

## 附录：涉及的核心代码文件

想深入看代码的话，这些是最重要的文件：

| 文件 | 一句话说明 |
|------|-----------|
| `src/agents/skills/workspace.ts` | Skill 加载、过滤、格式化的主逻辑 |
| `src/agents/skills/config.ts` | 判断一个 Skill 是否有资格被加载 |
| `src/agents/skills/refresh.ts` | 文件监听 + 版本号管理 |
| `src/agents/skills/types.ts` | SkillEntry、SkillSnapshot 等类型定义 |
| `src/agents/skills/env-overrides.ts` | 环境变量的注入与恢复 |
| `src/agents/system-prompt.ts` | 整个 system prompt 的拼装逻辑 |
| `src/agents/pi-embedded-runner/run/attempt.ts` | 每次 AI 运行的入口，串起上面所有步骤 |
| `src/auto-reply/reply/session-updates.ts` | Session 级 SkillSnapshot 缓存管理 |
| `src/auto-reply/skill-commands.ts` | `/skill` 斜杠命令的解析 |

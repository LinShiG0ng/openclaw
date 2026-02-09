# OpenClaw Skill 加载与上下文工程分析

## 一、整体架构概述

OpenClaw 是一个多通道 AI 网关单仓库（pnpm workspace），它构建了自己的 system prompt 而非使用底层 `@mariozechner/pi-coding-agent` SDK 的默认 prompt。Skill 系统是其上下文工程的核心组成部分。

### 核心文件

| 文件 | 职责 |
|------|------|
| `src/agents/skills/workspace.ts` | Skill 加载、过滤、格式化 |
| `src/agents/skills/types.ts` | 类型定义（SkillEntry, SkillSnapshot 等） |
| `src/agents/skills/config.ts` | Skill 资格判断（gating）逻辑 |
| `src/agents/skills/refresh.ts` | 文件监听与版本管理 |
| `src/agents/skills/env-overrides.ts` | 环境变量注入与恢复 |
| `src/agents/skills/frontmatter.ts` | YAML frontmatter 解析 |
| `src/agents/skills/plugin-skills.ts` | 插件提供的 skills |
| `src/agents/skills/bundled-dir.ts` | 内置 skills 目录解析 |
| `src/agents/system-prompt.ts` | System prompt 构建（包含 Skills 段落） |
| `src/agents/pi-embedded-runner/run/attempt.ts` | Agent 执行入口 |
| `src/agents/pi-embedded-runner/system-prompt.ts` | 嵌入式 system prompt 构建与覆盖 |
| `src/auto-reply/skill-commands.ts` | Slash 命令解析 |
| `src/auto-reply/reply/get-reply-inline-actions.ts` | Skill 命令执行 |
| `src/auto-reply/reply/session-updates.ts` | Session 级别 snapshot 缓存管理 |

---

## 二、Skill 的定义与存储

### 2.1 SKILL.md 文件格式

每个 Skill 是一个目录，包含一个 `SKILL.md` 文件，使用 YAML frontmatter + Markdown 正文：

```markdown
---
name: nano-banana-pro
description: Generate or edit images via Gemini 3 Pro Image
metadata: {"openclaw": {"requires": {"bins": ["uv"], "env": ["GEMINI_API_KEY"]}, "primaryEnv": "GEMINI_API_KEY"}}
---

# Skill 使用说明

具体的操作指引...
```

### 2.2 关键类型定义

```typescript
// src/agents/skills/types.ts

// 来自 pi-coding-agent SDK 的基础类型
type Skill = {
  name: string;
  description: string;
  filePath: string;    // SKILL.md 的完整路径
  baseDir: string;     // skill 目录
  source: string;      // 来源标识
};

// OpenClaw 的扩展类型
type SkillEntry = {
  skill: Skill;
  frontmatter: ParsedSkillFrontmatter;   // 解析后的 YAML frontmatter
  metadata?: OpenClawSkillMetadata;       // openclaw 专有元数据
  invocation?: SkillInvocationPolicy;     // 调用策略
};

// Session 级别的快照
type SkillSnapshot = {
  prompt: string;        // 格式化后的 XML 列表（注入 system prompt）
  skills: Array<{ name: string; primaryEnv?: string }>;
  resolvedSkills?: Skill[];
  version?: number;      // 版本号，用于缓存失效判断
};
```

### 2.3 Skill 来源与优先级

Skills 从 4 个来源加载，优先级从低到高：

```
extraDirs + pluginSkillDirs  <  bundled skills  <  managed skills  <  workspace skills
（最低优先级）                                                       （最高优先级）
```

对应目录：

| 来源 | 目录 | source 标识 |
|------|------|-------------|
| Extra/Plugin | 配置的额外目录 + 插件目录 | `openclaw-extra` |
| Bundled | 随安装包附带（约 52 个） | `openclaw-bundled` |
| Managed | `~/.openclaw/skills/` | `openclaw-managed` |
| Workspace | `<workspace>/skills/` | `openclaw-workspace` |

同名 skill 按优先级覆盖，workspace 中的 skill 优先级最高。

---

## 三、Skill 加载到上下文的完整流程

Skill 的加载分为 **两个阶段**：

### 阶段 1：Skill 列表注入 System Prompt（静态阶段）

每次 agent run 开始时，在 `runEmbeddedAttempt()`（`src/agents/pi-embedded-runner/run/attempt.ts:169-188`）中执行以下流程：

```
loadWorkspaceSkillEntries(workspaceDir)
    ↓
resolveSkillsPromptForRun({ skillsSnapshot, entries, config, workspaceDir })
    ↓
buildEmbeddedSystemPrompt({ ..., skillsPrompt, ... })
    ↓
applySystemPromptOverrideToSession(session, systemPromptText)
```

#### 步骤详解

**Step 1: 加载所有 Skill 文件**

`loadSkillEntries()` 函数（`workspace.ts:99-189`）从 4 个来源加载 skills，使用 `loadSkillsFromDir()` 扫描每个目录中的 SKILL.md 文件，然后按优先级合并到 `Map<string, Skill>` 中。

**Step 2: 过滤不符合条件的 Skill**

`shouldIncludeSkill()` 函数（`config.ts:114-191`）依次检查：
- `enabled: false` → 排除
- bundled allowlist 过滤
- OS 平台匹配（`metadata.openclaw.os`）
- `always: true` → 直接包含，跳过后续检查
- `requires.bins` — 所有指定二进制必须存在于 PATH
- `requires.anyBins` — 至少一个二进制存在
- `requires.env` — 环境变量必须已设置或在 config 中提供
- `requires.config` — 配置路径必须为 truthy

**Step 3: 排除仅限用户调用的 Skill**

`disableModelInvocation: true` 的 skill 不会出现在 system prompt 中，只能通过用户 slash 命令调用。

**Step 4: 格式化为 XML**

由 SDK 的 `formatSkillsForPrompt()` 生成：

```xml
<available_skills>
  <skill>
    <name>summarize</name>
    <description>Summarize URLs, files, and YouTube videos</description>
    <location>/path/to/skills/summarize/SKILL.md</location>
  </skill>
  <skill>
    <name>gemini</name>
    <description>Use Gemini CLI for coding assistance and Google search lookups.</description>
    <location>/path/to/skills/gemini/SKILL.md</location>
  </skill>
  <!-- 更多 skill... -->
</available_skills>
```

Token 开销公式：
```
total = 195 + Σ (97 + len(name_escaped) + len(description_escaped) + len(location_escaped))
```

**Step 5: 注入 System Prompt**

`buildSkillsSection()` 函数（`system-prompt.ts:16-38`）将 XML 列表包装在指令中：

```
## Skills (mandatory)
Before replying: scan <available_skills> <description> entries.
- If exactly one skill clearly applies: read its SKILL.md at <location> with `read`, then follow it.
- If multiple could apply: choose the most specific one, then read/follow it.
- If none clearly apply: do not read any SKILL.md.
Constraints: never read more than one skill up front; only read after selecting.

<available_skills>
  ...
</available_skills>
```

### 阶段 2：Agent 按需读取 SKILL.md（动态阶段）

模型在处理用户请求时，根据 system prompt 中的指令：

1. 扫描 `<available_skills>` 列表中的 `<description>` 条目
2. 判断是否有适用的 skill
3. 如果有 → 使用 `read` 工具读取 `<location>` 指向的 SKILL.md 文件
4. SKILL.md 的完整内容作为 **tool_result message** 进入对话历史
5. 模型按照 SKILL.md 中的指令执行任务

**关键设计**：System prompt 中只包含 Skill 的名称、描述和文件路径——**不包含 SKILL.md 的完整内容**。这保持了 system prompt 的紧凑性，同时让模型能够按需加载。

---

## 四、Skill 在上下文中的位置

System prompt 的完整结构如下（`system-prompt.ts:380-608`）：

```
 1.  身份声明: "You are a personal assistant running inside OpenClaw."
 2.  ## Tooling              — 可用工具列表及简短描述
 3.  ## Tool Call Style       — 工具调用风格指南
 4.  ## Safety               — 安全准则
 5.  ## OpenClaw CLI Quick Reference
 6.  ★ ## Skills (mandatory) — 【Skill XML 列表在这里】
 7.  ## Memory Recall        — 记忆检索指引
 8.  ## OpenClaw Self-Update
 9.  ## Model Aliases
10.  ## Workspace            — 工作目录
11.  ## Documentation        — 文档路径
12.  ## Sandbox              — 沙箱信息（如启用）
13.  ## User Identity        — 用户身份
14.  ## Current Date & Time
15.  ## Workspace Files (injected)
16.  ## Reply Tags
17.  ## Messaging
18.  ## Voice (TTS)
19.  ## Group Chat Context / Subagent Context
20.  ## Reactions
21.  ## Reasoning Format
22.  # Project Context        — SOUL.md, AGENTS.md 等引导文件内容
23.  ## Silent Replies
24.  ## Heartbeats
25.  ## Runtime              — 运行时信息（host, OS, model 等）
```

**Skills 位于 system prompt 的第 6 个位置**，在工具定义和安全准则之后，在记忆系统和工作区信息之前。这确保模型在处理任何请求之前就已经知道有哪些 skill 可用。

### PromptMode 对 Skills 的影响

| 模式 | 使用场景 | Skills 段落 |
|------|----------|-------------|
| `full` | 主 agent | 包含完整 Skills 段落 |
| `minimal` | 子 agent (subagent) | **跳过** Skills 段落 |
| `none` | 最小化上下文 | **跳过** Skills 段落 |

代码逻辑（`system-prompt.ts:21-23`）：

```typescript
function buildSkillsSection(params: { skillsPrompt?: string; isMinimal: boolean; readToolName: string }) {
  if (params.isMinimal) {
    return [];  // 子 agent 不注入 skills
  }
  // ...
}
```

---

## 五、Skill 的生命周期：持久化 vs 卸载/重新加载

### 5.1 Skill Snapshot 缓存机制

每个 session 维护一个 `SkillSnapshot`，存储在 `SessionEntry.skillsSnapshot` 中。

**缓存判断逻辑**（`src/auto-reply/reply/session-updates.ts`）：

```
每次 agent turn 开始前:
  1. snapshotVersion = getSkillsSnapshotVersion(workspaceDir)
  2. cachedVersion = sessionEntry.skillsSnapshot.version
  3. if (snapshotVersion > cachedVersion) → 重新构建 snapshot
  4. else → 复用缓存的 snapshot
```

同样的逻辑也存在于：
- CLI agent 运行（`src/commands/agent.ts`）
- Cron 定时任务运行（`src/cron/isolated-agent/run.ts`）
- Compaction 压缩操作（`src/agents/pi-embedded-runner/compact.ts`）

### 5.2 版本号更新触发条件

版本号由 `refresh.ts` 中的机制管理：

| 触发条件 | reason | 说明 |
|----------|--------|------|
| 文件监听 | `"watch"` | chokidar 监听 skill 目录的 add/change/unlink，debounce 250ms |
| 手动触发 | `"manual"` | 代码显式调用 `bumpSkillsSnapshotVersion()` |
| 远程节点 | `"remote-node"` | 新的 macOS 节点连接时 |

版本号使用时间戳，确保单调递增：

```typescript
function bumpVersion(current: number): number {
  const now = Date.now();
  return now <= current ? current + 1 : now;
}
```

监听的目录包括：
- `<workspace>/skills/`
- `~/.openclaw/skills/`
- `skills.load.extraDirs` 中配置的目录
- 插件 skill 目录

### 5.3 Skill 内容（SKILL.md 正文）的生命周期

这是理解 Skill 上下文工程的核心：

| 内容 | 是否常驻上下文 | 位置 | 生命周期 |
|------|---------------|------|----------|
| Skill XML 列表（名称+描述+路径） | 是 | System prompt | 每个 turn 都存在 |
| SKILL.md 正文内容 | **否** | 对话历史（tool_result） | 按需读取，可能被 compaction 移除 |

详细说明：

1. **不会预加载**：System prompt 只包含紧凑的 XML 列表（名称、描述、路径），不包含任何 SKILL.md 的正文内容。

2. **按需读取**：当模型判断某个 skill 适用时，使用 `read` 工具读取 `<location>` 指向的 SKILL.md 文件。读取结果作为 tool_use + tool_result 消息对出现在对话历史中。

3. **读取后存在于对话历史**：一旦模型读取了 SKILL.md，该内容作为对话历史的一部分存在。在后续 turn 中，模型可以看到这些历史消息。

4. **Compaction 可能移除**：当对话历史过长触发 compaction 时，较早的 SKILL.md 读取结果可能被压缩或移除。如果后续 turn 再次需要该 skill，模型需要重新读取。

5. **Session 间不共享**：每个 session 独立，一个 session 中读取的 SKILL.md 不会传递到另一个 session。

6. **约束：一次只读一个**：System prompt 明确指示 "never read more than one skill up front; only read after selecting"。

### 5.4 环境变量的生命周期

环境变量是 per-run scoped（`src/agents/skills/env-overrides.ts`）：

```
Agent Run 开始
  → applySkillEnvOverridesFromSnapshot() 注入环境变量到 process.env
    （从 skill config 中读取 apiKey 和 env 配置）
  → Agent 执行（exec 工具可以使用这些环境变量）
  → Agent Run 结束
  → restoreSkillEnv() 恢复原始环境变量
```

---

## 六、Slash 命令调用 Skill 的处理

当用户通过 `/skillname args` 格式调用时，有两条路径：

### 路径 A：工具直接分发（`command-dispatch: tool`）

Frontmatter 中配置了 `command-dispatch: tool` 和 `command-tool: <toolName>` 的 skill：

1. 跳过模型推理，直接调用指定工具
2. 参数传递：`{ command: "<raw args>", commandName: "<slash command>", skillName: "<skill name>" }`
3. Skill 内容不进入上下文

### 路径 B：消息重写（默认行为）

没有配置工具分发的 skill：

1. 用户消息 `/my_skill do something` 被重写为自然语言指令
2. 重写后的消息作为用户消息发送给 agent
3. Agent 看到指令后，会去读取对应 skill 的 SKILL.md

### Slash 命令名称处理

- Skill 名称会被 sanitize（`workspace.ts:70-78`）：小写、非法字符替换为 `_`、限制 32 字符
- 名称冲突时自动加后缀（`_2`, `_3` 等）
- `userInvocable: false` 的 skill 不会注册为 slash 命令

---

## 七、完整数据流图

```
┌─ Session 首次 Turn ──────────────────────────────────────────────┐
│                                                                  │
│  1. buildWorkspaceSkillSnapshot()                                │
│     ├─ loadSkillEntries()                                        │
│     │   ├─ 扫描 4 个来源目录                                      │
│     │   ├─ 按优先级合并同名 skills                                 │
│     │   └─ 解析 frontmatter 和 metadata                           │
│     ├─ filterSkillEntries()                                      │
│     │   ├─ shouldIncludeSkill() — OS/bins/env/config 检查          │
│     │   └─ disableModelInvocation 过滤                            │
│     ├─ formatSkillsForPrompt() → XML 列表                         │
│     └─ 存储到 sessionEntry.skillsSnapshot (含 version)             │
│                                                                  │
│  2. buildEmbeddedSystemPrompt({ skillsPrompt })                  │
│     ├─ buildSkillsSection() → "## Skills (mandatory)" 段落        │
│     └─ 组装完整 system prompt                                     │
│                                                                  │
│  3. applySystemPromptOverrideToSession(session, systemPromptText)│
│     └─ 将完整 system prompt 设置到 agent session                   │
│                                                                  │
│  4. applySkillEnvOverridesFromSnapshot()                         │
│     └─ 注入 skill 配置的环境变量                                   │
│                                                                  │
│  5. Agent 执行                                                    │
│     ├─ 模型看到 <available_skills> XML 列表                        │
│     ├─ 判断是否有适用的 skill                                       │
│     ├─ 如果有 → 调用 read 工具读取 SKILL.md                         │
│     │   └─ SKILL.md 内容作为 tool_result 进入对话历史                │
│     ├─ 按照 SKILL.md 的指令执行任务                                 │
│     └─ 完成后 restoreSkillEnv() 恢复环境变量                        │
│                                                                  │
└──────────────────────────────────────────────────────────────────┘

┌─ 后续 Turn ─────────────────────────────────────────────────────┐
│                                                                  │
│  1. 版本检查                                                      │
│     ├─ getSkillsSnapshotVersion(workspaceDir)                    │
│     ├─ 比较 sessionEntry.skillsSnapshot.version                   │
│     ├─ 版本匹配 → 复用缓存 snapshot（无需重新加载 skills）           │
│     └─ 版本不匹配 → 重建 snapshot（skill 文件有变化）               │
│                                                                  │
│  2. System prompt 重新构建（含最新 skills 列表）                    │
│                                                                  │
│  3. Agent 执行                                                    │
│     ├─ 对话历史中可能包含之前 turn 读取的 SKILL.md 内容              │
│     │   （模型可以直接引用，无需再次读取）                            │
│     ├─ 如果历史被 compaction 压缩                                  │
│     │   → 之前读取的 SKILL.md 可能已丢失                            │
│     │   → 如需使用需要重新读取                                      │
│     └─ 如果是新的 skill 需求 → 照常通过 read 工具按需读取            │
│                                                                  │
└──────────────────────────────────────────────────────────────────┘
```

---

## 八、设计理念总结

| 设计决策 | 实现方式 | 优势 |
|----------|----------|------|
| Skill 列表轻量化 | XML 格式仅含 name/description/location | 保持 system prompt 紧凑 |
| 内容按需加载 | 模型通过 `read` 工具读取 SKILL.md | 避免一次性加载所有 skill 内容 |
| Session 级缓存 | SkillSnapshot + version 机制 | 避免每个 turn 重新扫描磁盘 |
| 文件监听热更新 | chokidar watcher + debounce | 修改 skill 文件后下个 turn 自动生效 |
| 环境变量隔离 | per-run inject + restore | 不同 skill 的 API key 不会泄露到其他 run |
| 子 agent 不加载 Skills | promptMode=minimal 跳过 | 减少子 agent 上下文开销 |
| 一次只读一个 Skill | System prompt 明确约束 | 避免上下文膨胀 |

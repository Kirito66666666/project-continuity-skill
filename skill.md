---
name: project-continuity
description: Use when starting a new conversation, when the user wants to continue previous work, or when wrapping up a session and needing to save project state
---

# Project Continuity

## 核心原则

**`D:/Claude Projects/` 是唯一真相源** — 所有项目都在这里，每个文件夹就是一个项目。

```
D:/Claude Projects/
├── REAPER自动对齐拉伸脚本/
│   ├── CLAUDE.md              ← 打开文件夹 → Claude 自动加载
│   └── ...（项目文件）
├── 每日任务打卡App/
│   ├── CLAUDE.md
│   └── ...（代码文件）
└── _归档/
    └── 已完结或废弃的项目
```

**命名规则**: 文件夹名 = 项目中文名称，不用英文代号。

## 三个存储位置，各司其职

| 位置 | 角色 | 内容 | 更新频率 |
|------|------|------|----------|
| `D:/Claude Projects/{项目名}/CLAUDE.md` | **快速恢复** — 够用就行 | 一句话现状 + 下一步 + 最后更新时间 | 每次收工 |
| `D:/KnowledgeVault/1-Notes/项目-{项目名}.md` | **详细日志** — 决策历史 | 完整进度、每阶段决策及原因 | 每次收工 |
| `D:/Claude Projects/_归档/` | **完结项目** | 不再活跃但保留备查 | 完成/废弃时移入 |

**关键区分**: CLAUDE.md 只答"我现在在哪、下一步做什么"，不记录历史决策。历史决策只在 KnowledgeVault 进度文件里。

## 项目状态

| 状态 | 含义 | 触发词 |
|------|------|--------|
| 进行中 | 正在活跃开发 | 新建时默认 |
| 暂停 | 暂时搁置，以后可能继续 | "暂停项目" |
| 完成 | 已完结，移到归档 | "完成项目" |

## When to Use

**MUST use when:**
- Starting a new conversation → 主动扫描 `D:/Claude Projects/`
- User says "继续项目" / "继续上次的" → 列出项目
- User says "创建项目进度：XX" / "新建项目：XX" → 创建项目
- User says "收工" / "保存进度" / "checkpoint" → 保存进度
- User says "暂停项目" / "完成项目" → 切换状态
- User says "归档项目" → 移入 _归档/

**Skip when:**
- Simple Q&A without ongoing project context
- One-shot tasks with no follow-up expected

## Operations

### 1. 启动扫描 (Conversation Start)

新对话开始时，主动问：

> 要接着上次的项目继续吗？我先扫描一下 D:/Claude Projects/

步骤:
1. `ls "D:/Claude Projects/"` 列出所有文件夹（排除 `_归档/`）
2. 读每个项目的 `CLAUDE.md`，提取状态和下一步
3. 按更新时间倒序排列，打印表格
4. 让用户选择恢复哪个（或新建）

如果只有一个项目，直接提供。如果没有项目，问是否新建。

### 2. 恢复项目 (Resume)

用户选择项目后：
1. 读项目的 `CLAUDE.md` → 展示快速摘要
2. 问："要不要看详细历史记录？" → 需要时才读 KnowledgeVault 进度文件
3. 搜索 QA-Library 找关联条目
4. **切换到项目目录**: `cd "D:/Claude Projects/{项目名}/"` （代码类项目自动切，询问用户确认）
5. 展示摘要：在哪、上次决策、下一步
6. 问："继续从下一步开始？还是先回顾代码？"

### 3. 新建项目 (Create)

用户说"创建项目进度：XX"或"新建项目：XX"时：
1. 问：项目中文名称、一句话目标
2. 创建 `D:/Claude Projects/{项目名}/`
3. 创建 `CLAUDE.md`（按下方模板）
4. 创建 `D:/KnowledgeVault/1-Notes/项目-{项目名}.md`（按详细模板）
5. 链接相关 QA 条目
6. 切换到项目目录

### 4. 保存进度 (Checkpoint) ⚠️ 执行铁律见下方

用户说"收工" / "保存进度" / "checkpoint"时：

1. 回顾本次会话做了什么
2. **重写 CLAUDE.md**（覆盖更新，非追加）:
   - 使用 Write 工具完全覆盖旧文件
   - 按四模块模板输出：[当前阶段] / [已完成的核心功能] / [已知坑点] / [下一次打开时的第一步]
   - 剔除已完成的旧任务，不保留历史痕迹
   - **写完数行数**，超过 50 行必须裁剪
3. **更新 KnowledgeVault 进度文件**（这里是放详细历史的地方）:
   - 更新 `updated` 日期
   - 追加 `## 变更记录`（本次做了什么、为什么、踩了什么坑）
   - 更新 `上次决策`
   - 更新 `下一步`
4. 问："要不要存入 QA 库？"

### CLAUDE.md 收工执行铁律

以下规则在每次收工时**必须逐条核验**，违反任何一条即为操作失败：

```
☐ 1. 使用了 Write 工具完全覆盖（不是 Edit 追加）
☐ 2. 总行数 ≤ 50 行（超过必须裁剪）
☐ 3. 四个模块完整：[当前阶段] / [已完成的核心功能] / [已知坑点] / [下一次打开时的第一步]
☐ 4. "下一次打开时的第一步"包含具体文件名 + 具体动作，不含"继续开发"等模糊词
☐ 5. 已完成且不再需要的旧任务已删除，不在文件中出现
```

### 5. 暂停项目 (Pause)

用户说"暂停项目"时：
1. 更新 `CLAUDE.md` 状态为 `暂停`
2. 更新 KnowledgeVault 进度文件 status 为 `暂停`，记录暂停原因
3. 项目保留在 `D:/Claude Projects/`，不归档

### 6. 完成项目 (Complete)

用户说"完成项目"时：
1. 更新 `CLAUDE.md` 状态为 `完成`
2. 更新 KnowledgeVault 进度文件 status 为 `完成`
3. 问："要不要移到归档？"
4. 如果确认 → `mv "D:/Claude Projects/{项目名}" "D:/Claude Projects/_归档/{项目名}"`

### 7. 归档项目 (Archive)

用户说"归档项目"时：
1. 确认该项目是否要归档
2. 移入 `D:/Claude Projects/_归档/`
3. 更新 KnowledgeVault 进度文件 status

## CLAUDE.md 模板（固定四模块 + 元信息）

```markdown
# {项目中文名}

> 最后更新: YYYY-MM-DD | 状态: {进行中|暂停|完成}

## 当前阶段
{一句话说清现在处于哪个阶段，例："UI 层开发，4 个页面中已完成首页和日历页"}

## 已完成的核心功能
- {只列功能点，不写实现细节}
- {最多 6 条}

## 已知坑点
- {踩过的坑，一句话描述 + 解决方案}
- {避免下次重犯}
- {没有就写"暂无"}

## 下一次打开时的第一步
{一句具体指令，例："打开 HomeScreen.kt，完成打卡卡片的 onClick 逻辑"}
```

**铁律（违反即为操作失败）**:

1. **覆盖更新，禁止追加** — 每次收工必须用 Write 工具完全重写 CLAUDE.md，不得在旧内容上 Edit 追加。已完成的任务直接删除，不留痕迹。

2. **50 行红线** — 写完后数行数，超过 50 行必须裁剪。优先删"已完成的功能"中的旧条目，其次精简"已知坑点"。

3. **四个模块缺一不可** — [当前阶段] [已完成的核心功能] [已知坑点] [下一次打开时的第一步] 必须全部存在。

4. **最后一步必须可执行** — 不能写"继续开发"这种废话，必须是具体文件名+具体动作。

## KnowledgeVault 进度文件模板

```markdown
---
title: {项目名}
status: {进行中|暂停|完成}
updated: YYYY-MM-DD
---

## 项目目标
{一句话描述}

## 当前进度
- [x] 已完成
- [ ] 进行中
- [ ] 待办

## 关键文件
- 项目文件夹: `D:/Claude Projects/{项目名}/`
- QA 库: [[关联条目]]

## 上次决策
- {决策 + 原因}

## 下一步
{具体要做什么}

## 变更记录
### YYYY-MM-DD
- {做了什么，为什么}
```

## Quick Reference

| 用户说 | 动作 |
|--------|------|
| "继续项目" / "继续上次的" | 扫描 `D:/Claude Projects/` → 选择 → 恢复 + 切目录 |
| "创建项目进度：XX" / "新建项目：XX" | 创建文件夹 + CLAUDE.md + 进度文件 |
| "收工" / "保存进度" / "checkpoint" | 更新 CLAUDE.md → 更新进度文件 → 可选存 QA |
| "暂停项目" | 状态 → 暂停，保留在项目目录 |
| "完成项目" | 状态 → 完成，可选归档 |
| "归档项目" | 移入 `_归档/` |
| (新对话，无提示) | 主动扫描 `D:/Claude Projects/` |

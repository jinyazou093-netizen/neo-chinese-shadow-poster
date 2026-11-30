# 新中式皮影系列海报 · Skill

把「手 — 丝线 — 影人」三层关系做成三张系列海报的提示词工作流。主题为孙悟空「执线翻身」：从被操控，到夺线，到反过来操控手掌。

## 这是什么

一个遵循 agentskills.io 规范的 Agent Skill。把它放进支持该规范的 AI 工具（GitHub Copilot、Claude Code、WorkBuddy 等）的 skills 目录，AI 会在你说"做新中式海报/三张系列海报/皮影主题"时自动发现并使用它。

## 目录结构

```
neo-chinese-shadow-poster/
├── SKILL.md                      # 主指令：何时用、怎么用
└── references/
    ├── visual-spec.md            # 视觉规范定稿（构图/手/悟空/丝线/配色）
    ├── prompts.md                # 三张完整提示词（中文+英文）
    └── generator-notes.md        # 生图避坑与工具能力边界
```

## 三张海报

| 张 | 动作 | 内涵 |
|---|---|---|
| 一 | 被操控：三手紧压，悟空昂首不屈，红线牵着他 | 主体性失落的起点 |
| 二 | 夺线：悟空反手抓住红线，三手被拽歪 | 控制权逆转 |
| 三 | 执线：悟空握线头，三手像木偶被操控 | 我命由我 |

## 安装

- **GitHub Copilot / VS Code**：把整个文件夹放到 `.github/skills/neo-chinese-shadow-poster/`（项目级）或 `~/.copilot/skills/`（个人级）。
- **Claude Code**：放到 `.claude/skills/neo-chinese-shadow-poster/`。
- **WorkBuddy**：放到 `~/.workbuddy/skills/neo-chinese-shadow-poster/`。

## 使用

对话里直接说"用这套规范做第一张海报"，AI 会读取 SKILL.md 和 references 里的定稿提示词，不需要你重新描述。

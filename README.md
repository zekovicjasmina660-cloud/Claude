# Vibe Coding PRD Skill

> 把需求、原始 PRD、飞书/Lark 文档、竞品分析或模糊产品想法，整理成可直接发给 Claude Code、Codex 等编码 Agent 的精简 PRD。

![Skill](https://img.shields.io/badge/Codex-Skill-176B87)
![Language](https://img.shields.io/badge/Language-中文-D97706)
![Output](https://img.shields.io/badge/Output-Markdown%20PRD-138A43)

## 一句话介绍

`vibe-coding-prd` 是一个面向“Vibe Coding”的产品需求整理 Skill。它会先判断输入材料类型，再通过必要的确认问题把需求收敛成编码 Agent 能直接执行的 Markdown PRD。

## 适用场景

| 输入材料 | Skill 会做什么 |
| --- | --- |
| 明确需求 | 进入功能设计，拆模块、排优先级、写验收标准 |
| 原始 PRD | 提炼编码 Agent 必须知道的信息，删除商业背景和口号 |
| 飞书/Lark 文档 | 调用飞书文档能力读取内容，再改写为 Vibe Coding PRD |
| 竞品分析 | 转成用户问题、参考流程、候选功能和差异化方向 |
| 模糊想法 | 用选择题引导用户说清用户、场景和痛点 |

## 触发方式

```text
帮我写一个用来vibe coding的PRD
```

或显式调用：

```text
使用 $vibe-coding-prd，把这份原始 PRD 改写成可直接发给 Codex 的开发 PRD。
```

## 工作流

```mermaid
flowchart TD
  A["用户输入需求 / PRD / 竞品分析 / 文档链接"] --> B{"判断输入类型"}
  B -->|明确需求| C["功能模块设计"]
  B -->|原始 PRD| D["提炼实现信息，删除商业描述"]
  B -->|竞品分析| E["转化为候选方向并请用户确认"]
  B -->|不清晰| F["用选择题澄清真实需求"]
  C --> G["确认 MVP 范围与优先级"]
  D --> G
  E --> G
  F --> B
  G --> H["推荐技术栈"]
  H --> I["设计框架版原型"]
  I --> J["输出明细功能模块"]
  J --> K["写可测试验收标准"]
  K --> L["生成完整 Markdown PRD"]
```

## 输出结构

```markdown
# Vibe Coding PRD：<产品/功能名称>

## 1. 需求定义
## 2. MVP 范围与优先级
## 3. 推荐技术栈
## 4. 原型图设计（框架版）
## 5. 明细功能设计
## 6. 验收标准
## 7. 给编码 Agent 的执行提示
```

## 安装方式

把本仓库放到 Codex skills 目录下：

```bash
mkdir -p ~/.codex/skills
cp -R vibe-coding-prd-skill ~/.codex/skills/vibe-coding-prd
```

目录结构应为：

```text
vibe-coding-prd/
├── SKILL.md
└── agents/
    └── openai.yaml
```

## 文件说明

| 文件 | 说明 |
| --- | --- |
| `SKILL.md` | Skill 主体说明，包含触发描述、流程、输出格式和限制 |
| `agents/openai.yaml` | Codex UI 展示信息和默认提示 |

## 设计原则

- 不猜需求：用户、场景、痛点不清楚时先确认。
- 少写黑话：PRD 面向编码 Agent，不写无助于实现的商业描述。
- 强调 MVP：优先把能跑通产品闭环的功能排在前面。
- 验收可测：避免“体验良好”等无法验证的描述。
- AI 产品要写清 Agent 工作流、提示词和 tool 体系。

## 示例请求

```text
使用 $vibe-coding-prd，读取这个飞书 PRD 链接，改写成能直接发给 Claude Code 的开发 PRD：
https://example.feishu.cn/wiki/xxx
```

```text
帮我写一个用来 vibe coding 的 PRD。我想做一个给销售团队用的客户跟进助手，但功能还没想清楚。
```

## License

MIT

# User Journey PRD Writer

一个 AI 编程助手的 Skill / Agent，用「用户旅程拆解法」引导非技术人员从模糊想法到清晰的功能级 PRD。

支持 [Claude Code](https://docs.anthropic.com/en/docs/claude-code) 和 [Codex CLI](https://github.com/openai/codex)。

## 它能做什么

- 每次只问一个问题，逐步引导你描述产品需求
- 自动将你的回答转化为结构化的需求卡片
- 按优先级排序，输出完整的功能级 PRD
- 不输出排期/路线图，专注于「要做什么」而非「什么时候做」

适合产品经理、创业者、或任何「有想法但写不出 PRD」的人。

## 效果示例

查看 [examples/](./examples/) 目录，包含一个完整的实际产出：

- [拜年短信生成 APP PRD](./examples/拜年短信生成APP-PRD.md) — 从零开始，通过对话生成的完整需求文档

## 安装

### Claude Code

克隆仓库后，将 `user-journey-prd-writer` 文件夹复制到你项目的 `.claude/skills/` 下：

```bash
git clone https://github.com/dingshuxin353/user-journey-prd-writer.git
cp -r user-journey-prd-writer/user-journey-prd-writer \
   /path/to/your-project/.claude/skills/
```

最终你的项目中应该有：

```
your-project/
└── .claude/
    └── skills/
        └── user-journey-prd-writer/
            ├── SKILL.md
            ├── agents/
            └── references/
```

### Codex CLI

克隆后，将 `agents/openai.yaml` 复制到你的 Codex 配置目录：

```bash
cp user-journey-prd-writer/user-journey-prd-writer/agents/openai.yaml \
   /path/to/your-codex-config/
```

具体路径取决于你的 Codex CLI 配置方式，请参考 [Codex 文档](https://github.com/openai/codex)。

## 使用

### Claude Code

在项目目录下启动 Claude Code，输入：

```
/user-journey-prd-writer
```

或直接告诉 Claude：

```
帮我写一个 PRD，我不太会描述需求
```

Skill 会自动激活，开始逐问逐答的引导流程。

### Codex CLI

按 Codex 的 agent 调用方式启动即可，prompt 中包含 `PRD` 或 `需求` 相关描述会自动匹配。

## 工作流程

```
产品定位 → 首次打开 → 第一个动作 → 核心任务路径
→ 感受与反馈 → 困惑与流失点 → 回访动机 → 优先级校准
→ 需求清单 → 功能级 PRD → （可选）高优功能深度设计
```

每个阶段问一个问题，回答后立即输出一张需求卡片：

```
【页面/功能】：XX
【用户行为】：XX
【产品需求】：XX
【优先级】：高/中/低
```

## 项目结构

```
user-journey-prd-writer/          ← 直接复制到 .claude/skills/ 下
├── SKILL.md                      # Skill 主定义
├── agents/
│   └── openai.yaml               # Codex CLI agent 配置
└── references/
    ├── journey-question-flow.md  # 用户旅程提问流
    └── prd-output-template.md    # PRD 输出模板
examples/
└── 拜年短信生成APP-PRD.md         # 实际产出示例
```

## 自定义

- 修改 `references/journey-question-flow.md` 可调整提问顺序和追问策略
- 修改 `references/prd-output-template.md` 可调整 PRD 输出格式
- 修改 `SKILL.md` 可调整交互规则和优先级判定逻辑

## License

[MIT](./LICENSE)

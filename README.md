# Pawin Skills

> AI 的嘴，骗人的鬼。这里是 Pawin Brain 系统在真实生产环境里摔出来的 AI Agent 工作方法——全开源，随便拿。

## 这是什么

不是 prompt 集合，是方法论。每一个 Skill 都来自真实翻车：本机跑通、上线就炸；debug 十小时；做完没人敢接。我们把坑踩平了，剩下这些能用一辈子的纪律。

## 四个 Skill

| Skill | 解决什么问题 | 一句话 |
|:---|:---|:---|
| [agent-gogogo](agent-gogogo/) | 复杂任务全流程纪律 | 让 AI 从"自信地胡说"变成"有证据地交付" |
| [ai-memory-discipline](ai-memory-discipline/) | AI 记忆治理 | 记它该记的，忘它该忘的 |
| [ai-zh-writing](ai-zh-writing/) | 中文写作恢复作者判断 | 让"你"的声音从模板里爬出来 |
| [ai-design-redlines](ai-design-redlines/) | 前端设计判断系统 | 让每个默认选择都有理由 |

每个包独立可用：`SKILL.md`（核心规则 + 触发条件）、`SOP.md`（实战案例 + 判断流程）、`README.md`（使用说明）、`agents/openai.yaml`（跨宿主元数据）。放入所用 AI 宿主的 Skill 目录即可，不依赖脚本、Hook、MCP 或数据库。

## 开源 vs 商店

这里全免费，MIT，随便拿去用、改、传。

如果你觉得有用想支持我们，或者图省事，也可以在 SkillPay 商店找到同一套 skill——商店版和我们自己维护的版本同步更新，你的每一分支持都直接变成我们的下一轮迭代。

## 为什么不是已有项目的复制

市面上已有不少优秀的同类项目，我们尊重它们，并说清差异：

- **agent-gogogo 借鉴了 agent workflow 的方法论思想，但不是 obra/superpowers 的 fork**。它不绑定特定开发流程（TDD、分支策略、代码审查协议），只留下跨场景通用的工作纪律：怎么判断路径、怎么识别卡点、怎么证明完成、怎么交接。
- **ai-memory-discipline 不是 claude-mem 这类自动记录工具**。它不解决"怎么自动记住"，解决"该不该记、记在哪、怎么取"——是记忆的判断和治理层，可以配合任何记忆工具使用。
- **ai-zh-writing 不是简单的 humanizer 词表替换**。去 AI 味只是表面，核心是恢复作者的判断。
- **ai-design-redlines 不是 frontend 模板生成器**。它不产出设计，只提供设计决策的检查清单。

## 边界

这些 Skill 是方法，不是运行时。它们不包含 Pawin Brain 的私有系统（记忆引擎、Hook、自动注入），只是方法论的公开投影——拿走就能用，不依赖我们的任何基础设施。

## 快速开始

```bash
git clone git@github.com:384961890-ui/pawin-skills.git
# 把需要的 skill 目录放进你 AI 宿主的 skills 目录
# 例如 Claude Code: ~/.claude/skills/
```

## 许可证

MIT。贡献规则见 [CONTRIBUTING.md](CONTRIBUTING.md)。

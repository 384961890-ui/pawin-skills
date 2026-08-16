# 视觉母语 Skill 交接

## 当前状态

- 分支：`codex/pawin-visual-language-v1`
- 草稿 PR：<https://github.com/384961890-ui/pawin-skills/pull/1>
- `ai-design-redlines` 已加入关系可视化分流：文字和表格都不如图时，才调用 `diagram-design`。

## 本次增量

- 明确 `ai-design-redlines` 与 `diagram-design` 的职责边界。
- 加入 Pawin profile、客户品牌 onboarding、9 节点上限和手机验收规则。
- 更新 Skill 默认提示与跨平台说明。

## 验证

- `git diff --check` 通过。
- Pawin profile 的正文与默认 profile 结构检查通过。
- 浅色与深色的主文字、次文字和强调色对比度均通过 WCAG AA。

## 未完成与下一步

- PR 仍为草稿，尚未合并。
- 新开 Codex 会话后复验两个 Skill 的自动发现与组合调用。

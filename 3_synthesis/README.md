# Synthesis 层

本层负责横向比较、human-in-the-loop 规则总结和最终分析文档。

## 入口

- `cross_case_comparison/` — 横向比较表
- `rule_summary/` — 规则总结
- `final_doc/` — 最终 synthesis 文档

## 规则

- 只有经过 human sign-off 的 final legal conclusions 可以进入 final_doc。
- 普通案例不能单独作为 rule anchor。
- paper card 只能作为 scholarly interpretation，不能写成 court rule。
- output 层不得强化、删改或新增 synthesis 层结论。

详见 `docs/synthesis-human-review-workflow.md`。

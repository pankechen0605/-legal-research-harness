# 法律研究管线模板

本项目是一个可复用的法律研究管线。它用于把原始法律材料逐步转化为 case cards、rule cards、paper cards、观察框架、横向比较、结论单元、最终总结文稿和展示材料。

核心原则：原始材料保持干净，单一材料先被消化，横向结论只能在 synthesis 层形成，最终法律判断必须经过人工确认。

## 目录分层

| 层级 | 目录 | 功能 | 红线 |
|---|---|---|---|
| 原始材料层 | `0_raw/` | 存放法条、案例、论文、官方材料、来源记录 | 不放 AI 总结 |
| 单材料消化层 | `1_digest/` | 生成 case card、rule card、paper card | 不做横向结论 |
| 观察框架层 | `2_framework/` | 设计观察字段、权重、topic config | 不写最终裁判规则 |
| 横向综合层 | `3_synthesis/` | 横向比较、规则关系、结论单元、最终 synthesis | final legal conclusion 需要人工 sign-off |
| 展示输出层 | `4_output/` | 总结文稿、PPT 提纲、handout | 不能新增或强化 synthesis 没有的结论 |

## 推荐入口

1. `00_START_HERE.md`
2. `docs/canonical-operating-flow.md`
3. `docs/layer-contracts.md`
4. `docs/reusability-model.md`

## 固定工作流

本项目的规范流程以 `docs/canonical-operating-flow.md` 为准：

```text
activate topic config
→ 0_raw 收材料
→ 1_digest 单材料消化
→ 2_framework 设计观察要素和权重
→ pilot 试跑
→ framework v1 lock
→ 批量 case cards
→ 3_synthesis/cross_case_comparison 横向比较
→ 3_synthesis/rule_summary + final_doc human-in-the-loop 规则总结 / 最终分析文档
→ 4_output 展示适配
```

## 协作角色

- Human：收集 raw、核验卡片、决定材料纳入、签署最终法律判断。
- Codex / Claude Code：结构整理、复核、索引、提示词、检查清单、非法律结论性的文档维护。
- MiMo：在给定材料边界内生成初稿或执行返工。
- NotebookLM / Gemini：可用于论文观点梳理，但不能把论文观点转写成法院规则。

所有 agent 均应遵守 `AGENTS.md`。

## 复用新主题

当研究主题切换时，复用 workflow 和模板，而不是复用旧主题结论。详见 `docs/reusability-model.md`。

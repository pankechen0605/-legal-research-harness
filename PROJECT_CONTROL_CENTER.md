# Project Control Center

本文件是当前项目的总控索引。它只用于导航、状态说明和后续治理建议，不新增法律结论，不替代任何 raw、digest、framework、synthesis 或 output 文件。

## 当前一句话状态

（填写当前项目状态）

## 五层结构入口

| 层级 | 目录 | 当前用途 | 入口 |
|---|---|---|---|
| 原始材料层 | `0_raw/` | 法条、司法解释、案例原文、论文原文、来源记录 | `0_raw/metadata/source-index.md` |
| 单材料消化层 | `1_digest/` | rule cards、case cards、paper cards | `1_digest/case_cards/README.md`；`1_digest/rule_cards/README.md`；`1_digest/paper_cards/` |
| 观察框架层 | `2_framework/` | topic config、观察要素、权重模型 | `2_framework/field_design/current_topic_config.md` |
| 横向综合层 | `3_synthesis/` | 规则关系、结论单元、final synthesis、风险控制 | `3_synthesis/README.md` |
| 展示输出层 | `4_output/` | 总结文稿、handout、PPT 提纲 | `4_output/summary/` |

总入口：

- [[README]]
- [[00_START_HERE]]

固定工作流：

- [[docs/canonical-operating-flow|canonical-operating-flow]]
- [[docs/layer-contracts|layer-contracts]]
- [[docs/synthesis-human-review-workflow|synthesis-human-review-workflow]]

## 明确禁止事项

- 不得把 AI 总结放进 `0_raw/`。
- 不得在 `1_digest/` 写横向结论。
- 不得把观察要素写成最终法律规则。
- 不得把论文观点写成法院规则。
- 不得把单案事实提升成一般法律结论。
- 不得把待核验内容写成结论。
- 不得让 `4_output/` 新增、强化、软化或改写 synthesis 层没有确认的结论。

## 维护记录

本文件首次建立于 2026-05-24。后续若项目状态发生变化，应同步更新本文件和 `_logs/workflow-log.md`。

# 从这里开始

这个文件是当前项目的入口导航。它不替代 `AGENTS.md` 和 `docs/canonical-operating-flow.md`，只是告诉后来接手的人应该先看哪里。

## 新主题启动

如果是全新研究主题，按以下顺序：

1. 阅读 `docs/canonical-operating-flow.md` 了解固定流程。
2. 阅读 `docs/reusability-model.md` 了解哪些可复用、哪些不可。
3. 运行 `_prompts/activate_topic_config_prompt.md` 生成 topic config。
4. 收集 raw 材料。
5. 生成 rule cards / paper cards。
6. 形成观察要素模型和权重模型。
7. 试跑 2-3 个案例。
8. 锁定 framework v1 后批量生成 case cards。

## 如果你要继续已有研究

先看：

1. `2_framework/field_design/current_topic_config.md`
2. `1_digest/case_cards/README.md`
3. `3_synthesis/README.md`
4. `PROJECT_CONTROL_CENTER.md`

## 如果你要复盘项目结构

先看：

1. `docs/project-structure-cleanup-plan.md`
2. `docs/layer-contracts.md`
3. `docs/canonical-operating-flow.md`

## 绝对不要做的事

- 不要把 AI 总结放进 `0_raw/`。
- 不要在 `1_digest/` 写横向结论。
- 不要把论文观点写成法院规则。
- 不要把单案事实提升成一般法律结论。
- 不要把待核验内容写成已确认结论。
- 不要让 `4_output/` 反向强化 synthesis 没有确认的内容。

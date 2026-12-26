# 上游来源

- 作者：Matt Pocock
- 仓库：[mattpocock/skills](https://github.com/mattpocock/skills)
- 固定提交：[`4ae2317ddb22b046e26455e4f9c9b3aaaf62212d`](https://github.com/mattpocock/skills/commit/4ae2317ddb22b046e26455e4f9c9b3aaaf62212d)
- 原目录：[`skills/productivity/grilling/`](https://github.com/mattpocock/skills/tree/4ae2317ddb22b046e26455e4f9c9b3aaaf62212d/skills/productivity/grilling)、[`skills/engineering/grill-with-docs/`](https://github.com/mattpocock/skills/tree/4ae2317ddb22b046e26455e4f9c9b3aaaf62212d/skills/engineering/grill-with-docs)
- 许可证：[MIT，Copyright (c) 2026 Matt Pocock](LICENSE)

本技能最初由上游 `grilling` 与 `grill-with-docs` 合并而成，名称取自上游的手动入口 [`grill-me`](https://github.com/mattpocock/skills/tree/4ae2317ddb22b046e26455e4f9c9b3aaaf62212d/skills/productivity/grill-me)，通过 `/grill-me`（Codex 为 `$grill-me`）调用。与上游的差异：

- `SKILL.md` 正文改为仓库作者自己编写的采访模式技能（interview-spec）的英文版：必须使用结构化提问工具、十个采访维度、六个步骤（对齐期望、按维度分轮采访、采访风格、判断结束时机、起草 SPEC、写入 SPEC）以及简短示例。上游 `grilling` 的设计树、frontier 与推荐答案机制不再使用。
- `COVERAGE.md`（各维度要弄清的内容与示例问题）与 `SPEC-FORMAT.md`（SPEC 模板）同样来自该采访模式，非上游文件。
- 优先遵循目标仓库既有的设计/SPEC 文档路径与结构约定（见 `COVERAGE.md` 第 11 节），未定义时默认写入 `docs/exec-plans/YYYY-MM-DD-<slug>.md`（取代采访模式原来的 `docs/SPEC.md`）。
- 提问节奏按决策依赖关系自适应：高杠杆根/分叉决策或复杂权衡单问 1 题，彼此独立且前置条件已满足的问题一次打包问 2–5 题，禁止同轮捆绑有前置依赖的问题；能从代码库核实的事实自行核实，有明确默认项时将推荐项置首（`(Recommended)`）。
- 显式固化带稳定编号的验收标准表（AC table）规范：`SKILL.md` 第 5 步、`COVERAGE.md` 第 10 节与 `SPEC-FORMAT.md` 第 11 节同步要求为每条可独立验证的承诺分配稳定编号（如 `AC-01`），写明起始状态、动作、可观察结果、测试边界、验证命令及替代边界/缺口，随 SPEC 一并确认，测试生成与执行留到实现阶段。
- 固化通用设计文档结构、正文/附录分工与自然易读写作规范：`COVERAGE.md` 新增第 11 节通用文档结构规范（Why/What/How/Verify+Check、模块/目录树与设计焦点、≤15 行概念骨架、树形可判定验收、禁 TODO/TBD）；`SKILL.md` 第 5 步与 `SPEC-FORMAT.md` 明确正文讲设计、将完整函数签名、长 schema/DDL、详尽枚举、路径迁移表与词汇表/ADR 草稿下沉可选 `## Appendix` / `附录`，并保持一条主心骨不重复与自然可读表达。
- 保留上游 `grill-with-docs` 的文档职责：读取同级 `domain-modeling` 技能维护术语表与 ADR（原为 Skill 工具调用，改为读取同级文件）。
- 保留 `disable-model-invocation: true` 与 Codex 的 `allow_implicit_invocation: false`，维持手动调用；`description` 与 `agents/openai.yaml` 相应调整。

安装时需同时安装 `domain-modeling`。此目录额外包含本来源记录，以及从上游根目录复制的许可证，确保单独安装时保留版权声明。更新时对照固定提交检查上述三个上游目录、依赖与调用策略，再通过 PR 更新内容和版本记录。

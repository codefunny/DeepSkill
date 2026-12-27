# DeepSkill

把项目里成熟的工程方法整理成可复用的流程、约定和模板，适用于软件项目与 AI 编码协作。内容借鉴了 [onevcat/Prowl](https://github.com/onevcat/Prowl) 中公开可见的方法实践，并已改写为可跨项目采用的通用材料；不是 Prowl 源码或项目专属配置的镜像。

## 快速开始

1. 先阅读 [`docs/methodology.md`](docs/methodology.md)，按风险挑选流程，不要求每项任务都走完整套。
2. 新功能或重要修复从 [`templates/plan.md`](templates/plan.md) 开始；若跨模块或由多个调用方依赖，先补 [`templates/contract.md`](templates/contract.md)。
3. 实施前写清可观察验收条件，按 [`templates/verification.md`](templates/verification.md) 选择最小充分验证。
4. 需要重复执行的 Agent 工作，复制 [`templates/agent-skill.md`](templates/agent-skill.md) 并填入前置条件、步骤、证据与清理要求。
5. 只有重要、持久的设计选择才记录到 [`templates/decision-log.md`](templates/decision-log.md)。

## 内容

- `docs/methodology.md`：风险分级的端到端工程方法、文档维护和 CI 原则。
- `docs/agent-workflow.md`：可直接采用的编码 Agent 工作约定。
- `templates/`：方案、接口契约、验证记录、Agent Skill 和决策记录模板。

## 原则

- 契约先行、事实可查、验证有证据。
- 文档差异驱动、尽量少改；不把文档变成工作日志。
- 自动化应明确前置条件、失败语义和清理路径。
- 结果要区分通过、失败、跳过和无法判定；缺少证据不等于通过。
- 按风险采用流程：简单改动轻量处理，复杂或高影响变更加强规划与验证。

## 来源与边界

这套方法归纳自 Prowl 的公开仓库实践：设计记录、CLI 契约、文档同步规程、Agent Skills、验证流程与 CI。具体流程应结合目标项目的语言、工具链、隐私要求和团队约定调整；本仓库不包含 Prowl 的代码或内部资料。

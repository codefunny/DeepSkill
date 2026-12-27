# DeepSkill

把可复用的工程方法包装为 **Agent Skills**：在支持 Skills 的编码 Agent 中安装一次，Agent 可按任务需要发现并调用对应流程，而不是把整套文档塞进每个项目的上下文。

## 安装到项目

在目标项目根目录运行：

```bash
npx skills add codefunny/DeepSkill
```

按 CLI 提示选择需要的 Skills 和目标 Agent。Skills CLI 会将选中的技能安装到项目的 Agent Skills 目录，并可按工具支持写入对应 Agent 的目录。该仓库为私有时，安装环境需要有 GitHub 读取权限。

安装后可在 Agent 对话中直接提出任务，例如：

- “这个跨模块功能先按 `engineering-plan` 帮我整理方案和验收条件。”
- “先用 `interface-contract` 定义 CLI 和服务之间的输入、输出与错误契约。”
- “按 `evidence-based-verification` 为这个 UI 行为设计可观察的验证。”
- “检查本次改动涉及的用户文档，只做有证据支持的最小同步。”

技能是否自动触发取决于所用 Agent 对 Skills 的支持和任务描述；也可直接在提示中点名。简单任务不需要强行调用复杂流程。

## 可用技能

| Skill | 适用场景 |
| --- | --- |
| `engineering-plan` | 重要功能、复杂修复、长期设计取舍 |
| `interface-contract` | 多模块、多个调用方或 Agent 并行协作 |
| `evidence-based-verification` | 设计测试断言、集成或 UI 验证方案 |
| `documentation-sync` | 根据代码改动保守同步用户文档 |
| `durable-decision` | 记录值得未来复用的架构和流程决策 |
| `agent-workflow-design` | 创建安全、可复现、失败语义明确的 Agent 流程 |

## 参考资料

- [`docs/methodology.md`](docs/methodology.md)：完整方法论和何时采用的建议。
- [`docs/agent-workflow.md`](docs/agent-workflow.md)：可按项目裁剪的通用 Agent 工作约定。
- [`templates/`](templates/)：方案、契约、验证、决策与 Skill 模板。
- [`.agents/skills/`](.agents/skills/)：技能源文件，每个 Skill 独立、按需加载。

## 适配原则

Skills 提供通用方法，不代替目标项目规则。落地时应补充项目自己的构建/测试命令、目录边界、分支约定、敏感数据处理和发布权限。外部安装器可能会将技能内容复制到目标项目；更新时按安装器提供的更新流程同步。

这些材料归纳并改写自公开工程实践，面向跨项目复用，不包含 Prowl 源码或项目专属配置。

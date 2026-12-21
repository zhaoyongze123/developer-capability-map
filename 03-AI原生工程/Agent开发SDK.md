# Agent开发SDK

> 能力地图 · AI原生工程 · 初版候选方案（官方入口尚未逐链接实时复核；版本、许可证、维护状态须在选型时验证）。

## 能力目标

采用成熟 Agent 运行时，领域层定义工具、权限、结构化输出与会话边界。

## 技术候选

| 方案 | 官方入口 | 负责的能力 |
|---|---|---|
| OpenAI Agents SDK | [官方资料](https://openai.github.io/openai-agents-python/) | Agent 工具与交接 |
| OpenAI Agents SDK JS | [官方资料](https://openai.github.io/openai-agents-js/) | TS Agent SDK |
| Pydantic AI | [官方资料](https://ai.pydantic.dev/) | 类型化 Python Agent |

## 选型与集成

- 采用成熟 Agent 运行时，领域层定义工具、权限、结构化输出与会话边界。
- 先识别现有项目的能力 owner；明确消费者、输入输出、状态来源、错误及替换边界。
- 不凭热度选型。核查官方文档、实际版本、授权与维护；做最小 PoC 后再进入产品。

## 实践验收

验证工具调用、取消、错误、模型替换、上下文和结构化输出。

## 能力记录

- 当前等级：未评估（见 [六级掌握模型](../个人能力矩阵/六级掌握模型.md)）。
- 实践证据：待补充。
- ADR：需要作出具体选型时填写 [架构决策模板](../知识沉淀模板/架构决策模板.md)。

[返回本领域目录](README.md) · [返回能力地图](../README.md)

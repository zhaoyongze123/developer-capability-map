# 多Agent协作平台

> 参考架构蓝图：用于组织成熟技术能力，不是现有私有项目源码或已部署成果。

## 用户与目标
配置多个职责明确的 Agent 与确定性协作流程；通过统一对话发起任务、观察协作、人工介入并取得产物。

## 领域模型
Agent、应用、会话、消息、WorkflowDefinition/Version、Run、NodeExecution、Attempt、Event、Artifact、HumanTask。

## 分层技术方案

| 层级 | 负责人及集成关系 |
|---|---|
| 前端 | React + assistant-ui + shadcn/ui + Motion Primitives + React Flow/ELK；Studio 配置与用户 Chat 分离，拓扑绑定具体 Run。 |
| 后端与数据 | NestJS + PostgreSQL + 可靠执行引擎（DBOS/Temporal/Restate 候选）+ SSE；DSL 控制流与消息状态独立，Run 生命周期管理。 |
| AI 能力 | 主 Agent 统一对话，工具触发异步 Workflow Run，返回 runId；各 Agent 独立执行，结果幂等回注。MCP 负责工具，A2A 负责 Agent 通信（按实际需求）。 |
| 基础设施 | 单机先 Docker Compose；反代、TLS、健康检查、数据备份；CI 验证类型、测试、依赖与安全；按需接入 OpenTelemetry。 |

## 依赖关系

```mermaid
flowchart LR
    U[用户] --> UI[产品前端]
    UI --> API[API 与应用服务]
    API --> D[领域模型与数据]
    API --> R[可选 AI 与任务执行]
    R --> D
    API --> O[日志与遥测]
    R --> O
```

## 工程验收
验证并行、条件、循环、人工挂起恢复、重试与返工区分、会话锁、事件去重、断线恢复与历史回放。

## 决策边界

- 先做最小真实业务闭环，明确数据唯一来源与模块接口，再引入额外技术。
- 上述为候选组合；正式采用前核验对应版本、许可、部署成本与替代方案，填写 [ADR](../知识沉淀模板/架构决策模板.md)。
- 参考 [技术选型总表](../开源技术选型库/技术选型总表.md)；不将未实施方案写成真实交付成果。

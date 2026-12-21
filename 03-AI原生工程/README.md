# AI原生工程

以能力分类组织技术选型，不以框架数量作为目标。

| 能力主题 | 代表方案 | 主要选型判断 |
|---|---|---|
| [Agent开发SDK](Agent开发SDK.md) | OpenAI Agents SDK、OpenAI Agents SDK JS、Pydantic AI | 采用成熟 Agent 运行时，领域层定义工具、权限、结构化输出与会话边界。 |
| [多Agent编排](多Agent编排.md) | LangGraph、AutoGen | 根据确定性流程、自主协作和监督需求选型；核验项目最新维护状态。 |
| [模型接入](模型接入.md) | Vercel AI SDK、LiteLLM | 提供商适配负责模型和流协议，不能重复构建 Agent 生命周期。 |
| [工具协议MCP](工具协议MCP.md) | MCP | 标准化模型可调用的工具，避免把普通 GUI API 原样暴露为 Agent 工具。 |
| [Agent通信A2A](Agent通信A2A.md) | A2A | 跨 Agent 或跨供应商通信采用明确任务协议；不取代 MCP 的工具职责。 |
| [检索增强RAG](检索增强RAG.md) | LlamaIndex、Haystack | 先定义文档结构切分、检索、重排、引用与权限，再决定框架。 |
| [向量检索](向量检索.md) | pgvector、Qdrant、Milvus | 关系数据与向量混合检索可先评估 pgvector；独立向量规模与吞吐需求另测。 |
| [知识图谱](知识图谱.md) | Neo4j | 多跳关系、图检索和知识关联是图数据库候选场景；不替代所有关系数据。 |
| [文档解析](文档解析.md) | Docling、Unstructured | 按文档类型、表格、OCR 和结构保留评估。 |
| [AI可观测性](AI可观测性.md) | Langfuse、Phoenix | 统一 trace/run/tool 关联，避免记录秘密与敏感输入。 |
| [AI评估](AI评估.md) | Ragas、DeepEval、Promptfoo | 离线数据集与真实任务验收结合，模型评分不能当唯一事实。 |
| [持久化执行](持久化执行.md) | Temporal、DBOS、Restate | 见后端可靠工作流；Agent 执行和持久生命周期分层。 |
| [AI产品交互与AX](AI产品交互与AX.md) | assistant-ui、AI Elements、MCP | 将面向人类的 UX 与面向 Agent 的 AX 区分；对话是任务入口，工具是业务意图接口。 |

[返回能力地图](../README.md)

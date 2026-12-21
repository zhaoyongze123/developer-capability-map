# 后端产品工程

以能力分类组织技术选型，不以框架数量作为目标。

| 能力主题 | 代表方案 | 主要选型判断 |
|---|---|---|
| [后端框架](后端框架.md) | NestJS、FastAPI、Spring Boot | AI/Python 生态偏 FastAPI，TS 全栈偏 NestJS，Java 企业生态偏 Spring Boot。 |
| [数据库选型](数据库选型.md) | PostgreSQL、MySQL、SQLite、Redis、Neo4j | 默认先评估关系型数据库；按实际图关系、缓存、嵌入式需求扩展，核查授权。 |
| [数据访问与ORM](数据访问与ORM.md) | Drizzle、Prisma、SQLAlchemy、MyBatis | 重 SQL 可控性考虑 Drizzle/MyBatis；领域和团队语言决定 ORM。 |
| [数据校验](数据校验.md) | Zod、Pydantic | 边界采用强类型契约、运行时校验并区分领域不变量。 |
| [身份认证](身份认证.md) | Better Auth、Keycloak、Auth.js | 根据单应用或统一身份中心选型；OIDC/SSO 需求评估 Keycloak。 |
| [权限管理](权限管理.md) | CASL、Casbin、OpenFGA | RBAC/ABAC/ReBAC 按领域模型选型，后端为唯一授权事实源。 |
| [可靠工作流](可靠工作流.md) | Temporal、DBOS、Restate | 根据步骤重放、状态、语言、部署复杂度及恢复需求比较，不与 BPMN 编辑器混淆。 |
| [BPMN流程](BPMN流程.md) | bpmn-engine、Camunda | 轻量内嵌 BPMN 与独立流程平台分别评估，区分流程执行和可靠底座；核查版本授权。 |
| [异步任务](异步任务.md) | BullMQ、Celery | 适合后台短任务；长生命周期、多步骤恢复需求单独评估持久化工作流。 |
| [消息队列](消息队列.md) | RabbitMQ、Kafka、NATS | 任务分发、日志事件流和低延迟通信是不同需求；先明确消费语义。 |
| [定时任务](定时任务.md) | NestJS Schedule、Quartz | 简单周期任务用框架调度；需要持久化、集群和复杂触发时单独评估。 |
| [全文检索](全文检索.md) | Meilisearch、Elasticsearch | 先评估数据库全文检索；复杂搜索再增加独立索引服务。 |
| [对象存储](对象存储.md) | MinIO | 区分元数据与文件本体；按部署需求核查项目当前维护与授权。 |
| [实时通信](实时通信.md) | SSE、WebSocket、Socket.IO | 服务端推送优先 SSE；双向实时协同评估 WebSocket/Socket.IO。 |
| [API契约](API契约.md) | OpenAPI、tRPC | 跨语言和外部集成优先 OpenAPI；TS 同仓内部可评估 tRPC。 |
| [数据库迁移](数据库迁移.md) | Flyway、Alembic、Drizzle Kit | 迁移必须版本化且可审查，不能仅依赖自动同步 schema。 |

[返回能力地图](../README.md)

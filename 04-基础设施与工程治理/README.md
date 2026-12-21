# 基础设施与工程治理

以能力分类组织技术选型，不以框架数量作为目标。

| 能力主题 | 代表方案 | 主要选型判断 |
|---|---|---|
| [容器化](容器化.md) | Docker、Docker Compose | 单机部署优先 Compose；明确镜像、网络、卷、环境变量。 |
| [容器编排](容器编排.md) | Kubernetes | 有多机、扩缩容、滚动发布等实际需求再引入，避免小项目过度设计。 |
| [网关](网关.md) | Traefik、Nginx、Kong | 根据 Docker 服务发现、静态反代、API 策略选择，避免重复网关。 |
| [持续集成与交付](持续集成与交付.md) | GitHub Actions、GitLab CI | 流水线先覆盖构建、类型、测试、审查再部署；密钥隔离。 |
| [单元与集成测试](单元与集成测试.md) | Vitest、Pytest、JUnit | 测试应匹配业务风险；单元、集成和契约分别验证。 |
| [端到端测试](端到端测试.md) | Playwright | 覆盖关键用户旅程、失败路径、权限和实际交互；截图不代替断言。 |
| [压力测试](压力测试.md) | k6、Locust | 按实际流量和 SLO 定义场景，不只测平均延迟。 |
| [可观测性](可观测性.md) | OpenTelemetry | 统一 trace、metric、log 的关联；避免无限标签与敏感数据。 |
| [指标监控](指标监控.md) | Prometheus、Grafana | 先建立可行动的 SLO、告警与仪表盘。 |
| [日志系统](日志系统.md) | Loki | 结构化日志、trace id、保留策略和访问隔离。 |
| [异常追踪](异常追踪.md) | Sentry | 按数据合规、部署和授权评估，聚合异常并关联版本。 |
| [安全扫描](安全扫描.md) | Trivy、Semgrep | 扫描策略需要配合依赖更新、secret 检查、人工安全审查。 |
| [架构治理](架构治理.md) | Steiger、dependency-cruiser | 把单向依赖、禁止重复能力及模块边界变成可执行规则。 |
| [Monorepo](Monorepo.md) | pnpm Workspace、Turborepo、Nx | 小型多包仓库先 pnpm workspace，任务图与缓存复杂时才引入额外框架。 |

[返回能力地图](../README.md)

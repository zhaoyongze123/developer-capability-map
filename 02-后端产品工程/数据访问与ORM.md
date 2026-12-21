# 数据访问与ORM

> 能力地图 · 后端产品工程 · 初版候选方案（官方入口尚未逐链接实时复核；版本、许可证、维护状态须在选型时验证）。

## 能力目标

重 SQL 可控性考虑 Drizzle/MyBatis；领域和团队语言决定 ORM。

## 技术候选

| 方案 | 官方入口 | 负责的能力 |
|---|---|---|
| Drizzle | [官方资料](https://orm.drizzle.team/) | TypeScript SQL ORM |
| Prisma | [官方资料](https://www.prisma.io/) | 类型化 ORM |
| SQLAlchemy | [官方资料](https://www.sqlalchemy.org/) | Python ORM |
| MyBatis | [官方资料](https://mybatis.org/) | Java SQL 映射 |

## 选型与集成

- 重 SQL 可控性考虑 Drizzle/MyBatis；领域和团队语言决定 ORM。
- 先识别现有项目的能力 owner；明确消费者、输入输出、状态来源、错误及替换边界。
- 不凭热度选型。核查官方文档、实际版本、授权与维护；做最小 PoC 后再进入产品。

## 实践验收

验证事务传播、N+1、连接池、批量写入和实际查询计划。

## 能力记录

- 当前等级：未评估（见 [六级掌握模型](../个人能力矩阵/六级掌握模型.md)）。
- 实践证据：待补充。
- ADR：需要作出具体选型时填写 [架构决策模板](../知识沉淀模板/架构决策模板.md)。

[返回本领域目录](README.md) · [返回能力地图](../README.md)

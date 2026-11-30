# 学成在线 plus — 业务与代码文档

> 本文档集基于仓库源码逐类逐接口分析生成，分析对象为 `master` 分支提交 `e6c7098 学成在线`。
> 所有结论均可在源码中定位；配置外置到 Nacos 的部分已明确标注"源码不可见"。

## 项目一句话

一个基于 **Spring Cloud Alibaba（Nacos）+ OAuth2/JWT** 的在线教育平台后端，覆盖"课程生产 → 审核发布 → 媒资转码 → 搜索 → 选课支付 → 学习"的完整链路，采用 **api/model/service 三层子模块** 的微服务拆分方式，配套 XXL-JOB + 消息表补偿 + RabbitMQ 实现分布式最终一致性。

## 关键事实速览

| 项 | 值 |
|---|---|
| 源码规模 | 310 个 Java 文件、29 个 pom.xml、约 30 张业务表 |
| 技术基线 | Java 8 / Spring Boot 2.3.7.RELEASE / Spring Cloud Hoxton.SR9 / Spring Cloud Alibaba 2.2.6.RELEASE |
| 主要存储 | MySQL 8（MyBatis-Plus 3.4.1）、Redis+Redisson、Elasticsearch 7.12.1、MinIO 8.4.3 |
| 异步与调度 | XXL-JOB 2.3.1、消息表 `mq_message` 补偿框架（message-sdk）、RabbitMQ（支付结果通知） |
| 认证 | Spring Security OAuth2 授权服务器 + JWT（对称密钥 `mq123`），网关 GlobalFilter 鉴权 |
| 仓库特征 | 单一提交、无 README、**无任何 SQL 脚本**、**无 Nacos 配置文件**、大量教学注释与 TODO |
| 运行前提 | 需自备 MySQL 表结构、Nacos 配置（`dev148` 命名空间）、MinIO/Redis/ES/XXL-JOB/RabbitMQ 环境 |

## 文档导航

| 文档 | 内容 | 适合读者 |
|---|---|---|
| [01-架构与技术栈](./01-架构与技术栈.md) | 技术版本矩阵、服务拓扑、模块依赖、配置中心、横切能力 | 架构师、后端开发 |
| [02-业务域与领域模型](./02-业务域与领域模型.md) | 七大业务域、核心概念、实体关系、状态码字典、业务规则 | 产品、业务分析、后端开发 |
| [03-模块代码地图](./03-模块代码地图.md) | 14 个模块的包结构、类清单、职责定位（代码级索引） | 接手代码的开发者 |
| [04-核心业务流程](./04-核心业务流程.md) | 9 条端到端流程的时序与分支（含课程发布、支付、登录等） | 全体 |
| [05-API接口清单](./05-API接口清单.md) | 所有 Controller 的 URL、方法、请求/响应、Feign 调用 | 前后端联调、测试 |
| [06-数据库与索引设计](./06-数据库与索引设计.md) | 表清单、关键字段、ES 索引与查询字段、表关系 | DBA、后端开发 |
| [07-异步任务与消息补偿](./07-异步任务与消息补偿.md) | message-sdk、XXL-JOB 任务、RabbitMQ 支付通知、缓存与静态化 | 后端开发 |
| [08-开发部署指南](./08-开发部署指南.md) | 启动顺序、Nacos 配置项、端口、api-test 用法、代码生成器 | 运维、新同学 |
| [09-代码现状与风险清单](./09-代码现状与风险清单.md) | 硬编码、未实现链路、缺陷、教学痕迹与改造建议 | 技术负责人、重构者 |

## 建议阅读顺序

1. 先看本文档和 `01`，建立全局印象；
2. 业务同学直接看 `02` 和 `04`；
3. 开发同学按 `03 → 05 → 06 → 07` 深入代码；
4. 准备运行时看 `08`，准备改造时必看 `09`。

## 服务与端口（来自 `api-test/http-client.env.json`）

| 服务 | 端口 | 网关前缀 |
|---|---|---|
| gateway | 63010 | — |
| learning-api | 63020 | `/learning` |
| content-api | 63040 | `/content` |
| media-api | 63050 | `/media` |
| auth-service | 63070 | `/auth` |
| checkcode | 63075 | `/checkcode` |
| search | 63080 | `/search` |
| system-service | 63110 | `/system` |

> orders-api 端口未在环境变量中登记；从支付二维码 URL 看，订单接口经网关 `/api/orders` 暴露。

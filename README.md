# OpsAgent — 企业智能运维与工单协同平台

## 项目介绍

OpsAgent 是一个正在开发的 Java + AI Agent 综合实战项目，面向模拟企业内部 IT 运维场景，采用模块化单体架构。

项目实现设备资产、维修历史、故障申报及工单全生命周期管理，并通过 AI Agent 多步骤调用业务工具，生成有依据的故障分析及结构化工单草稿。

Agent 负责查询、分析及草稿生成，用户负责人工确认，Java 后端负责身份认证、权限校验、业务约束及正式操作执行。

项目仅使用公开或模拟数据。

## 项目目标

采用业务驱动学习与 AI 协作开发方式。

- 核心项目：30天左右完成。
- 综合项目：40天左右完成。
- 优先实现可运行、可测试、可部署的完整业务闭环。
- 掌握必要的 Java 后端及 AI Agent 核心知识。

以上为开发目标，实际完成状态以功能实现及验收结果为准。

## 核心功能规划

- 用户认证、RBAC 及资源权限。
- 设备资产与维修历史管理。
- 工单审批、派单、领取、维修、验收及关闭。
- 事务、并发及幂等控制。
- 大模型接入及多步骤 Tool Calling。
- 结构化工单草稿、人工确认及安全审计。
- 核心业务测试及基本部署。

## 综合功能规划

- Redis 热点查询缓存及一致性。
- RabbitMQ 工单异步通知及消费幂等。
- Embedding 与带来源的 RAG 知识库。
- AI 评估及综合测试。
- Docker Compose 可复现部署。

## 当前技术栈

- Java 21
- IntelliJ IDEA 原生构建
- Git / GitHub
- Windows / PowerShell

## 目标技术栈

| 类别 | 技术 |
|---|---|
| 基础 | Java 21、Maven |
| 后端 | Spring Boot、Spring MVC、Spring AOP |
| 数据 | MyBatis、MySQL |
| 安全 | Spring Security、JWT |
| 中间件 | Redis、RabbitMQ |
| AI | Spring AI、Tool Calling、Embedding、RAG |
| 测试 | JUnit、Mockito |
| 接口 | REST API、OpenAPI |
| 部署 | Linux、Docker Compose、Actuator |

具体依赖版本及兼容性在实际接入时核实。

规划技术不代表已经实现。

## 当前开发状态

已完成历史工程初始化及总体业务设计：

- JDK 21、IDEA及Git工程初始化。
- 最小Java程序编译及运行验证。
- 业务边界及模块化单体架构设计。
- 工单生命周期及权限规则设计。
- Agent工具调用、人工确认及安全方案设计。

当前采用新的 D01–D09 开发路线。

下一步：D01 数据库与最小可运行后端。

正式数据库访问、运维业务及AI Agent功能尚未完成。

详细任务状态见 [项目进度](docs/progress.md)。

## 当前工程结构

```text
enterprise-operations-platform/
├── src/
│   └── main/
│       └── java/
│           └── com/opsagent/
│               └── OpsAgentApplication.java
├── docs/
│   ├── design.md
│   ├── progress.md
│   └── evaluation.md
├── .gitignore
└── README.md
```

后续根据实际开发需要增加Maven配置、资源文件、测试、SQL、知识库及部署文件。

## 当前运行方式

环境要求：JDK 21。

在项目根目录执行：

```powershell
javac -encoding UTF-8 -d out src/main/java/com/opsagent/OpsAgentApplication.java
java -cp out com.opsagent.OpsAgentApplication
```

预期输出：

```text
OpsAgent started successfully.
```

也可以使用 IntelliJ IDEA 配置 JDK 21 后运行入口类。

当前入口仅用于工程初始化验证，不代表正式后端业务已实现。

正式 Spring Boot 运行方式在 D01 完成后更新。

## 项目文档

- [需求与架构设计](docs/design.md)
- [开发任务与项目进度](docs/progress.md)
- [测试与评估记录](docs/evaluation.md)

## 开发原则

- 业务闭环优先，技术服务于实际需求。
- 充分使用AI辅助，提高开发效率。
- 掌握必要核心知识及关键业务逻辑。
- 安全、正确性及数据一致性优先。
- 根据真实运行和测试结果记录项目成果。
- 不提交密钥、密码、真实敏感数据及编译产物。

Java基础与数据结构算法学习独立并行，总体学习路线由 java-dsa 仓库维护。
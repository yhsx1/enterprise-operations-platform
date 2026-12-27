# OpsAgent — 企业智能运维与工单协同平台

## 项目介绍

OpsAgent 是一个正在开发的 Java + AI Agent 综合实战项目，面向模拟企业内部 IT 运维场景，采用模块化单体架构。

项目旨在实现设备资产管理、故障申报、维修历史查询及工单全生命周期管理，并通过 AI Agent 多步骤调用业务工具，生成有依据的故障分析和结构化工单草稿。

Agent 负责查询、分析及草稿生成，用户负责人工确认，Java 后端负责身份认证、权限校验、业务约束及正式操作执行。

项目仅使用公开或模拟数据。

## 功能规划

- 用户认证、RBAC 及资源权限。
- 设备资产与维修历史管理。
- 运维工单审批、派单、维修、验收及关闭。
- 事务管理及关键并发控制。
- 大模型接入与多步骤 Tool Calling。
- 结构化工单草稿、人工确认及安全审计。
- 核心业务测试、安全测试及部署。
- Redis 缓存、RabbitMQ 异步通知及 RAG 知识库（重点争取）。

以上为规划功能，实际完成状态见项目任务清单。

## 当前技术栈

- Java 21
- IntelliJ IDEA 原生构建
- Git / GitHub
- Windows / PowerShell 开发环境

## 规划技术栈

Java 21、Maven、Spring Boot、Spring MVC、Spring AOP、
MyBatis、MySQL、Spring Security、JWT、Spring AI、
Tool Calling、JUnit、Mockito、OpenAPI、Linux。

Redis、RabbitMQ、Embedding、RAG、Docker Compose
为重点争取的技术实践内容。

具体依赖版本及兼容性在对应开发阶段核实。

## 当前开发状态

已完成 P00 总体规划与工程初始化、P01 业务需求与架构设计，下一阶段为 P02 MySQL 与数据库设计。

已完成：

- 项目定位、业务边界及总体架构方向确认。
- JDK 21 与 IntelliJ IDEA 工程初始化。
- 最小 Java 程序的 IDE 及命令行编译运行验证。
- Git 本地仓库初始化及 GitHub 连接验证。
- 核心业务需求与工单生命周期设计。
- RBAC、资源权限及模块化单体设计。
- Agent 工具调用、结构化草稿、人工确认及安全机制设计。

当前已完成工程初始化和总体设计，尚未实现正式运维业务、数据库访问及 AI Agent 功能。

详细开发进度见 [项目任务清单](docs/progress.md)。

## 工程结构

```text
enterprise-operations-platform/
├── src/
│   └── main/
│       └── java/
│           └── com/
│               └── opsagent/
│                   └── OpsAgentApplication.java
├── docs/
│   ├── design.md
│   ├── progress.md
│   └── evaluation.md
├── .gitignore
└── README.md
```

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

也可以使用 IntelliJ IDEA 打开项目，配置 JDK 21，
将 src/main/java 设置为源码根目录，
然后运行 OpsAgentApplication 的 main 方法。

当前入口仅用于工程初始化验证，不代表正式业务系统已实现。

## 项目文档

- [需求与架构设计](docs/design.md)
- [开发任务与项目进度](docs/progress.md)
- [测试与评估记录](docs/evaluation.md)

## 开发原则

- Java 后端与 AI Agent 业务闭环优先。
- 与 Java 基础及算法学习双线并行。
- 按实际业务需求逐步引入技术组件。
- 安全、正确性及数据一致性优先。
- 不提交密钥、密码、真实敏感数据及编译产物。

共享学习路线及总进度由 java-dsa 仓库维护。
---
name: dayima-optimizeconfig
description: 整理和核查 Dayima 的 Maven 与 Spring Boot 项目配置。适用于合并环境配置、保留父 POM 属性、迁移 XML 装配和 Quartz 任务、合并 Redis 或线程池 Bean，以及统一 startup 和 assembly 打包。
---

# Dayima 项目配置整理

先明确目标模块、实际部署环境和本次授权的改动范围。逐模块核对 POM、资源配置、启动类、Bean 注册、assembly 和部署入口。沿着「属性来源 → Maven 过滤 → Spring 加载 → 业务读取」确认配置是否生效。用户只要求核查时，给出代码和运行依赖的证据。

整理 Forum 或需要参考 Mall 配置和 RMC 启动模板时，读 [Forum 配置整理案例](references/forumapi.md)。

## 环境与属性来源

- 各环境一致的运行参数放进 `application.properties`，环境有差异的参数放进对应的 `application-<profile>.yaml`。每个实际环境维护一份配置，合并 `testxxx.yaml` 之类的重复变体前先核对部署引用。项目仅使用 `test` 和 `product` 时，清理 `develop` profile 及其引用，并确认默认构建所选的环境。
- 原来从父 POM 继承的值，继续通过模块 POM 的稳定属性名引用。环境 profile 可选择不同的父 POM 值，配置文件统一引用 `@redis.host@`、`@dubbo.registry.url@` 这样的模块属性。核对这些占位符确实经过项目的 Maven 资源过滤。
- 模块 POM 中直接写入的运行参数迁到对应配置文件。依赖版本、打包参数和用于选择环境的构建属性继续由 Maven 管理。保留运行时 `${...}` 占位符的解析语义。
- 将 `redis.properties`、`tomcat.properties` 等散落属性文件中的生效值归入应用配置，再同步 `@PropertySource`、`@InitDefaults(propertyLocations)`、XML、assembly 和部署脚本的引用。区分框架加载与业务读取，确认配置键和 Bean 的实际消费路径后再清理。

## Spring 装配和定时任务

- 优先用 `@Configuration`、`@Bean` 和组件扫描装配 Bean。适合组件扫描的类可直接加 `@Component`。核对启动类的扫描范围或 `@Import`，确认新定义可达，再删除重复的 XML 注册。保留仍由框架使用的 XML，例如带 SQL 的 MyBatis Mapper。
- 清理别名前搜索 Java、XML 和配置文件中的 `@Resource`、`@Qualifier`、`@Async`、按名查找与 `ref`。统一调用名后再删别名。排查 `SpringUtils` 时同时检查静态上下文设置和生命周期回调，确认上下文确实会被初始化。
- 合并 Redis 时逐环境比较连接地址、端口、认证、DB、连接模式和读写语义。等价连接可共享工厂，按序列化和缓存用途保留必要的 Template。同步引用后移除重复配置、连接、Service 和别名。
- 合并业务线程池时核对提交点、隔离用途、容量和拒绝策略。使用统一的注入名，保留明确承担独立业务负载的池。判断未使用的池时区分 Bean 定义、字段注入和实际任务提交。
- 将 Quartz 任务迁到 Spring 调度时启用 `@EnableScheduling` 并配置调度线程池。按原触发器核对 Cron、时区、首次执行、多个触发时间及重叠执行语义。固定且环境一致的 Cron 可以直接写在对应任务上。验证新调度入口后清理 Quartz 注册和纯转发的基类。XXL-JOB 等已有独立调度入口按其原方式管理。

## 启动与打包

- 使用用户指定的 startup 模板时保留脚本主体和启停流程。以模板约定的配置提供启动类和其他入口参数。从各模块旧脚本中提取原 JVM 参数，分别填入模板的 `JAVA_OPTS` 和 `JAVA_MEM_OPTS`。核对发布实际调用的 `bin/startup` 或 `bin/start`。
- 同步修改 `assembly.xml` 和资源过滤，使 `conf/` 包含 `application.properties`、当前环境的 YAML 及确实需要的资源。检查配置和 XML 是否由 `conf/` 或 JAR 提供，以及 `conf` 与 `lib/*` 在类路径中的顺序。
- 检查分实例部署的 HTTP 端口和 Dubbo QoS 端口来自哪里。旧部署脚本若修改已迁走的文件，更新对应的配置读取或实例覆盖参数。核对产物名称、解包目录和启动入口与发布脚本一致。

## 验证

1. 搜索已迁移属性、旧文件名、Bean 名和旧任务注册点的剩余引用，逐一确认用途。
2. 构建受影响模块的实际部署 profile。检查发布包内的配置文件、环境选择、过滤后的占位符、启动脚本、JVM 参数和依赖。核对 Spring Boot 的 YAML 加载依赖，例如 SnakeYAML，是否在运行类路径上。
3. 对整理过的装配和调度，核对实际 Bean 注册和任务入口。验证外部服务依赖的配置时，说明结论来自源码、构建产物还是已运行实例。

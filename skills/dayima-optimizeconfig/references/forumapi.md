# Forum 配置整理案例

## 对照项目

- `mall/mall-server` 的 `application.properties`、环境 YAML 和 `assembly.xml` 用作配置分层参考。
- `yoloho-rmc/yoloho-rmc-provider/src/main/assembly/bin/startup` 用作启动模板。模板从 `conf/application.properties` 的 `manifest.mainclass` 读取启动类，以 `conf` 和 `lib/*` 作为类路径。
- Forum 的发布模块为 `forum-provider`、`forum-consumer`、`forum-h5-consumer` 和 `forumapi-processor`。前三个模块使用 `bin/startup`，Processor 使用 `bin/start`。两种文件名都可采用同一模板。

## Maven 和应用配置

Forum 用 `test` 和 `product`。`profiles.active` 同时决定 `spring.profiles.active=@profiles.active@` 的过滤结果和 assembly 选取的 `application-${profiles.active}.yaml`。各模块在公共配置中声明各自的 `manifest.mainclass`。

父 POM 提供环境地址时，在模块 POM 维护逻辑名。以下是测试环境所用的引用方式，生产 profile 对应替换为父 POM 中的生产属性。

```xml
<properties>
    <redis.host>${dayima.redis.host.office}</redis.host>
    <dubbo.registry.url>${dayima.zookeepers.office}</dubbo.registry.url>
</properties>
```

应用配置使用过滤后的 `@redis.host@` 和 `@dubbo.registry.url@`。生产 profile 即使选用 `${dayima.redis.host.hangzhou}`，应用配置也继续引用 `@redis.host@`。消费 Redis、Dubbo 的 Java 和 XML 读取 Spring 属性。

部署脚本原先逐实例改 `conf/tomcat.properties` 的 `server.port` 和 `conf/dubbo.properties` 的 `dubbo.application.qos-port`。配置迁移后，按新的配置载体设置这两项，检查 Consumer 和 H5 每个实例的端口配对。Dubbo 注册地址、Web 端口和 QoS 端口分别核对。

## Bean 和调度

- Provider 的普通异步提交统一注入 `taskExecutor`，推荐任务单独使用 `recommendTaskExecutor`。Consumer 的 `taskExecutorDSP` 只有注入、无提交点，可一起移除 Bean 和注入字段。H5 的普通 `taskExecutor` 有帖子详情、反作弊等调用。
- Provider 核对通用 Redis、队列 Redis 和举报 Redis 的实际连接配置后合并等价连接。调用使用 `redisTemplate`、`cacheRedisTemplate` 和 `redisService`，各 Template 的序列化契约按用途保留。
- Processor 使用 `@EnableScheduling` 和 `spring.task.scheduling.*` 配置调度池。`RecommendSendMsgTask` 将原先配置项间接指定的固定时间移到任务的 `@Scheduled`。热评等任务应检查所有原触发点和代码内的追加调度。删除 `BaseTask` 前核对剩余继承关系及生命周期职责。由 XXL-JOB 控制的数据同步仍沿用对应的任务入口。

## 配置生效的证据

- Consumer 的 `messages.properties` 由 `@InitDefaults` 加载，Spring Boot 也能把它作为默认 `MessageSource`。判断文案来源时追到 `MsgBean.setFailure` 和异常处理。小组搜索接口直接传入错误文案，返回码碰巧与文件中的键相同也不足以证明读取了配置。
- Consumer 和 H5 的 `sentinelPort` 会写入 `csp.sentinel.api.port`。核对 Sentinel 运行依赖、打包类和 Bean 注册，才能判断对应端口和限流是否启用。Forum 的 `spring-common` Sentinel 依赖为 `provided`，当前发布包未带入 Sentinel。Consumer 的 `16000` 另有 Dubbo QoS 配置。

## 发布包检查

在仓库根目录对受影响 profile 执行打包。根据改动范围选择模块并按需使用 `-am`，例如全量验证可运行以下命令。

```powershell
mvn -B -Ptest '-Dmaven.test.skip=true' package
mvn -B -Pproduct '-Dmaven.test.skip=true' package
```

每次构建后立即检查对应产物，避免同名文件被下一次打包覆盖。用 `tar -tf` 核对包的顶层目录和 `bin/`、`conf/`、`lib/`，用 `tar -xOf` 查看必要的非敏感配置项。检查 profile 过滤结果、启动类、旧属性文件的去留以及环境 YAML 是否与当前包一致。有 Bash 时可对新启动脚本及相关部署脚本执行 `bash -n`。

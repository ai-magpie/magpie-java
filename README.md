<!-- 本文件由 scripts/build.ts 从 data/ 自动生成，请勿直接编辑；修改 data/ 后运行 `npm run build`。 -->

# Magpie Java

> 从 JDK 选型到上线交付，按研发链路整理。

**[在线浏览](https://ai-magpie.github.io/magpie-java/)**

一份值得关注的 Java 框架、库、工具与资源清单。

收录 554 个项目 · 数据更新 2026-12-05

## 目录

- [JDK 与运行时](#jdk-与运行时)
- [基础工具库](#基础工具库)
- [构建与依赖](#构建与依赖)
- [代码质量](#代码质量)
- [应用框架](#应用框架)
- [Web 与 API](#web-与-api)
- [网络与底层](#网络与底层)
- [命令行与终端](#命令行与终端)
- [数据访问](#数据访问)
- [存储与检索](#存储与检索)
- [序列化](#序列化)
- [文档与内容](#文档与内容)
- [安全](#安全)
- [消息与事件](#消息与事件)
- [服务治理](#服务治理)
- [调度与流程](#调度与流程)
- [数据工程](#数据工程)
- [测试](#测试)
- [可观测性](#可观测性)
- [性能与诊断](#性能与诊断)
- [交付与运维](#交付与运维)
- [AI 与智能应用](#ai-与智能应用)
- [平台与领域](#平台与领域)
- [学习与规范](#学习与规范)
- [社区与资讯](#社区与资讯)

## JDK 与运行时

JDK 发行版、版本管理、JVM 语言与字节码工具，不含应用框架。

- [Eclipse Temurin](https://adoptium.net/) — Adoptium 维护的 OpenJDK 构建，社区最常用的免费 LTS 发行版。
- [Azul Zulu](https://www.azul.com/downloads/) — Azul 的 OpenJDK 构建，覆盖主流平台与多个 JDK 版本。
- [BellSoft Liberica JDK](https://bell-sw.com/libericajdk/) — 可选带 JavaFX 与精简运行时的 OpenJDK 发行版，适合桌面与容器。
- [Amazon Corretto](https://aws.amazon.com/corretto/) — AWS 提供的免费 OpenJDK 发行版，承诺长期免费更新。
- [Microsoft Build of OpenJDK](https://learn.microsoft.com/java/openjdk/) — 微软维护的 OpenJDK 构建，Azure 与 Windows 平台支持完善。
- [IBM Semeru Runtime](https://developer.ibm.com/languages/java/semeru-runtimes/) — 基于 Eclipse OpenJ9 的 OpenJDK 发行版，内存占用与启动开销更低。
- [Oracle JDK](https://www.oracle.com/java/technologies/downloads/) — 官方参考实现，含商业支持选项；生产使用需留意许可证与更新政策。
- [Alibaba Dragonwell](https://dragonwell-jdk.io/) — 阿里巴巴维护的 OpenJDK 发行版，面向大规模服务端与云场景。
- [GraalVM](https://www.graalvm.org/) — 支持 Native Image 提前编译的 JDK 发行版，可显著缩短启动时间。
- [OpenJDK CRaC](https://openjdk.org/projects/crac/) — 检查点与恢复运行时，让 JVM 从快照启动，接近瞬时。
- [SDKMAN!](https://sdkman.io/) — 命令行管理多个 JDK 与 JVM 工具版本，切换只需一条命令。
- [jenv](https://www.jenv.be/) — 按目录切换 JDK 版本，适合同机维护多个项目。
- [mise](https://mise.jdx.dev/) — 跨语言运行时版本管理器，支持按目录切换 JDK 等工具链。
- [Kotlin](https://kotlinlang.org/) — 与 Java 完全互操作的 JVM 语言，空安全与协程是代表特性。
- [Scala](https://www.scala-lang.org/) — 融合函数式与面向对象的 JVM 语言，大数据生态使用广泛。
- [Groovy](https://groovy-lang.org/) — 动态类型的 JVM 语言，Gradle 与脚本化场景常见。
- [Clojure](https://clojure.org/) — Lisp 方言的 JVM 语言，强调不可变数据与函数式编程。
- [ASM](https://asm.ow2.io/) — 字节码操作与分析框架，许多代码生成和增强工具的地基。
- [Byte Buddy](https://bytebuddy.net/) — 高层字节码生成库，运行时动态代理与 Mock 框架常用。
- [Javassist](https://www.javassist.org/) — 以源码级 API 操作字节码，适合快速实现动态代理。
- [ClassGraph](https://github.com/classgraph/classgraph) — 高性能类路径与模块扫描库，运行时发现类与注解。
- [Jandex](https://github.com/smallrye/jandex) — 类与注解索引库，Quarkus、WildFly 等框架借此加速启动扫描。
- [CFR](https://www.benf.org/other/cfr/) — Java 反编译器，输出可读性高，适合排查依赖与学习字节码。
- [Java 版本支持矩阵](https://endoflife.date/java) — 各 JDK 版本的发布与支持截止时间，选型前先看这张表。

## 基础工具库

与框架无关的通用库：集合、工具、日期、缓存、并发与响应式原语。

- [Guava](https://github.com/google/guava) — Google 的 Java 核心库，集合、缓存、I/O 与并发工具齐全。
- [Eclipse Collections](https://eclipse.dev/collections/) — 同时支持对象与原始类型的高性能集合框架。
- [Vavr](https://vavr.io/) — 提供不可变集合与函数式数据类型的函数式库。
- [fastutil](https://fastutil.di.unimi.it/) — 原始类型特化的集合库，大数据场景内存效率高。
- [Apache Commons](https://commons.apache.org/) — Apache 的通用工具库，包括集合、字符串、IO、日期、加密等。
- [Apache Commons Collections](https://commons.apache.org/proper/commons-collections/) — Apache 的集合扩展，Bag、MultiValuedMap 等类型齐全；新项目建议使用 4.x。
- [Apache Commons Lang](https://commons.apache.org/proper/commons-lang/) — 字符串、反射与对象操作的常用补充工具。
- [Apache Commons IO](https://commons.apache.org/proper/commons-io/) — 文件与流操作的实用工具集合。
- [Apache Commons Text](https://commons.apache.org/proper/commons-text/) — 字符串相似度、转义与变量替换等文本工具。
- [Hutool](https://hutool.cn/) — 国产全能工具库，把常见零碎操作收进一套 API。
- [Joda-Time](https://www.joda.org/joda-time/) — Java 8 之前的事实标准日期库，老项目仍在用。
- [ThreeTen-Extra](https://www.threeten.org/threeten-extra/) — java.time 的扩展，补充区间、季度等缺失类型。
- [JavaMoney Moneta (JSR 354)](https://javamoney.github.io/ri.html) — JSR 354 金额与货币 API 的参考实现，处理多币种与精度。
- [Caffeine](https://github.com/ben-manes/caffeine) — 高性能本地缓存，命中率与并发表现优于 Guava Cache。
- [Ehcache](https://www.ehcache.org/) — 成熟的进程内缓存，支持堆外存储与持久化。
- [JCTools](https://github.com/JCTools/JCTools) — 并发队列的补充实现，面向低延迟场景。
- [Agrona](https://github.com/aeron-io/agrona) — 低延迟系统的基础数据结构与缓冲工具。
- [LMAX Disruptor](https://lmax-exchange.github.io/disruptor/) — 无锁环形队列，用于高吞吐的线程间消息传递。
- [Reactor](https://projectreactor.io/) — JVM 响应式库，Flux 与 Mono 支持背压与组合。
- [Reactive Streams](https://github.com/reactive-streams/reactive-streams-jvm) — 异步流处理与背压的标准规范，Reactor/RxJava 的底座。
- [RxJava](https://github.com/ReactiveX/RxJava) — JVM 上的响应式扩展库，用流式 API 组合异步与事件。
- [Apache Commons Codec](https://commons.apache.org/proper/commons-codec/) — Base64、Hex 与摘要算法的常用封装。
- [cron-utils](https://github.com/jmrozanec/cron-utils) — Cron 表达式解析与人类可读描述，调度配置常用。

## 构建与依赖

构建、依赖与发布工具，含脚手架与代码生成，不含 CI。

- [Apache Maven](https://maven.apache.org/) — 约定优于配置的项目管理与构建工具，企业项目最常见。
- [Gradle](https://gradle.org/) — 基于 Groovy/Kotlin DSL 的构建工具，增量构建与缓存强。
- [Shadow](https://github.com/GradleUp/shadow) — Gradle 插件，构建包含依赖的 fat jar。
- [Bazel](https://bazel.build/) — Google 开源的跨语言构建系统，适合大型单体仓库。
- [Mill](https://mill-build.org/) — Scala 生态起家的构建工具，配置即代码、构建速度快。
- [sbt](https://www.scala-sbt.org/) — Scala 生态的主流构建工具，支持增量编译与多项目构建。
- [Apache Ant](https://ant.apache.org/) — 基于 XML 的老牌构建工具，遗留企业项目仍在维护。
- [Maven Central](https://central.sonatype.com/) — Java 依赖的中央仓库，发布与检索都从这里开始。
- [Nexus Repository](https://www.sonatype.com/products/sonatype-nexus-repository) — 制品仓库管理，托管 Maven 与容器镜像等依赖。
- [Renovate](https://docs.renovatebot.com/) — 自动提交依赖升级 PR，可按包配置合并策略。
- [Dependabot](https://github.com/dependabot) — GitHub 原生依赖更新，支持 Maven 与 Gradle。
- [OpenRewrite](https://docs.openrewrite.org/) — 基于配方的自动化重构，批量升级依赖与框架版本。
- [JReleaser](https://jreleaser.org/) — 一条命令完成发布：制品、校验和、公告与包管理器。
- [Docker Maven Plugin](https://github.com/fabric8io/docker-maven-plugin) — 从 Maven 构建并运行 Docker 镜像。
- [git-commit-id Maven Plugin](https://github.com/git-commit-id/git-commit-id-maven-plugin) — 把 Git 提交信息注入构建与运行时。
- [Frontend Maven Plugin](https://github.com/eirslett/frontend-maven-plugin) — 在 Maven 构建中安装并运行 Node.js 前端工具链。
- [Dependency Analysis Gradle Plugin](https://github.com/autonomousapps/dependency-analysis-gradle-plugin) — 分析 Gradle 依赖与插件，给出精简建议。
- [Spring Initializr](https://start.spring.io/) — Spring 项目脚手架，勾选依赖即生成可运行工程。
- [JHipster](https://www.jhipster.tech/) — 生成 Spring Boot 加前端的全栈应用骨架。
- [Micronaut Launch](https://micronaut.io/launch/) — Micronaut 项目的官方脚手架。
- [code.quarkus.io](https://code.quarkus.io/) — Quarkus 官方项目生成器，勾选扩展即可生成可运行工程。
- [MapStruct](https://mapstruct.org/) — 编译期生成 Bean 映射代码，无反射、类型安全。
- [Lombok](https://projectlombok.org/) — 用注解消除样板代码，注意与 IDE 和编译器版本的兼容。
- [Immutables](https://immutables.org/) — 编译期生成不可变值对象与 Builder。
- [AutoValue](https://github.com/google/auto/tree/main/value) — 编译期生成不可变值对象，Google 出品的注解处理器。
- [OpenAPI Generator](https://openapi-generator.tech/) — 从 OpenAPI 描述生成客户端、服务端与文档。

## 代码质量

静态分析、格式化、架构约束与覆盖率，守住代码底线。

- [SpotBugs](https://spotbugs.github.io/) — 字节码级静态分析，查空指针、并发与资源泄漏。
- [Infer](https://github.com/facebook/infer) — Facebook 的静态分析工具，验证代码正确性。
- [PMD](https://pmd.github.io/) — 源码级规则检查，覆盖坏味道与常见错误。
- [Spoon](https://github.com/INRIA/spoon) — 分析并转换 Java 源码的库，适合自定义重构。
- [Checkstyle](https://checkstyle.org/) — 编码规范检查，团队风格统一的基础设施。
- [Alibaba Java Coding Guidelines](https://github.com/alibaba/p3c) — 阿里巴巴 Java 开发手册的配套插件与 PMD 规则，国内团队常用。
- [Error Prone](https://errorprone.info/) — Google 的编译期检查器，把常见 Bug 挡在编译阶段。
- [NullAway](https://github.com/apache/nullaway) — 基于 Error Prone 的空安全静态检查，运行开销低。
- [Checker Framework](https://checkerframework.org/) — 可插拔的类型检查框架，在编译期校验空安全、不可变等约束。
- [JSpecify](https://github.com/jspecify/jspecify) — 跨 IDE、编译器与静态分析工具的空安全注解标准。
- [SonarQube](https://www.sonarsource.com/products/sonarqube/) — 代码质量平台，聚合 Bug、漏洞与覆盖率。
- [SonarLint](https://www.sonarsource.com/products/sonarlint/) — IDE 内实时运行 Sonar 规则，写完就发现问题。
- [Spotless](https://github.com/diffplug/spotless) — 统一格式化与许可证头，支持多种格式化器。
- [google-java-format](https://github.com/google/google-java-format) — Google 风格的格式化工具，可与 IDE 集成。
- [palantir-java-format](https://github.com/palantir/palantir-java-format) — 基于 google-java-format 的 120 列格式变体。
- [ArchUnit](https://www.archunit.org/) — 用测试守护架构约束，防止分层被悄悄破坏。
- [jMolecules](https://github.com/xmolecules/jmolecules) — 用注解表达 DDD 与架构概念，配合 ArchUnit 校验。
- [jQAssistant](https://jqassistant.github.io/jqassistant/) — 把代码结构导入图数据库，做架构与依赖查询。
- [JaCoCo](https://www.jacoco.org/jacoco/) — JVM 代码覆盖率工具，Maven/Gradle 集成成熟。
- [PIT Mutation Testing](https://pitest.org/) — 变异测试，评估测试是否真的能发现缺陷。
- [Revapi](https://revapi.org/) — 二进制兼容性检查，库升级前先看有没有破坏 API。
- [japicmp](https://siom79.github.io/japicmp/) — 对比两个版本的二进制与源码兼容性，Maven/Gradle 集成。

## 应用框架

一站式应用框架与 IoC 容器：Spring、Quarkus、Micronaut 与 Jakarta EE。

- [Spring Boot](https://spring.io/projects/spring-boot) — 约定优于配置的 Spring 应用骨架，生态与文档最完整。
- [Spring Framework](https://spring.io/projects/spring-framework) — IoC 容器与 AOP 基础，Spring 全家桶的核心。
- [Dagger](https://dagger.dev/) — 编译期依赖注入框架，无反射，适合 Android 与服务端。
- [Guice](https://github.com/google/guice) — Google 的轻量依赖注入容器，注解驱动、启动快。
- [Spring Modulith](https://spring.io/projects/spring-modulith) — 在单体应用里划模块边界，支持模块事件与文档化。
- [Quarkus](https://quarkus.io/) — 面向 GraalVM 与容器的云原生框架，启动快、内存低。
- [Micronaut](https://micronaut.io/) — 编译期依赖注入，启动快，适合 Serverless 与微服务。
- [Helidon](https://helidon.io/) — Oracle 的云原生框架，提供 SE 与 MP 两种编程模型。
- [Eclipse Vert.x](https://vertx.io/) — 基于事件循环的响应式工具包，适合高并发 I/O。
- [Play Framework](https://www.playframework.com/) — Java 与 Scala 的全栈 Web 框架，异步非阻塞、支持热重载。
- [Solon](https://solon.noear.org/) — 国产轻量级应用框架，主打启动快与低内存，兼容 Java 8+。
- [WildFly](https://www.wildfly.org/) — 红帽维护的 Jakarta EE 应用服务器。
- [Azul Payara Server](https://www.azul.com/products/payara-server/) — Jakarta EE 应用服务器，现由 Azul 维护，提供社区与商业版。
- [Open Liberty](https://openliberty.io/) — IBM 开源的应用服务器，启动快、可按需裁剪。
- [Apache TomEE](https://tomee.apache.org/) — 构建在 Tomcat 之上的 Jakarta EE 实现，轻量。
- [Eclipse GlassFish](https://glassfish.org/) — Jakarta EE 参考实现，适合规范验证与兼容性测试。
- [Dropwizard](https://www.dropwizard.io/) — 把 Jetty、Jackson、Metrics 拼成开箱即用的服务框架。

## Web 与 API

HTTP 层：Web 框架、API 契约、模板引擎、校验与 HTTP 客户端。

- [Spring MVC](https://docs.spring.io/spring-framework/reference/web/webmvc.html) — Spring 的 Servlet 栈 Web 框架，注解式控制器。
- [Spring WebFlux](https://docs.spring.io/spring-framework/reference/web/webflux.html) — Spring 的响应式 Web 栈，基于 Reactor 与 Netty。
- [Javalin](https://javalin.io/) — 轻量的 Java/Kotlin Web 框架，路由与 WebSocket 简洁。
- [Jooby](https://jooby.io/) — 模块化的 Java Web 框架，兼顾 Servlet 与 Netty。
- [Ktor](https://ktor.io/) — JetBrains 的 Kotlin 异步 Web 框架，协程优先。
- [Eclipse Jersey](https://eclipse-ee4j.github.io/jersey/) — JAX-RS 参考实现，注解式 REST 服务与客户端。
- [RESTEasy](https://resteasy.dev/) — JAX-RS 实现，WildFly 等 Jakarta EE 运行时常用。
- [SpringDoc](https://springdoc.org/) — 为 Spring Boot 自动生成 OpenAPI 文档与 Swagger UI。
- [Swagger Core](https://github.com/swagger-api/swagger-core) — OpenAPI 规范的 Java 实现，提供注解与序列化。
- [GraphQL Java](https://www.graphql-java.com/) — GraphQL 的 Java 服务端实现。
- [DGS Framework](https://netflix.github.io/dgs/) — Netflix 的 GraphQL 服务框架，与 Spring Boot 集成。
- [Spring GraphQL](https://spring.io/projects/spring-graphql) — Spring 的 GraphQL 集成，基于 GraphQL Java，支持注解式数据获取。
- [Thymeleaf](https://www.thymeleaf.org/) — 服务端模板引擎，Spring 官方推荐。
- [FreeMarker](https://freemarker.apache.org/) — 成熟的模板引擎，常用于代码生成与页面渲染。
- [Pebble](https://pebbletemplates.io/) — 受 Twig 启发的模板引擎，语法简洁。
- [JTE](https://jte.gg/) — 编译期模板引擎，类型安全、运行时快。
- [Hibernate Validator](https://hibernate.org/validator/) — Bean Validation 的参考实现，注解式参数校验。
- [OkHttp](https://github.com/lysine-dev/okhttp) — 高效的 HTTP 客户端，支持连接池与拦截器。
- [Retrofit](https://github.com/lysine-dev/retrofit) — 把 HTTP API 声明成接口的客户端。
- [Apache HttpClient 5](https://hc.apache.org/) — Apache 的 HTTP 客户端，功能全、可定制。

## 网络与底层

异步网络、WebSocket、SSH/DNS 与 Native 互操作。

- [Netty](https://netty.io/) — 异步事件驱动网络框架，HTTP、WebSocket 与 RPC 的底座。
- [Undertow](https://github.com/undertow-io/undertow) — 基于 NIO 的 Web 服务器，支持阻塞与非阻塞 API。
- [Java-WebSocket](https://github.com/TooTallNate/Java-WebSocket) — 轻量 WebSocket 客户端与服务端实现。
- [sshj](https://github.com/hierynomus/sshj) — 用 Java 编程方式使用 SSH、SCP 与 SFTP。
- [dnsjava](https://github.com/dnsjava/dnsjava) — DNS 协议的 Java 实现，支持查询与解析。
- [JNA](https://github.com/java-native-access/jna) — Java 原生互操作库，直接调用 C/C++ 动态库。
- [JavaCPP](https://github.com/bytedeco/javacpp) — 高效访问 C++ 原生库，自动生成 JNI 绑定。
- [JNR](https://github.com/jnr/jnr-ffi) — 无需写 JNI 即可调用原生库，JNA 的高性能替代。

## 命令行与终端

命令行解析、终端交互与 Shell 框架，构建 CLI 应用。

- [Picocli](https://picocli.info/) — 注解式命令行解析，支持补全与子命令。
- [JLine](https://jline.org/) — 终端交互库，提供补全、历史与行编辑。
- [Jansi](https://fusesource.github.io/jansi/) — 在 Windows 等终端处理 ANSI 转义序列，输出颜色与光标控制。
- [Lanterna](https://github.com/mabe02/lanterna) — 终端 UI 库，提供窗口、控件与文本界面。
- [Spring Shell](https://spring.io/projects/spring-shell) — 基于 Spring 的交互式命令行应用框架。
- [JCommander](https://jcommander.org/) — 注解驱动的命令行参数解析库。
- [Apache Commons CLI](https://commons.apache.org/proper/commons-cli/) — Apache 的经典参数解析器，支持选项、参数组与帮助生成。
- [Clikt](https://ajalt.github.io/clikt/) — Kotlin 的命令行框架，多平台、DSL 友好。

## 数据访问

应用侧持久层：ORM、SQL 映射、响应式访问、迁移、连接池与分片。

- [Hibernate ORM](https://hibernate.org/orm/) — 最主流的 JPA 实现，功能与生态最完整。
- [EclipseLink](https://eclipse.dev/eclipselink/) — Jakarta Persistence 的参考实现，附带 MOXy（JAXB）等扩展。
- [Ebean](https://ebean.io/) — 设计更简洁的 ORM，查询 API 直观，性能表现好。
- [Spring Data JPA](https://spring.io/projects/spring-data-jpa) — Repository 抽象，减少样板持久层代码。
- [Micronaut Data](https://micronaut-projects.github.io/micronaut-data/latest/guide/) — 编译期生成 Repository 与查询，启动快、无反射。
- [Quarkus Panache](https://quarkus.io/guides/hibernate-orm-panache) — Quarkus 的 Hibernate ORM 增强，简化实体与 Repository 写法。
- [R2DBC](https://r2dbc.io/) — 响应式关系数据库访问规范，配套驱动与连接池。
- [Hibernate Reactive](https://hibernate.org/reactive/) — 基于 R2DBC 的响应式 ORM，配合 Vert.x 等运行时使用。
- [Spring Data Relational](https://spring.io/projects/spring-data-relational/) — Spring Data 的关系型模块，覆盖 JDBC 与 R2DBC 两种访问方式。
- [MyBatis](https://mybatis.org/mybatis-3/) — SQL 映射框架，SQL 可控、上手直接。
- [MyBatis-Plus](https://baomidou.com/) — MyBatis 增强工具，内置通用 CRUD 与分页。
- [jOOQ](https://www.jooq.org/) — 类型安全的 SQL DSL，把 SQL 当一等公民。
- [Querydsl](https://github.com/querydsl/querydsl) — 类型安全的查询 DSL，常与 JPA、SQL 搭配使用。
- [JDBI](https://jdbi.org/) — 轻量的 SQL 访问库，SQL 与对象映射分离。
- [Kotlin Exposed](https://github.com/JetBrains/Exposed) — Kotlin 的 SQL 框架，DSL 与轻量 DAO 两种用法。
- [Hibernate Envers](https://hibernate.org/orm/envers/) — 实体审计扩展，自动记录版本与变更历史。
- [Hibernate Search](https://hibernate.org/search/) — 把实体变更同步到 Lucene、Elasticsearch 等索引。
- [Flyway](https://www.red-gate.com/products/flyway/) — 数据库迁移与版本管理，现由 Redgate 维护。
- [Liquibase](https://www.liquibase.com/) — 数据库变更管理，支持 SQL/XML/YAML 变更集。
- [HikariCP](https://github.com/brettwooldridge/HikariCP) — 高性能 JDBC 连接池，Spring Boot 默认选择。
- [Agroal](https://agroal.github.io/) — Quarkus 默认的 JDBC 连接池，支持 XA 事务。
- [Druid](https://github.com/alibaba/druid) — 阿里开源的连接池，带监控与 SQL 防护。
- [Apache ShardingSphere](https://shardingsphere.apache.org/) — 分库分表、读写分离与数据加密中间件。
- [Narayana](https://www.narayana.io/) — 分布式事务管理器，支持 JTA 与 XA。
- [Atomikos](https://www.atomikos.com/) — 轻量 JTA 事务管理器，嵌入式使用方便。
- [Seata](https://seata.io/) — 分布式事务解决方案，支持 XA 与 AT 模式。

## 存储与检索

数据库、缓存、搜索与对象存储的 Java 驱动、客户端与引擎。

- [PostgreSQL JDBC](https://jdbc.postgresql.org/) — PostgreSQL 官方 JDBC 驱动。
- [MySQL Connector/J](https://dev.mysql.com/downloads/connector/j/) — MySQL 官方 JDBC 驱动。
- [MariaDB Connector/J](https://mariadb.com/kb/en/about-mariadb-connector-j/) — MariaDB 官方 JDBC 驱动。
- [Oracle JDBC](https://www.oracle.com/database/technologies/appdev/jdbc.html) — Oracle 数据库的官方 JDBC 驱动，企业环境常用。
- [Microsoft JDBC Driver for SQL Server](https://learn.microsoft.com/sql/connect/jdbc/microsoft-jdbc-driver-for-sql-server) — SQL Server 与 Azure SQL 的官方 JDBC 驱动。
- [IBM Db2 JDBC](https://www.ibm.com/products/db2/jdbc-driver) — IBM Db2 的官方 JDBC 驱动，企业环境常用。
- [H2 Database](https://h2database.com/) — 嵌入式关系数据库，测试与本地开发常用。
- [SQLite JDBC](https://github.com/xerial/sqlite-jdbc) — SQLite 的 JDBC 驱动。
- [MapDB](https://github.com/jankotek/mapdb) — 嵌入式数据库，提供磁盘/堆外并发集合。
- [Chronicle Map](https://github.com/OpenHFT/Chronicle-Map) — 堆外键值存储，可持久化，低延迟。
- [QuestDB](https://questdb.io/) — 高性能时序数据库，SQL 与列式存储。
- [MongoDB Java Driver](https://www.mongodb.com/docs/drivers/java/) — MongoDB 官方 Java 驱动，支持同步与响应式。
- [Cassandra Java Driver](https://github.com/apache/cassandra-java-driver) — Cassandra 的官方 Java 驱动。
- [HBase Client](https://hbase.apache.org/) — HBase 的 Java 客户端 API。
- [Neo4j Java Driver](https://github.com/neo4j/neo4j-java-driver) — Neo4j 官方 Java 驱动，支持 Bolt 协议与响应式 API。
- [JanusGraph](https://janusgraph.org/) — 分布式图数据库，支持大规模图存储与查询。
- [Lettuce](https://redis.io/docs/latest/develop/clients/lettuce/) — 线程安全的 Redis 客户端，支持响应式与集群。
- [Jedis](https://github.com/redis/jedis) — 轻量的 Redis 客户端，API 直观。
- [Redisson](https://redisson.org/) — Redis 之上的分布式对象与服务，含锁与集合。
- [Elasticsearch Java Client](https://www.elastic.co/guide/en/elasticsearch/client/java-api-client/current/index.html) — Elasticsearch 官方 Java 客户端。
- [OpenSearch Java Client](https://opensearch.org/docs/latest/clients/java/) — OpenSearch 官方 Java 客户端。
- [SolrJ](https://solr.apache.org/) — Solr 的 Java 客户端，检索与索引管理。
- [Apache Lucene](https://github.com/apache/lucene) — 高性能全文检索库，Solr 与 Elasticsearch 的底座。
- [MinIO Java SDK](https://min.io/docs/minio/linux/developers/java/minio-java.html) — MinIO 对象存储的 Java SDK。
- [Alibaba Cloud OSS SDK](https://github.com/aliyun/aliyun-oss-java-sdk) — 阿里云对象存储的 Java SDK。
- [Milvus Java SDK](https://github.com/milvus-io/milvus-sdk-java) — Milvus 向量数据库的 Java SDK。
- [Qdrant Java Client](https://github.com/qdrant/java-client) — Qdrant 向量数据库的 Java 客户端。
- [Spring Data Redis](https://spring.io/projects/spring-data-redis) — Spring 对 Redis 的 Repository 与模板封装。
- [JetCache](https://github.com/alibaba/jetcache) — 阿里开源的缓存框架，支持本地/分布式与注解。
- [Hazelcast](https://hazelcast.com/) — 分布式内存数据网格，提供 Map、Queue 等结构。
- [Infinispan](https://github.com/infinispan/infinispan) — 高并发键值存储与数据网格，常用于缓存。

## 序列化

JSON、YAML、XML 与二进制协议的读写和映射库。

- [Jackson](https://github.com/FasterXML/jackson) — JSON 序列化的事实标准，数据格式模块生态丰富。
- [Gson](https://github.com/google/gson) — Google 的 JSON 库，API 简单、依赖少。
- [Moshi](https://github.com/square/moshi) — Square 的 JSON 库，对 Kotlin 支持好。
- [Fastjson2](https://github.com/alibaba/fastjson2) — 阿里开源的高性能 JSON 库，Fastjson 的继任者。
- [JSON-B](https://github.com/eclipse-ee4j/jsonb-api) — Jakarta EE 的 JSON 绑定标准。
- [Eclipse Yasson](https://eclipse-ee4j.github.io/yasson/) — JSON-B 的参考实现，适配 Jakarta EE 运行时。
- [JsonPath](https://github.com/json-path/JsonPath) — 用 XPath 风格语法提取 JSON 数据。
- [Jolt](https://github.com/bazaarvoice/jolt) — JSON 到 JSON 的结构转换工具。
- [DSL-JSON](https://github.com/ngs-doo/dsl-json) — 编译期数据绑定的高性能 JSON 库。
- [SnakeYAML](https://bitbucket.org/snakeyaml/snakeyaml) — YAML 解析与生成，Spring Boot 配置解析依赖它。
- [Typesafe Config](https://github.com/lightbend/config) — HOCON 配置格式的实现，Akka 与 Play 使用。
- [Jackson YAML](https://github.com/FasterXML/jackson-dataformats-text) — Jackson 的 YAML 数据格式模块。
- [JAXB](https://eclipse-ee4j.github.io/jaxb-ri/) — XML 与 Java 对象绑定的标准实现。
- [Jackson XML](https://github.com/FasterXML/jackson-dataformat-xml) — Jackson 的 XML 数据格式模块。
- [XStream](https://x-stream.github.io/) — XML 与对象互转，配置少、上手快。
- [Protocol Buffers](https://protobuf.dev/) — Google 的二进制序列化格式与 IDL，gRPC 的基础。
- [Wire](https://github.com/square/wire) — Square 的 Protobuf 实现，生成 Java/Kotlin 模型与 gRPC 代码。
- [Apache Avro](https://avro.apache.org/) — 带 Schema 的二进制格式，大数据管道常用。
- [Apache Thrift](https://thrift.apache.org/) — 跨语言 RPC 与序列化框架。
- [MessagePack](https://msgpack.org/) — 紧凑的二进制格式，可作 JSON 的轻量替代。
- [FlatBuffers](https://flatbuffers.dev/) — 零拷贝二进制格式，适合游戏与高性能数据传输。
- [SBE](https://github.com/aeron-io/simple-binary-encoding) — 简单二进制编码，低延迟消息格式。
- [Kryo](https://github.com/EsotericSoftware/kryo) — 快速的 Java 序列化库，Spark 等场景使用。
- [Apache Fory](https://fory.apache.org/) — 多语言序列化框架，性能高，支持对象图与跨语言交换。

## 文档与内容

PDF、Office、邮件、图片、CSV、爬虫与文本抽取等内容处理库。

- [Apache PDFBox](https://pdfbox.apache.org/) — PDF 解析、生成与文本抽取的 Apache 库。
- [iText](https://itextpdf.com/) — 商业 PDF 库，排版与表单能力强，提供 AGPL 版本。
- [OpenPDF](https://github.com/LibrePDF/OpenPDF) — iText 的 LGPL/MPL 分叉，免费可商用。
- [openhtmltopdf](https://github.com/danfickle/openhtmltopdf) — 用 HTML/CSS 排版生成 PDF，适合报表与发票。
- [flyingsaucer](https://github.com/flyingsaucerproject/flyingsaucer) — XHTML/CSS 2.1 渲染器，可输出 PDF。
- [Apache FOP](https://github.com/apache/xmlgraphics-fop) — 用 XSL-FO 生成 PDF。
- [Apache POI](https://poi.apache.org/) — 读写 Excel、Word、PPT 的事实标准库。
- [EasyExcel](https://easyexcel.opensource.alibaba.com/) — 阿里开源的 Excel 读写库，低内存、注解式；已进入维护模式，仅修复缺陷。
- [Apache Fesod](https://github.com/apache/fesod) — 低内存读写大 Excel 文件的库。
- [fastexcel](https://github.com/dhatim/fastexcel) — 高性能读写大 XLSX 工作表的库。
- [Jxls](https://github.com/jxlsteam/jxls) — 用 Excel 模板生成报表。
- [poi-tl](https://github.com/Sayi/poi-tl) — 基于 POI 的 Word 模板引擎，用占位符渲染 docx。
- [docx4j](https://github.com/plutext/docx4j) — 操作 docx 与 OpenXML 的库，适合复杂文档生成。
- [JODConverter](https://github.com/jodconverter/jodconverter) — 调用 LibreOffice 做 Office 与 PDF 等格式互转。
- [Jakarta Mail](https://github.com/eclipse-ee4j/mail) — 收发邮件的标准 API，原 JavaMail。
- [Simple Java Mail](https://www.simplejavamail.org/) — 更友好的邮件发送封装，支持附件与模板。
- [Spring Mail](https://docs.spring.io/spring-framework/reference/integration/email.html) — Spring 的邮件发送抽象，JavaMailSender 简单直接。
- [Thumbnailator](https://github.com/coobird/thumbnailator) — 链式 API 生成缩略图与水印。
- [TwelveMonkeys ImageIO](https://github.com/haraldk/TwelveMonkeys) — 补充 ImageIO 的图片格式支持，如 TIFF 与 WebP。
- [ZXing](https://github.com/zxing/zxing) — 二维码与条形码的生成与识别。
- [jsoup](https://jsoup.org/) — HTML 解析、清洗与抓取。
- [webmagic](https://github.com/code4craft/webmagic) — 可扩展的 Java 爬虫框架，下载、解析与持久化。
- [commonmark-java](https://github.com/commonmark/commonmark-java) — CommonMark 规范的 Markdown 解析与渲染。
- [Apache Commons CSV](https://commons.apache.org/proper/commons-csv/) — 读写 CSV 的轻量库，覆盖引号、分隔符等细节。
- [Apache Tika](https://tika.apache.org/) — 从各种文档中抽取文本与元数据。
- [Tess4J](https://github.com/nguyenq/tess4j) — Tesseract OCR 的 Java 封装，图片文字识别。
- [ICU4J](https://unicode-org.github.io/icu/userguide/icu4j/) — 国际化与 Unicode 处理的完整实现。
- [JasperReports](https://github.com/TIBCOSoftware/jasperreports) — 报表设计与导出，支持 PDF、Excel 与 HTML。

## 安全

认证授权、令牌、加密、应用安全测试与供应链安全，不含网关与 WAF。

- [Spring Security](https://spring.io/projects/spring-security) — Spring 生态的认证授权框架，扩展点完整。
- [Apache Shiro](https://shiro.apache.org/) — 轻量的认证、授权与会话框架。
- [Sa-Token](https://sa-token.com/) — 国产轻量权限框架，登录、权限与单点登录开箱即用。
- [Keycloak](https://www.keycloak.org/) — 开源身份与访问管理，支持 OIDC 与 SAML。
- [OpenAM](https://github.com/OpenIdentityPlatform/OpenAM) — 访问管理方案，覆盖认证、SSO、授权与联邦。
- [Apereo CAS](https://www.apereo.org/projects/cas) — 企业级单点登录服务器，支持 CAS、OAuth、OIDC 与 SAML。
- [WebAuthn4J](https://github.com/webauthn4j/webauthn4j) — 服务端 WebAuthn 与 Passkey 验证库。
- [pac4j](https://www.pac4j.org/) — 多协议认证引擎，支持 OAuth、OIDC、SAML 与 CAS。
- [Spring Authorization Server](https://docs.spring.io/spring-authorization-server/reference/) — Spring 的 OAuth2 与 OIDC 授权服务器实现。
- [Nimbus JOSE+JWT](https://connect2id.com/products/nimbus-jose-jwt) — JOSE 与 JWT 的标准 Java 实现。
- [JJWT](https://github.com/jwtk/jjwt) — 简单直接的 JWT 创建与校验库。
- [java-jwt](https://github.com/auth0/java-jwt) — Auth0 的 JWT 库，API 简洁。
- [ScribeJava](https://github.com/scribejava/scribejava) — 轻量 OAuth 客户端，支持主流 OAuth1/OAuth2 提供方。
- [Bouncy Castle](https://www.bouncycastle.org/) — 完整的密码学算法库，补齐 JDK 缺失的算法。
- [Google Tink](https://github.com/tink-crypto/tink-java) — 易用且防误用的密码学库。
- [Themis](https://github.com/cossacklabs/themis) — 高层密码学库，提供前向保密消息与加密存储。
- [Semgrep](https://semgrep.dev/) — 多语言静态分析平台，规则可定制，覆盖 SAST、SCA 与密钥检测。
- [OWASP ZAP](https://www.zaproxy.org/) — Web 应用动态安全扫描，适合 CI 基线检查与渗透测试。
- [OWASP Dependency-Check](https://owasp.org/www-project-dependency-check/) — 扫描依赖中的已知漏洞并生成报告。
- [CycloneDX](https://cyclonedx.org/) — SBOM 标准，配套 Maven 与 Gradle 插件。
- [Trivy](https://trivy.dev/) — 容器与依赖漏洞扫描，CI 里常用。
- [Dependency-Track](https://github.com/DependencyTrack/dependency-track) — 软件成分分析平台，识别供应链风险与漏洞。
- [Sigstore Cosign](https://github.com/sigstore/cosign) — 容器镜像与制品的签名和验证，供应链安全的基础设施。
- [Gitleaks](https://github.com/gitleaks/gitleaks) — 扫描 Git 仓库中的密钥与凭据泄露。

## 消息与事件

Kafka、RabbitMQ 等消息平台，JMS 与 CloudEvents 标准，MQTT 客户端。

- [Apache Kafka](https://kafka.apache.org/) — 分布式事件流平台，高吞吐日志与消息场景首选。
- [Aeron](https://github.com/aeron-io/aeron) — 高效可靠的单播/组播消息传输。
- [AutoMQ](https://github.com/AutoMQ/automq) — 云原生 Kafka 兼容平台，弹性扩缩与低成本存储。
- [Apache RocketMQ](https://rocketmq.apache.org/) — 阿里开源的分布式消息队列，支持事务与顺序消息。
- [RocketMQ Spring](https://github.com/apache/rocketmq-spring) — RocketMQ 的 Spring Boot 集成，简化生产、消费与事务消息。
- [Apache Pulsar](https://pulsar.apache.org/) — 存算分离的多租户消息与流平台。
- [RabbitMQ](https://www.rabbitmq.com/) — 成熟的 AMQP 消息代理，路由灵活。
- [RabbitMQ Java Client](https://github.com/rabbitmq/rabbitmq-java-client) — RabbitMQ 官方 Java 客户端，Spring AMQP 的底层依赖。
- [NATS](https://nats.io/) — 轻量高性能的消息系统，云原生场景常见。
- [NATS Java Client](https://github.com/nats-io/nats.java) — NATS 官方 Java 客户端，支持发布订阅、请求响应与 JetStream。
- [JeroMQ](https://github.com/zeromq/jeromq) — ZeroMQ 的纯 Java 实现。
- [Apache ActiveMQ Artemis](https://activemq.apache.org/components/artemis/) — ActiveMQ 的下一代代理，支持多种协议。
- [Apache ActiveMQ](https://github.com/apache/activemq) — 实现 JMS 的消息代理，经典 ActiveMQ 5.x。
- [Jakarta Messaging](https://jakarta.ee/specifications/messaging/) — JMS 标准的 Jakarta 版本，定义队列、主题与消息消费者的统一 API。
- [CloudEvents Java SDK](https://github.com/cloudevents/sdk-java) — CloudEvents 规范的 Java SDK，统一事件信封的编解码。
- [Spring for Apache Kafka](https://spring.io/projects/spring-kafka) — Spring 对 Kafka 的模板、监听器与事务封装。
- [Spring AMQP](https://spring.io/projects/spring-amqp) — Spring 的 RabbitMQ 与 AMQP 集成。
- [Spring Cloud Stream](https://spring.io/projects/spring-cloud-stream) — 用统一模型对接多种消息中间件。
- [Spring Integration](https://spring.io/projects/spring-integration) — 基于 Spring 的企业集成模式框架，提供通道、适配器与路由。
- [Apache Camel](https://camel.apache.org/) — 企业集成模式框架，路由、转换与多协议适配。
- [Kafka Streams](https://kafka.apache.org/documentation/streams/) — 构建在 Kafka 之上的流处理库。
- [Eclipse Paho](https://eclipse.dev/paho/) — MQTT 客户端实现，覆盖 Java 与嵌入式。
- [HiveMQ MQTT Client](https://github.com/hivemq/hivemq-mqtt-client) — 高性能的 MQTT 5 客户端。
- [Smack](https://github.com/igniterealtime/Smack) — 跨平台 XMPP 客户端库。
- [Pushy](https://github.com/jchambers/pushy) — 发送 Apple Push Notification 的 Java 库。

## 服务治理

注册配置、RPC、网关、容错限流、分布式锁与事务。

- [Nacos](https://nacos.io/) — 注册中心与配置中心二合一，国内微服务常用。
- [Consul](https://developer.hashicorp.com/consul) — 服务发现、配置与健康检查的平台。
- [Eureka](https://github.com/Netflix/eureka) — Netflix 的服务注册与发现组件。
- [Apollo](https://www.apolloconfig.com/) — 携程开源的配置中心，灰度与权限完善。
- [Apache ZooKeeper](https://zookeeper.apache.org/) — 分布式协调服务，用于选主与元数据存储。
- [Apache Curator](https://curator.apache.org/) — ZooKeeper 的客户端封装，提供分布式锁与选主。
- [jetcd](https://github.com/etcd-io/jetcd) — etcd 的 Java 客户端。
- [Apache Dubbo](https://dubbo.apache.org/) — 高性能 Java RPC 框架，服务治理能力完整。
- [gRPC-Java](https://grpc.io/docs/languages/java/) — Google 的 RPC 框架，基于 HTTP/2 与 Protobuf。
- [RSocket](https://rsocket.io/) — 双向流式通信协议，支持响应式背压。
- [OpenFeign](https://github.com/OpenFeign/feign) — 声明式 HTTP 客户端，Spring Cloud 集成常见。
- [Spring Cloud Gateway](https://spring.io/projects/spring-cloud-gateway) — Spring 生态的 API 网关，基于 WebFlux。
- [Apache APISIX](https://apisix.apache.org/) — 云原生 API 网关，插件生态丰富。
- [Kong](https://konghq.com/) — 成熟的 API 网关，插件与多协议支持完善。
- [Apache ShenYu](https://shenyu.apache.org/) — 国产高性能微服务网关，支持多协议。
- [Sentinel](https://sentinelguard.io/) — 流量控制、熔断降级与系统自适应保护。
- [Resilience4j](https://github.com/resilience4j/resilience4j) — 函数式容错库，熔断、重试、限流与隔离。
- [Failsafe](https://failsafe.dev/) — 轻量容错库，重试与熔断策略组合简单。
- [Apache Seata](https://seata.apache.org/) — 分布式事务框架，支持 AT、TCC、SAGA 与 XA 模式。
- [Spring Cloud](https://spring.io/projects/spring-cloud) — Spring 的微服务全家桶，配置、网关与负载均衡。
- [Spring Cloud Alibaba](https://sca.aliyun.com/) — 阿里中间件的一站式微服务方案，串联 Nacos、Sentinel、Seata 等组件。
- [Akka](https://github.com/akka/akka) — Actor 模型工具包，构建并发、分布式与容错应用。
- [Axon](https://axoniq.io/) — CQRS 与事件溯源框架，支持分布式命令与事件。

## 调度与流程

任务调度、工作流引擎、规则引擎与批处理。

- [Quartz](https://www.quartz-scheduler.org/) — 经典的 Java 任务调度框架，支持 Cron 与持久化。
- [XXL-JOB](https://www.xuxueli.com/xxl-job/) — 分布式任务调度平台，自带管理界面。
- [PowerJob](https://github.com/PowerJob/PowerJob) — 分布式调度与计算平台，支持工作流与容器。
- [ElasticJob](https://shardingsphere.apache.org/elasticjob/) — Apache 的分布式弹性调度，支持分片与失效转移。
- [ShedLock](https://github.com/lukas-krecan/ShedLock) — 多实例部署下保证定时任务只执行一次。
- [Flowable](https://www.flowable.com/open-source) — BPMN 工作流引擎，支持流程设计器与表单。
- [Camunda](https://camunda.com/) — 企业级流程自动化平台，BPMN 与 DMN 支持完整。
- [Temporal Java SDK](https://github.com/temporalio/sdk-java) — 持久化工作流引擎的 Java SDK，用代码编排长流程。
- [Conductor OSS](https://docs.conductor-oss.org/) — Netflix 开源的微服务编排引擎，现由 Conductor OSS 社区维护。
- [Maestro](https://github.com/Netflix/maestro) — Netflix 的工作流编排引擎，面向大规模任务调度。
- [Apache KIE Drools](https://kie.apache.org/drools/) — 规则引擎与复杂事件处理。
- [Easy Rules](https://github.com/j-easy/easy-rules) — 轻量规则引擎，用注解定义规则。
- [QLExpress](https://github.com/alibaba/QLExpress) — 阿里开源的表达式与规则引擎。
- [AviatorScript](https://github.com/killme2008/aviatorscript) — 高性能表达式脚本引擎，适合动态规则。
- [Spring Batch](https://spring.io/projects/spring-batch) — 批处理框架，提供分片、重试与事务管理。
- [JBeret](https://jberet.org/) — Jakarta Batch 的参考实现，支持批处理作业、分区与重启。
- [JobRunr](https://www.jobrunr.io/) — Java 后台任务队列，支持持久化与仪表盘。

## 数据工程

批流计算、CDC、数据集成、OLAP 与湖仓格式。

- [Apache Spark](https://spark.apache.org/) — 通用分布式计算引擎，批处理与 SQL 生态成熟。
- [Apache Flink](https://flink.apache.org/) — 流批一体的计算引擎，低延迟状态计算。
- [Apache Storm](https://storm.apache.org/) — 分布式流处理框架，低延迟事件处理。
- [Apache Beam](https://beam.apache.org/) — 统一的批流编程模型，可运行在多种执行引擎上。
- [Tablesaw](https://github.com/jtablesaw/tablesaw) — DataFrame 与列式存储，数据转换与统计。
- [Siddhi](https://github.com/siddhi-io/siddhi) — 云原生流处理与复杂事件处理引擎。
- [Debezium](https://debezium.io/) — CDC 平台，把数据库变更实时流进 Kafka。
- [Flink CDC](https://github.com/apache/flink-cdc) — Flink 的 CDC 连接器，全增量一体化读取。
- [Apache SeaTunnel](https://seatunnel.apache.org/) — 数据集成平台，支持海量数据源与目标端。
- [OpenRefine](https://github.com/OpenRefine/OpenRefine) — 数据清洗与转换工具，适合脏数据整理。
- [Embulk](https://github.com/embulk/embulk) — 批量数据加载与传输工具，支持多种源与目标。
- [DataX](https://github.com/alibaba/DataX) — 阿里开源的数据同步工具，离线场景常用。
- [Apache DolphinScheduler](https://dolphinscheduler.apache.org/) — 可视化工作流调度，编排 ETL 任务与依赖。
- [ClickHouse](https://clickhouse.com/) — 列式 OLAP 数据库，分析查询快。
- [Apache Doris](https://doris.apache.org/) — 实时分析数据库，兼容 MySQL 协议。
- [StarRocks](https://www.starrocks.io/) — 高性能 OLAP 数据库，支持实时分析与湖上查询。
- [Apache Druid](https://druid.apache.org/) — 实时分析数据库，适合时序与事件数据。
- [Trino](https://trino.io/) — 分布式 SQL 查询引擎，联邦查询多数据源。
- [Presto](https://github.com/prestodb/presto) — 分布式 SQL 查询引擎，适合大规模数据源。
- [Apache Iceberg](https://iceberg.apache.org/) — 开放表格式，多引擎共享同一张表，支持快照与模式演进。
- [Apache Parquet](https://github.com/apache/parquet-java) — 列式存储格式，分析场景高效压缩与读取。
- [Apache Orc](https://github.com/apache/orc) — 面向 Hadoop 的列式存储格式。
- [Apache Hudi](https://hudi.apache.org/) — 支持增量与近实时写入的数据湖格式。
- [Delta Lake](https://delta.io/) — 带事务日志的湖仓存储格式。
- [Apache Paimon](https://paimon.apache.org/) — 流式湖仓格式，Flink 原生支持，实时写入与批量读取兼顾。
- [Apache Calcite](https://calcite.apache.org/) — SQL 解析、校验与优化框架，许多查询引擎的底座。

## 测试

单测、Mock、容器化集成、契约与端到端、测试数据。

- [JUnit](https://junit.org/) — Java 测试标准框架，扩展模型现代。
- [junit-pioneer](https://github.com/junit-pioneer/junit-pioneer) — JUnit 5 扩展包，补充参数化、笛卡尔积与环境变量等能力。
- [TestNG](https://testng.org/) — 受 JUnit 启发的测试框架，适合集成测试。
- [Spring Boot Test](https://docs.spring.io/spring-boot/reference/testing/index.html) — Spring Boot 的测试支持：切片测试、MockMvc 与上下文缓存。
- [AssertJ](https://assertj.github.io/doc/) — 流式断言库，错误信息友好。
- [Hamcrest](https://hamcrest.org/JavaHamcrest/) — 匹配器风格断言，可与 JUnit 集成。
- [Truth](https://truth.dev/) — Google 的断言库，API 简洁。
- [JSONassert](https://jsonassert.skyscreamer.org/) — JSON 断言库，支持严格与非严格模式比较。
- [JsonUnit](https://github.com/lukas-krecan/JsonUnit) — 测试中的 JSON 比较库，支持灵活匹配。
- [Mockito](https://site.mockito.org/) — 最常用的 Mock 框架。
- [WireMock](https://wiremock.org/docs/) — HTTP 服务模拟，支持契约测试与故障注入。
- [MockServer](https://www.mock-server.com/) — 模拟 HTTP/HTTPS 依赖，支持录制与回放。
- [Moco](https://github.com/dreamhead/moco) — 简洁的 HTTP stub 与 mock 服务。
- [GreenMail](https://greenmail-mail-test.github.io/greenmail/) — 测试用邮件服务器，支持 SMTP、IMAP 与 POP3。
- [Testcontainers](https://testcontainers.com/) — 用真实容器跑集成测试，数据库与中间件开箱即用。
- [LocalStack](https://localstack.cloud/) — 本地模拟 AWS 服务，方便云依赖测试。
- [REST Assured](https://rest-assured.io/) — REST API 测试 DSL，断言与请求构造简洁。
- [Pact](https://pact.io/) — 消费者驱动的契约测试。
- [Selenium](https://www.selenium.dev/) — 浏览器自动化，Web 端到端测试标准。
- [Selenide](https://selenide.org/) — 基于 Selenium 的流畅 UI 测试封装，自带等待与截图。
- [Playwright](https://playwright.dev/java/) — 现代浏览器自动化，提供 Java 绑定。
- [Cucumber](https://cucumber.io/) — BDD 场景测试，业务语言可读。
- [Serenity BDD](https://github.com/serenity-bdd/serenity-core) — 验收测试与报告库，配合 Cucumber/JUnit 生成可读报告。
- [Karate](https://github.com/karatelabs/karate) — API 测试与 Mock 一体的 DSL。
- [Instancio](https://www.instancio.org/) — 自动生成测试对象图，减少手工造数据。
- [Datafaker](https://www.datafaker.net/) — 生成假数据，支持多语言与多种类型。
- [jqwik](https://jqwik.net/) — 属性测试框架，用生成的数据找边界。
- [Awaitility](https://github.com/awaitility/awaitility) — 异步断言与轮询等待，处理最终一致性场景。

## 可观测性

日志、指标与链路追踪三大支柱，附健康检查与可视化。

- [SLF4J](https://www.slf4j.org/) — 日志门面，几乎所有 Java 应用的日志入口。
- [Logback](https://logback.qos.ch/) — SLF4J 的原生实现，配置灵活。
- [Apache Log4j 2](https://logging.apache.org/log4j/2.x/) — 高性能日志实现，支持异步日志。
- [tinylog](https://github.com/tinylog-org/tinylog) — 轻量日志框架，静态 Logger API。
- [Flogger](https://github.com/google/flogger) — Google 的流式日志 API，功能丰富。
- [logstash-logback-encoder](https://github.com/logfellow/logstash-logback-encoder) — 输出结构化 JSON 日志，便于采集与检索。
- [Logbook](https://github.com/zalando/logbook) — HTTP 请求/响应日志库，可扩展。
- [Micrometer](https://micrometer.io/) — 指标门面，兼容 Prometheus 等多种后端。
- [Prometheus client_java](https://github.com/prometheus/client_java) — Prometheus 的 Java 埋点库。
- [Prometheus](https://prometheus.io/) — 指标采集与存储服务，配合 client_java 抓取埋点。
- [HertzBeat](https://github.com/dromara/hertzbeat) — 实时监控系统，支持自定义监控与无代理采集。
- [Dropwizard Metrics](https://metrics.dropwizard.io/) — 老牌指标库，提供计数器、直方图与健康检查。
- [OpenTelemetry Java](https://opentelemetry.io/docs/languages/java/) — 厂商中立的遥测标准，统一追踪、指标与日志。
- [Micrometer Tracing](https://docs.micrometer.io/tracing/reference/) — Spring 生态的追踪门面。
- [Zipkin](https://zipkin.io/) — 分布式追踪系统，轻量易部署。
- [Jaeger](https://www.jaegertracing.io/) — CNCF 的分布式追踪平台。
- [Apache SkyWalking](https://skywalking.apache.org/) — APM 与分布式追踪平台，Java 探针成熟。
- [Glowroot](https://github.com/glowroot/glowroot) — 开源 Java APM，轻量易部署。
- [Pinpoint](https://pinpoint-apm.github.io/pinpoint/) — APM 与分布式追踪平台，Java 探针无侵入。
- [Sentry](https://github.com/getsentry/sentry-java) — 错误追踪与性能分析平台，提供 Java SDK。
- [Spring Boot Actuator](https://docs.spring.io/spring-boot/reference/actuator/index.html) — 健康检查、指标与端点暴露。
- [Jolokia](https://jolokia.org/) — 把 JMX 暴露为 HTTP 接口，便于远程采集 JVM 指标。
- [Spring Boot Admin](https://github.com/codecentric/spring-boot-admin) — 管理 Spring Boot 应用的可视化界面。
- [Grafana](https://grafana.com/) — 可视化与告警面板，对接 Prometheus 与 Loki。
- [Grafana Loki](https://grafana.com/oss/loki/) — 轻量日志聚合，与 Grafana 一体。

## 性能与诊断

JVM 调优、基准测试、压测与线上诊断工具。

- [JMH](https://openjdk.org/projects/code-tools/jmh/) — JVM 微基准测试框架，帮助正确测量热点代码。
- [jHiccup](https://github.com/giltene/jHiccup) — 测量 JVM 停顿与延迟分布，定位尾延迟。
- [Gatling](https://gatling.io/) — 基于 Scala DSL 的负载测试，报告详细。
- [Apache JMeter](https://jmeter.apache.org/) — 老牌压测工具，支持图形化与分布式压测。
- [async-profiler](https://github.com/async-profiler/async-profiler) — 低开销采样剖析器，支持 CPU、分配与锁分析。
- [JProfiler](https://www.ej-technologies.com/products/jprofiler/overview.html) — 商业 Java 剖析器，CPU、内存与线程分析全面。
- [YourKit](https://www.yourkit.com/java/profiler/) — 商业剖析器，低开销、上手快。
- [VisualVM](https://visualvm.github.io/) — JDK 生态的监控与剖析工具，可查看堆、线程与采样结果。
- [JDK Mission Control](https://www.oracle.com/java/technologies/jdk-mission-control.html) — JFR 的图形分析工具，定位延迟与内存问题。
- [Eclipse MAT](https://eclipse.dev/mat/) — 堆转储分析，定位内存泄漏。
- [Arthas](https://arthas.aliyun.com/) — 线上诊断工具，无需重启即可排查问题。
- [Byteman](https://github.com/bytemanproject/byteman) — 用规则在运行时修改字节码，做故障注入与诊断。
- [Eclipse Jifa](https://eclipse.dev/jifa/) — 在线分析堆转储、GC 日志、线程转储与 JFR 文件。
- [fastThread](https://fastthread.io) — 在线线程转储分析，可视化定位问题。
- [GCeasy](https://gceasy.io) — 在线 GC 日志分析，识别停顿与吞吐问题。
- [GCViewer](https://github.com/chewiebug/GCViewer) — GC 日志可视化分析，支持各代收集器。
- [JITWatch](https://github.com/chriswhocodes/jitwatch) — 分析 JIT 编译日志，理解热点代码的编译行为。
- [JOL](https://github.com/openjdk/jol) — 对象布局分析，估算对象内存占用。

## 交付与运维

镜像、打包、制品仓库、Kubernetes、CI/CD、IaC 与云厂商 SDK。

- [Jib](https://github.com/GoogleContainerTools/jib) — 无需 Docker 构建 Java 镜像，分层缓存好。
- [Cloud Native Buildpacks](https://buildpacks.io/) — 从源码构建 OCI 镜像，标准化运行环境。
- [JavaPackager](https://github.com/javapackager/JavaPackager) — 把 Java 应用打包为原生可执行文件与安装包。
- [IzPack](https://github.com/izpack/izpack) — 跨平台安装包制作工具。
- [Artipie](https://github.com/artipie/artipie) — 二进制制品管理，支持文件系统与 S3 存储。
- [Docker](https://www.docker.com/) — 容器运行时与镜像构建，交付链路的起点。
- [Kubernetes Java Client](https://github.com/kubernetes-client/java) — Kubernetes 官方 Java 客户端。
- [Fabric8 Kubernetes Client](https://github.com/fabric8io/kubernetes-client) — Kubernetes 的 Java 客户端与测试工具。
- [Eclipse JKube](https://github.com/eclipse-jkube/jkube) — Maven/Gradle 插件，构建并部署到 Kubernetes。
- [Spring Cloud Kubernetes](https://spring.io/projects/spring-cloud-kubernetes) — 让 Spring 应用直接使用 ConfigMap 与 Service 做配置和发现。
- [Helm](https://helm.sh/) — Kubernetes 包管理，把部署模板化。
- [Kustomize](https://kustomize.io/) — 基于 overlay 复用基础清单，kubectl 已内置。
- [Argo CD](https://argoproj.github.io/cd/) — GitOps 持续交付，声明式同步集群状态。
- [Flux CD](https://fluxcd.io/) — GitOps 工具包，从 Git 仓库同步集群状态与发布。
- [Argo Rollouts](https://argoproj.github.io/rollouts/) — 渐进式发布控制器，支持金丝雀与蓝绿发布。
- [Tekton](https://tekton.dev/) — Kubernetes 原生的 CI/CD 流水线。
- [GitHub Actions](https://github.com/features/actions) — 托管 CI/CD，与代码仓库一体。
- [Jenkins](https://www.jenkins.io/) — 可自托管的 CI 服务器，插件生态庞大。
- [GitLab CI/CD](https://docs.gitlab.com/ci/) — 与 GitLab 一体的流水线。
- [Pulumi](https://www.pulumi.com/docs/iac/languages-sdks/java/) — 用 Java 编写基础设施代码。
- [AWS SDK for Java](https://aws.amazon.com/sdk-for-java/) — AWS 官方 Java SDK。
- [Azure SDK for Java](https://azure.github.io/azure-sdk-for-java/) — Azure 官方 Java SDK。
- [Google Cloud Java](https://cloud.google.com/java) — Google Cloud 的 Java 客户端与文档。
- [HashiCorp Vault](https://developer.hashicorp.com/vault) — 密钥与凭据管理，运行时注入敏感配置。

## AI 与智能应用

LLM 应用与 Agent、模型推理、机器学习与 NLP 的 Java 方案。

- [LangChain4j](https://docs.langchain4j.dev/) — Java 的 LLM 应用框架，RAG 与工具调用齐全。
- [Spring AI](https://spring.io/projects/spring-ai) — Spring 生态的 AI 抽象，覆盖模型、向量库与 MCP。
- [Spring AI Alibaba](https://github.com/alibaba/spring-ai-alibaba) — 基于 Spring AI 的智能体框架，接入 DashScope 与 Nacos 等阿里服务。
- [Google Gen AI Java SDK](https://github.com/googleapis/java-genai) — Google 生成式 AI 的官方 Java SDK。
- [Embabel](https://github.com/embabel/embabel-agent) — 面向 Java 的 Agent 框架，基于 Spring 生态。
- [AgentScope Java](https://github.com/agentscope-ai/agentscope-java) — 多智能体编排框架的 Java 版本，面向长时运行的分布式 Agent。
- [MCP Java SDK](https://github.com/modelcontextprotocol/java-sdk) — Model Context Protocol 的官方 Java SDK。
- [A2A Java SDK](https://github.com/a2aproject/a2a-java) — Agent2Agent 协议的官方 Java SDK。
- [openai-java](https://github.com/openai/openai-java) — OpenAI 官方 Java SDK，覆盖 Chat、Responses 与嵌入等接口。
- [Ollama4j](https://github.com/ollama4j/ollama4j) — Ollama 的 Java 客户端，调用本地模型做对话与嵌入。
- [ONNX Runtime](https://onnxruntime.ai/) — 跨平台推理引擎，提供 Java API。
- [Deep Java Library](https://djl.ai/) — Java 深度学习框架，可加载 PyTorch 与 TensorFlow 模型。
- [Jlama](https://github.com/tjake/Jlama) — 纯 Java 的 LLM 推理引擎，支持主流开源模型与量化。
- [Eclipse Deeplearning4j](https://deeplearning4j.konduit.ai/) — JVM 上的深度学习框架。
- [Smile](https://github.com/haifengl/smile) — Java 与 Scala 的机器学习库，算法覆盖广、性能好。
- [Weka](https://www.cs.waikato.ac.nz/ml/weka/) — 经典 Java 机器学习工具包，含 GUI 与大量算法。
- [Tribuo](https://tribuo.org/) — Oracle 的 Java 机器学习库。
- [Apache OpenNLP](https://opennlp.apache.org/) — NLP 工具包，提供分词、词性与实体识别。
- [Stanford CoreNLP](https://stanfordnlp.github.io/CoreNLP/) — 经典 NLP 流水线，覆盖多语言分析。
- [HanLP](https://hanlp.hankcs.com/) — 中文 NLP 工具包，分词与句法分析。
- [JTokkit](https://github.com/knuddelsgmbh/jtokkit) — OpenAI 的 BPE 分词器 Java 实现，用于 token 计数与截断。

## 平台与领域

桌面、游戏、IoT 与科学计算等平台方向。

- [OpenJFX](https://openjfx.io/) — JavaFX 的官方站点，桌面 UI 与多媒体。
- [ControlsFX](https://github.com/controlsfx/controlsfx) — JavaFX 的补充控件与组件。
- [Compose Multiplatform](https://kotlinlang.org/compose-multiplatform/) — Kotlin 跨平台 UI，可共享桌面与移动代码。
- [FlatLaf](https://www.formdev.com/flatlaf/) — 现代 Swing 外观库，支持浅色/深色主题与高 DPI。
- [Eclipse SWT](https://www.eclipse.org/swt/) — Eclipse 的桌面控件工具包，使用原生控件。
- [LibGDX](https://libgdx.com/) — 跨平台 Java 游戏开发框架。
- [FXGL](https://github.com/AlmasB/FXGL) — JavaFX 游戏开发框架。
- [jMonkeyEngine](https://jmonkeyengine.org/) — 纯 Java 的 3D 游戏引擎。
- [LWJGL](https://www.lwjgl.org/) — OpenGL、Vulkan 等原生图形 API 的 Java 绑定。
- [Pi4J](https://pi4j.com/) — 树莓派 GPIO 的 Java 封装。
- [Eclipse Milo](https://eclipse.dev/milo/) — OPC UA 的 Java 实现，工业 IoT 常用。
- [Eclipse Californium](https://eclipse.dev/californium/) — CoAP 协议的 Java 实现，面向低功耗 IoT 设备。
- [JTS](https://locationtech.github.io/jts/) — 几何计算库，GIS 场景的基础组件。
- [GeoTools](https://geotools.org/) — 地理空间数据处理库。
- [finmath](https://github.com/finmath/finmath-lib) — 金融数学库，提供定价与风险模型。
- [Apache Commons Math](https://commons.apache.org/proper/commons-math/) — 数学与统计库，覆盖线性代数、概率与优化。
- [JGraphT](https://jgrapht.org/) — 图算法与数据结构库，覆盖最短路、流与匹配。
- [JFreeChart](https://github.com/jfree/jfreechart) — 2D 图表库，支持 Swing、JavaFX 与服务端。
- [XChart](https://github.com/knowm/XChart) — 轻量绘图库，图表类型丰富。
- [Scene Builder](https://gluonhq.com/products/scene-builder/) — JavaFX 可视化布局工具，拖拽生成 FXML。

## 学习与规范

规范、教程、书籍与认证，按学习路径而非热度排列。

- [Java 规范（JLS/JVMS）](https://docs.oracle.com/javase/specs/) — 语言与虚拟机规范的官方入口，语义争议的最终依据。
- [JEP Index](https://openjdk.org/jeps/0) — JDK 特性提案列表，追踪语言与平台的演进。
- [Java SE 文档](https://docs.oracle.com/en/java/javase/) — 官方 API 文档与各版本文档索引，查类与方法的权威来源。
- [Java Almanac](https://javaalmanac.io/) — 各版本 API 差异速查。
- [Jakarta EE](https://jakarta.ee/) — Jakarta EE 规范与生态入口。
- [Dev.java](https://dev.java/) — Oracle 的官方 Java 学习站。
- [Baeldung](https://www.baeldung.com/) — Spring 与 Java 实战教程，覆盖面广。
- [Spring Guides](https://spring.io/guides) — Spring 官方入门与专题指南。
- [Quarkus Guides](https://quarkus.io/guides/) — Quarkus 官方指南，覆盖扩展与部署。
- [roadmap.sh Java](https://roadmap.sh/java) — Java 学习路线图，按阶段列出知识点。
- [JavaGuide](https://javaguide.cn/) — 中文 Java 学习与面试指南，覆盖基础到框架。
- [Java 全栈知识体系](https://pdai.tech/) — 成体系的 Java 知识库，原理与源码笔记完整。
- [Effective Java](https://www.oreilly.com/library/view/effective-java-3rd/9780134686097/) — Joshua Bloch 的 Java 实践经典。
- [Java Concurrency in Practice](https://jcip.net/) — 并发编程经典，理解 JMM 与线程安全。
- [Modern Java in Action](https://www.manning.com/books/modern-java-in-action) — Lambda、Stream 与集合的现代 Java 实践读本。
- [Awesome Java](https://github.com/akullpp/awesome-java) — 按类别整理的 Java 库清单，适合查漏。
- [Spring Academy](https://spring.academy/) — Spring 官方课程与认证。
- [Oracle 认证](https://education.oracle.com/) — Oracle 的 Java 认证与培训入口。

## 社区与资讯

社区、资讯、博客、播客与会议，追踪生态动向的固定入口。

- [InfoQ Java](https://www.infoq.com/java/) — Java 生态新闻与深度文章。
- [Foojay](https://foojay.io/) — Java 社区内容聚合与教程。
- [Inside Java](https://inside.java/) — Java 平台团队的官方博客与播客，JDK 特性的一手解读。
- [Spring Blog](https://spring.io/blog) — Spring 官方博客，版本发布与工程实践的第一来源。
- [Java Weekly](https://www.baeldung.com/java-weekly) — Baeldung 每周整理的 Java 生态摘要。
- [JVM Weekly](https://www.jvm-weekly.com/) — 每周汇总 JVM 生态的文章、工具与版本动向。
- [Java Annotated Monthly](https://blog.jetbrains.com/idea/tag/java-annotated-monthly/) — JetBrains 每月汇编的 Java 文章与生态动态。
- [Java Specialists](https://www.javaspecialists.eu/) — Heinz Kabutz 的技术通讯，深挖 JVM 与并发细节。
- [Aleksey Shipilëv](https://shipilev.net/) — JVM 性能与并发的一手深度文章。
- [Martin Fowler](https://martinfowler.com/) — 架构、重构与工程实践的经典博客。
- [Vlad Mihalcea](https://vladmihalcea.com/) — JPA 与 Hibernate 性能实践。
- [Java Off Heap](https://www.javaoffheap.com/) — 周更的 Java 播客，新闻速览与嘉宾访谈。
- [Airhacks.fm](https://airhacks.fm/) — Adam Bien 主持的播客，聊架构与 Java 工程实践。
- [Devoxx](https://devoxx.com/) — 全球系列社区技术大会，演讲视频在官方频道公开。
- [Spring I/O](https://springio.net/) — Spring 社区大会，巴塞罗那举办。
- [JavaOne](https://www.oracle.com/javaone/) — Oracle 的 Java 旗舰大会，平台路线与 JEP 动向集中发布。
- [JFokus](https://www.jfokus.se/) — 瑞典最大的开发者大会，以 Java 为主轴。
- [QCon](https://qconferences.com/) — 架构与技术大会，覆盖大量 Java 实践。
- [OpenJDK](https://openjdk.org/) — JDK 源码、项目主页与社区协作入口。
- [JCP](https://www.jcp.org/) — Java 社区进程，JSR 规范制定与投票的官方入口。
- [Apache Software Foundation](https://www.apache.org/) — 大量 Java 项目所在的基金会。
- [Eclipse Foundation](https://www.eclipse.org/) — Jakarta EE 与工具链的基金会。
- [InfoQ 中文](https://www.infoq.cn/) — 中文技术资讯，Java 内容稳定。
- [掘金](https://juejin.cn/) — 中文开发者社区，Java 实践文章多。
- [美团技术团队](https://tech.meituan.com/) — 美团技术团队的工程实践博客，中间件与高并发内容多。
- [开源中国](https://www.oschina.net/) — 中文开源资讯与项目库。
- [阿里云开发者社区](https://developer.aliyun.com/) — 阿里云开发者社区，Java 与中间件实践文章集中。
- [有赞技术团队](https://tech.youzan.com/) — 电商场景的 Java 工程实践，交易与中间件文章质量高。

## 贡献

发现遗漏或失效的项目，欢迎提交 PR。请按分类收录，每个项目附一句话说明它解决什么问题；提交前运行 `npm run format` 统一格式。

编辑 `data/sections/` 下的 JSON 文件后运行 `npm run build` 重新生成 README，不要直接修改本文件。

提交前可运行 `npm run check:links` 抽查外链，失效链接请替换或移除。

## 许可

[MIT](LICENSE) © ai-magpie

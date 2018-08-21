# 参考文档
打开[http://projects.spring.io/spring-cloud/](http://projects.spring.io/spring-cloud/)可以看到最新版本的Spring Cloud都有哪些组件及其文档和Demo代码。

# Spring Cloud的作用？
Spring Cloud旨在给用户提供良好的开箱即用的一些软件工具。它有以下作用：
- 分布式、版本化的配置中心
- 服务发现和注册
- 路由
- 服务之间的互相调用
- 负载均衡
- 熔断
- 全局锁
- 分布式结点选举和集群状态管理
- 分布式消息

# Spring Cloud主要的项目介绍

## 1 Spring Cloud Netflix
**Netflix**公司开源出来的一些组件。涉及内容太多，另写了一篇文章专门介绍**Netflix**。

## 2 Spring Cloud Config
一个基于**HTTP**的分布式服务管理组件。分为**Server**端和**Client**端。

配置文件可以放在文件系统、SVN、Git库里面。

**Spring Cloud Config**还可以对一些配置属性进行加密解密。

## 3 Spring Cloud Bus
用于连接分布式系统中的各个消息`broker`结点。可以用于：广播“状态”的改变。

目前是使用**AMQP broker**作为消息传输实现的。也可以自己扩展其它消息传输框架。

## 3 Spring Cloud Cloud Foundry
**Cloud Foundry**是VMware推出的业界第一个开源PaaS云平台，它支持多种框架、语言、运行时环境、云平台及应用服务，使开发人员能够在几秒钟内进行应用程序的部署和扩展，无需担心任何基础架构的问题。

**Spring Cloud Cloud Foundry**可以让你的Spring Cloud应用能够轻松地跑在**Cloud Foundry**平台上。

## Spring Cloud Open Service Broker
严格来说，应该叫**Spring Cloud - Cloud Foundry Service Broker**。

可以更快地在**Cloud Foundry**平台上部署一个**service broker**。

## 4 Spring Cloud Cluster
一个集群结点的状态管理与选举的抽象。具体实现可以用**Zookeeper,Redis,Hazelcast,Consul**。

## 5 Spring Cloud Consul
一个服务注册发现与配置管理的组件。底层使用的是**Hashicorp Consul**。

它有以下功能：
- 服务注册和发现
- 支持Ribbon集成，做客户端复杂均衡
- 支持Zuul网关集成
- 分布式配置，使用**Consul**的**Key/Calue**来存储
- 控制总线(Control Bus)，分布式的事件控制，使用**Consul Events**。

## 6 Spring Cloud Security
使用**Spring Security**组件可以很轻松地构建一个微服务的安全体系。主要是使用**OAuth2**认证，可以快速创建出**single sign on, token relay, token exchenge**等认证系统。

有哪些特征：
- 可以在一个Zuul代理里面使用SSO (single sign on) tokens，做系统前端到后端的认证
- 系统内部后端的服务使用tokens
- 可以再一个Feign Client里面配置拦截器
- 可以对Zuul代理做下游认证

## 7 Spring Cloud Sleuth
用于微服务之间的调用路径追踪，可视化。借鉴了**Dapper, Zipkin, HTrace**等框架。

具有日志记录、日记收集、仪表盘等功能。

## 8 Spring Cloud Data Flow
Spring Cloud Data Flow是一个用于构建**数据集成**和**实时数据处理Pipeline**的工具。

Spring Cloud Data Flow可以集成**Spring Cloud Stream**和**Spring Cloud Task**。

Spring Cloud Data Flow有自带的**dashboard**。

## 9 Spring Cloud Stream
一个轻量级的，事件驱动的微服务框架。可以用于微服务与外部发送消息和接受消息。

## 10 Spring Cloud Stream App Starters
可用于消息中间件与微服务的打包和部署工作。

## 11 Spring Cloud Task
Spring Cloud Task是用于创建“短期”的微服务，它可以在产品环境提供一个JVM进程来运行你的“短期”的微服务，这个JVM进程是一个后台进程。

## 12 Spring Cloud Task App Starters
可与**Spring Cloud Data Flow**集成，用于创建、部署和管理“短期”的数据微服务。

**备注：哪些情况下用Task？**：
> 需要耗时很久的任务，比如：数据库迁移、机器学习、定时任务、批量任务等。

## 13 Spring Cloud Zookeeper
基于Zookeeper的微服务发现和注册组件。

## 14 Spring Cloud for Amazon Web Services
提供了一些易用的**AWS**API。比如消息和缓存的API。使得开发者可以不用考虑基础设施和维护的问题。

## 15 Spring Cloud Connectors
用于更方便地连接“云平台”，比如**Cloud Foundry, Heroku**

## 16 Spring Cloud Starters
用于Spring Cloud应用的依赖管理。

## 17 Spring Cloud CLI
使用命令行，用于快速创建Spring CLoud引用，基于Groovy。

```bash
$ spring version
Spring CLI v1.5.4.RELEASE

$ sdk install springboot 1.5.4.RELEASE
$ sdk use springboot 1.5.4.RELEASE

$ mvn install
$ spring install org.springframework.cloud:spring-cloud-cli:1.4.1.BUILD-SNAPSHOT
```

## 18 Spring Cloud Contract
用于**消费驱动的契约测试**。

## 19 Spring Cloud Gateway
微服务网关，可用于路由控制、安全管理、路径重写、请求限流等工作，可添加自定义过滤器和断言。可与Hystrix和服务注册客户端集成。

## 20 Spring Cloud OpenFeign
一个基于接口的易用的HTTP客户端。前身是**Feign**。

## 21 Spring Cloud Pipelines
用于很方便地与**Concourse, Jenkins, Cloud Foundry Paas, Kubernetes PaaS**集成，创建微服务管道。

## 22 Spring Cloud Function
用于给微服务添加函数式编程支持。Spring Cloud Function有以下目标：
- 通过函数促进业务逻辑的实现
- 将业务逻辑的开发生命周期与任何特定运行时目标分离，以便相同的代码可以作为Web端点，流处理器或任务运行。
- 支持无服务器提供商之间的统一编程模型，以及独立运行（本地或PaaS）的能力。
- 在无服务器提供商上启用Spring Boot功能（自动配置，依赖注入，指标）。
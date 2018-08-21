Spring Cloud Netflix是由**Netflix**公司开源出来的一些组件。是早期的Spring Cloud版本中很常用的组件。

如下，可以一次性导入**Netflix**的所有组件。也可以单独导入。
```xml
<dependencyManagement>
    <dependencies>
        <dependency>
            <groupId>org.springframework.cloud</groupId>
            <artifactId>spring-cloud-netflix</artifactId>
            <version>2.0.2.BUILD-SNAPSHOT</version>
            <type>pom</type>
            <scope>import</scope>
        </dependency>
    </dependencies>
</dependencyManagement>
<dependencies>
    <dependency>
        <groupId>org.springframework.cloud</groupId>
        <artifactId>spring-cloud-starter-eureka</artifactId>
    </dependency>
</dependencies><repositories>
    <repository>
        <id>spring-snapshots</id>
        <name>Spring Snapshots</name>
        <url>https://repo.spring.io/libs-snapshot</url>
        <snapshots>
            <enabled>true</enabled>
        </snapshots>
    </repository>
</repositories>
```
那么Netflix下有哪些组件呢？

### 1.1 服务注册发现组件-Eureka
Eureka是一个服务注册发现组件，分为:
- Eureka Server
- Eureka Client

其中所有应该注册的微服务都应该是一个**Eureka Client**。

### 1.2 熔断组件-Hystrix
一个微服务系统中，微服务之间的调用可能有很多层级关系。熔断组件能够保证某个微服务挂了之后，上层的微服务能得到一个“降级处理”的返回值(Fallback)。
**Hystrix**可以配置超时、Fallback返回值、监控微服务是否可用等功能。

**Hystrix**还具有一个配套的监控面板组件：Hystrix-dashboard。

### 1.3 Hystrix统一管理组件-Turbine

**Hystrix**只能做到对某一个微服务的监控。而**Turbine**组件可以把整个系统的**Hystrix**返回的信息统一起来，做一个统一的分析。

### 1.4 负载均衡组件-Ribbon
**Ribbon**是**Netflix**的一个负载均衡组件。它是由**微服务的消费者**引入和配置。

**Ribbon**可以单独使用，也可以和**Eureka**集成在一起。

### 1.5 内部配置-Archaius

**Archaius**是一个**Netflix**的客户端配置库。它允许客户端去配置source“拉”和“推”两种形式。

**Archaius**可以从**Spring Environment**中读取配置。

简单来说就是一个读取配置的组件。

### 1.6 微服务网关Zuul
Zuul只一个基于JVM的路由和服务端负载均衡组件。

**Netflix**使用Zuul可以做一下事情：
- 认证
- 监控
- 压力测试
- 金丝雀测试
- 动态路由
- 服务迁移
- 负载脱离
- 安全
- 静态响应处理
- 流量管理

**Zuul**现在使用的默认的HTTP客户端是**Apache HTTP**客户端。

**Zuul**可以和**Hystrix**配合，做一些失败降级处理。

#### 重试机制
需要在**classpath**中引入[Spring Retry](https://github.com/spring-projects/spring-retry)依赖。


这样就可以配合**Ribbon**和**Zuul**做一些**失败重试**的配置。


# 1.7 多语言支持组件-Sidecar
如果你的应用不是用**Java语言**开发，**Sidecar**提供了一些HTTP接口，供你的应用去调用这些接口而使用**Netflix**的套件，比如**Eureka, Ribbon, Cloud Server**等。



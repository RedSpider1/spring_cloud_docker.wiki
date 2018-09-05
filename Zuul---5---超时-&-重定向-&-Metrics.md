# Zuul Timeouts
根据你的配置，你有两种方式可以设置Timeout:
- 如果Zuul使用了服务发现组件，你需要使用`ribbon.ReadTimeout`和`ribbon.socketTimeout`来配置。
- 如果使用了特定的URL来配置Zuul路由，需要使用`zuul.host.connect-timeout-millis`和`zuul.host.socket-timeout-millis`配置。

# 重写Location header
如果Zuul是整个微服务的前端接口，你可能需要重写`Location` header， 因为有可能请求会重定向（HTTP状态码为3xx）。这个时候，浏览器就会重定向到后端的微服务的URL而不是Zuul的URL。

你可以配置一个`LocationRewriteFilter`来重写`Location` header使它重定向到Zuul的URL。比如：
```java
import org.springframework.cloud.netflix.zuul.filters.post.LocationRewriteFilter;
...

@Configuration
@EnableZuulProxy
public class ZuulConfig {
    @Bean
    public LocationRewriteFilter locationRewriteFilter() {
        return new LocationRewriteFilter();
    }
}
```
当然，如果重定向到了一个外部的URL，Zuul不会做处理。

# Metrics
Zuul可以在`actuator/metrics`端点下提供metrics信息。像这样：
```json
{
    "names": [
        "jvm.memory.max",
        "http.server.requests",
        "jvm.gc.memory.promoted",
        "tomcat.cache.hit",
        "tomcat.cache.access",
        "jvm.memory.used",
        "jvm.gc.max.data.size",
        "jvm.gc.pause",
        "jvm.memory.committed",
        "system.cpu.count",
        "logback.events",
        "tomcat.global.sent",
        "jvm.buffer.memory.used",
        "tomcat.sessions.created",
        "jvm.threads.daemon",
        "system.cpu.usage",
        "jvm.gc.memory.allocated",
        "tomcat.global.request.max",
        "tomcat.global.request",
        "tomcat.sessions.expired",
        "jvm.threads.live",
        "jvm.threads.peak",
        "tomcat.global.received",
        "process.uptime",
        "tomcat.sessions.rejected",
        "process.cpu.usage",
        "tomcat.threads.config.max",
        "jvm.classes.loaded",
        "jvm.classes.unloaded",
        "tomcat.global.error",
        "tomcat.sessions.active.current",
        "tomcat.sessions.alive.max",
        "jvm.gc.live.data.size",
        "tomcat.servlet.request.max",
        "tomcat.threads.current",
        "tomcat.servlet.request",
        "jvm.buffer.count",
        "jvm.buffer.total.capacity",
        "tomcat.sessions.active.max",
        "tomcat.threads.busy",
        "process.start.time",
        "tomcat.servlet.error"
    ]
}
```
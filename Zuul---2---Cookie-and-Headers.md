# Zuul HTTP Client
Zuul目前使用的默认的HTTP Client是 Apache HTTP Client。以前是有的是Ribbon的`Rest Client`。不过你也可以把Zuul的HTTP客户端换成`RestClient`或者`okhttp3.OkHttpClient`。

按如下配置：
```properties
ribbon.restclient.enabled=true

// or

ribbon.okhttp.enabled=true
```

# Cookie和敏感Header
默认情况下，header的内容会在微服务之间传递。

如果你不想下游的服务获取到一些敏感的herder，那你可以配置zuul把它忽略掉。
```yml
 zuul:
  routes:
    users:
      path: /myusers/**
      sensitiveHeaders: Cookie,Set-Cookie,Authorization
      url: https://downstream
```
这个配置是从**Spring Cloud Netflix 1.1**才有的。上述配置是`sensitivHeaders`的**默认值**。后面的value跟的是**黑名单**。也就是说默认就会过滤掉上述三个header。如果想要不过滤它们，可以这样设置：
```yml
 zuul:
  routes:
    users:
      path: /myusers/**
      sensitiveHeaders:
      url: https://downstream
```

# 忽略Header
你可以设置一个全局的`zuul.ignoredHeaders`来过滤掉下游微服务的header。它会同时对**request和response都生效**。

默认情况下，如果**Spring Security没在classpath**里，这个值就是空的。否则，这个值会被设置为**Spring Security**的一些常见的Header。

这样做的目的是假设下游微服务也设置了**Spring Security**的这些Header， 但外部系统其实只想要Zuul网关设置的。

如果不想忽略下游系统的**Spring Security**的这些Header，那你可以简单的把它的值设置为`false`。

# 管理端点
如果你集成了**Spring Boot Actuator**，默认情况下，Zuul会暴露这两个端点：
- routes
- filters

## routes
`/actuator/routes`端点有**GET**和**POST**方法。用于获取和**刷新**路由配置。**POST请求只有强制刷新作用，没有更改配置的作用**。

可以通过配置`endpoints.routes.enabled=false`来关闭routes端点。（实测无效，相关issue: [https://github.com/spring-cloud/spring-cloud-netflix/issues/1797](https://github.com/spring-cloud/spring-cloud-netflix/issues/1797)

访问`/actuator/routes`，就可以获得更详细的路由信息。

## filters
`/actuator/filters`端点得到所有过滤器的信息。大概长这样：
```json
{
    "error": [
        {
            "class": "org.springframework.cloud.netflix.zuul.filters.post.SendErrorFilter",
            "order": 0,
            "disabled": false,
            "static": true
        }
    ],
    "post": [
        {
            "class": "org.springframework.cloud.netflix.zuul.filters.post.SendResponseFilter",
            "order": 1000,
            "disabled": false,
            "static": true
        }
    ],
    "pre": [
        {
            "class": "org.springframework.cloud.netflix.zuul.filters.pre.DebugFilter",
            "order": 1,
            "disabled": false,
            "static": true
        },
        {
            "class": "org.springframework.cloud.netflix.zuul.filters.pre.FormBodyWrapperFilter",
            "order": -1,
            "disabled": false,
            "static": true
        },
        {
            "class": "org.springframework.cloud.netflix.zuul.filters.pre.Servlet30WrapperFilter",
            "order": -2,
            "disabled": false,
            "static": true
        },
        {
            "class": "org.springframework.cloud.netflix.zuul.filters.pre.ServletDetectionFilter",
            "order": -3,
            "disabled": false,
            "static": true
        },
        {
            "class": "org.springframework.cloud.netflix.zuul.filters.pre.PreDecorationFilter",
            "order": 5,
            "disabled": false,
            "static": true
        }
    ],
    "route": [
        {
            "class": "org.springframework.cloud.netflix.zuul.filters.route.SimpleHostRoutingFilter",
            "order": 100,
            "disabled": false,
            "static": true
        },
        {
            "class": "org.springframework.cloud.netflix.zuul.filters.route.RibbonRoutingFilter",
            "order": 10,
            "disabled": false,
            "static": true
        },
        {
            "class": "org.springframework.cloud.netflix.zuul.filters.route.SendForwardFilter",
            "order": 500,
            "disabled": false,
            "static": true
        }
    ]
}
```
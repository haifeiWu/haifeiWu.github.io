---
categories: ["Java"]
title: "Spring 5 WebFlux 性能测试[译]"
date: "2018-11-11T00:00:00+08:00"
tags: ["Spring", "WebFlux", "性能优化"]
summary: "Java 世界对反应式编程抱有很高的期望。根据 官方文档 的描述，它使程序员能够构建更具弹性，弹性，响应和消息驱动的应用程序。简而言之，它是一种更好，更快，更现代的模型，可以防止应用程序空闲。Spring 5 通过结合基于 Proje"
---

> 📌 本文原发布于代码星冰乐：[Spring 5 WebFlux 性能测试[译]](https://changhuin.github.io/article/2018/b971/)

`Java` 社区对响应式编程（Reactive Programming）寄予了很高期望。按照 <a href="https://www.reactivemanifesto.org/" target="_blank" rel="noopener">官方文档</a>（响应式宣言）的描述，它能帮助开发者构建即时响应（Responsive）、具备回弹容错能力（Resilient）、弹性伸缩（Elastic）且基于消息驱动（Message Driven）的应用。说白了，这是一种更快、更现代的编程模型，能避免线程在等待 I/O 时白白空转。

`Spring 5` 整合了基于 <a href="https://projectreactor.io/" target="_blank" rel="noopener">Project Reactor</a> 的 `Spring` 响应式技术栈，正式引入了全新的响应式编程模型。但它在实战中真能扛起大梁吗？

我们梳理了 `Spring` 带来的这项新特性，并专门做了一轮性能压测，实测数据请往下看，相信不会让你白看一趟。

**注意**：压测结论在未来几周或几个月内可能会有所变化。截至测试时，官方尚未放出完整的 `Spring` 生产级示例，相关文档也还不完善；`Spring 5` 与 `Spring Boot 2` 仍处于开发阶段（`Spring Framework 5.0.0 RC3`、`Spring Boot 2.0.0.M2`），`Project Reactor` 也在持续迭代，社区里（`JHipster`、`Spring`、`Reddit`）的实测反馈还非常少。

## What’s new in Spring 5?

Spring 框架在这一代引入了不少新特性，其中最受关注的就是响应式编程支持。

## Spring MVC and Spring WebFlux

现在可能还有人试着在老旧的 `Spring 4` 上硬拼一套响应式编程方案，真这么干大概率会踩不少坑。`Spring 5` 直接提供了开箱即用的新模块 `spring-webflux`，它的职责与同门兄弟 `spring-mvc` 一致，只是底层彻底换成了响应式编程模型。下面看看它是怎么运作的。

`WebFlux` 的核心围绕 `Project Reactor` 中的两个基础类型展开：`Mono` 和 `Flux`。

`Mono` 相当于响应式世界里的 `CompletableFuture`，用于以响应式方式异步处理单个对象；`Flux` 则对应多个对象的异步序列。两者的操作方式很像 `Stream`（可以直接配合 `lambda` 表达式链式调用），写出来的业务代码通常长这样：

    reactiveService.getResults()
        .mergeWith(Flux.interval(100))
        .map(r -> r * 2)
        .doOnNext(Service1::someObserver)
        .doAfterTerminate(Service2::incrementTerminate);

它们都实现了 `Reactive Streams` 规范定义的 `Publisher` 接口，因此必须有订阅者（Subscriber）发起订阅，数据流才会真正开始流动。

好在大家熟悉的注解式编程模型依然保留了下来，跟 `Spring MVC` 唯一的直观区别在于 `REST` 层接口方法现在返回的是 `Mono` 或 `Flux`：

    @PutMapping("/operations")
    public Mono<Operation> updateOperation(@Valid @RequestBody Operation operation)
    throws URISyntaxException {

       log.debug("REST request to update Operation : {}", operation);
       return operationRepository.save(operation);
    }

`Spring` 知道该如何消费这些 `Monos` 和 `Fluxs`，会自动把里面封装的数据序列化后返回给前端。

至于数据库访问层，`Spring 5` 原生支持 `Cassandra`、`CouchBase`、`MongoDB` 和 `Redis` 的响应式驱动，可以直接配合 `Spring Data` 使用。

下面是一个响应式读写 `MongoDB` 的 Repository 示例：

    @Repository
    public interface BankAccountRepository extends ReactiveMongoRepository<BankAccount,String> {
       Mono<BankAccount> getFirstByBalanceEndingWith(BigDecimal bigDecimal);
       Mono<Long> countByBalanceEquals(BigDecimal bigDecimal);
       Flux<BankAccount> findAllByIdBefore(UUID uuid);
    }

## Our tests

### Why?

响应式编程眼下风头正盛，`Pivotal` 顺理成章地将其整合进 `Spring` 框架，并宣称能带来更出色的性能与高并发扩展性。遗憾的是，官方并没有放出任何性能基准测试数据……

### How?

我们在生产模式配置下，使用 `Gatling` 对多组由 `JHipster` 生成的应用（涵盖 `MySQL`、`Mongo`、`Model` 等）进行了压力测试。

每套基准应用都被复制并改造出多个对照版本，同时预置了充足的测试数据集，以保证压测结果的公平与准确。

以 MySQL 应用为例，我们准备了四个对照版本：

- 基于 `Spring 4`（当时 `JHipster` 默认直接生成的基准版本）
- 基于 `Spring 5`（仅升级框架版本，代码模型不变）
- 基于 `Spring 5` + 响应式编程（将整个 `REST` 层改为响应式返回）
- 基于 `Spring 5` + 响应式编程（仅将单个实体的 `RestController` 类改为响应式）

对于拥有原生异步驱动的 Mongo，我们准备了五个对照版本：

- 基于 `Spring 4`（当时 `JHipster` 默认直接生成的基准版本）
- 基于 `Spring 5`（仅升级框架版本）
- 基于 `Spring 5` + 响应式编程（在 `REST` 层改造）
- 基于 `Spring 5` + 响应式编程（仅在单个实体的 `RestController` 类上改造）
- 基于 `Spring 5`，将单个实体从 Controller 一路贯穿到 Repository 存储层改为全链路响应式。

`Spring` 允许开发者自行指定调度器（即负责执行响应式调用的线程池）。在仅对 `REST` 层（不含底层存储实体）启用响应式编程的对照实验中，我们还分别测试了两种调度器：`Schedulers.parallel()`（为每个 CPU 核心固定分配一个工作线程）与 `Schedulers.elastic()`（按需动态创建线程）。

每轮压测都会通过 `Gatling 5000/10000/15000` 并发用户同时施压，每个虚拟用户依次执行如下业务场景：

    scenario("Test the Operation entity")
            .exec(http("First unauthenticated request")
            .get("/api/account")
            .headers(headers_http)
            .check(status.is(401))).exitHereIfFailed
            .pause(5)
            .exec(http("Authentication")
            .post("/api/authenticate")
            .headers(headers_http_authentication)
            .body(StringBody("""{"username":"admin", "password":"admin"}""")).asJSON
            .check(header.get("Authorization").saveAs("access_token"))).exitHereIfFailed
            .pause(1)
            .repeat(2) {
                exec(http("Authenticated request")
                .get("/api/account")
                .headers(headers_http_authenticated)
                .check(status.is(200)))
                .pause(5)
            }
            .repeat(2) {
                exec(http("Get all operations")
                .get("/api/operations")
                .headers(headers_http_authenticated)
                .check(status.is(200)))
                .pause(5 seconds, 10 seconds)
                .exec(http("Create new operation")
                .post("/api/operations")
                .headers(headers_http_authenticated)
                .body(StringBody("""{"id":null, "date":"2020-01-01T00:00:00.000Z", "description":"SAMPLE_TEXT", "amount":"1"}""")).asJSON
                .check(status.is(201))
                .check(headerRegex("Location", "(.*)").saveAs("new_operation_url"))).exitHereIfFailed
                .pause(5)
                .repeat(8) {
                    exec(http("Get created operation")
                    .get("${new_operation_url}")
                    .headers(headers_http_authenticated))
                    .pause(3)
                }
                .exec(http("Delete created operation")
                .delete("${new_operation_url}")
                .headers(headers_http_authenticated))
                .pause(5)
           }

压测跑完后，我们通过对比响应耗时以及请求报错/崩溃率来评估各版本的实际表现。

### Our big configuration:

- 机器 1 运行 `Spring Boot` 服务端与本地数据库：`i7-4790K 4GHz - 16Go - SSD - Ubuntu 16.04 64bits`
- 机器 2 运行 `Gatling` 压测客户端：`i7-4790K 4GHz - 16Go - SSD - Ubuntu 16.04 64bits`
- 网络互联：`Cisco SG100-24 24` 口千兆交换机
> 📷 图注：configuration

## Results

以下图表数据均采集自 `5000` 并发用户的模拟压测。我们也跑了 `10000/15000/20000` 并发用户的测试，但由于高并发下请求报错过多，跑出来的数据波动极大、缺乏对比价值。

### With a MySQL-based JHipster application:

（注：下方统计耗时均已剔除压测脚本中的 pause 停顿时间。）\
> 📷 图注：MySQL-based

在 Gatling 脚本中，一旦某个虚拟用户中途请求出错（触发 exitHereIfFailed），该用户的后续模拟流程就会立即中止。也就是说，报错越多的版本，真正打到后续接口上的有效请求反而越少，服务端负载和总耗时都会随之变化。

压测中观察到的报错主要有几类：请求超时、触达数据库连接池上限、Spring 创建或销毁 Bean 时的并发异常等。

下面的图表展示了单个虚拟用户跑完整个 Gatling 场景所需的总耗时：\
> 📷 图注：MySQL-based2
> 📷 图注：MySQL-based3

### With a Mongo-based JHipster application:
> 📷 图注：MySQL-based3
> 📷 图注：MySQL-based3
> 📷 图注：MySQL-based3

## Regarding the execution times

从图表结果可以看出，`Reactive`（响应式）应用的整体响应速度反而比传统的经典 `Spring` 应用更慢。

在 MySQL 场景下，这一结果并不意外：关系型数据库在事务执行期间存在各类锁竞争，而且目前也缺乏官方的响应式/异步 JDBC 驱动。

但在 `Mongo` 场景下，明明已经配齐了全套响应式组件（异步驱动、响应式 Repository 等），实测性能却依然落后于传统同步模型。

另外我们还观察到，即便不引入响应式编程，单纯从 `Spring 4` 升级到 `Spring 5`，执行速度也没有肉眼可见的提升。

## Regarding scalability

再看高并发扩展能力：`Reactive` 应用能够稳定承载的并发用户数反而低于传统的 `Spring4` / `Spring5` 应用。\
在用 `Gatling` 阶梯模拟 `5000,10000,15000` 直至 `20000` 并发用户的过程中，这一差距表现得非常明显。

一旦并发达到 `10000` 用户，`Reactive` 应用就会爆出大量错误，失败（`KO`）请求占比往往超过 `40％`。

## Conclusion

- 实测下来，我们改造的响应式应用并没有跑出更快的速度（`Gatling` 压测成绩甚至比传统模式略差）。
- 从开发体验来看，响应式编程虽然不会显著增加代码行数，但编写和调试的心智负担明显更高，动手前最好先重温一遍 `Java 8` 的函数式与流式 API。
- 现阶段最大的拦路虎是文档匮乏。我们在搭建这套压测样本时在这上面栽了不少跟头，也不排除因为缺少官方指引而漏掉了某个关键调优配置。
- 基于以上实测，我们建议现阶段先别急着在生产项目里全面铺开响应式编程，不妨再观望一下社区演进与后续反馈。至少在当前版本下，`Spring WebFlux` 还没有展现出足以胜过 `Spring MVC` 的实测优势。

压测所用的全部源码都已开源在 GitHub 仓库：<a href="https://github.com/jhipster/webflux-jhipster" target="_blank" rel="noopener">jhipster / webflux-jhipster</a>。

完整的 `Gatling` 压测报告存放在各个子模块根目录下的 `gatling-results` 文件夹中。

## 原文链接

- <a href="https://blog.ippon.tech/spring-5-webflux-performance-tests/" target="_blank" rel="noopener">Spring 5 WebFlux: Performance tests</a>


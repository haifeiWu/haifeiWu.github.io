---
aliases: ["/posts/kafka-de-ri-zhi-fu-zhi-ji-zhi/"]
categories: ["后端"]
title: "Kafka 的 Replica 机制"
date: "2021-05-12T12:19:58+08:00"
tags: ["后端", "Kafka", "分布式", "Java"]
summary: "Kafka 是一个分布式的发布-订阅消息系统，本文围绕数据一致性方案对比、分区副本存储结构与 ISR（in-sync replicas）机制，梳理 Kafka 日志复制与高可用设计。"
---

> 📌 本文原发布于掘金社区：[Kafka 的 Replica 机制](https://juejin.cn/post/6961253310233837599)

Kafka 是一个分布式的发布-订阅消息系统，最初由 LinkedIn 开发，2011 年 7 月进入 Apache 孵化器并成为开源项目，广泛用于日志聚合、消息队列、实时监控和事件处理等场景。下面聊聊 Kafka 的日志复制（replication）设计。

引入副本复制的核心目的是保障服务高可用：即使集群中部分节点发生故障，Producer 依然可以继续发布消息，Consumer 也能继续消费消息。

## 保证数据一致性的方式

分布式系统里通常有两种典型方案来保证数据强一致。两者都会先选出一个 leader，所有写请求统一发给 leader，再由 leader 按相同顺序把数据变更传播给其他 follower。

### 多数复制

基于多数派提交（Quorum）：leader 等到大多数副本写成功后即可判定数据已提交；当 leader 宕机时，由多数 follower 投票协调选出新 leader。典型算法有 Raft、Paxos，代表系统包括 ZooKeeper、Google Spanner、etcd 等。在部署 `2n + 1` 个节点的情况下，最多可以容忍 `n` 个节点故障。

### 主从复制

基于全副本确认的主从复制：leader 需要等待所有存活同步副本都写入成功后才算消息提交，配备 `n + 1` 个副本时最多可以容忍 `n` 个节点故障。

Kafka 采用了主从复制思路来实现集群内的日志复制，主要有两方面考量：

一是相同副本数量下能容忍更多节点故障。主从模式用 `n + 1` 个副本就能容忍 `n` 个故障，而多数派复制需要 `2n + 1` 个副本才能容忍 `n` 个故障；比如只有 2 个副本时，多数派模式连 1 台节点宕机都无法容忍。二是 Kafka 的默认日志复制主要面向同一数据中心内机器之间的数据同步，内网延迟较低，一般不会成为主从同步的主要瓶颈。

## 几个概念

在 Kafka 中，消息流按 topic 组织，每个 topic 被划分为一个或多个 partition。副本复制发生在 partition 粒度上，每个 partition 配置一个或多个副本（replica）。

<img src="https://p3-juejin.byteimg.com/tos-cn-i-k3u1fbpfcp/6da05f7449b54d34bde097018e543a06~tplv-k3u1fbpfcp-zoom-in-crop-mark:1512:0:0:0.awebp?" style="width:70.0%" loading="lazy" alt="topic 的逻辑关系" />

Kafka 集群会将各分区的副本尽量均匀地分散到不同 broker 上，每个副本都在本地磁盘维护一份追加写日志。发布进来的消息按顺序追加到日志末尾，并通过单调递增的 offset 唯一标识。offset 是分区内的逻辑偏移量，给定同一个 offset，就能在该分区的任意同步副本上定位到同一条消息。consumer 订阅主题时，会在本地或服务端跟踪每个分区的消费 offset，并携带该偏移量向 broker 发起拉取请求。

<img src="https://p3-juejin.byteimg.com/tos-cn-i-k3u1fbpfcp/1176ac165a9642148c5c7a3fdcb787bf~tplv-k3u1fbpfcp-zoom-in-crop-mark:1512:0:0:0.awebp" style="width:100.0%" loading="lazy" alt="topic 的物理存储与副本同步关系" />

如上图所示，当 producer 向某个 partition 发送消息时，消息会先路由到该 partition 的 leader 副本并追加写入本地日志，各 follower 副本持续从 leader 拉取新数据。一旦有足够多的副本写成功，leader 就将该消息标记为已提交。

但这里有个棘手的问题：leader 怎么界定“足够多”？任何 follower 副本都可能随时故障或网络卡顿，leader 不可能每次都死等所有副本写完，否则为了保一致性就会把在线服务的可用性拖垮。为了解决这个矛盾，Kafka 引入了 ISR 机制。

## Kafka 的 ISR 模型

ISR 是 `in-sync replicas` 的缩写，指当前与 leader 保持同步的副本集合（leader 自身也始终在 ISR 中）。初始状态下分区的所有副本都在 ISR 里；每当新消息发到 leader，leader 只需等待当前 ISR 内的所有副本确认接收即可提交。一旦某个 follower 宕机或落后太多，leader 就会把它移出 ISR，后续新消息只需同步给留在 ISR 中的健康节点。

与此同时，leader 维护着分区的高水位 HW（high watermark），即最后一条已提交（committed）消息的 offset。leader 会在拉取响应中持续把最新 HW 同步给 follower，broker 也会定期将其持久化到磁盘以便重启恢复。

当一个故障副本重启恢复时，它会先读取磁盘上记录的 HW，把本地日志截断到 HW 位置（因为 HW 之后的消息在宕机前未必完成集群提交，不能保证一致），随后作为 follower 从 HW 开始重新向当前 leader 拉取追赶数据；等完全追上 leader 进度后，即可重新加回 ISR。

早期版本的 Kafka 借助 ZooKeeper 协调完成 leader 选举：一旦当前 leader 故障下线，controller 会从存活的 ISR 列表中选出新 leader 接管读写。切换过程中未提交的尾部数据可能被截断，但所有已达到 HW 的已提交消息都能保证不丢失。

## 数据一致性与服务可用性的权衡

依托 ISR 模型，Kafka 在一致性与可用性之间留出了灵活的配置空间：比如 follower 拉取到 leader 的日志后，写入操作系统页缓存（内存）即可向 leader 返回确认，不必等待同步刷盘，从而拿到了极高的复制吞吐；业务侧也可以结合 `acks`、`min.insync.replicas` 等参数，按实际场景在吞吐延迟与持久性保障之间做取舍。

## 参考文档

- [Apache Kafka Documentation - Replication](https://kafka.apache.org/documentation/#replication)
- [Kafka Replication 设计详解 - 鸟窝](https://colobu.com/2017/11/02/kafka-replication/)
- [Intra-cluster Replication in Apache Kafka - LinkedIn Engineering](https://engineering.linkedin.com/kafka/intra-cluster-replication-apache-kafka)
- [Kafka Detailed Replication Design V3 - Apache Wiki](https://cwiki.apache.org/confluence/display/KAFKA/kafka+Detailed+Replication+Design+V3)

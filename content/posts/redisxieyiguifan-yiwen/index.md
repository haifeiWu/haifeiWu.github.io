---
categories: ["后端"]
title: "Redis 协议规范（译文）"
date: "2018-08-08T00:57:50+08:00"
tags: ["Redis", "后端", "Java", "服务器"]
summary: "Redis 客户端使用名为 RESP（Redis 序列化协议）的协议与 Redis 服务器进行通信。虽然该协议是专为 Redis 设计的，但它可以用于其他 CS 软件项目的通讯协议。RESP 可以序列化不同的数据类型，如整型，字符串，数组。还有一种特定的错误类型。请求将要执行的命令作为字符…"
---

> 📌 本文原发布于掘金社区：[Redis 协议规范（译文）](https://juejin.cn/post/6844903653141118983)

> 原文地址：<a href="https://link.juejin.cn?target=http%3A%2F%2Fwww.hchstudio.cn%2F%3F_ref%3Djuejin" target="_blank" data-ref="nofollow noopener noreferrer" title="http://www.hchstudio.cn/?_ref=juejin">haifeiWu 的博客</a>\
> 博客地址：<a href="https://link.juejin.cn?target=http%3A%2F%2Fwww.hchstudio.cn%2Farticle%2F2018%2Fe687%2F%3F_ref%3Djuejin" target="_blank" data-ref="nofollow noopener noreferrer" title="http://www.hchstudio.cn/article/2018/e687/?_ref=juejin">www.hchstudio.cn</a>\
> 欢迎转载，转载请注明作者及出处，谢谢！

Redis 客户端通过名为 RESP（Redis Serialization Protocol，Redis 序列化协议）的协议与 Redis 服务端通信。虽然这套协议专为 Redis 设计，但也完全可以用于其他客户端-服务端（Client-Server）软件项目。

RESP 在设计上主要兼顾以下三点：

- 实现简单
- 解析高效
- 人类可读性好

RESP 支持序列化多种数据类型，包括整型、字符串、数组，以及专门的错误类型。客户端将待执行的命令编码成字符串数组发往 Redis 服务端，服务端执行后再按命令语义返回相应的 RESP 数据类型。

RESP 是二进制安全的。由于它通过长度前缀（prefixed-length）来界定批量数据的边界，进程间传输大块数据时无需对内容做转义或逐字节扫描处理。

**注意：** 本文介绍的协议仅用于客户端与服务端之间的通信；Redis Cluster 节点之间交换消息采用的是另一套二进制协议。

## 网络层

客户端通过建立到 6379 端口的 TCP 连接接入 Redis 服务端。尽管 RESP 本身在技术上并不绑定 TCP，但在 Redis 中，该协议仅运行在 TCP 连接（或类似的面向流连接，如 Unix 域套接字）之上。\

## 请求 - 响应模型

Redis 接收由不同参数组成的命令，收到后执行处理并将回复发回客户端。这是最基础的交互模型，只有两个例外：

- Redis 支持流水线（Pipelining，下文会介绍），允许客户端一次性连续发送多条命令，再统一等待并读取回复。
- 当 Redis 客户端进入 Pub/Sub（发布/订阅）状态时，协议语义会切换为服务端推送模式：客户端不再需要主动发命令请求，服务端一旦收到频道新消息就会自动推送给客户端。

除去以上两种情况，Redis 协议就是一个标准的请求-响应协议。\

## RESP 协议描述

RESP 协议最早在 Redis 1.2 中引入，从 Redis 2.0 开始成为与 Redis 服务端通信的标准方式，也是每个 Redis 客户端都必须实现的协议。

RESP 本质上是一个支持以下五种数据类型的序列化协议：单行字符串（Simple Strings）、错误信息（Errors）、整型（Integers）、多行字符串（Bulk Strings）和数组（Arrays）。它在 Redis 中承担请求-响应通信的规则如下：

- 客户端将命令封装为多行字符串组成的 RESP 数组发往 Redis 服务端。
- 服务端根据命令的执行结果，回复某一种 RESP 数据类型。

在 RESP 中，数据类型直接由回复的第一个字节区分：

- 单行字符串（Simple Strings）：首字节为 "+"

- 错误信息（Errors）：首字节为 "-"

- 整型数字（Integers）：首字节为 ":"

- 多行字符串（Bulk Strings）：首字节为 "\$"

- 数组（Arrays）：首字节为 "\*"

除此之外，RESP 还能通过下文介绍的多行字符串或数组的特殊变体来表示 Null 值。在 RESP 协议中，各个字段片段统一以 "\r\n"（CRLF）结尾。\

## RESP 单行字符串（简单字符串）

单行字符串（Simple Strings）的编码格式为：以加号 "+" 开头，后面紧跟一段不含 CR 或 LF 字符的字符串（即不允许换行），末尾以 CRLF（"\r\n"）结束。\
单行字符串用于以最小开销传输非二进制安全的短文本。比如许多 Redis 命令执行成功后只会返回 "OK"，用 RESP 单行字符串编码只需下面这 5 个字节：

``` bash
"+OK\r\n"
```

如果需要传输二进制安全的字符串，应当改用 RESP 多行字符串（Bulk Strings）。\
当 Redis 返回单行字符串时，客户端库应去掉开头的 "+" 和末尾的 CRLF 字节，把中间的字符内容作为字符串返回给调用方。

## RESP 错误信息

RESP 设有专门表示错误的数据类型。它的编码格式与单行字符串完全一样，只是首字节由加号换成了减号 "-"。

单行字符串与错误类型在 RESP 中的真正区别在于：客户端会把错误回复当成异常处理，而减号后面的文本就是具体的错误消息。基本格式如下：

``` bash
"-Error message\r\n"
```

只有操作出错时服务端才会发送错误回复，比如对数据类型不匹配的键执行操作、调用了不存在的命令等。收到错误回复时，客户端库应当向调用方抛出异常或返回错误对象。

下面是两条典型的错误回复示例：

``` bash
-ERR unknown command 'foobar'
-WRONGTYPE Operation against a key holding the wrong kind of value
```

"-" 之后直到第一个空格或换行符之前的第一个单词，代表错误类别。需要注意，这只是 Redis 自身约定的惯例，并非 RESP 错误格式的强制规范。

例如，ERR 表示通用错误，而 WRONGTYPE 则更具体，代表客户端试图对持有错误值类型的键执行操作。这一段被称为**错误前缀（Error Prefix）**，它让客户端无需依赖可能随版本调整的具体报错文案，就能准确识别服务端返回的错误种类。

客户端在实现时，既可以按不同错误前缀映射为不同的异常类型，也可以直接把错误前缀字符串透传给调用方做统一捕获处理。

不过这项细分能力并非必不可少，实际用得不多，一些精简的客户端实现可能只会返回一个通用的错误标识（比如 false）。

## RESP 整型数据

整型回复同样是以 CRLF 结尾的文本行，只是以冒号 ":" 作为前缀字节来标识整数。例如 ":0\r\n" 或 ":1000\r\n" 都是合法的整数回复。不少 Redis 命令都会返回 RESP 整型，比如 INCR、LLEN 和 LASTSAVE。

返回的整数本身没有固定附加含义，具体代表什么取决于所执行的命令，例如 INCR 自增后的最新数值、LASTSAVE 的 UNIX 时间戳等；但协议保证返回值一定落在有符号 64 位整数的表示范围内。

整型回复也常用来充当布尔返回值：像 EXISTS、SISMEMBER 这类命令，会用 1 表示 true，用 0 表示 false。

另一些命令（如 SADD、SREM 和 SETNX）则会在操作实际生效时返回 1，未发生变更时返回 0。

以下常见命令都会返回整型回复：SETNX、DEL、EXISTS、INCR、INCRBY、DECR、DECRBY、DBSIZE、LASTSAVE、RENAMENX、MOVE、LLEN、SADD、SREM、SISMEMBER、SCARD。

## RESP 多行字符串

多行字符串（Bulk Strings，也常译作批量字符串）用于表示单个二进制安全的字符串，最大长度可达 512 MB。

多行字符串的编码格式由三部分组成：

- 首字节为 "\$"，紧跟组成该字符串的字节长度（十进制前缀长度），以 CRLF 结束；
- 实际的字符串字节数据；
- 结尾的 CRLF。

按照这个规则，字符串 "foobar" 编码后如下：

``` bash
"$6\r\nfoobar\r\n"
```

如果是空字符串，则编码为：

``` bash
"$0\r\n\r\n"
```

RESP 多行字符串还支持用一种特殊格式来表示 Null 值（即目标值不存在）：将前缀长度设为 -1，且后面不跟任何数据字节及数据结尾 CRLF，写法如下：

``` bash
"$-1\r\n"
```

当服务端返回 Null 多行字符串时，客户端库 API 绝不能返回空字符串，而应当返回对应语言里的空对象：比如 Ruby 库返回 'nil'，C 语言库返回 NULL（或在 reply 结构体中置位专门的标志位），以此类推。

## RESP 数组

客户端向 Redis 服务端发送命令时，统一使用 RESP 数组封装。反过来，需要向客户端返回一组元素集合的 Redis 命令，也会以 RESP 数组作为回复类型，典型例子就是返回列表元素的 LRANGE 命令。

RESP 数组的编码格式如下：

- 首字节为星号 "\*"，后面紧跟数组元素个数的十进制数字，以 CRLF 结束；
- 随后依次拼接数组中每个元素各自完整的 RESP 编码。

因此，空数组编码如下：

``` bash
"*0\r\n"
```

包含 "foo" 和 "bar" 两个 RESP 多行字符串的数组，编码结果为：

``` bash
"*2\r\n$3\r\nfoo\r\n$3\r\nbar\r\n"
```

可以看到，在数组头部的 "\*<元素数>CRLF" 之后，构成数组的各个元素直接首尾相连排在一起即可。比如包含三个整数的数组编码如下：

``` bash
"*3\r\n:1\r\n:2\r\n:3\r\n"
```

RESP 数组支持混合类型，不要求所有元素类型一致。比如由四个整数和一个多行字符串组成的列表可以编码为：

``` bash
*5\r\n
:1\r\n
:2\r\n
:3\r\n
:4\r\n
$6\r\n
foobar\r\n
```

(为便于阅读，上方将报文按行拆开展示。) 服务端先发出第一行 \*5\r\n 告知客户端接下来跟着五个回复元素，随后依次写出每个子元素的完整编码。

RESP 里同样存在 Null 数组的概念，它是表示 Null 值的另一种方式（通常优先使用 Null 多行字符串，保留两种写法主要是出于历史兼容原因）。

比如当 BLPOP 命令阻塞超时时，服务端就会返回一个元素计数为 -1 的 Null 数组：

``` bash
"*-1\r\n"
```

收到 Null 数组回复时，客户端库 API 应当返回 nil/null 对象而不是空数组：只有这样，调用方才能区分“目标列表为空”与“BLPOP 等待超时”这两种截然不同的情况。

RESP 数组还支持嵌套数组。比如包含两个子数组的嵌套数组可以编码如下：

``` bash
*2\r\n
*3\r\n
:1\r\n
:2\r\n
:3\r\n
*2\r\n
+Foo\r\n
-Bar\r\n
```

数组中的单个元素也可以为 Null。比如当第二个元素为 Null 时，客户端库对应的解析结果如下：

``` bash
["foo",nil,"bar"]
```

注意，这种数组内嵌 Null 元素属于协议常规能力，并不是前文提到的特殊例外，这里只是用来演示协议的组合表达方式。

## 发送命令到 Redis 服务端

摸清了 RESP 序列化格式之后，动手写一个 Redis 客户端库其实非常直接。客户端与服务端的标准交互遵循两条规则：

- 客户端向 Redis 服务端发送**仅由多行字符串（Bulk Strings）组成**的 RESP 数组；
- Redis 服务端执行后，向客户端返回任意一种合法的 RESP 数据类型作为回复。

下面看一次完整的典型交互过程。

客户端发送命令 LLEN mylist，查询键（key）mylist 下存储的列表长度，服务端返回一个整型结果（下面 C: 代表客户端发出，S: 代表服务端回复）：

``` bash
C: *2\r\n
C: $4\r\n
C: LLEN\r\n
C: $6\r\n
C: mylist\r\n
S: :48293\r\n
```

为了方便阅读，上面按协议分段做了换行展示；实际网络传输时，客户端是一次性把 \*2\r\n <img src="https://juejin.cn/equation?tex=4%20%5C%20r%20%5C%20nLLEN%20%5C%20r%20%5C%20n" class="equation" loading="lazy" alt="4 \ r \ nLLEN \ r \ n" /> 6\r\nmylist\r\n 作为连续字节流发出的。

## 小结

这是楼主第一次尝试翻译技术文档。整体读下来，英文原版技术规范行文还是挺清爽好懂的，迈出第一步之后，相信后面继续翻译会越来越顺手。受限于个人水平，译文中难免有疏漏之处，欢迎各位小伙伴批评指正，感谢！

## 参考链接

- <a href="https://link.juejin.cn?target=https%3A%2F%2Fredis.io%2Ftopics%2Fprotocol" target="_blank" data-ref="nofollow noopener noreferrer" title="https://redis.io/topics/protocol">Redis Protocol specification</a>

---
title: 用 Go 重写 Addax：从数 GB 到 30MB 单二进制的演进之路
description: 介绍 Addax next 分支纯 Go 离线批量采集引擎的重构动机、开发路线、列式核心架构、28 组内置插件进展、百万行性能基线与端到端准确性验证，以及首个 2026.12-alpha.1 预览版
date: 2026-12-27 11:40
tags: ["go", "etl", "addax", "bigdata", "architecture"]
---

# 用 Go 重写 Addax：从数 GB 到 30MB 单二进制的演进之路

![Addax Next Cover](../images/addax-next-cover.jpg)

多年来，[Addax](https://github.com/wgzhao/Addax)（Java 6.x）一直是数仓与企业离线批量数据采集的可靠主力，覆盖数十种数据库、文件格式与存储系统，支撑着成千上万个夜间离线同步作业。

但凡在**单台机器上同时跑过几十到上百个并发离线同步任务**的人，都很清楚 JVM 架构在什么时候开始捉襟见肘：

1. **分发体积膨胀**：把各数据源插件 JAR 和 JDK 运行时打在一起，一套完整的 Java Addax 部署包动辄数 GB。
2. **一任务一 JVM 的内存税**：单机并发 50 个任务就意味着拉起 50 个 JVM。即便显式限制 `-Xmx1G`，单任务实际 RSS 仍常驻 **1.9–2.7 GB**（默认堆配置下甚至高达 **11+ GB**），往往在 CPU 和网络远未打满前就把宿主机内存吃光。
3. **启动与 GC 开销**：对于夜间 ODS 批量入湖中大量短平快的表同步作业，JVM 启动与类加载耗时常常超过真正搬运数据的时间。

这正是我们开启 **`next` 分支**的直接动机：从第一性原理出发，构建一个纯 Go（`CGO_ENABLED=0`）的离线批量采集引擎，聚焦**单机高并发、有界内存与零负担部署**。

今天，我们正式发布首个公开预览版：**`2026.12-alpha.1`**。

<!-- more -->

---

## 明确的架构边界（Non-Goals）

在写第一行 Go 代码之前，我们先划定了清晰的边界，确保引擎长期保持轻量、高速、可维护：

- **只做纯离线批量与单机高并发**。
- **不做 CDC / 流批一体**：这类场景已有 Flink CDC、Debezium 等专业工具。
- **不在引擎内做 Schema 演进**：DDL 与元数据治理交由 `addax-admin` 等调度管理平台负责。
- **不内置分布式集群调度**：Addax 保持锋利的 Unix 风格单二进制定位，与 Airflow、DolphinScheduler、cron 或 `addax-admin` 无缝协作。

---

## 开发路线：并行演进，而非一刀切切换

我们不会放弃 Java 6.x 稳定版。`master` 分支继续按 SemVer（`6.5.x`）稳定维护，而 Go 引擎在 `next` 分支采用 **CalVer**（`2026.12-alpha.1`）并行演进：

- **Phase 0 — 核心引擎与运维兼容（已完成）**：列式执行引擎、配置与 CLI 兼容（Job JSON/JSONC/YAML、`conf/core.json`、`-p`/`-D` 变量、`${enc:...}` 密文、`bin/addax.sh` 兼容包装脚本）、令牌桶限速、脏数据阈值控制，以及支持 `--resume` 的分片级断点续传。
- **Phase 1 — 原生插件生态与生产加固（基本完成）**：28 组纯 Go 内置插件、兼容 Hive 3.1 的纯 Go ORC 与 Parquet 读写、HA HDFS 与 Kerberos 认证、轻量化 Transformer、`addax-admin` 统计上报，以及面向长尾专有 JDBC 驱动的共享 `addax-jdbc-bridge`。
- **Phase 2 — 全量回归、Beta 与 GA（进行中）**：补齐剩余容器 E2E 验证（`databend`、达梦/人大金仓）、CI 自动化回归、文档重写，稳步推进至 Beta 与 GA。

---

## 核心架构

![Addax Next Core Engine Architecture](../images/addax-next-arch-diagram.jpg)

### 1. 列式批与端到端有界内存

与 Java 版逐行、逐字段创建对象不同，Addax Next 中的数据以连续的列式 `Batch`（`internal/columnar`）在链路中流转。

所有 `Batch` 均由 **`BoundedPool`** 统一租借与复用（单任务默认内存上限 `64 MB`）。当下游 Writer 变慢时，内存池会自然阻塞上游 Reader，天然形成端到端背压，在避免热路径频繁堆分配的同时给出确定性的内存上限。

### 2. 严格且时区安全的时间语义

跨库同步中，日期时间偏移是最隐蔽也最痛的坑之一。Addax Next 在列式引擎内部将所有时间字段统一存储为 `int64` 微秒（`UnixMicro`，支持公元前至 9999 年且无微秒截断），并严格区分三种语义：

- `TypeDate`：纯日期（无时分秒）。
- `TypeTimestamp`：无时区墙钟时间（如 MySQL `DATETIME`、PostgreSQL `TIMESTAMP`）。
- `TypeTimestampTZ`：UTC 绝对时间戳（如 MySQL `TIMESTAMP`、PostgreSQL `TIMESTAMPTZ`）。

所有 Reader 和 Writer 均显式以 `.UTC()` 读写，绝不依赖宿主机 `time.Local`，彻底消除跨时区或容器环境下的 +8h/-5h 静默漂移。

### 3. 动态分片队列与原子断点续传

Reader 在 `Plan()` 阶段生成确定性分片——支持显式 `splitPk`、自动主键探测（`autoPk`/`autoKey`）、抗数据倾斜的分位采样切分（`splitMode: "sample"`），且仅在分片列实际可空时生成独立的 `IS NULL` 分片。

多个 Worker 协程从共享队列动态抢占分片消费（避免长尾慢分片拖垮整批任务）；每完成一个分片即原子落盘状态，任务中断后可通过 `--resume` 幂等续传。

### 4. 纯静态主二进制 + 共享 `addax-jdbc-bridge`

主程序保持零 CGO 依赖（`CGO_ENABLED=0`），静态交叉编译为 Linux（`amd64`/`arm64`）、macOS（`arm64`）与 Windows（`amd64`）的约 30 MB 独立归档包。

对于仅提供专有 JDBC JAR 驱动的长尾数据源（如达梦 DM、人大金仓 Kingbase、DB2、Sybase 等），我们没有污染静态二进制，也没有为 100 个任务起 100 个 JVM，而是通过零外部依赖的 **`addax-jdbc-bridge`** 常驻守护进程统一代理：内置分数据源有界连接池、跨进程防并发风暴按需自动拉起与 `429` 限流退避，让几十个 Go 任务按需共享单个 JVM。

---

## 当前进展

截至 `2026.12-alpha.1`，单二进制已内置 **28 组纯 Go 插件**：

- **RDBMS / OLAP**：MySQL、PostgreSQL、Greenplum、SQL Server、Oracle（`go-ora`）、ClickHouse（HTTP 与 Native TCP 双协议）、Doris、StarRocks、Databend、SQLite、Hive（`wgzhao/hive-go`）。
- **文件与对象/分布式存储**：`stream`、`txtfile`、`jsonfile`、`excel`、`dbf`、S3、FTP/SFTP、HTTP、HDFS（支持 HA NameNode、基于 `wgzhao/hdfs` + `gokrb5` 的纯 Go Kerberos、基于 `wgzhao/orc-go` 的 ORC 以及 Parquet，覆盖 `snappy`/`lz4`/`zstd`/`zlib` 压缩）。
- **NoSQL / 消息队列 / 云数仓**：MongoDB、Redis、Elasticsearch、Kafka、Cassandra、InfluxDB 2、TDengine、IoTDB、BigQuery。

同时，我们在运维体验上做到了**低成本平滑过渡**（含 `addax-admin` 集成）：

- 兼容现有 Job JSON（同时支持对象与历史数组形式 `content`）、带注释 JSONC 与 YAML 配置。
- 自动加载 `conf/core.json`（优先级：`CLI 参数 > Job 文件 > conf/core.json > 内置默认值`）。
- 提供 `bin/addax.sh` 薄包装脚本，支持 `-Dlog.file.name` / `-Daddax.log` / `-L` 日志级别、带时间戳与随机后缀的分片输出命名（如 `addax_20261226_020011_223_e51nbdh4.orc`），以及向 `core.server.address` 自动 POST 上报任务统计结果。

---

## 性能基线与准确性验证

### 性能对比（100 万行 × 14 列）

在本地 MySQL 8.0 与 PostgreSQL 16 实测中（100 万行 × 14 列混合类型，含约 5% NULL，约 150 MB 逻辑数据，3 次测量取中位数；为保证公平，Java 耗时不含 JVM 启动时间）：

| 测试场景 | 并发通道 | Go 耗时 | Go 吞吐 | Java 耗时 | Java 吞吐 | 加速比 |
| :--- | :---: | :---: | :---: | :---: | :---: | :---: |
| MySQL read → txt | 4 | **0.29s** | 347 万行/s | 1.20s | 83.4 万行/s | **4.1×** |
| MySQL 同库 copy | 8 | **1.88s** | 53.2 万行/s | 5.11s | 19.6 万行/s | **2.7×** |
| PostgreSQL read → txt | 8 | **0.16s** | 633 万行/s | 1.00s | 100 万行/s | **6.3×** |
| PostgreSQL 同库 copy | 8 | **0.85s** | 118 万行/s | 2.29s | 43.6 万行/s | **2.7×** |

资源开销对比同样悬殊：

- **部署包体积**：纯 Go 单静态归档约 **30 MB**，对比 Java 全量发行包 + JDK 动辄 **GB 级**。
- **内存占用（RSS）**：Go 引擎 **20–120 MB**，对比 Java `-Xmx1G` 下 **1.9–2.7 GB**（默认堆高达 **2.7–11.4 GB**）。

完整评测方法与原始数据见 [`PERFORMANCE.md`](https://github.com/wgzhao/Addax/blob/next/PERFORMANCE.md)。

### 端到端准确性验证

快的前提是数据零失真。目前 **28 组内置插件中已有 27 组**通过真实容器或生产级集群的端到端准确性核对（仅 `databend` 暂待本地镜像，已完成单测覆盖）：

- **跨库时间边界矩阵**：在 `TZ=UTC`、`Asia/Shanghai`、`America/New_York` 三种宿主机时区下，验证 MySQL ↔ PostgreSQL 往返同步，覆盖 `DATETIME(6)`、`TIMESTAMP(6)`、`TIMETZ`、公元前日期、`9999-12-31` 及 MySQL 极端 `TIME`（`838:59:59`、`-12:34:56`），全部 **0 差异**。
- **真实 HA HDFS + Hive 3.1 专项**：在真实 HA HDFS 集群与 Hive 3.1 上逐字段校验 ORC / Parquet × `zlib`/`gzip`/`snappy`/`lz4`/`none` 写入与查询，覆盖 `TINYINT`..`BIGINT`、`DECIMAL(38,10)` 满精度、`NaN`/`±Inf`/`-0.0`、120 万行 ORC 与 40 万行 Parquet 谓词下推、Hadoop LZ4 帧格式与 Parquet `INT96` 时间戳。

完整准确性回归矩阵见 [`e2e/ACCURACY_MATRIX.md`](https://github.com/wgzhao/Addax/blob/next/e2e/ACCURACY_MATRIX.md)。

---

## 欢迎尝鲜 `2026.12-alpha.1`

`2026.12-alpha.1` 是面向早期评估与测试的 **Alpha 预览版**。欢迎大家在测试环境下载体验，帮助我们打磨通往 Beta 版的最后一公里。

直接从 GitHub Releases 下载对应平台的静态压缩包（Linux `amd64`/`arm64`、macOS `arm64`、Windows `amd64`）：

```bash
tar -xzf addax-2026.12-alpha.1-linux-amd64.tar.gz
cd addax-2026.12-alpha.1

# 查看内置插件并运行自带示例作业
./bin/addax --list-plugins
./bin/addax job/job.json
```

- **版本下载**：[Addax 2026.12-alpha.1](https://github.com/wgzhao/Addax/releases/tag/2026.12-alpha.1)
- **源码分支**：[`wgzhao/Addax`（`next`）](https://github.com/wgzhao/Addax/tree/next)
- **基线与路线**：[`PERFORMANCE.md`](https://github.com/wgzhao/Addax/blob/next/PERFORMANCE.md) · [`e2e/ACCURACY_MATRIX.md`](https://github.com/wgzhao/Addax/blob/next/e2e/ACCURACY_MATRIX.md) · [`ROADMAP.md`](https://github.com/wgzhao/Addax/blob/next/ROADMAP.md)

如果你也在生产或测试环境使用 Addax，欢迎用 `2026.12-alpha.1` 跑一跑你的现有作业，有任何问题、边界场景或性能反馈，欢迎在 [GitHub Issues](https://github.com/wgzhao/Addax/issues) 交流！

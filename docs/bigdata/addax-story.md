---
title: 持续维护一个现代化的 DataX 分支：我为什么做了 Addax
description: 介绍 Addax（6.4.1）如何从停更的阿里 DataX 演进到 JDK 17 + ZGC、30+ 数据源、YAML 配置、REST 服务与可复现的 400–600k rows/s 性能基线
date: 2026-12-23 15:13
tags: ["java", "etl", "datax", "addax", "bigdata"]
---

# 持续维护一个现代化的 DataX 分支：我为什么做了 Addax

![Addax: Modern DataX](../images/addax-story-cover.jpg)

阿里开源的 DataX 推广了一个非常干净的批处理 ETL 思路：把核心引擎做小，把所有数据源都拆进解耦的 Reader/Writer 插件里。

但问题在于：DataX 上游自 2023 年 9 月（`datax_v202309`）后再未发版，运行时仍停留在 JDK 8，且捆绑了大量依赖阿里内部生态的云服务插件。

我把它 fork 出来维护成了 **[Addax](https://github.com/wgzhao/Addax)**（当前最新 **`6.4.1`**），保留了这套简单稳健的架构，同时把它现代化到了今天的 JVM、数据库和湖仓格式，并保持**月度维护发版**（持续更新依赖与修复 CVE）。

<!-- more -->

![Addax Pluginized ETL Architecture](../images/addax-arch-diagram.jpg)

## 保留精华，现代化其余部分

Addax 延续了 DataX 经典的 **Framework + Plugin** 模型：`JobContainer` 将作业切分为并行任务，每条通道由 `Reader` 读取数据，经过可选的 `Transformer` 和有界内存 `Channel`，交给 `Writer` 写出。

围绕这个核心，Addax 做了三件事：

### 1. 运行时与核心框架升级

- **升级到 JDK 17（兼容 JDK 21+）**，默认 GC 从 G1 切换为 **ZGC**。
- 使用 JDK 内置 `HttpClient` 替代 Apache HttpClient，减少外部依赖。
- **同时支持 JSON 和 YAML** 作业配置（DataX 仅支持 JSON）。
- **配置密码加密**：通过 `encrypt_password.sh` 将明文密码替换为 `${enc:...}` 密文。
- **内置 `addax-server`**：通过 REST 接口提交任务、限制并发、查询状态与结果，而不必只靠命令行。
- **Transformer 增强**：内置更多 UDF（`dx_substr`、`dx_pad`、`dx_replace`、脱敏、过滤、类型转换等）并支持 **Groovy 自定义脚本**。
- RDBMS 共享连接池缓存、通配符列（`column: "*"`）、HTTP POST 统计上报。

### 2. 精简历史包袱，补齐现代数据源

删除了依赖阿里内部环境或特定云服务的插件（`ADS`、`DRDS`、`ODPS`、`OSS`、`OTS`、`Hologres`、`LogHub` 等），并将老旧的 HBase `094x` 统一到 `hbase11x` / `hbase20x`。

同时新增并持续维护 **30+ 数据源**，覆盖传统数仓与现代湖仓：

- **新增 Reader**：`elasticsearchreader`、`hivereader`、`kafkareader`、`kudureader`、`redisreader`、`s3reader`、`databendreader`、`httpreader`、`influxdbreader`/`influxdb2reader`、`iotdbreader`、`hanareader`、`excelreader`、`dbfreader`、`sqlitereader`、`jsonfilereader`、`accessreader`、`hbase20xreader`。
- **新增 Writer**：`icebergwriter`、`paimonwriter`、`s3writer`（ORC/Parquet）、`kafkawriter`、`greenplumwriter`、`rediswriter`、`influxdbwriter`/`influxdb2writer`、`iotdbwriter`、`hanawriter`、`excelwriter`（直接生成 XML 高速写入）、`dbfwriter`、`sqlitewriter`、`accesswriter`。
- **原有插件增强**：`doriswriter` 基于异步 Stream Load（`dorisreader` 支持 Arrow Flight SQL）；`oraclewriter` 支持 `merge into`、`postgresqlwriter` 支持 `insert ... on conflict`；`hdfswriter` 支持 Decimal、Parquet、ORC Bloom Filter、纳秒级 `TIMESTAMP`；MongoDB 支持通配符列和嵌套点路径。

### 3. 工程化与配套控制台

- 移除本地 JAR 依赖，统一改由 Maven 仓库管理；提供 `build-module.sh` 支持单插件独立编译。
- 提供 `install.sh` 一键安装脚本和官方容器镜像 `quay.io/wgzhao/addax:latest`。
- **配套管理控制台**：[**Addax Admin**](https://github.com/wgzhao/addax-admin)（Vue 3 + Spring Boot）面向企业级 T+1 ODS 采集，在一个界面里完成采集表管理、调度执行、历史补数、数据对账、告警和审计。

## 可复现的性能基线（不是宣传跑分）

`PERFORMANCE.md` 里保留了一套可复现的 200 万行压测套件（`e2e/perf/`，约 96.6 bytes/行，12 列混合类型，含中文、NULL、日期、浮点与 `varbinary`）：

| 场景 | 环境 | 吞吐（数据阶段） | 备注 |
| --- | --- | ---: | --- |
| MariaDB → HDFS ORC/SNAPPY | Mac 经约 5 MB/s 代理链路 | **83k rows/s**（wall 68k） | 受限于带宽（CPU 不足 1 核） |
| MariaDB → HDFS Parquet/SNAPPY | Mac 经约 5 MB/s 代理链路 | **76k rows/s**（wall 68k） | 与 ORC 同处链路瓶颈 |
| MariaDB → 本地 FS ORC/SNAPPY | i5-10400 (6C/12T), JDK 17 | **≈602k rows/s**（3.32 s） | CPU 瓶颈，4 通道 |
| MariaDB → 本地 FS TEXT | i5-10400 (6C/12T), JDK 17 | **≈434k rows/s**（4.61 s） | TEXT 写入瓶颈 |
| `streamreader` → stdout sink | Apple M4, JDK 23, ZGC | **209k rows/s** | 引擎与行模型下限 |

结合 JFR Profile 可以得到两个很实用的结论：

- **ZGC 几乎不是开销**：在 29 秒、4 GB 堆的 ORC 任务里，ZGC 总停顿时间只有 **0.138 ms**。
- **优化代码前先看拓扑**：12 线程机器上 **4–8 通道**即达平台期，开到 16 通道反而更慢；当瓶颈在网络或 JDBC 读取时，盲目重写 `DefaultRecord` 模型并不会提升端到端耗时。

## 快速体验

```bash
docker pull quay.io/wgzhao/addax:latest
docker run -ti --rm --name addax \
  quay.io/wgzhao/addax:latest \
  /opt/addax/bin/addax.sh /opt/addax/job/job.json
```

相关链接：[github.com/wgzhao/Addax](https://github.com/wgzhao/Addax) · [在线文档](https://addax.wgzhao.com) · [Addax Admin](https://github.com/wgzhao/addax-admin)

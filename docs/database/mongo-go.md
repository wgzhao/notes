---
title: 17 MB 静态二进制的 MongoDB Shell：自带 SQL 引擎的 mongo-go
description: 纯 Go、零 CGO、基于 goja 与 mongo-driver/v2 构建的轻量级 MongoDB Shell，替代笨重的 Node.js mongosh，并内置 SQL 查询引擎
date: 2026-12-22 16:06
tags: ["go", "mongodb", "database", "sql", "cli"]
---

# 17 MB 静态二进制的 MongoDB Shell：自带 SQL 引擎的 `mongo-go`

![mongo-go cover](../images/mongo-go-cover.jpg)

官方的 `mongosh` 很好用，但只要你尝试把它放进 Alpine 精简容器、临时 Kubernetes 调试 Pod、CI Runner 或离线跳板机，就会明显感受到它的重量：因为它打包了完整的 Node.js 与 V8 运行时，安装体积大，而且每次冷启动都有可感知的延迟。

**[mongo-go](https://github.com/wgzhao/mongo-go)** 就是我针对这个痛点写的替代品：基于官方 `mongo-driver/v2` 和纯 Go JavaScript 引擎 `goja`，零 CGO 编译出**单个约 17 MB 的静态二进制文件**。把它丢到 Linux、macOS 或 Windows 上，毫秒级即可启动，并且同时支持 `mongosh` 风格 JavaScript 和标准 SQL 两种查询方式。

<!-- more -->

## `mongo-go` 与官方 `mongosh` 对比

| 维度 | `mongo-go` | 官方 `mongosh` |
| --- | --- | --- |
| **分发形态** | 单个静态 Go 二进制（约 17 MB，零 CGO） | 打包 Node.js + V8 运行时 |
| **冷启动速度** | 毫秒级即开即用 | 明显的 Node.js 启动开销 |
| **容器与跳板机** | 复制一个二进制即可（兼容 `alpine` / `scratch`） | 镜像层体积大，或需额外安装包 |
| **查询语言** | 兼容 `mongosh` 的 JS（`goja`）+ 内置 SQL 引擎 | 完整 JavaScript / `mongosh` API |
| **版本兼容性** | MongoDB 4.0+（CI 覆盖 MongoDB 7 & 8 副本集） | MongoDB 4.0+（完整官方特性矩阵） |

`mongo-go` 不追求复刻 Node.js 生态里的每个冷门插件，而是专注覆盖日常运维、排障和脚本自动化里 90% 的高频场景——在这些场景里，快启动和零运行时依赖才是刚需。

## 双模式查询：JavaScript 与 SQL

### 熟悉的 `mongosh` 语法

日常的 `db.<coll>` CRUD、聚合管道、索引管理、`rs.*` / `sh.*` 以及常见 BSON 辅助函数（`ObjectId`、`ISODate`、`Decimal128`、`Long`、`UUID`、`EJSON`）都可以直接使用：

```javascript
rs0 [primary] test> use shop
rs0 [primary] shop> db.users.find({ age: { $gt: 25 } }, { _id: 0, name: 1, age: 1 }).sort({ age: -1 }).limit(10)
rs0 [primary] shop> db.orders.aggregate([
  { $match: { status: "paid" } },
  { $group: { _id: "$userId", total: { $sum: "$amount" } } }
])
```

### 内置 SQL 引擎

如果你更习惯 PostgreSQL/MySQL，或者只是想做一次跨集合关联而不想手写冗长的 `$lookup` 聚合管道，`mongo-go` 会直接把 SQL 编译为 MongoDB 的 `find` 或聚合管道执行：

```sql
SELECT u.name, COUNT(*) AS orders, SUM(o.amount) AS total
FROM users u
LEFT JOIN orders o ON u._id = o.userId
WHERE u.active = true
GROUP BY u.name
ORDER BY total DESC
LIMIT 10;

EXPLAIN ANALYZE SELECT name, age FROM users WHERE age >= 25;
DESCRIBE users LIMIT 200;
```

目前 SQL 引擎支持 `SELECT`、`WITH` CTE、`JOIN`、`UNNEST`、`INSERT`/`ON CONFLICT`、`UPDATE`、`DELETE`、`EXPLAIN ANALYZE`、`DESCRIBE` 以及 `SHOW INDEXES`。使用 `\format` 可以在 `table`、`json`、`csv`、`tsv`、`markdown`、`vertical` 之间即时切换，用 `\out` 可以直接导出到文件。

想先不安装直接体验 SQL 编译效果，可以打开在线的 **[WebAssembly SQL Playground](https://wgzhao.github.io/mongo-go/#playground)**。

## 面向生产运维的安全与效率特性

连向生产数据库的 Shell 不能只顾语法好看。`mongo-go` 在安全防护和交互效率上内置了不少实用的运维能力：

- **写入安全保护**：支持会话级 `--readonly`（只读拦截）与 `--dry-run`（空跑预览 SQL `DELETE`/`UPDATE` 等操作）；破坏性操作会二次确认（脚本模式可加 `--yes`）
- **可复用连接配置（Profile）**：通过 `--save-profile prod` 保存常用连接信息；默认剥离密码，如果显式加上 `--save-password`，则使用绑定本机的 AES-256-GCM 加密存储；不带参数的 `-p` 会在 `stderr` 上无回显提示输入
- **脚本自动化友好**：支持 `--eval`、`-f script.js`、`--shell init.js`、标准输入管道、Extended JSON（`--json=relaxed`）以及确定性退出码（`0/1/2/3/4`）
- **现代交互体验**：JS/SQL 语法高亮、上下文感知 Tab 补全、脱敏历史记录（`\history`）、调用外部编辑器（`\e`）、终端分页器（`\pset pager`）、运行时切换连接（`\connect`），以及排查故障时非常好用的 **`\watch --diff`**（定时轮询并高亮差异）

```bash
# 保存连接配置并开启只读会话
mongo-go --host <host> -u <user> --authenticationDatabase admin --save-profile prod --save-password
mongo-go --profile prod --readonly

# 空跑预览删除语句，不实际修改数据
mongo-go mydb --dry-run --eval 'DELETE FROM users WHERE age < 18;'

# 非交互脚本输出 Extended JSON
mongo-go mydb --quiet --json=relaxed --eval 'db.users.find().limit(5)'
```

## 安装

直接从 [GitHub Releases](https://github.com/wgzhao/mongo-go/releases) 下载对应平台的静态包（提供 `.deb`、`.rpm`、tarball、Windows `.zip` 以及 SHA-256 `checksums.txt`）：

```bash
# Debian / Ubuntu
sudo apt install ./mongo-go_0.9.0_amd64.deb

# RHEL / CentOS / Fedora
sudo dnf install ./mongo-go_0.9.0-1.x86_64.rpm

# Linux / macOS tarball
tar -xzf mongo-go_v0.9.0_linux_amd64.tar.gz
sudo mv mongo-go /usr/local/bin/
mongo-go --version
```

内置 `bash`、`zsh`、`fish` 自动补全：

```bash
source <(mongo-go completion bash)   # 或 zsh / fish | source
```

从源码构建（Go 1.24+）：

```bash
make build   # 在 bin/mongo-go 生成 CGO_ENABLED=0 静态二进制
```

## 迈向 `v1.0.0`

目前最新稳定版是 **`v0.9.0`**，预发布版 **`v1.0.0-rc3`** 已发布，正在为 `v1.0.0` GA 做最后打磨。所有集成测试都在 CI 中针对真实的 MongoDB 7 和 8 副本集执行。

`v1.0.0` GA 之后，路线图计划把内置 SQL 引擎逐步开放给 Go 开发者直接嵌入使用：先拆出零 CLI 依赖的 `mongosql` 编译/执行包，再提供标准的 `database/sql` 驱动。

## 相关链接

- **GitHub**：[github.com/wgzhao/mongo-go](https://github.com/wgzhao/mongo-go)
- **在线 WASM SQL Playground**：[wgzhao.github.io/mongo-go/#playground](https://wgzhao.github.io/mongo-go/#playground)
- **协议**：MIT

同系列的另外两个免 JVM 纯 Go 大数据工具：**[`hive-go`](../bigdata/hive-go.md)** 与 **[`hdfs`](../bigdata/hdfs.md)**。

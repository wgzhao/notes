---
title: 15 毫秒访问 HDFS：原生 Go 客户端与命令行工具 hdfs
description: 原生 Go 实现的 Apache HDFS 客户端与 CLI（wgzhao/hdfs），无需 JVM 与 Hadoop 安装，支持 Kerberos、委派令牌、KMS 透明加密与 hadoop fs 兼容
date: 2026-12-22 16:07
tags: ["go", "hdfs", "hadoop", "bigdata", "cli"]
---

# 15 毫秒访问 HDFS：原生 Go 客户端与命令行工具 `hdfs`

![hdfs cover](../images/hdfs-cover.jpg)

只是想确认 HDFS 上某个目录存不存在，却要等 JVM 启动两秒多才出结果？

```text
$ time hadoop fs -ls / > /dev/null
real  0m2.218s

$ time hdfs ls / > /dev/null
real  0m0.015s
```

这就是 **[HDFS for Go](https://github.com/wgzhao/hdfs)** —— 一个纯 Go、零 CGO 的库与单个静态命令行工具，直接通过 Hadoop protobuf RPC 协议连接 NameNode，通过 data-transfer 协议直连 DataNode，**无需 JVM、无需安装 Hadoop 客户端**。

该项目最初由 Colin Marc 创建，目前由我接手维护在 [`github.com/wgzhao/hdfs`](https://github.com/wgzhao/hdfs)（原 `colinmarc/hdfs` 会自动重定向到新地址）。为了保证老用户无缝升级，**Go module 路径依然保留为 `github.com/colinmarc/hdfs/v2`**，无需改动任何 `import` 语句。

<!-- more -->

## 贴合标准库 `os` 风格的 Go API

如果你熟悉 Go 标准库的 `os` 包，上手 `hdfs` 几乎没有学习成本。`Open`、`Create`、`Stat`、`ReadDir`、`Mkdir`、`Remove`、`Walk`、`Chmod`、`Chown` 等方法返回标准的 `os.FileInfo` 和 `*os.PathError`，可以直接搭配 `errors.Is(err, os.ErrNotExist)` 使用。

```go
package main

import (
	"errors"
	"fmt"
	"io"
	"log"
	"os"

	hdfs "github.com/colinmarc/hdfs/v2"
)

func main() {
	client, err := hdfs.New("namenode:8020")
	if err != nil {
		log.Fatal(err)
	}
	defer client.Close()

	f, err := client.Open("/data/events.json")
	if err != nil {
		if errors.Is(err, os.ErrNotExist) {
			log.Println("file does not exist")
			return
		}
		log.Fatal(err)
	}
	defer f.Close()

	data, err := io.ReadAll(f)
	if err != nil {
		log.Fatal(err)
	}
	fmt.Print(string(data))
}
```

### 完整的 `hflush` 与 `hsync` 语义

`FileWriter` 内部带缓冲，并提供清晰的持久化控制：

- **`Flush()`**：将缓冲数据刷到 DataNode（对新 reader 尚不可见）
- **`Sync()`**：对应 **`hflush`** —— 发送带 sync 标记的数据包并等待整个流水线确认，之后新 reader 即可立即读取到数据
- **`Hsync()`**：对应 **`hsync`** —— 在 `Sync()` 基础上额外调用 NameNode 的 `fsync` RPC，使 `Stat` 能立刻看到最新持久化文件长度

写入中途遇到 DataNode 故障时，库默认快速失败（返回 `ErrWritePipelineFailed`，可通过 `Abandon()` 丢弃未完成块）；如果开启 `ClientOptions.DatanodeRecovery`（CLI 默认开启），则会剔除故障节点、重连剩余副本并重放未确认的数据包，尽力完成写入恢复。

## 面向生产环境的完整安全能力

很多轻量 Hadoop 客户端只停留在简单认证阶段，而 `hdfs` 支持 Hadoop 2.2.x–3.x 集群，并在 CI 中跑通了开启安全认证的真实 Hadoop 3.x 集群端到端测试：

- **Kerberos（SASL DIGEST-MD5）**：直接复用标准的 `kinit` / `KRB5CCNAME` 凭据缓存
- **委派令牌（Delegation Token）自动续期**：CLI 设置 `HADOOP_TOKEN_FILE_LOCATION`（或库传入 `ClientOptions.Token`）后，会在剩余有效期过半时自动后台续期
- **SASL 完整性保护与 AES-CTR 数据传输加密**
- **透明加密区（KMS TDE）**：从集群配置的 KMS 获取并解密 DEK（Kerberos 环境下使用 SPNEGO），对读写与追加操作透明加解密

## 可直接替换 `hadoop fs` 的命令行工具

使用 Go 安装：

```bash
go install github.com/colinmarc/hdfs/v2/cmd/hdfs@latest
```

也可以直接从 [GitHub Releases](https://github.com/wgzhao/hdfs/releases) 下载 Linux、macOS（含 Apple Silicon 原生包）和 Windows（`amd64` / `arm64`）的预编译包，所有发行包均附带 **Sigstore** 签名（可用 `cosign verify-blob` 校验）。

CLI 会按 `HADOOP_CONF_DIR` → `$HADOOP_HOME/etc/hadoop` → `$HADOOP_HOME/conf` → `/etc/hadoop/conf` 的顺序自动加载 `core-site.xml`、`hdfs-site.xml` 和 `mapred-site.xml`，并附带 bash 路径自动补全。

```bash
hdfs ls /
hdfs mkdir -p /tmp/demo
hdfs put ./data.csv /tmp/demo/data.csv
hdfs cat /tmp/demo/data.csv | head
hdfs df -h
```

在近期版本（截至 **`v2.13.0`**）中，对 **`hadoop fs` 的兼容性**也补齐了大量常用能力：

- **全局参数**：`-D<key>=<value>`、`-fs <URI>`、`-conf <FILE>`
- **回收站机制**：遵循 `fs.trash.interval`，支持 `rm -skipTrash`、`rm -safely` 与 `expunge [-immediate]`
- **并发传输**：`put -t/-q`、`get -t/-q`、`cp -t/-q` 支持多线程与有界队列并行拷贝
- **元数据与权限**：POSIX ACL（`getfacl`/`setfacl`）、扩展属性（`getfattr`/`setfattr`）、快照（`createSnapshot`/`snapshotDiff`）、`checksum`、`truncate`、`concat`、`setrep`
- **只读管理命令**：`dfsadmin -report`、`ec -listPolicies|-listCodecs|-getPolicy`、`crypto -listZones`、`storagepolicies`、`haadmin -getServiceState`
- **基础 `viewfs://` 挂载表解析**：支持 `link.<prefix>` 最长前缀匹配、`linkFallback` 与 `homedir`（针对同一 nameservice 下的 `hdfs://` 目标）

## 已知局限

- **纠删码（Erasure Coding）文件**：元数据操作（`ls`、`stat`、`count`、`mv`、`rm`、快照等）可用，数据读写会快速失败并返回 `hdfs.ErrErasureCoded`，避免静默产出损坏数据
- **ViewFS**：单条命令仅支持同一 nameservice 下的 `hdfs://` 目标，不支持 `linkMerge`、`linkMergeSlash`、`linkNfly` 及跨 nameservice 的 `mv`/`cp`
- **排序参数**：由于 HDFS 协议只暴露 mtime 和 atime（没有 ctime），`ls -c` 会回退为按修改时间排序

## 相关链接

- **GitHub**：[github.com/wgzhao/hdfs](https://github.com/wgzhao/hdfs)
- **Go 模块**：`go get github.com/colinmarc/hdfs/v2`
- **文档**：[pkg.go.dev/github.com/colinmarc/hdfs/v2](https://pkg.go.dev/github.com/colinmarc/hdfs/v2)

同系列的另外两个免 JVM 纯 Go 工具：**[`hive-go`](hive-go.md)** 与 **[`mongo-go`](../database/mongo-go.md)**。

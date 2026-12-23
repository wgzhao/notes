---
title: 用纯 Go 把 SQL 编译为 MongoDB 聚合管道——并编译成 WASM 跑进浏览器
description: 拆解 mongo-go 的 internal/sql 纯 Go 编译器架构，以及如何用不到 100 行胶水代码编译出零后端的浏览器 WASM SQL Playground
date: 2026-12-23 15:12
tags: ["go", "mongodb", "wasm", "compiler", "database"]
---

# 用纯 Go 把 SQL 编译为 MongoDB 聚合管道——并编译成 WASM 跑进浏览器

![SQL to MongoDB Pipelines](../images/mongo-go-sql-wasm-cover.jpg)

在终端里排查 MongoDB 集群时，敲一句 `db.users.find({ age: { $gt: 25 } })` 很轻松；但要把带 `GROUP BY`、`HAVING` 和嵌套投影的多集合关联写成一长串 `$lookup` + `$unwind` + `$group` JSON 数组，就非常折磨人了。

在 **[mongo-go](https://github.com/wgzhao/mongo-go)**（替代 Node.js `mongosh` 的约 17 MB 零 CGO 单二进制）里，我内置了一个 SQL 引擎，直接把常用 SQL 编译为 MongoDB `find`、聚合管道或 DML 操作。而且因为编译器完全没有数据库和 CLI 依赖，它可以直接编译成 **WebAssembly**，在浏览器里零后端运行。

<!-- more -->

![mongo-go Shared SQL Compiler: CLI & Browser WASM](../images/mongo-go-sql-wasm-diagram.jpg)

## 清晰的边界：一个编译器，两个消费方

整个 SQL 前端与规划器都在纯 Go 包 `internal/sql` 里：

- **`splitter.go` / `lexer.go`**：切分多语句输入，正确处理引号、转义与注释。
- **`parser.go` / `parser_dml.go` / `parser_expr.go` / `ast.go`**：手写递归下降解析器，生成覆盖 `SELECT`、`WITH` CTE、`JOIN`、`UNNEST`、`INSERT`/`ON CONFLICT`、`UPDATE`、`DELETE`、`EXPLAIN ANALYZE`、`DESCRIBE`、`SHOW INDEXES` 的类型化 AST。
- **`compile_select.go` / `compile_filter.go` / `compile_dml.go` / `compile_subquery.go` / `expr_compiler.go`**：将 AST 降低为结构化的执行计划 `Plan`（`plan.go`），内部包含 `find` 过滤条件或有序聚合管道以及语义/安全警告。
- **`explain.go`**：把编译出的 `Plan` 格式化为可读的 MongoDB shell / 管道输出。

最重要的是 `internal/sql` **没有任何外部运行时依赖**：不引入 `mongo-driver/v2`、不引入 `goja`、不引入 `readline`，也不碰文件系统。

## 两个消费端，零重复实现

### 1. `mongo-go` CLI 与执行引擎

`internal/engine/sql_exec.go` 调用 `sql.ParseStmt` 和 `sql.CompileStmt`，再通过官方 `mongo-driver/v2` 执行生成的 `Plan`。同一份 `Plan` 同时支撑了：

- 实时查询执行（支持 `table`/`json`/`csv`/`tsv`/`markdown`/`vertical` 输出）
- **`--dry-run`** 安全预览（执行 `UPDATE`/`DELETE` 前先看将要操作的内容）
- **`EXPLAIN ANALYZE`**（把编译后的管道和 MongoDB 真实执行统计结合展示）

### 2. 零后端浏览器 Playground（`cmd/sql-wasm`）

正因为 `internal/sql` 是纯 Go，把它编成 `GOOS=js GOARCH=wasm` 只用了不到 100 行胶水代码。`cmd/sql-wasm/main.go` 全部内容就这么短：

```go
//go:build js && wasm

package main

import "syscall/js"

func main() {
	js.Global().Set("mongoGoExplain", js.FuncOf(func(_ js.Value, args []js.Value) any {
		if len(args) == 0 {
			return explainSQL("")
		}
		return explainSQL(args[0].String())
	}))
	js.Global().Set("__mongoGoWasmReady", true)
	if cb := js.Global().Get("__onMongoGoWasmReady"); cb.Type() == js.TypeFunction {
		cb.Invoke()
	}
	select {}
}
```

而 `cmd/sql-wasm/explain.go` 里的 `explainSQL` 直接复用 CLI 调用的**完全相同的函数**：

```go
stmts := sql.SplitStatements(trimmed)
for _, raw := range stmts {
	if sql.IsSQLCommentOrBlank(raw) {
		continue
	}
	stmt, err := sql.ParseStmt(raw)
	// ...
	plan, err := sql.CompileStmt(stmt)
	// ...
	outputs = append(outputs, plan.FormatExplain())
	warnings = append(warnings, plan.Warnings...)
}
```

返回 `{ ok, kind, collection, output, warnings, stage, error }` JSON。这样带来了三个直接好处：

- **不需要维护和防护演示后端服务器**
- **浏览器 Playground 展示的结果与 CLI 实际执行的管道零偏差**
- 任何想评估 `mongo-go` 的用户都可以直接打开 **[WASM SQL Playground](https://wgzhao.github.io/mongo-go/#playground)**，粘贴自己的 SQL 毫秒级看到编译结果

## 纯 Go 解耦的长期收益

保持 `internal/sql` 与驱动和 CLI 彻底解耦，也让仓库文档里的 post-`v1.0.0` 路线图水到渠成：

1. `v1.1.0` 暴露零 CLI 依赖的独立 **`mongosql`** 编译/执行包。
2. `v1.2.0` 提供标准 Go **`database/sql` 驱动**（`mongosql/driver`）。

当解析器、规划器和格式化器完全脱离 I/O 后，复用给 CLI、浏览器 WASM 和未来 SDK 几乎是零成本的。

相关链接：[github.com/wgzhao/mongo-go](https://github.com/wgzhao/mongo-go) · [WASM Playground](https://wgzhao.github.io/mongo-go/#playground) · [项目介绍文](mongo-go.md)

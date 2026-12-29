# yaml

[English](README.md) | 简体中文

面向 [Lin](https://github.com/linlang-dev/lin) 语言的纯 Lin YAML 1.2 Core Schema 解析器、多文档加载器、确定性块级序列化器与 `std.json` 互转库。最低要求 **Lin `>=0.22.0`**。

## 特性

- **严格 YAML 1.2 Core Schema 标量解析**：
  - `null` / `Null` / `NULL` / `~` / 空值 -> `Value.Null`。
  - `true` / `True` / `TRUE` 与 `false` / `False` / `FALSE` -> `Value.Bool`（规避 YAML 1.1 中 `yes`/`no`/`on`/`off` 陷阱，保留为 `Value.Str`）。
  - 十进制（`42`、`-17`）、十六进制（`0x2A`）与八进制（`0o52`）64 位整数 -> `Value.Int`。
  - IEEE-754 浮点数（`3.14`、`-1.5e-3`、`.5`、`12.`、`.inf`、`-.inf`、`.nan`） -> `Value.Float`。
  - 标准核心标签（`!!null`、`!!bool`、`!!int`、`!!float`、`!!str`、`!`）。
- **完整的块级、流式与多文档 YAML 1.2 解析器（`Parse` 与 `ParseAll`）**：
  - 支持多文档流、`%YAML` 指令、`---` 文档起始与 `...` 文档结束标记。
  - 支持块映射（裸键、单/双引号键以及显式 `? key` / `: value` 键）、块序列、紧凑嵌套映射序列（`- name: web\n  port: 80`）以及映射键下的无缩进序列（`containers:\n- name: app`）。
  - 支持流式序列（`[1, "two", {a: 3}]`）与流式映射（`{host: localhost, port: 8080}`），完整兼容 JSON 超集。
  - 支持单引号（`'it''s literal'`）与双引号（`"escapes \n \t \" \\ \u0041 \x41 \U0001F680"`）字符串，以及字面量（`|`）与折叠（`>`）块标量，含裁剪指示符（`|-`、`+`、默认 clip）与显式缩进（`|2`）。
  - 支持注释（`# ...`）、锚点（`&default`）、别名（`*default`）与合并键（`<<: *default`、`<<: [*base1, *base2]`），内置环检测、嵌套深度上限与 Billion-Laughs 别名展开炸弹防护。
  - 拒绝 YAML 块中的 Tab 缩进并给出从 1 开始的行号诊断。
- **点分路径查询、`std.json` 桥接与确定性块序列化**：
  - 点分路径辅助函数（支持引号键段与数字序列索引）：`GetPath`、`HasPath`、`GetString` / `GetStringOr`、`GetInt` / `GetIntOr`、`GetFloat` / `GetFloatOr`、`GetBool` / `GetBoolOr`、`GetSeq`、`GetMap` 与结构相等 `Equals`。
  - 双向 JSON 转换：`ToJsonValue` / `FromJsonValue`（值类型 `std.json.JsonValue` AST，无装箱 `^JsonValue`）与 RFC 8259 `ToJson` / `FromJson`。
  - `Parse` 与 `ParseAll` 返回结构化 `YamlError{ kind, message, line, offset }`（`"ParseError"`、`"LimitExceeded"`、`"InvalidUtf8"`），实现 `Eq` 与 `ToString`。
  - `FromJson` 委托严格的 `std.json.JsonValue.Parse`（支持 UTF-8/BOM 检测、重复键与深度限制）并映射为 `YamlError`；`ToJson` 通过 `StringifyWith(json.StringifyOptions{ sortKeys: true })` 保证输出确定性。
  - `Parse` 严格解析普通标量且不裁剪内部空白（引号标量原样保留空白；显式标签拒绝前后填白 token）。
  - 确定性块级 YAML 序列化器（`Format` 与 `FormatAll`）：自动按映射键排序、输出紧凑映射序列并支持往返安全引号转义。

## 近期更新（`0.2.3`）

- 引入 `core.simd.U8x16` 向量化缩进、换行、引号、普通/流式标量、转义与 64 字节展开 UTF-8 ASCII 扫描器（`src/simd_scan.lin`）。
- 新增单遍裸映射键快速路径（`TryFastSimpleBlockMappingKey`）、`PeekNextBlockLine` 前瞻缓存、Core Schema O(1) 首字节分发、Clinger 精确 IEEE-754 浮点快速解析、无中间 AST 直出 `ToJson`/`ToJsonInto`，以及单缓冲 `List[U8]` 融合序列化器。
- 新增零分配缓冲 API（`0 breaking`）：`ParseSlice`、`ParseAllSlice`、`EmitInto`、`EmitAllInto` 与 `ToJsonInto`。

## 性能基准

测试环境：Apple M6（`aarch64-macos`），`Lin 0.22.0-rc.1 --opt speed`，对比 `0.2.2` 基线与 Python PyYAML（`CSafeLoader`）：

| 负载 | `yaml 0.2.2` | `yaml 0.2.3` | 加速比 | 参考对比 |
| --- | ---: | ---: | ---: | ---: |
| `BenchYamlParseK8sLike` | `139.5 us`（`19.2 MB/s`） | **`79.1 us`**（`33.8 MB/s`） | **1.76×** | — |
| `BenchYamlEmitK8sLike` | `52.7 us`（`50.8 MB/s`） | **`48.1 us`**（`55.7 MB/s`） | **1.10×** | — |
| `BenchYamlToJsonK8sLike` | `82.1 us`（`32.6 MB/s`，`314 allocs`） | **`41.7 us`**（`64.2 MB/s`，`95 allocs`） | **1.97×** | — |
| 1 MiB K8s YAML（`Parse`） | `37.92 ms`（`26.4 MB/s`） | **`22.01 ms`**（`45.5 MB/s`） | **1.72×** | Python PyYAML `CSafeLoader`：`68.83 ms`（`14.5 MB/s`，**快 3.13×**） |
| 1 MiB K8s YAML（`ParseSlice`） | — | **`22.10 ms`**（`45.3 MB/s`） | — | — |
| 1 MiB K8s YAML（`EmitInto`，0 字节差异） | `14.47 ms`（`63.2 MB/s`） | **`13.39 ms`**（`68.3 MB/s`） | **1.08×** | — |
| 1 MiB K8s YAML（`ToJsonInto`） | — | **`11.58 ms`**（`62.4 MB/s`） | — | — |

## 安装

要求 **Lin `>=0.22.0-rc.1`**。

```toml
[dependencies]
"lin-community/yaml" = "0.2.3"
```

```bash
lin fetch
```

## 快速上手

```lin
import yaml

pub fun Main() -> I64 {
	let src = """
defaults: &default
  adapter: postgres
  port: 5432

services:
  - name: api
    <<: *default
    enabled: true
    region: no
    script: |-
      lin check
      lin test
"""
	let doc = match yaml.Parse(src) {
		.Ok(v) => v
		.Err(err) => {
			Println(err.ToString())
			return 1
		}
	}

	Println(doc.GetStringOr("services.0.name", ""))
	Println(doc.GetStringOr("services.0.adapter", ""))
	Println(doc.GetIntOr("services.0.port", 0).ToString())
	Println(doc.GetStringOr("services.0.region", ""))
	Println(yaml.ToJson(doc))
	Print(yaml.Format(doc))
	0
}
```

## 许可证

Apache-2.0 — 详见 [LICENSE](LICENSE)。

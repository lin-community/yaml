# yaml

纯 Lin（`[pure]`）、零依赖、零 `unsafe` 的 YAML 1.2 解析与序列化库。

## 特性

- **零外部依赖、零 `unsafe`、零 FFI**（按语义拆分为 `parser` / `scanner` / `flow_parser` / `scalars` / `block_parser` 等）。
- **结构化错误 `YamlError`**：`Parse`、`ParseAll` 与 `FromJson` 统一返回 `! YamlError`（实现 `Eq` 与 `ToString`，含 `kind` / `message` / `line` / `offset`）。

## 安装与验证

```bash
lin add lin-community/yaml
lin fmt --check . && lin check --deny-warnings . && lin test --no-cache -v .
```

## 许可证

Apache-2.0，详见 [LICENSE](LICENSE)。

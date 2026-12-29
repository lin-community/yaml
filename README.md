# yaml

English | [简体中文](README.zh-CN.md)

Pure-Lin YAML 1.2 Core Schema parser, multi-document loader, deterministic block serializer, and `std.json` bridge for the [Lin](https://github.com/linlang-dev/lin) programming language. Requires **Lin `>=0.22.0`**.

## Features

- **Strict YAML 1.2 Core Schema Scalar Resolution**:
  - `null` / `Null` / `NULL` / `~` / empty value -> `Value.Null`.
  - `true` / `True` / `TRUE` and `false` / `False` / `FALSE` -> `Value.Bool` (avoids YAML 1.1 `yes`/`no`/`on`/`off` traps, keeping them as `Value.Str`).
  - Decimal (`42`, `-17`), hex (`0x2A`), and octal (`0o52`) 64-bit integers -> `Value.Int`.
  - IEEE-754 floats (`3.14`, `-1.5e-3`, `.5`, `12.`, `.inf`, `-.inf`, `.nan`) -> `Value.Float`.
  - Standard core tags (`!!null`, `!!bool`, `!!int`, `!!float`, `!!str`, `!`).
- **Full Block, Flow & Multi-Document YAML 1.2 Parser (`Parse` & `ParseAll`)**:
  - Multi-document streams with `%YAML` directives, `---` document starts, and `...` document ends.
  - Block mappings (bare, single/double-quoted, and explicit `? key` / `: value` keys), block sequences, compact nested sequence-of-maps (`- name: web\n  port: 80`), and indentless sequences under mapping keys (`containers:\n- name: app`).
  - Flow sequences (`[1, "two", {a: 3}]`) and flow mappings (`{host: localhost, port: 8080}`) with full JSON superset compatibility.
  - Single-quoted (`'it''s literal'`) and double-quoted (`"escapes \n \t \" \\ \u0041 \x41 \U0001F680"`) strings, plus literal (`|`) and folded (`>`) block scalars with chomping (`|-`, `|+`, default clip) and explicit indentation (`|2`) indicators.
  - Comments (`# ...`), anchors (`&default`), aliases (`*default`), and merge keys (`<<: *default`, `<<: [*base1, *base2]`) with cycle, nesting-depth, and Billion-Laughs alias-expansion bomb protection.
  - Rejects tab indentation in YAML blocks with clear 1-based line-number diagnostics.
- **Dotted-Path Queries, `std.json` Bridge & Clean Block Serializer**:
  - Dotted-path helpers supporting quoted key segments and numeric sequence indices: `GetPath`, `HasPath`, `GetString` / `GetStringOr`, `GetInt` / `GetIntOr`, `GetFloat` / `GetFloatOr`, `GetBool` / `GetBoolOr`, `GetSeq`, `GetMap`, and structural `Equals`.
  - Bidirectional JSON conversion: `ToJsonValue` / `FromJsonValue` (`std.json.JsonValue` value-type AST, no boxed `^JsonValue`) and RFC 8259 `ToJson` / `FromJson`.
  - `Parse` and `ParseAll` return structured `YamlError{ kind, message, line, offset }` (`"ParseError"`, `"LimitExceeded"`, `"InvalidUtf8"`), implementing `Eq` and `ToString`.
  - `FromJson` delegates to strict `std.json.JsonValue.Parse` (UTF-8/BOM aware, duplicate-key and depth limited) and maps failures to structured `YamlError{ kind, message, line, offset }`; `ToJson` is deterministic via `StringifyWith(json.StringifyOptions{ sortKeys: true })`.
  - `Parse` resolves plain scalars strictly without trimming embedded whitespace (quoted scalars preserve whitespace verbatim; explicit tags reject padded tokens).
  - Deterministic block YAML serializer (`Format` & `FormatAll`) with sorted mapping keys, compact sequence-of-maps, and round-trip scalar quoting.

## Recent Updates (`0.2.1`)

- Upgraded to **Lin `>=0.22.0`** and migrated `std.json` aliases.
- Fixed-pointer scanner loops, fast plain-scalar emission, and pre-sized maps.

## Installation

Requires **Lin `>=0.22.0`**.

```toml
[dependencies]
"lin-community/yaml" = "0.2.1"
```

```bash
lin fetch
```

## Usage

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

## License

Apache-2.0

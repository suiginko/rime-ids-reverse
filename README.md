# rime-ids-reverse

面向 **东风破（plum）** 与群聊 Rime 机器人的 **IDS5 汉字部件反查方案**（纯 Lua 实现，免编译 C++ 插件，内置 103,375 字 `IDS5` 索引 `build/ids_data.bin`）。

## 方案列表

本仓库共用同一份 `build/ids_data.bin` 与 `lua/ids_reverse*`，提供三个独立方案（对应不同拼写编码）：

| schema_id | 拼写编码 | 示例 |
| :--- | :--- | :--- |
| `ids_reverse` | 全拼 | `Imumu` → 林、`Ilaiquanyu` → 𩻜、`Ijianjianjian` → 𧢞 |
| `ids_reverse_xh` | 小鹤双拼 | `Imumu` → 林、`Ildqryu` → 𩻜、`Ijmjmjm` → 𧢞 |
| `ids_reverse_zr` | 自然码双拼 | `Imumu` → 林、`Illqryu` → 𩻜、`Ijmjmjm` → 𧢞 |

## 使用方式

- **`I` 引导（部首拼音检字）**：输入 `I` + 部件拼音（全拼），例如：
  - `Imu` → 木 / 目 / 母 …
  - `Imumu` → 林 / 相 …
  - `Imumumu` → 森 …
  - `Ilaiquanyu` → 𩻜 (`U+29EDC`)
  - `Ijianjianjian` → 𧢞 (`U+2789E`)
- **`O` 引导（混合部件与加减法检字）**：输入 `O` 后用拼音选定部件再继续叠加，支持 `+` / `-` / `!` 部件代数。

## 东风破（plum）安装

```bash
bash rime-install suiginko/rime-ids-reverse
```

> 说明：`recipe.yaml` 仅安装本方案自身文件（`ids_reverse.schema.yaml`、`ids_custom.txt`、`build/ids_data.bin` 与 `lua/ids_reverse*`），不会覆盖 `default.yaml` 或其他任何方案配置。

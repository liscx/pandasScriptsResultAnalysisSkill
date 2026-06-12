---
name: write-script-doc
description: 读取 workflow_scripts 目录下的 Python 脚本，分析其逻辑并自动写入脚本逻辑详情.md。当用户提到"写脚本文档"、"更新脚本说明"、"生成脚本详情"时触发。
user_invocable: true
---

# 脚本文档生成 Skill

## 功能

读取 `workflow_scripts/` 目录下的 Python 脚本，自动分析其数据源、列映射、统计逻辑，并按照固定格式写入 `脚本逻辑详情.md`。

## 参数

`$ARGUMENTS` - 脚本名称（不含 .py）或 `all`

- 具体名称如 `zhuanqu_config_update`：只处理该脚本
- `all`：扫描所有脚本并更新文档

## 执行步骤

### 1. 确定目标脚本

```
如果 $ARGUMENTS == "all":
    扫描 workflow_scripts/*.py（排除 utils.py）
否则:
    读取 workflow_scripts/$ARGUMENTS.py
```

### 2. 读取并分析脚本

读取脚本内容，提取以下信息：

| 分析项 | 提取方式 |
|---|---|
| 数据源文件 | 查找 `get_latest_file(EXPORT_DIR, ...)` 或 `pd.read_excel(...)` 中的文件名 |
| 列映射 | 查找 `cmap.get(...)` 或 `get_col_map(...)` 的调用 |
| 分组逻辑 | 查找 `groupby(...)` 的参数 |
| 聚合逻辑 | 查找 `.sum()`, `.count()`, `.nunique()` 等 |
| 输出文件 | 查找 `save_to_process_data(res, 'Table_X_...')` 中的表名 |
| 筛选条件 | 查找 `df[df[...] == ...]` 或 `.query(...)` |

### 3. 确定文档章节类型

- 如果输出名为 `Table_X_...` → 使用 **Table 章节模板**
- 如果是配置维护类脚本 → 使用 **配置维护章节模板**

### 4. 读取现有文档

读取 `脚本逻辑详情.md`，检查是否已存在该脚本的章节：
- 已存在 → 更新该章节
- 不存在 → 追加到文件末尾

### 5. 写入文档

## Table 章节模板

```markdown
## Table_N 表名

> 脚本：`workflow_scripts/xxx.py`

### 数据源文件

| 文件 | 匹配模式 | 说明 |
|---|---|---|
| `data/xxx.xlsx` | 匹配模式 | 用途说明 |

### 逐列统计方式

| # | 列名 | 数据来源 | 统计逻辑 |
|---|---|---|---|
| 1 | 列名 | 源文件 → 源列 | 计算方式 |

### 数据流

\```
源文件 ──→ 处理逻辑 ──→ 输出 Table_N
\```

### 注意点
- 特殊处理说明
```

## 配置维护章节模板

```markdown
## 配置维护：功能描述

> 脚本：`workflow_scripts/xxx.py`

### 功能说明
脚本用途描述

### 配置文件结构
文件路径和格式说明

### 数据源文件

| 文件 | 匹配模式 | 说明 |
|---|---|---|
| ... | ... | ... |

### 统计逻辑

| 数据列 | 计算方式 |
|---|---|
| ... | ... |

### 使用方式
\```bash
python workflow_scripts/xxx.py
\```

### 注意点
- ...
```

## 注意事项

- 章节之间用 `---` 分隔
- 保持与现有文档风格一致
- 如果脚本中有 `# TODO` 或 `# 待完善` 注释，在注意点中标注

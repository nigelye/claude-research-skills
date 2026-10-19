# Claude Code 深度研究技能组

一套面向 **学术调研、benchmark 对比、技术选型** 的 Claude Code 技能工作流。通过「初步调研 → 字段定义 → 并行深度调研 → 汇总报告」四步，把一个调研主题拆解为多个调研对象，并行执行后输出结构化 JSON，最终汇总为 Markdown 报告。

## 技能清单

| 技能 | 触发命令 | 说明 |
|------|---------|------|
| `research` | `/research <topic>` | 初步调研，生成 `outline.yaml`（调研对象列表 + 执行配置）和 `fields.yaml`（字段定义） |
| `research-add-items` | `/research-add-items` | 向 outline 补充调研对象 |
| `research-add-fields` | `/research-add-fields` | 向 fields.yaml 补充字段定义 |
| `research-deep` | `/research-deep` | **核心**：为每个 item 启动独立 agent 并行深度调研，输出结构化 JSON |
| `research-report` | `/research-report` | 把所有 JSON 结果汇总成 Markdown 报告 |
| `validate_json.py` | （被 deep 调用） | 校验 JSON 是否覆盖 fields.yaml 中定义的所有必填字段 |

## 安装

将 `skills/` 目录下的所有技能文件夹复制到 Claude Code 技能目录：

```bash
# macOS / Linux
cp -r skills/* ~/.claude/skills/

# Windows (PowerShell)
Copy-Item -Recurse skills\* "$env:USERPROFILE\.claude\skills\"
```

> 依赖：Python 3 + `pyyaml`（`pip install pyyaml`），用于 `validate_json.py`。

## 使用流程

```
/research <主题>          → 生成 outline.yaml + fields.yaml
   ↓
/research-add-items       → 补充调研对象（可选）
/research-add-fields      → 补充字段（可选）
   ↓
/research-deep            → 并行 agent 深度调研，输出 results/*.json
   ↓
/research-report          → 汇总为 report.md
```

### 示例

```
/research AI 编程助手发展史
```

执行后会在当前目录生成 `AI_编程助手发展史/`：

```
AI_编程助手发展史/
├── outline.yaml      # items 列表 + execution 配置
├── fields.yaml       # 字段定义
├── results/          # research-deep 输出的 JSON
├── generate_report.py
└── report.md         # research-report 输出的汇总报告
```

## 核心设计

- **并行调研**：`research-deep` 按 `batch_size` 分批启动后台 agent，每个 agent 负责 `items_per_agent` 个对象
- **断点续传**：自动跳过 `results/` 下已完成的 JSON，中断后可随时续跑
- **字段校验**：每个 JSON 输出后自动运行 `validate_json.py`，确保覆盖所有必填字段
- **不确定标注**：无法确认的字段值标注 `[不确定]`，汇总报告时自动跳过
- **灵活输出**：`research-report` 兼容扁平/嵌套两种 JSON 结构，支持中英文分类映射

## 配置项（outline.yaml）

```yaml
topic: 调研主题
items:
  - name: GitHub Copilot
    category: 国际产品
    description: ...
execution:
  batch_size: 3          # 并行 agent 数量
  items_per_agent: 2     # 每个 agent 调研的 item 数
  output_dir: ./results  # JSON 输出目录
```

## License

MIT

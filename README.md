# 双模式深度研究技能组（Dual-Mode Deep Research Skills v2）

> **Author**: Nigel Ye (`nigelye@163.com`)  
> **适用平台**: Claude Code / Antigravity / Codex 等支持 `SKILL.md` 规范的 AI Agent 工具

一套覆盖**「单主体深度商业/专题研报」**与**「多对象横向矩阵调研」**的双模式深度研究技能工作流。v2 版本基于第一性原理重构了路由与取证机制：面对单品牌/公司/尽调类任务不再强套冗余的 YAML/JSON 模板，而是通过**多 Agent 正交并行取证 + 强制反方风控 + 三层事实分级 + 双情景量化建模**直接产出决策级深度报告；同时 100% 向下兼容多对象横向批量对比工作流。

---

## 核心特性：双模式自动路由

`research-deep` v2 会根据任务性质与当前目录状态自动选择最优路径：

| 维度 | Mode B：单主体深度研报模式（v2 新增，商业/尽调默认） | Mode A：多对象横向矩阵模式（兼容 v1） |
| :--- | :--- | :--- |
| **适用场景** | 单一品牌、公司商业模式拆解、投资/加盟尽调、行业专题深度剖析 | 学术综述、Benchmark 对比、技术选型、10–50 个竞品横向盘点 |
| **触发方式** | 直接说“开启深度研究技能调研某品牌/公司”或 `/research-deep` | `/research <主题>` → `/research-deep` → `/research-report` |
| **中间文件** | **零冗余中间文件**，直接多路并行取证并成稿 | `outline.yaml` + `fields.yaml` + `results/*.json` |
| **并行策略** | 按**正交专题维度**拆分为 3–5 路并行 `web-search-agent`（强制含反方风控） | 按 `batch_size` 和 `items_per_agent` 分批并行 |
| **核心产出** | 完整 Markdown 深度研报（含 Executive Summary、对比表、双情景 UE/压力测试、信源） | 结构化 JSON 资产库 + `report.md` 汇总表 |

---

## 技能清单

| 技能 | 触发命令 | 说明 |
| :--- | :--- | :--- |
| `research-deep` | `/research-deep` | **核心引擎（v2 双模式）**：自动识别单主体深度研报（Mode B）或多对象横向矩阵（Mode A） |
| `research` | `/research <topic>` | Mode A 入口：生成 `outline.yaml`（调研对象列表）与 `fields.yaml`（字段定义），遇到单主体研报自动分流至 `research-deep` Mode B |
| `research-add-items` | `/research-add-items` | Mode A 辅助：向 `outline.yaml` 补充调研对象 |
| `research-add-fields` | `/research-add-fields` | Mode A 辅助：向 `fields.yaml` 补充字段定义 |
| `research-report` | `/research-report` | Mode A 汇总：将 `results/*.json` 转换为带目录锚点的 `report.md` |
| `validate_json.py` | （Mode A 可选调用） | 校验 JSON 是否完整覆盖 `fields.yaml` 字段 |

---

## 安装方法

将 `skills/` 目录下的所有技能文件夹复制到对应 AI 工具的技能目录即可：

### 通用 Agent 技能目录（如 Antigravity / `~/.agents/skills/`）
```bash
# macOS / Linux
cp -r skills/* ~/.agents/skills/

# Windows (PowerShell)
Copy-Item -Recurse -Force skills\* "$env:USERPROFILE\.agents\skills\"
```

### Claude Code 技能目录（`~/.claude/skills/`）
```bash
# macOS / Linux
cp -r skills/* ~/.claude/skills/

# Windows (PowerShell)
Copy-Item -Recurse -Force skills\* "$env:USERPROFILE\.claude\skills\"
```

> **可选依赖**：仅在 Mode A 中运行 `validate_json.py` 时需要 Python 3 + `pyyaml`（`pip install pyyaml`）；Mode B 无需任何额外 Python 依赖。

---

## 使用说明与实战示例

### 场景一：单主体深度商业/尽调研报（Mode B — 推荐）

直接向 Agent 下达研究指令（可搭配 `/plan` 先审阅研究计划再执行）：

```text
/plan 开启深度研究技能，帮我深度调研「某新兴连锁品牌」：
1. 品牌溯源、工商/商标主体与门店扩张核查
2. 商业运营模式与成本重构拆解
3. 单店经济模型（UE）与盈亏平衡测算
4. 竞争格局与对存量玩家的挤压效应
5. 可持续性、真实负评与风险评估
```

**Mode B 内部执行机制：**
1. **正交拆解（4 路并行）**：自动拆分为「主体与基本盘」「运营与真实舆论（含差评/投诉/监管）」「UE 参数与行业 B 端成本基准」「竞争格局与上游周期」四个子课题并同步启动并行 `web-search-agent`。
2. **三层事实分级**：
   - `公开可查证事实`（工商、商标、监管公示、权威媒体）
   - `口径冲突与信息缺口`（显式标注无法核实项与尽调风险点，严禁编造）
   - `行业估算模型`（明确标注核心假设前提）
3. **量化去水分与压力测试**：用行业 B 端原料/租金/人工/扣点基准反推品牌宣称毛利，输出**双情景测算（如爆火期 vs 平稳期）**、**盈亏平衡点（BEP）**与**原料涨价敏感性测试**。
4. **直接成稿**：输出高密度 Markdown 深度研究报告（含核心结论摘要、对比矩阵、分角色实操建议与参考信源）。

---

### 场景二：多对象横向批量对比（Mode A）

适用于需要系统梳理十几个乃至几十个同类对象的场景（如 AI Coding 工具、大模型 Benchmark、SaaS 竞品库）：

```text
/research AI 编程助手发展史     → 生成 outline.yaml + fields.yaml
   ↓
/research-add-items            → 补充调研对象（可选）
/research-add-fields           → 补充字段定义（可选）
   ↓
/research-deep                 → 按 batch_size 并行调研，输出 results/*.json（支持断点续传）
   ↓
/research-report               → 汇总生成带目录锚点的 report.md
```

**Mode A 目录结构示例：**
```text
AI_编程助手发展史/
├── outline.yaml      # items 列表 + execution 并行配置
├── fields.yaml       # 字段定义
├── results/          # research-deep 输出的结构化 JSON
├── generate_report.py
└── report.md         # research-report 输出的汇总报告
```

---

## v2.0.0 更新日志

- **新增 Mode B（单主体深度研报模式）**：彻底解决单一品牌/公司/行业深度研究硬套 JSON 模板导致逻辑割裂、过度工程化的问题。
- **内置反方风控强制检索与三层事实分级**：防止深度报告沦为公关/招商软文，强制核查工商商标、差评投诉与上游大宗周期。
- **内置双情景量化建模规范**：商业/尽调类报告默认输出双情景财务测算、盈亏平衡点与敏感性压力测试。
- **修复环境硬编码缺陷**：移除旧版 `research-deep` 中写死的 `~/.Codex/skills/research/validate_json.py` 路径，提升跨平台兼容性。

---

## 作者与许可

- **Author**: Nigel Ye (`nigelye@163.com`)
- **License**: [MIT](LICENSE)

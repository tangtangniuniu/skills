# Skill Creator 架构说明

本文档详细描述 skill-creator 项目的系统架构、组件关系、数据流和设计决策。

---

## 1. 系统概述

Skill Creator 是一个用于创建、测试、评估和优化 Claude Code 技能（Skills）的完整工具链。它实现了一个数据驱动的迭代开发流程：

```
意图捕获 → 技能草稿 → 测试用例 → 执行评估 → 人工审查 → 技能改进 → 描述优化 → 打包分发
```

```mermaid
flowchart LR
  A[意图捕获] --> B[技能草稿] --> C[测试用例] --> D[执行评估] --> E[人工审查] --> F[技能改进] --> G[描述优化] --> H[打包分发]
```

![drawio-流程图：系统概述](assets/diagrams/png/arch-01-overview-lifecycle.png)

### 技术特征
- **零外部依赖**：所有脚本仅使用 Python 标准库（json, argparse, subprocess, pathlib, re, zipfile, http.server, concurrent.futures 等）
- **基于子进程的评估**：通过 `claude -p` CLI 进行评估，无需 API Key
- **并行执行**：使用 `ProcessPoolExecutor` 并行运行触发评估查询
- **纯文件系统数据存储**：所有数据以 JSON 文件形式存储在工作区目录中

---

## 2. 目录结构与组件

```
skill-creator/
├── SKILL.md                        # 主技能定义文件（指导 Claude 如何创建技能）
├── LICENSE.txt                     # Apache 2.0 许可证
│
├── scripts/                        # 核心 Python 工具集
│   ├── __init__.py
│   ├── utils.py                    # SKILL.md 前置元数据解析
│   ├── quick_validate.py           # 技能结构验证
│   ├── package_skill.py            # .skill 打包工具
│   ├── run_eval.py                 # 触发评估执行器
│   ├── improve_description.py      # 描述优化器
│   ├── run_loop.py                 # 评估-优化循环管理器
│   ├── aggregate_benchmark.py      # 基准测试聚合统计
│   └── generate_report.py          # HTML 优化报告生成
│
├── agents/                         # 专用子代理指令
│   ├── grader.md                   # 评分代理：评估断言是否通过
│   ├── comparator.md               # 比较代理：盲测 A/B 比较
│   └── analyzer.md                 # 分析代理：基准测试模式分析
│
├── eval-viewer/                    # Web 评审界面
│   ├── generate_review.py          # 生成交互式 HTML 评审页面
│   └── viewer.html                 # 自包含 HTML 模板（~45KB）
│
├── assets/                         # 静态资源
│   └── eval_review.html            # 触发评估查询审查模板
│
└── references/                     # 参考文档
    └── schemas.md                  # 所有 JSON 数据格式的完整 Schema 定义
```

---

## 3. 核心工作流架构

### 3.1 完整迭代流程

```
┌──────────────────────────────────────────────────────────────────┐
│                         迭代循环                                  │
│                                                                  │
│  ┌─────────┐    ┌──────────┐    ┌──────────┐    ┌───────────┐  │
│  │ 意图捕获 │───→│ 编写技能  │───→│ 编写测试  │───→│ 执行测试   │  │
│  └─────────┘    └──────────┘    └──────────┘    └─────┬─────┘  │
│                                                       │         │
│  ┌──────────────────────────────────────────────────┐ │         │
│  │  并行执行（子代理）                                │ │         │
│  │  ┌────────────┐  ┌─────────────┐                 │ │         │
│  │  │ with_skill │  │ without_skill│                 │ │         │
│  │  │  （使用技能）│  │ （基线对照） │                 │ │         │
│  │  └────────────┘  └─────────────┘                 │ │         │
│  └──────────────────────────────────────────────────┘ │         │
│                                                       ▼         │
│  ┌─────────┐    ┌──────────┐    ┌──────────┐    ┌──────────┐  │
│  │ 技能改进 │◄──│ 反馈收集  │◄──│ 人工审查  │◄──│ 评分聚合  │  │
│  └────┬────┘    └──────────┘    └──────────┘    └──────────┘  │
│       │                                                        │
│       └──────────────── 重复直到满意 ──────────────────────────┘ │
│                                                                  │
└──────────────────────────────────────────────────────────────────┘
                              │
                              ▼
                    ┌──────────────────┐
                    │ 描述优化（可选）   │
                    │ run_loop.py      │
                    └────────┬─────────┘
                             │
                             ▼
                    ┌──────────────────┐
                    │ 打包分发          │
                    │ package_skill.py │
                    └──────────────────┘
```

```mermaid
flowchart TD
  subgraph LOOP[迭代循环]
    A[意图捕获] --> B[编写技能] --> C[编写测试] --> D[执行测试]
    D --> E[with_skill]
    D --> F[without_skill]
    E --> G[评分聚合]
    F --> G
    G --> H[人工审查] --> I[反馈收集] --> J[技能改进]
    J -. 重复直到满意 .-> B
  end
  G --> K[描述优化（可选）]
  K --> L[打包分发]
```

![drawio-流程图：完整迭代流程](assets/diagrams/png/arch-02-iteration-loop.png)

### 3.2 评估执行管道

```
                        run_eval.py
                            │
            ┌───────────────┼───────────────┐
            ▼               ▼               ▼
     ┌────────────┐  ┌────────────┐  ┌────────────┐
     │  Query 1   │  │  Query 2   │  │  Query N   │  ← ProcessPoolExecutor 并行
     └─────┬──────┘  └─────┬──────┘  └─────┬──────┘
           │               │               │
           ▼               ▼               ▼
     ┌────────────┐  ┌────────────┐  ┌────────────┐
     │ claude -p  │  │ claude -p  │  │ claude -p  │  ← 子进程调用 CLI
     │ (检测触发) │  │ (检测触发) │  │ (检测触发) │
     └─────┬──────┘  └─────┬──────┘  └─────┬──────┘
           │               │               │
           ▼               ▼               ▼
     ┌──────────────────────────────────────────┐
     │         聚合触发结果 (trigger_rate)        │
     └──────────────────────────────────────────┘
```

```mermaid
flowchart TD
  A[run_eval.py] --> B1[Query 1]
  A --> B2[Query 2]
  A --> BN[Query N]
  B1 --> C1[claude -p 检测触发]
  B2 --> C2[claude -p 检测触发]
  BN --> CN[claude -p 检测触发]
  C1 --> D[聚合触发结果 trigger_rate]
  C2 --> D
  CN --> D
```

![drawio-流程图：评估执行管道](assets/diagrams/png/arch-03-eval-pipeline.png)

**触发检测机制**：`run_eval.py` 在 `.claude/commands/` 目录中创建临时命令文件，使技能出现在 Claude 的 `available_skills` 列表中。然后运行 `claude -p --include-partial-messages`，通过流式事件（`content_block_start`）检测技能是否被触发，而无需等待完整响应。

### 3.3 描述优化循环

```
                      run_loop.py
                          │
                ┌─────────┴─────────┐
                │   分割评估集       │
                │  60% 训练 / 40% 测试│
                └─────────┬─────────┘
                          │
              ┌───────────┴───────────┐
              │      迭代 N 次         │
              │  (默认 max=5)          │
              │                       │
              │  ┌─────────────────┐  │
              │  │ 训练集评估       │  │
              │  │ run_eval.py ×3  │  │ ← 每个查询运行 3 次
              │  └────────┬────────┘  │
              │           │           │
              │  ┌────────▼────────┐  │
              │  │ 分析失败案例     │  │
              │  │ improve_desc.py │  │ ← 使用 claude -p 生成改进建议
              │  └────────┬────────┘  │
              │           │           │
              │  ┌────────▼────────┐  │
              │  │ 测试集验证       │  │
              │  │ run_eval.py ×3  │  │ ← 防止过拟合
              │  └────────┬────────┘  │
              │           │           │
              │  ┌────────▼────────┐  │
              │  │ 记录最佳描述     │  │
              │  │ (按测试集得分)   │  │
              │  └─────────────────┘  │
              └───────────────────────┘
                          │
              ┌───────────▼───────────┐
              │ 输出 best_description │
              │ 生成 HTML 报告        │
              └───────────────────────┘
```

```mermaid
flowchart TD
  A[run_loop.py] --> B[分割评估集 60%训练/40%测试]
  B --> C[训练集评估 run_eval.py ×3]
  C --> D[分析失败案例 improve_desc.py]
  D --> E[测试集验证 run_eval.py ×3]
  E --> F[记录最佳描述 按测试集得分]
  F -. 下一轮迭代 .-> C
  F --> G[输出 best_description 并生成 HTML 报告]
```

![drawio-流程图：描述优化循环](assets/diagrams/png/arch-04-description-optimization-loop.png)

**防过拟合设计**：评估集按 `should_trigger` 标签进行分层抽样，60% 用于训练、40% 用于测试。最终选择基于测试集得分而非训练集得分。

---

## 4. 子代理系统

Skill Creator 使用三个专用子代理，各自有独立的指令文件：

### 4.1 评分代理 (Grader)

```
输入: 执行转录 + 输出文件 + 断言列表
  │
  ├── Step 1: 阅读完整转录
  ├── Step 2: 检查输出文件（不仅依赖转录中的声明）
  ├── Step 3: 评估每个断言 → PASS / FAIL + 证据引用
  ├── Step 4: 提取并验证隐含声明（事实/过程/质量）
  ├── Step 5: 读取执行者笔记 (user_notes.md)
  ├── Step 6: 评价评估用例本身的质量
  ├── Step 7: 写入 grading.json
  └── Step 8: 合并 metrics.json 和 timing.json
  │
输出: grading.json（断言结果 + 统计摘要 + 声明验证 + 评估反馈）
```

```mermaid
flowchart TD
  A[输入：执行转录 + 输出文件 + 断言列表] --> B[Step 1: 阅读完整转录]
  B --> C[Step 2: 检查输出文件]
  C --> D[Step 3: 评估每个断言 PASS/FAIL]
  D --> E[Step 4: 提取并验证隐含声明]
  E --> F[Step 5: 读取 user_notes.md]
  F --> G[Step 6: 评价评估用例质量]
  G --> H[Step 7: 写入 grading.json]
  H --> I[Step 8: 合并 metrics.json 和 timing.json]
  I --> J[输出：grading.json]
```

![drawio-流程图：评分代理](assets/diagrams/png/arch-05-grader-workflow.png)

**关键设计**：评分代理不仅评估预定义断言，还会主动提取输出中的隐含声明并验证，能捕捉断言遗漏的问题。同时会批判评估用例本身——如果某个断言过于宽松（错误输出也能通过），会主动指出。

### 4.2 比较代理 (Comparator)

```
输入: 输出 A + 输出 B + 任务描述（不知道哪个来自哪个技能）
  │
  ├── Step 1: 检查两份输出
  ├── Step 2: 理解任务要求
  ├── Step 3: 生成评分量规（内容 + 结构两个维度）
  ├── Step 4: 按量规评分（1-5 分制）
  ├── Step 5: 检查断言（如有）
  ├── Step 6: 综合判定胜者
  └── Step 7: 写入 comparison.json
  │
输出: comparison.json（胜者 + 推理 + 量规评分 + 质量评估）
```

```mermaid
flowchart TD
  A[输入：输出 A + 输出 B + 任务描述] --> B[Step 1: 检查两份输出]
  B --> C[Step 2: 理解任务要求]
  C --> D[Step 3: 生成评分量规]
  D --> E[Step 4: 按量规评分 1-5]
  E --> F[Step 5: 检查断言]
  F --> G[Step 6: 综合判定胜者]
  G --> H[Step 7: 写入 comparison.json]
  H --> I[输出：comparison.json]
```

![drawio-流程图：比较代理](assets/diagrams/png/arch-06-comparator-workflow.png)

**盲测设计**：比较代理不知道哪个输出来自哪个技能版本，防止偏见。判断纯粹基于输出质量。

### 4.3 分析代理 (Analyzer)

有两种工作模式：

**模式 A — 比较后分析**：在盲测比较之后"揭盲"，分析胜者为什么赢，生成可操作的改进建议。

**模式 B — 基准测试分析**：审查基准测试数据，发现聚合统计隐藏的模式（如始终通过的无区分力断言、高方差评估用例、时间/Token 权衡等）。

---

## 5. 数据流与文件系统布局

### 5.1 工作区目录结构

```
skill-name-workspace/
├── iteration-1/
│   ├── eval-descriptive-name/
│   │   ├── eval_metadata.json          # 评估用例元数据和断言
│   │   ├── with_skill/
│   │   │   ├── outputs/                # 技能执行的输出文件
│   │   │   │   ├── metrics.json        # 工具调用统计
│   │   │   │   └── (其他输出文件)
│   │   │   ├── grading.json            # 评分结果
│   │   │   └── timing.json             # 执行时间和 Token 用量
│   │   └── without_skill/
│   │       ├── outputs/
│   │       ├── grading.json
│   │       └── timing.json
│   ├── benchmark.json                  # 聚合基准测试结果
│   ├── benchmark.md                    # 可读基准摘要
│   └── feedback.json                   # 人工审查反馈
│
├── iteration-2/
│   ├── (同上结构)
│   └── ...
│
└── skill-snapshot/                     # 改进模式下旧版本快照
    └── SKILL.md
```

### 5.2 核心数据格式关系

```
evals/evals.json ──────→ eval_metadata.json ──────→ grading.json
  (测试用例定义)           (单次运行元数据)           (评分结果)
       │                        │                        │
       │                        │                        ▼
       │                        │              aggregate_benchmark.py
       │                        │                        │
       │                        │                        ▼
       │                        │               benchmark.json
       │                        │               (聚合统计)
       │                        │                        │
       ▼                        ▼                        ▼
  eval_review.html    generate_review.py ──────→ 交互式 HTML 查看器
  (触发评估审查)        (评审界面生成器)         (输出 + 基准测试可视化)
```

```mermaid
flowchart LR
  A[evals/evals.json] --> B[eval_metadata.json] --> C[grading.json] --> D[aggregate_benchmark.py] --> E[benchmark.json]
  F[eval_review.html] --> G[generate_review.py] --> H[交互式 HTML 查看器]
  E --> H
```

![drawio-数据流图：评估与评审](assets/diagrams/png/arch-07-evaluation-dataflow.png)

### 5.3 JSON 数据格式速览

| 文件 | 用途 | 关键字段 |
|------|------|----------|
| `evals.json` | 测试用例定义 | `skill_name`, `evals[].prompt`, `evals[].expectations` |
| `eval_metadata.json` | 单次评估元数据 | `eval_id`, `eval_name`, `prompt`, `assertions` |
| `grading.json` | 评分结果 | `expectations[].text/passed/evidence`, `summary.pass_rate` |
| `timing.json` | 执行计时 | `total_tokens`, `duration_ms`, `total_duration_seconds` |
| `benchmark.json` | 聚合基准 | `runs[]`, `run_summary.{config}.pass_rate.{mean,stddev}`, `notes[]` |
| `comparison.json` | 盲测比较 | `winner`, `rubric.{A,B}.overall_score`, `output_quality` |
| `analysis.json` | 后分析 | `winner_strengths`, `loser_weaknesses`, `improvement_suggestions` |
| `feedback.json` | 人工反馈 | `reviews[].run_id`, `reviews[].feedback` |

完整 Schema 详见 `references/schemas.md`。

---

## 6. 脚本组件详解

### 6.1 utils.py — 前置元数据解析器

解析 SKILL.md 的 YAML 前置元数据，提取 `name` 和 `description` 字段。支持 YAML 多行标量指示符（`>`, `|`, `>-`, `|-`）。这是所有其他脚本的基础依赖。

### 6.2 quick_validate.py — 技能验证器

验证规则：
- SKILL.md 文件必须存在
- YAML 前置元数据格式正确
- `name` 和 `description` 字段必填
- 名称使用 kebab-case 格式
- 名称长度 ≤ 64 字符
- 描述长度 ≤ 1024 字符

### 6.3 run_eval.py — 触发评估执行器

执行流程：
1. 在 `.claude/commands/` 创建临时命令文件（使其出现在技能列表中）
2. 对每个查询使用 `ProcessPoolExecutor` 并行运行 `claude -p`
3. 通过 `--include-partial-messages` 的流式事件检测触发
4. 查找 `content_block_start` 事件确认技能被调用
5. 清理临时文件并返回触发率

关键参数：`--runs-per-query`（默认 1）、`--trigger-threshold`（默认 0.5）

### 6.4 improve_description.py — 描述优化器

调用 `claude -p` 分析失败的触发案例（应触发未触发 + 不应触发却触发），生成改进后的描述。维护改进历史记录以避免重复尝试。

### 6.5 run_loop.py — 优化循环管理器

编排完整的评估-优化循环：
1. 分层分割评估集（60% 训练 / 40% 测试，按 `should_trigger` 标签分层）
2. 评估当前描述（每查询运行 3 次取可靠触发率）
3. 基于失败案例改进描述
4. 在训练集和测试集上重新评估
5. 记录每次迭代的历史，按测试集得分选择最佳描述
6. 迭代至多 5 次，生成 HTML 报告

### 6.6 aggregate_benchmark.py — 基准测试聚合器

从多次运行的 `grading.json` 中聚合统计：
- 按配置（with_skill / without_skill）计算 pass_rate, time, tokens 的均值、标准差、最小值、最大值
- 计算配置间的 delta
- 支持两种目录布局（工作区布局和传统布局）
- 输出 `benchmark.json`（供查看器使用）和 `benchmark.md`（人类可读）

### 6.7 generate_report.py — 优化报告生成器

生成描述优化过程的 HTML 报告，展示每次迭代的描述和得分变化。

### 6.8 eval-viewer/generate_review.py — 评审界面生成器

- 发现工作区中的所有运行结果目录
- 将输出文件编码为 Base64 嵌入自包含 HTML
- 支持内联渲染文本、图片、PDF、电子表格
- 反馈自动保存至 `feedback.json`
- 两种模式：HTTP 服务器（`webbrowser.open()`）或静态文件（`--static`）
- 两个标签页：「Outputs」查看输出 +「Benchmark」查看基准统计

---

## 7. 技能的三层加载模型

```
┌─────────────────────────────────────────────────────────┐
│  第一层：元数据（始终在上下文中）                           │
│  ┌────────────────────────────────────────────────────┐ │
│  │  name: skill-name                                  │ │
│  │  description: 何时触发、做什么（~100 词）             │ │
│  └────────────────────────────────────────────────────┘ │
│                                                         │
│  第二层：SKILL.md 正文（技能触发时加载）                    │
│  ┌────────────────────────────────────────────────────┐ │
│  │  详细指令、工作流程、模式说明                         │ │
│  │  理想 < 500 行                                      │ │
│  └────────────────────────────────────────────────────┘ │
│                                                         │
│  第三层：捆绑资源（按需加载）                              │
│  ┌────────────────────────────────────────────────────┐ │
│  │  scripts/   — 可执行脚本（无需加载到上下文即可运行）   │ │
│  │  references/ — 参考文档（按需读取相关部分）           │ │
│  │  assets/     — 模板、图标、字体等                    │ │
│  └────────────────────────────────────────────────────┘ │
└─────────────────────────────────────────────────────────┘
```

```mermaid
flowchart TD
  A[第一层：元数据<br/>name + description<br/>始终在上下文中] --> B[第二层：SKILL.md 正文<br/>触发时加载<br/>理想 &lt; 500 行]
  B --> C[第三层：捆绑资源<br/>scripts + references + assets<br/>按需加载]
```

![drawio-架构图：三层加载模型](assets/diagrams/png/arch-08-three-layer-loading-model.png)

**设计原理**：元数据用于触发决策（总是在上下文中），SKILL.md 正文在触发时加载（应保持精炼），大型资源按需加载（无大小限制）。这种渐进式披露减少了上下文窗口占用。

---

## 8. 环境适配

| 环境 | 子代理 | 浏览器 | CLI | 特殊处理 |
|------|--------|--------|-----|----------|
| **Claude Code** | ✅ 并行 | ✅ | ✅ `claude -p` | 完整功能 |
| **Cowork** | ✅ 并行 | ❌ | ✅ `claude -p` | 使用 `--static` 生成 HTML 文件 |
| **Claude.ai** | ❌ | ❌ | ❌ | 串行执行，跳过基准测试和描述优化 |

---

## 9. 设计决策与权衡

### 9.1 为什么使用 `claude -p` 子进程而非直接 API 调用？
- 无需 API Key，降低使用门槛
- 行为与用户实际体验一致（相同的技能发现和触发机制）
- 缺点：依赖 CLI 工具已安装

### 9.2 为什么使用训练/测试分割？
- 描述优化容易过拟合到特定查询措辞
- 60/40 分割 + 按 `should_trigger` 分层确保泛化能力
- 最终选择基于测试集得分，非训练集得分

### 9.3 为什么使用盲测比较？
- 消除知道"哪个是新版本"带来的确认偏误
- 比较代理只看输出质量，不知道来源
- 可选功能，大多数用户使用人工审查循环即可

### 9.4 为什么使用自包含 HTML 而非 Web 框架？
- 零依赖安装
- Base64 嵌入使 HTML 可脱机查看
- 纯 Vanilla JS，无框架依赖
- 支持服务器模式和静态文件模式

### 9.5 为什么评分代理还要批判评估用例？
- 弱断言产生虚假信心（通过 ≠ 正确）
- 评分代理在评估过程中最能发现断言的盲区
- 反馈闭环让评估用例随迭代一起改进

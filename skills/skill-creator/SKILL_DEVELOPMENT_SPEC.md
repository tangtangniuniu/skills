# Skill 开发流程规范 (Skill Development Specification)

本文档定义 Claude Code Skill 的工程化开发规范，涵盖从需求分析到发布验证的全生命周期。
适用于中大型复杂 Skill 的设计与开发，特别是包含多层子代理、多工具协调和异步流程的场景。

> 全文以**网络设备诊断 Skill（network-diag）**作为贯穿示例。该 Skill 包含 GUI 工具、CLI 工具、REST API 工具三类子代理，用于对交换机、路由器、防火墙等网络设备执行自动化故障诊断。

---

## 目录

1. [开发生命周期总览](#1-开发生命周期总览)
2. [需求分析与意图建模](#2-需求分析与意图建模)
3. [Skill 架构设计](#3-skill-架构设计)
4. [意图识别与触发策略](#4-意图识别与触发策略)
5. [高层计划生成](#5-高层计划生成)
6. [子代理协调与编排](#6-子代理协调与编排)
7. [工具调用规范](#7-工具调用规范)
8. [异步执行、通知与同步](#8-异步执行通知与同步)
9. [准确性保障](#9-准确性保障)
10. [安全性规范](#10-安全性规范)
11. [性能优化](#11-性能优化)
12. [复杂多层次 Skill 架构](#12-复杂多层次-skill-架构)
13. [评估与质量门禁](#13-评估与质量门禁)
14. [版本管理与发布](#14-版本管理与发布)

---

## 1. 开发生命周期总览

```
需求分析 → 意图建模 → 架构设计 → 实现编码 → 单元验证 → 集成评估 → 描述优化 → 发布
   │           │           │           │           │           │           │         │
   │  明确用户场景  │  设计分层结构  │  编写指令与脚本 │  快速验证   │  端到端评估  │  触发率优化 │ 打包
   │  定义触发边界  │  子代理拆分    │  工具集成      │  断言检查   │  基准对比    │  盲测比较   │ 分发
   ▼           ▼           ▼           ▼           ▼           ▼           ▼         ▼
  PRD      意图矩阵    架构文档     SKILL.md    quick_validate  benchmark   run_loop  .skill
```

```mermaid
flowchart LR
  A[需求分析] --> B[意图建模] --> C[架构设计] --> D[实现编码] --> E[单元验证] --> F[集成评估] --> G[描述优化] --> H[发布]
  A --> A1[PRD]
  B --> B1[意图矩阵]
  C --> C1[架构文档]
  D --> D1[SKILL.md]
  E --> E1[quick_validate]
  F --> F1[benchmark]
  G --> G1[run_loop]
  H --> H1[.skill]
```

![drawio-流程图：开发生命周期总览](assets/diagrams/png/spec-01-lifecycle-overview.png)

### 1.1 阶段产出物清单

| 阶段 | 产出物 | 格式 |
|------|--------|------|
| 需求分析 | 用户场景表、触发/不触发边界 | Markdown |
| 意图建模 | 意图分类树、路由决策表 | JSON / Markdown |
| 架构设计 | 分层架构图、子代理职责矩阵、数据流图 | Markdown + ASCII 图 |
| 实现编码 | SKILL.md + agents/ + scripts/ + references/ | 技能目录结构 |
| 单元验证 | quick_validate 通过、单子代理测试 | 脚本输出 |
| 集成评估 | benchmark.json + feedback.json | JSON |
| 描述优化 | 触发评估集 + best_description | JSON |
| 发布 | .skill 包 | ZIP |

---

## 2. 需求分析与意图建模

### 2.1 用户场景矩阵

为每个目标用户角色建立场景矩阵，明确**谁**在**什么情境下**提出**什么请求**，期望**什么结果**。

**示例：network-diag 场景矩阵**

| 角色 | 场景 | 典型提示词 | 期望输出 |
|------|------|-----------|----------|
| 网络运维工程师 | 交换机端口故障排查 | "帮我看下核心交换机 sw-core-01 的 Gi0/1 口为什么频繁 flap" | 端口状态、错误计数、日志分析、根因报告 |
| NOC 值班人员 | 设备不可达告警 | "192.168.1.1 ping 不通了，之前好好的" | 连通性测试、路由追踪、ARP/MAC 检查、恢复建议 |
| 安全工程师 | 防火墙策略审计 | "检查 fw-edge-01 上是否有放行 any-any 的策略" | 策略列表、风险评估、整改建议 |
| 网络架构师 | 容量规划 | "拉一下所有核心设备最近 7 天的接口利用率" | 批量数据采集、趋势图、瓶颈分析 |

### 2.2 意图分类树

将用户意图组织为树形结构，叶子节点对应具体的执行路径。

```
network-diag
├── 故障诊断 (troubleshoot)
│   ├── 连通性故障 (connectivity)
│   │   ├── ping/traceroute 不通
│   │   ├── 间歇性丢包
│   │   └── 延迟异常
│   ├── 接口故障 (interface)
│   │   ├── 端口 down/flapping
│   │   ├── 错误计数异常
│   │   └── 速率/双工不匹配
│   └── 协议故障 (protocol)
│       ├── OSPF/BGP 邻居丢失
│       ├── STP 拓扑变更
│       └── VLAN/trunk 问题
├── 配置审计 (audit)
│   ├── 安全策略审计
│   ├── 合规性检查
│   └── 配置一致性比对
├── 性能监控 (monitor)
│   ├── 接口利用率
│   ├── CPU/内存使用率
│   └── 流量 Top-N 分析
└── 批量运维 (batch)
    ├── 批量信息采集
    ├── 批量配置变更
    └── 固件版本检查
```

```mermaid
flowchart TD
  ROOT[network-diag] --> T[故障诊断 troubleshoot]
  ROOT --> A[配置审计 audit]
  ROOT --> M[性能监控 monitor]
  ROOT --> B[批量运维 batch]
  T --> T1[连通性故障]
  T --> T2[接口故障]
  T --> T3[协议故障]
```

![drawio-结构图：意图分类树](assets/diagrams/png/spec-02-intent-classification-tree.png)

### 2.3 意图-工具路由决策表

每个叶子意图需要映射到具体的工具链和子代理。

```json
{
  "intent_routes": [
    {
      "intent": "connectivity.ping_unreachable",
      "required_info": ["target_ip", "source_device"],
      "tool_chain": [
        {"agent": "cli-tools", "action": "ping_test", "priority": 1},
        {"agent": "cli-tools", "action": "traceroute", "priority": 2},
        {"agent": "cli-tools", "action": "arp_check", "priority": 3},
        {"agent": "rest-api-tools", "action": "get_interface_status", "priority": 3},
        {"agent": "cli-tools", "action": "route_table_check", "priority": 4}
      ],
      "escalation": "如果前 3 步无法定位，检查物理层（光功率、线缆）",
      "timeout_seconds": 120,
      "max_retries": 2
    },
    {
      "intent": "interface.port_flapping",
      "required_info": ["device_name", "interface_id"],
      "tool_chain": [
        {"agent": "cli-tools", "action": "show_interface", "priority": 1},
        {"agent": "cli-tools", "action": "show_log_interface", "priority": 1},
        {"agent": "rest-api-tools", "action": "get_interface_counters", "priority": 2},
        {"agent": "gui-tools", "action": "interface_traffic_graph", "priority": 3}
      ],
      "escalation": "如果是光口，检查光功率；如果是电口，建议换线或换端口",
      "timeout_seconds": 90
    }
  ]
}
```

---

## 3. Skill 架构设计

### 3.1 分层架构原则

复杂 Skill 采用**三层架构**：编排层、代理层、工具层。

```
┌─────────────────────────────────────────────────────────────────┐
│                      编排层 (Orchestrator)                       │
│                        SKILL.md 主文件                           │
│                                                                 │
│  职责：意图识别 → 计划生成 → 子代理调度 → 结果聚合 → 报告输出     │
└─────────────┬──────────────────┬──────────────────┬─────────────┘
              │                  │                  │
              ▼                  ▼                  ▼
┌─────────────────┐ ┌─────────────────┐ ┌─────────────────────────┐
│  CLI 工具代理    │ │ REST API 工具代理│ │     GUI 工具代理         │
│ agents/cli.md   │ │ agents/api.md   │ │   agents/gui.md         │
│                 │ │                 │ │                         │
│ SSH 命令执行     │ │ REST 接口调用    │ │ 可视化图表生成            │
│ 配置解析        │ │ 批量数据采集     │ │ 拓扑图渲染               │
│ 日志分析        │ │ 告警查询        │ │ 报告排版                 │
└────────┬────────┘ └────────┬────────┘ └────────────┬────────────┘
         │                   │                       │
         ▼                   ▼                       ▼
┌─────────────────────────────────────────────────────────────────┐
│                       工具层 (Tools)                             │
│                                                                 │
│  scripts/ssh_executor.py    scripts/api_client.py               │
│  scripts/config_parser.py   scripts/chart_generator.py          │
│  scripts/log_analyzer.py    scripts/topology_renderer.py        │
└─────────────────────────────────────────────────────────────────┘
```

```mermaid
flowchart TD
  O[编排层 Orchestrator<br/>SKILL.md] --> C[CLI 工具代理]
  O --> R[REST API 工具代理]
  O --> G[GUI 工具代理]
  C --> T[工具层 scripts/*.py]
  R --> T
  G --> T
```

![drawio-架构图：三层架构](assets/diagrams/png/spec-03-three-layer-architecture.png)

### 3.2 目录结构规范

```
network-diag/
├── SKILL.md                          # 编排层：意图路由 + 执行计划 + 结果聚合
├── agents/                           # 代理层：子代理指令
│   ├── cli-tools.md                  # CLI 工具代理（SSH 命令、配置解析）
│   ├── rest-api-tools.md             # REST API 代理（设备 API、监控平台 API）
│   ├── gui-tools.md                  # GUI 工具代理（图表、拓扑、报告）
│   └── analyzer.md                   # 分析代理（根因分析、关联分析）
├── scripts/                          # 工具层：确定性可执行脚本
│   ├── ssh_executor.py               # SSH 连接与命令执行
│   ├── api_client.py                 # REST API 封装
│   ├── config_parser.py              # 设备配置解析器（支持多厂商）
│   ├── log_analyzer.py               # 日志模式匹配与分析
│   ├── chart_generator.py            # 数据可视化图表生成
│   └── topology_renderer.py          # 网络拓扑图渲染
├── references/                       # 参考文档
│   ├── vendor_commands.md            # 各厂商 CLI 命令速查（Cisco/Huawei/Juniper）
│   ├── common_failures.md            # 常见故障模式与诊断步骤
│   ├── api_endpoints.md              # REST API 端点文档
│   └── severity_matrix.md            # 告警严重级别定义
├── assets/                           # 静态资源
│   ├── report_template.html          # 诊断报告 HTML 模板
│   └── topology_icons/               # 设备图标
└── evals/                            # 评估用例
    ├── evals.json
    └── files/                        # 测试用的模拟设备输出
        ├── show_interface_sample.txt
        └── bgp_summary_sample.txt
```

### 3.3 渐进式披露设计

#### 规则：SKILL.md 正文只包含编排逻辑，不包含具体执行细节

```markdown
# SKILL.md 正文结构示例

## 意图识别
（简要的路由逻辑，20-30 行）

## 执行计划模板
（针对每类意图的计划骨架，50-80 行）

## 子代理调度
（何时使用哪个子代理，调度规则，30-50 行）

## 结果聚合与输出
（如何合并多个子代理的结果，格式化报告，30-50 行）

## 参考文件索引
（何时读取哪个参考文件的清晰指引，10-20 行）
```

**总计约 150-230 行**，远低于 500 行上限。具体的命令参考、API 文档、故障模式库等放在 `references/` 中按需加载。

---

## 4. 意图识别与触发策略

### 4.1 Description 编写规范

Description 是技能触发的唯一决策依据。编写时遵循以下规则：

#### 规则 R-TRIG-1：覆盖性优先于精确性

Claude 存在"触发不足"倾向。Description 应主动列举触发场景，包括用户不会使用专业术语的情况。

```yaml
# 差的写法
description: 网络设备故障诊断工具。

# 好的写法
description: >
  诊断和排查网络设备故障，包括交换机、路由器、防火墙的连通性问题、
  接口故障、协议异常、性能瓶颈。当用户提到 ping 不通、网络断了、
  端口 down、丢包、延迟高、路由震荡、BGP/OSPF 邻居丢失、
  防火墙策略审计、设备配置检查、接口利用率、流量分析时使用此技能。
  即使用户只说"网不通了"或"这台设备有问题"也应触发。
```

#### 规则 R-TRIG-2：正向和负向触发边界

在 Description 中说明**不应**触发的场景，减少误触发。

```yaml
description: >
  ...（正向触发语句）...
  不要在用户讨论应用层问题（如 HTTP 502、数据库连接超时）时触发，
  除非他们明确怀疑是网络层原因。
```

#### 规则 R-TRIG-3：关键词密度控制

Description 限制在 1024 字符以内。用高区分度的关键词替代泛化描述。

```
高区分度：ping、traceroute、端口 flapping、BGP 邻居、OSPF area、ACL 策略
低区分度：问题、检查、分析、看一下（这些几乎所有 Skill 都匹配）
```

### 4.2 SKILL.md 内的意图精分

Description 决定是否触发，SKILL.md 正文决定触发后如何路由。

```markdown
## 意图识别

分析用户请求，归类到以下意图之一：

### 快速判定规则
- 提到 IP 地址 + "不通/不可达/超时" → `connectivity`
- 提到接口名（Gi/Te/Eth）+ "down/错误/flap" → `interface`
- 提到协议名（OSPF/BGP/STP）+ "邻居/丢失/震荡" → `protocol`
- 提到"策略/ACL/规则" + "审计/检查/合规" → `audit`
- 提到"利用率/带宽/流量/TopN" → `monitor`
- 提到"批量/所有设备/全网" → `batch`

### 信息补全
识别意图后，检查是否有足够信息执行。缺失时主动询问：

| 意图类别 | 必需信息 | 询问方式 |
|---------|---------|---------|
| connectivity | 目标 IP/主机名 | "请告诉我不可达设备的 IP 地址或主机名" |
| interface | 设备名 + 接口 ID | "请提供设备名称和接口编号，如 sw-core-01 的 Gi0/1" |
| audit | 设备名 + 审计范围 | "需要审计哪台设备？检查所有策略还是特定区域？" |
| batch | 设备范围 + 采集项 | "请提供设备清单或 IP 范围，以及需要采集的信息" |
```

### 4.3 意图歧义消解

当用户请求跨越多个意图或表述模糊时：

```markdown
### 歧义处理

**规则 A-1：多意图请求拆解**
用户说："看看 sw-core-01 是不是有问题，Gi0/1 总是丢包，顺便拉一下最近的流量"
→ 拆解为：interface.error_count + connectivity.packet_loss + monitor.traffic_stats
→ 制定包含三步的执行计划，按依赖关系排序

**规则 A-2：模糊请求的默认路径**
用户说："这台设备有问题"
→ 无法确定具体意图时，执行快速健康检查（接口摘要 + CPU/MEM + 最近日志）
→ 基于初步结果缩小范围后再深入诊断

**规则 A-3：确认而非假设**
当用户请求可以合理解读为两种不同操作时（如"检查防火墙"可以是审计策略或排查故障），
简要说明两种理解并让用户确认，而不是自行假设。但如果上下文明确，不要过度确认。
```

---

## 5. 高层计划生成

### 5.1 计划模板结构

每次执行前生成结构化计划，计划即是与用户的沟通契约。

```markdown
## 执行计划模板

针对已识别的意图，生成如下结构的计划：

### 计划格式
```
诊断计划：[一句话摘要]
──────────────────
目标设备：[设备名/IP]
问题描述：[用户原始描述]
诊断路径：[意图分类]

步骤：
1. [步骤描述] → [使用的子代理/工具] → [预期产出]
2. [步骤描述] → [使用的子代理/工具] → [预期产出]
   ↳ 如果 [条件]，则 [替代步骤]
3. [步骤描述] → [使用的子代理/工具] → [预期产出]

预计耗时：[估算]
需要用户提供：[缺失信息列表，如有]
```
```

### 5.2 计划生成示例

**用户输入**：`"sw-core-01 的 Gi0/1 口频繁 flap，帮我看看"`

**生成的计划**：

```
诊断计划：sw-core-01 Gi0/1 端口频繁 Flapping 排查
──────────────────
目标设备：sw-core-01
问题描述：Gi0/1 接口频繁上下震荡
诊断路径：interface.port_flapping

步骤：
1. 采集接口状态 → [cli-tools] show interface Gi0/1 → 当前状态、错误计数、最后变更时间
2. 采集接口日志 → [cli-tools] show log | include Gi0/1 → flap 频率、时间模式
3. 查询接口计数器趋势 → [rest-api-tools] GET /interfaces/counters → 历史错误率
   ├── 如果 CRC 错误递增 → 怀疑物理层，检查光功率/线缆
   └── 如果 input errors 为 0 → 怀疑对端问题，检查对端设备
4. 生成流量趋势图 → [gui-tools] 绘制近 24h 接口利用率 → 可视化图表
5. 关联分析 → [analyzer] 综合以上数据 → 根因判定 + 建议

预计耗时：约 60 秒
需要用户提供：无（信息充分）
```

### 5.3 计划调整规则

```markdown
### 动态计划调整

**规则 P-1：步骤结果驱动分支**
每个步骤完成后评估结果。如果结果改变了后续步骤的必要性，动态调整计划。
示例：步骤 1 发现接口 administratively down → 跳过后续诊断，直接报告"接口被管理员关闭"。

**规则 P-2：失败步骤的降级**
某个步骤失败（如 SSH 超时）时，不终止整个计划：
- 记录失败原因
- 尝试替代路径（如 SSH 不通则尝试 REST API）
- 用已有数据继续后续步骤
- 在最终报告中标注数据缺失

**规则 P-3：用户可见的计划变更**
如果动态调整导致计划显著偏离原始版本，告知用户：
"原计划第 3 步通过 API 查询历史数据，但 API 返回超时。我改为分析 CLI 采集的当前快照数据，
历史趋势信息将缺失。"
```

---

## 6. 子代理协调与编排

### 6.1 子代理职责定义规范

每个子代理的 `agents/*.md` 文件须包含以下部分：

```markdown
# [代理名称]

## 角色
一句话描述此代理的职责边界。

## 输入
- 明确列出此代理期望接收的所有参数
- 标注哪些是必需的、哪些是可选的

## 能力边界
- 此代理能做什么（正向清单）
- 此代理不做什么（负向清单）— 避免职责越界

## 执行流程
1. 步骤化的执行逻辑
2. 每步说明输入/输出和判断条件

## 输出格式
- 精确的 JSON 结构定义
- 字段含义和取值范围

## 错误处理
- 可能遇到的错误类型
- 每种错误的处理方式（重试/降级/上报）
```

### 6.2 子代理定义示例：CLI 工具代理

```markdown
# CLI 工具代理

## 角色
通过 SSH 连接网络设备执行 CLI 命令，采集配置和运行状态数据。

## 输入
- **device** (必需): 设备连接信息 {host, username, auth_method}
- **commands** (必需): 要执行的命令列表 [{command, parse_as}]
- **timeout** (可选): 单命令超时秒数，默认 30

## 能力边界
能做：
- 执行 show/display 类只读命令
- 解析已知格式的命令输出（参考 references/vendor_commands.md）
- 对比两次采集的配置差异

不做：
- 执行配置变更命令（write/configure/commit），除非编排层明确授权
- 猜测或构造未经验证的命令
- 直接向用户输出原始设备回显（需结构化后返回编排层）

## 执行流程
1. 读取 references/vendor_commands.md 中对应厂商的命令格式
2. 通过 scripts/ssh_executor.py 建立 SSH 连接
3. 逐条执行命令，每条命令独立捕获输出
4. 调用 scripts/config_parser.py 解析原始输出为结构化数据
5. 返回结构化结果

## 输出格式
{
  "device": "sw-core-01",
  "timestamp": "2026-03-20T10:30:00Z",
  "results": [
    {
      "command": "show interface Gi0/1",
      "raw_output": "...(原始文本)...",
      "parsed": {
        "status": "up/up",
        "speed": "1000Mbps",
        "input_errors": 142,
        "output_errors": 0,
        "crc_errors": 89,
        "last_flap": "2026-03-20T09:15:33Z"
      },
      "parse_confidence": "high"
    }
  ],
  "errors": []
}

## 错误处理
- SSH 连接失败 → 返回 {"error": "ssh_connect_failed", "detail": "..."}，编排层决定是否重试或降级到 API
- 命令执行超时 → 记录已执行的命令结果，标记超时命令
- 解析失败 → 返回 raw_output + {"parse_confidence": "failed"}，由编排层判断是否可用
```

### 6.3 编排模式

#### 模式一：顺序编排（依赖链）

后续步骤依赖前序步骤的结果。

```markdown
### 顺序编排示例：连通性故障诊断

步骤间有数据依赖时，严格按序执行：

1. [cli-tools] ping 目标 → 获取丢包率
   │
   ├── 丢包率 = 0% → 问题已恢复，采集当前状态作为参考后结束
   └── 丢包率 > 0%
       │
       2. [cli-tools] traceroute → 定位断点跳数
          │
          3. [cli-tools] 检查断点设备的接口 + 路由表
             │
             4. [analyzer] 综合所有数据 → 根因报告
```

```mermaid
flowchart TD
  A[ping 目标] --> B{丢包率}
  B -->|= 0%| C[问题已恢复，结束]
  B -->|> 0%| D[traceroute]
  D --> E[检查断点设备接口+路由表]
  E --> F[analyzer 根因报告]
```

![drawio-流程图：顺序编排](assets/diagrams/png/spec-04-sequential-orchestration.png)

#### 模式二：并行编排（无依赖）

多个数据采集任务互不依赖时并行执行。

```markdown
### 并行编排示例：设备健康检查

以下数据采集互不依赖，同时启动：

并行启动:
├── [cli-tools] 子代理 A: 采集接口摘要 (show ip interface brief)
├── [cli-tools] 子代理 B: 采集 CPU/内存 (show processes cpu / show memory)
├── [rest-api-tools] 子代理 C: 查询最近 1 小时告警
└── [rest-api-tools] 子代理 D: 查询接口流量 Top-10

全部完成后:
└── [analyzer] 综合分析 → 健康报告
```

```mermaid
flowchart TD
  P[并行启动] --> A[子代理A: 接口摘要]
  P --> B[子代理B: CPU/内存]
  P --> C[子代理C: 最近告警]
  P --> D[子代理D: 流量Top-10]
  A --> Z[analyzer 综合分析]
  B --> Z
  C --> Z
  D --> Z
```

![drawio-流程图：并行编排](assets/diagrams/png/spec-05-parallel-orchestration.png)

**SKILL.md 中的编排指令写法**：

```markdown
## 并行采集规则

当需要从同一设备采集多种独立数据时，在同一轮次中启动多个子代理。
每个子代理负责一个数据维度，互不依赖。

子代理 prompt 模板：
"""
你是 [代理角色]，执行以下任务：
- 目标设备：{device}
- 要执行的操作：{action}
- 将结果保存到：{output_path}
- 读取 agents/{agent}.md 了解你的详细职责
"""

所有子代理完成后，读取所有输出，交给 analyzer 做关联分析。
```

#### 模式三：扇出-汇聚（批量操作）

同一操作需要在多台设备上执行。

```markdown
### 扇出-汇聚示例：批量信息采集

用户请求对 10 台设备批量采集版本信息：

扇出阶段:
├── [cli-tools] 子代理 1: 设备 A → show version
├── [cli-tools] 子代理 2: 设备 B → show version
├── ...
└── [cli-tools] 子代理 10: 设备 J → show version

汇聚阶段:
└── 编排层读取所有结果 → 生成对比表格 → 标记版本不一致的设备

汇聚时的异常处理：
- 部分设备采集失败 → 在结果中标注"采集失败"，不阻塞其他设备
- 超过 50% 设备失败 → 告警用户可能存在网络大面积问题
```

```mermaid
flowchart TD
  A[用户请求: 10台设备版本采集] --> B1[设备A show version]
  A --> B2[设备B show version]
  A --> BN[设备... show version]
  A --> BJ[设备J show version]
  B1 --> C[编排层汇聚]
  B2 --> C
  BN --> C
  BJ --> C
  C --> D[对比表格 + 标记不一致设备]
```

![drawio-流程图：扇出-汇聚](assets/diagrams/png/spec-06-fanout-merge.png)

### 6.4 子代理间通信规范

子代理之间**不直接通信**。所有数据流经编排层。

```
  ┌─────────┐                         ┌─────────┐
  │ CLI 代理 │ ──→ 结构化结果 ──→ ┌──→ │ 分析代理 │
  └─────────┘                    │    └─────────┘
                            编排层│
  ┌─────────┐                    │    ┌─────────┐
  │ API 代理 │ ──→ 结构化结果 ──→ └──→ │ GUI 代理 │
  └─────────┘                         └─────────┘
```

```mermaid
flowchart LR
  C[CLI 代理] -->|结构化结果| O[编排层]
  A[API 代理] -->|结构化结果| O
  O --> N[分析代理]
  O --> G[GUI 代理]
```

![drawio-架构图：子代理通信](assets/diagrams/png/spec-07-agent-collaboration-architecture.png)

**禁止**：子代理直接读取其他子代理的输出文件。
**原因**：编排层需要对中间结果做验证、过滤、格式转换后再传递。

---

## 7. 工具调用规范

### 7.1 脚本设计原则

#### 规则 T-1：确定性操作封装为脚本

凡是不需要 LLM 判断的操作都应封装为脚本，而非依赖子代理"临场发挥"。

```
适合脚本化：
✅ SSH 连接与命令执行（固定流程）
✅ JSON/XML API 请求（固定协议）
✅ 命令输出解析（正则匹配）
✅ 图表生成（固定模板 + 数据）
✅ 报告渲染（模板填充）

适合子代理：
✅ 意图理解和歧义消解
✅ 结果分析和根因推理
✅ 决策分支选择
✅ 非结构化文本理解
✅ 向用户解释和沟通
```

#### 规则 T-2：脚本接口标准化

所有脚本使用统一的输入/输出约定：

```python
#!/usr/bin/env python3
"""脚本描述（一句话）。

用法：python -m scripts.ssh_executor --host 192.168.1.1 --commands commands.json
"""
import argparse
import json
import sys


def main():
    parser = argparse.ArgumentParser(description="...")
    parser.add_argument("--host", required=True, help="目标设备 IP 或主机名")
    parser.add_argument("--commands", required=True, help="命令列表 JSON 文件路径")
    parser.add_argument("--output", default="-", help="输出文件路径，默认 stdout")
    parser.add_argument("--timeout", type=int, default=30, help="单命令超时秒数")
    args = parser.parse_args()

    # 执行逻辑...
    result = execute_commands(args)

    # 统一输出格式
    output = json.dumps(result, indent=2, ensure_ascii=False)
    if args.output == "-":
        print(output)
    else:
        Path(args.output).write_text(output)


if __name__ == "__main__":
    main()
```

#### 规则 T-3：脚本错误不静默

脚本通过退出码和结构化错误信息报告问题：

```python
# 成功：exit code 0，stdout 输出 JSON 结果
# 失败：exit code 非 0，stderr 输出错误 JSON

def handle_error(error_type: str, detail: str, recoverable: bool = False):
    """标准化错误输出。"""
    error = {
        "error": error_type,
        "detail": detail,
        "recoverable": recoverable,
        "timestamp": datetime.now().isoformat()
    }
    print(json.dumps(error), file=sys.stderr)
    sys.exit(0 if recoverable else 1)

# 使用示例
handle_error(
    error_type="ssh_auth_failed",
    detail="Authentication failed for user admin@192.168.1.1",
    recoverable=False  # 编排层不应重试相同凭证
)

handle_error(
    error_type="command_timeout",
    detail="Command 'show tech-support' exceeded 30s timeout",
    recoverable=True  # 可以重试或跳过此命令
)
```

### 7.2 工具选择决策矩阵

当同一操作有多种工具可选时，在 SKILL.md 中明确选择规则：

```markdown
## 工具选择规则

### 数据采集方式选择
| 条件 | 首选工具 | 回退工具 | 原因 |
|------|---------|---------|------|
| 设备支持 REST API | rest-api-tools | cli-tools | API 返回结构化数据，无需解析 |
| 需要实时 CLI 交互 | cli-tools | — | API 不支持交互式诊断命令 |
| 批量采集 > 5 台设备 | rest-api-tools | cli-tools (并行) | API 批量效率更高 |
| 需要配置变更（已授权）| cli-tools | — | 配置变更必须通过 CLI 留审计日志 |

### 可视化方式选择
| 数据类型 | 工具 | 输出格式 |
|---------|------|---------|
| 时序数据（流量、CPU） | scripts/chart_generator.py | PNG/SVG 图表 |
| 拓扑关系 | scripts/topology_renderer.py | SVG 拓扑图 |
| 表格数据 | 编排层直接格式化 | Markdown 表格 |
| 诊断报告 | assets/report_template.html | HTML 报告 |
```

---

## 8. 异步执行、通知与同步

### 8.1 异步模式

对于耗时操作（批量采集、大规模扫描），使用异步执行模式：

```markdown
## 异步执行规则

### 何时使用异步
- 单个子代理预计耗时 > 30 秒
- 需要同时对 > 3 台设备操作
- 需要等待外部系统响应（API 调用、审批流）

### 异步执行流程

1. 向用户确认计划并说明预计耗时
2. 启动后台任务
3. 立即回复用户："任务已启动，我会在完成后通知你。
   预计耗时约 X 分钟。期间你可以继续其他操作。"
4. 任务完成后汇总结果呈现给用户
```

### 8.2 进度通知

```markdown
### 进度反馈规则

**规则 N-1：里程碑通知**
在每个关键步骤完成时简要通知用户：
- "✓ 步骤 1/4 完成：已采集 sw-core-01 接口状态"
- "✓ 步骤 2/4 完成：日志分析发现 12 次 flap 事件"
- "... 步骤 3/4 进行中：正在查询历史计数器数据"

**规则 N-2：异常即时通知**
不等到最终报告才报告问题：
- "⚠ 步骤 3 异常：API 返回 503，将改用 CLI 采集历史数据"
- "⚠ 设备 rtr-02 SSH 连接失败，跳过此设备继续其他设备"

**规则 N-3：不打扰原则**
并行执行多个子代理时，不逐个报告每个子代理的状态。
汇总为："5 台设备中已完成 3 台，2 台进行中..."
```

### 8.3 同步屏障

当后续步骤依赖前序步骤的全部结果时，使用同步屏障：

```markdown
### 同步屏障规则

**屏障点定义**：所有并行子代理完成后才能进入下一阶段。

并行阶段（数据采集）：
├── 子代理 A: 采集接口数据      [完成]
├── 子代理 B: 采集 CPU/内存     [完成]
├── 子代理 C: 查询告警          [完成]
└── 子代理 D: 查询流量          [超时]
    │
    ▼ 同步屏障
    │
    判定：3/4 完成，子代理 D 超时
    策略：用已有的 3 份数据继续分析，在报告中注明流量数据缺失
    │
    ▼
串行阶段（分析）：
└── [analyzer] 综合分析

**超时容忍规则**：
- 采集阶段：单个子代理超时不阻塞，记录缺失后继续
- 分析阶段：不设超时，等待完成
- 全局超时：整个诊断流程不超过 5 分钟，超时后用已有数据生成初步报告
```

```mermaid
flowchart TD
  P[并行采集阶段] --> A[子代理A 完成]
  P --> B[子代理B 完成]
  P --> C[子代理C 完成]
  P --> D[子代理D 超时]
  A --> S[同步屏障]
  B --> S
  C --> S
  D --> S
  S --> J[判定: 3/4 完成，继续分析并标注缺失]
  J --> Z[串行分析阶段 analyzer]
```

![drawio-流程图：同步屏障](assets/diagrams/png/spec-08-sync-barrier-flow.png)

### 8.4 并发控制

```markdown
### 并发限制

**规则 C-1：设备并发上限**
对同一台设备同时不超过 2 个 SSH 连接（避免触发安全策略）。
对同一 API 端点同时不超过 5 个并发请求。

**规则 C-2：全局子代理并发**
同时运行的子代理不超过 8 个。
超过时排队等待，优先级：数据采集 > 分析 > 可视化。

**规则 C-3：幂等性要求**
所有只读操作（show 命令、GET 请求）可安全重试。
写操作（配置变更）不可重试，失败后上报编排层。
```

---

## 9. 准确性保障

### 9.1 数据验证规则

```markdown
## 数据准确性

### 规则 ACC-1：交叉验证
对关键诊断数据，通过多个来源交叉验证：

示例 - 验证接口状态：
1. CLI: show interface Gi0/1 → status = "up/up"
2. API: GET /interfaces/Gi0_1 → operStatus = "up"
3. 如果两者矛盾 → 标记为"状态不一致，需人工确认"

### 规则 ACC-2：时间戳校验
所有采集数据必须附带时间戳。跨设备数据对比时检查时间偏差：
- 偏差 < 30 秒：直接对比
- 偏差 30 秒 ~ 5 分钟：标注时间差异
- 偏差 > 5 分钟：不做直接对比，分别呈现

### 规则 ACC-3：解析可信度标注
CLI 输出解析结果附带可信度标签：
- "high": 使用已验证的正则模式解析成功
- "medium": 解析成功但格式与预期略有差异
- "low": 部分字段解析失败，依赖启发式提取
- "failed": 解析完全失败，仅返回原始文本

编排层只对 high/medium 可信度的数据做自动分析，
low/failed 的数据呈现给用户并建议人工确认。
```

### 9.2 推理准确性

```markdown
### 规则 ACC-4：因果推理必须有证据链
不能凭单一数据点就下结论。诊断结论必须有完整的证据链。

错误示例：
"CRC 错误数为 89，因此是光模块故障。" ← 缺乏因果论证

正确示例：
"CRC 错误在最近 1 小时增加了 89 个（之前为 0），同时：
 - 光功率接收值为 -18.5 dBm（阈值为 -14 dBm，已低于安全范围）
 - 对端设备同接口 CRC 错误同步增长
 → 判断：光链路质量劣化导致 CRC 错误递增
 → 建议：检查光模块/光纤物理状态，必要时更换"

### 规则 ACC-5：不确定性必须标注
当证据不充分时，使用分级置信度表达：

- 确定（有充分证据）："根因为 OSPF 邻居被对端主动 reset（日志明确记录）"
- 高度可能（证据充分但非直接）："很可能是 MTU 不匹配导致，因为 ping 大包丢失但小包正常"
- 可能（有间接证据）："可能与最近的配置变更有关（变更窗口与故障时间吻合），建议确认"
- 无法确定："现有数据无法定位根因，建议 [进一步操作]"
```

### 9.3 幻觉防护

```markdown
### 规则 ACC-6：禁止编造设备输出
- 所有设备数据必须来自实际执行的命令或 API 调用
- 不得基于"常见情况"推测设备当前状态
- 如果某项数据未采集，标注"未采集"而非填充推测值

### 规则 ACC-7：厂商命令验证
执行 CLI 命令前，确认命令格式与目标设备厂商/版本匹配：
- 读取 references/vendor_commands.md 中对应厂商的命令参考
- 不确定的命令不执行，向用户确认后再执行
- 厂商类型不明时先执行 show version 判定
```

---

## 10. 安全性规范

### 10.1 权限控制

```markdown
## 安全规则

### 规则 SEC-1：最小权限原则
- 默认只执行只读操作（show/display/get）
- 配置变更（configure/set/delete）需要用户在当前会话中明确授权
- 授权范围精确到操作类型 + 目标设备，不接受笼统的"随便改"

### 规则 SEC-2：操作分级

| 安全级别 | 操作类型 | 要求 |
|---------|---------|------|
| L1 只读 | show, display, get, ping | 无需额外授权 |
| L2 诊断 | debug, packet-capture, test | 需告知用户可能的性能影响 |
| L3 配置 | configure, set, no/undo | 需用户逐条确认命令 |
| L4 关键 | reload, write erase, firmware upgrade | 需用户二次确认 + 回退方案 |

### 规则 SEC-3：变更前快照
执行任何 L3/L4 操作前：
1. 采集当前配置快照保存到工作区
2. 向用户展示即将执行的具体命令
3. 明确说明回退方法
4. 获得用户确认后才执行
```

### 10.2 凭证安全

```markdown
### 规则 SEC-4：凭证处理
- 不在 SKILL.md、agents/*.md 或任何文本文件中存储凭证
- 凭证通过环境变量或用户实时提供
- 在日志和输出中脱敏（替换为 ***）
- 子代理的 prompt 中不传递明文密码

### 规则 SEC-5：凭证传递方式
```python
# 正确：通过环境变量
import os
password = os.environ.get("DEVICE_PASSWORD")

# 正确：通过交互式输入
password = input("请输入设备密码：")  # 仅在脚本中

# 错误：硬编码或明文传递
password = "admin123"  # 绝对禁止
```

### 10.3 输出安全

```markdown
### 规则 SEC-6：敏感信息过滤
诊断报告中自动脱敏以下内容：
- 密码字段（password, secret, key）
- SNMP community string
- API token / Bearer token
- 证书私钥

脱敏方式：替换为 "***REDACTED***"

### 规则 SEC-7：安全告警
在诊断过程中发现以下安全风险时主动告警用户：
- 设备使用默认密码
- 发现 any-any permit 策略
- 管理接口暴露在公网
- SNMP 使用 v1/v2c（无加密）
- 发现异常登录记录
```

---

## 11. 性能优化

### 11.1 上下文窗口管理

```markdown
## 性能规则

### 规则 PERF-1：渐进加载
不预加载所有参考文件。按需加载：

SKILL.md 启动时读取：无（正文已在上下文中）
意图识别后读取：references/common_failures.md 中对应章节
子代理启动时读取：对应的 agents/*.md
CLI 命令执行前读取：references/vendor_commands.md 中对应厂商章节

### 规则 PERF-2：大文件分段读取
对于 > 300 行的参考文件，读取目录后只加载相关章节。

示例：vendor_commands.md 结构
```
## 目录
- Cisco IOS/IOS-XE ... 第 10 行
- Cisco NX-OS ... 第 120 行
- Huawei VRP ... 第 230 行
- Juniper Junos ... 第 340 行
```
如果设备是华为，只读取第 230-339 行。

### 规则 PERF-3：原始输出不进上下文
设备命令的原始输出（可能数百行）不应完整传入后续步骤的 prompt。
由脚本解析为结构化摘要后，只传递摘要。

反例（消耗大量 Token）：
"以下是 show tech-support 的完整输出：[2000 行文本]，请分析..."

正例（高效）：
"接口 Gi0/1 状态摘要：
 - Status: up/up, Speed: 1G
 - Input errors: 142 (CRC: 89, frame: 12, overrun: 0)
 - Last flap: 2026-03-20T09:15:33Z
请基于以上摘要分析根因。"
```

### 11.2 并行化策略

```markdown
### 规则 PERF-4：最大化并行
识别无依赖的步骤并同时执行。

常见可并行场景：
- 对同一设备采集不同维度的数据（接口 + CPU + 日志）
- 对不同设备采集相同数据
- 数据采集与断言起草同时进行

不可并行场景：
- 前序结果决定后续命令（如先 traceroute 定位断点再检查断点设备）
- 分析步骤依赖所有采集数据

### 规则 PERF-5：提前终止
当早期步骤已能确定结论时，取消不必要的后续步骤。

示例：
步骤 1 发现接口 administratively down
→ 直接生成结论"接口被手动关闭"
→ 取消步骤 2-5（无需再查错误计数、流量趋势等）
→ 节省约 50 秒执行时间
```

### 11.3 缓存策略

```markdown
### 规则 PERF-6：会话内数据复用
同一诊断会话中，已采集的数据可被后续步骤复用：

- 用户先问"sw-core-01 的 Gi0/1 状态"→ 采集了 show interface
- 用户接着问"那 CRC 错误趋势呢"→ 复用已有的 show interface 数据，仅补充查询历史数据

判断复用条件：
1. 数据采集时间 < 5 分钟前
2. 目标设备和命令相同
3. 不涉及实时变化的计数器（如果是实时值则重新采集）

### 规则 PERF-7：脚本输出缓存
脚本执行结果保存到工作区文件中，避免重复执行。

文件命名：{workspace}/cache/{device}_{command_hash}_{timestamp}.json
过期策略：会话内不过期，跨会话不复用
```

---

## 12. 复杂多层次 Skill 架构

### 12.1 架构层次模型

对于企业级复杂 Skill，推荐四层架构：

```
┌─────────────────────────────────────────────────────────────────────────┐
│                         表示层 (Presentation)                           │
│    职责：用户交互、进度展示、报告输出                                      │
│    实现：SKILL.md 中的沟通规则 + assets/report_template.html             │
└──────────────────────────────────┬──────────────────────────────────────┘
                                   │
┌──────────────────────────────────▼──────────────────────────────────────┐
│                         编排层 (Orchestration)                          │
│    职责：意图路由、计划生成、子代理调度、结果聚合、异常处理                   │
│    实现：SKILL.md 核心逻辑                                               │
└───────┬──────────────────┬──────────────────┬──────────────────────────┘
        │                  │                  │
┌───────▼───────┐  ┌───────▼───────┐  ┌──────▼────────┐
│   领域代理层   │  │   领域代理层   │  │   领域代理层   │
│  (Domain)     │  │  (Domain)     │  │  (Domain)     │
│               │  │               │  │               │
│ cli-tools.md  │  │ api-tools.md  │  │ gui-tools.md  │
│ 协议诊断代理  │  │ 监控集成代理   │  │ 报告生成代理   │
│ 配置审计代理  │  │ CMDB 查询代理  │  │ 拓扑绘制代理   │
└───────┬───────┘  └───────┬───────┘  └───────┬───────┘
        │                  │                  │
┌───────▼──────────────────▼──────────────────▼──────────────────────────┐
│                         工具层 (Tools)                                  │
│    职责：确定性操作执行                                                   │
│    实现：scripts/*.py                                                   │
│                                                                        │
│  ssh_executor.py  api_client.py  config_parser.py  chart_generator.py  │
│  log_analyzer.py  topology_renderer.py  report_builder.py              │
└────────────────────────────────────────────────────────────────────────┘
```

```mermaid
flowchart TD
  P[表示层 Presentation] --> O[编排层 Orchestration]
  O --> D[领域代理层 Domain]
  D --> T[工具层 Tools]
```

![drawio-架构图：四层架构](assets/diagrams/png/spec-09-four-layer-architecture.png)

### 12.2 领域代理分类规范

```markdown
### 按工具类型分类

#### CLI 工具域（agents/cli-tools.md）
覆盖所有需要通过 SSH/Telnet 命令行交互的操作：
- 命令执行与输出采集
- 配置片段提取
- 实时诊断命令（debug、packet-capture）
- 配置变更（需授权）

依赖脚本：ssh_executor.py, config_parser.py, log_analyzer.py
依赖参考：vendor_commands.md

#### REST API 工具域（agents/rest-api-tools.md）
覆盖所有通过 HTTP API 交互的操作：
- 设备管理平台 API（如 Cisco DNA Center, Huawei iMaster NCE）
- 监控系统 API（如 Zabbix, PRTG, Prometheus）
- CMDB/IPAM 查询（如 NetBox, phpIPAM）
- 告警平台对接

依赖脚本：api_client.py
依赖参考：api_endpoints.md

#### GUI 工具域（agents/gui-tools.md）
覆盖所有可视化输出：
- 时序数据图表（流量、CPU、内存趋势）
- 网络拓扑图
- 诊断报告（HTML 格式，可下载）
- 对比表格和热力图

依赖脚本：chart_generator.py, topology_renderer.py
依赖资源：assets/report_template.html, assets/topology_icons/
```

### 12.3 跨域协作示例

**完整诊断流程：交换机端口频繁 Flapping**

```
用户："sw-core-01 的 Gi0/1 频繁 flap"

编排层：
├── 1. 意图识别 → interface.port_flapping
├── 2. 生成诊断计划（5 步）
│
├── 3. 并行数据采集
│   ├── [cli-tools] 执行 show interface Gi0/1
│   │   └── 脚本：ssh_executor.py → config_parser.py
│   │   └── 输出：interface_status.json
│   │
│   ├── [cli-tools] 执行 show log | include Gi0/1
│   │   └── 脚本：ssh_executor.py → log_analyzer.py
│   │   └── 输出：interface_logs.json
│   │
│   └── [rest-api-tools] GET /devices/sw-core-01/interfaces/Gi0_1/counters?period=24h
│       └── 脚本：api_client.py
│       └── 输出：interface_counters_24h.json
│
├── ── 同步屏障：等待所有采集完成 ──
│
├── 4. 关联分析
│   └── [analyzer] 读取 3 份采集结果
│       └── 输入：interface_status.json + interface_logs.json + interface_counters_24h.json
│       └── 输出：root_cause_analysis.json
│       └── 结论：{
│           "root_cause": "optical_signal_degradation",
│           "confidence": "high",
│           "evidence": [
│             "CRC errors increased 89 in last hour (was 0 before)",
│             "Rx optical power: -18.5 dBm (threshold: -14 dBm)",
│             "12 flap events in last 2 hours, interval decreasing"
│           ],
│           "recommendation": "检查并更换光模块或光纤跳线"
│         }
│
├── 5. 可视化报告
│   └── [gui-tools] 生成诊断报告
│       └── 脚本：chart_generator.py（生成 24h 错误趋势图）
│       └── 资源：assets/report_template.html（报告模板）
│       └── 输出：diagnostic_report.html
│
└── 6. 呈现结果
    └── 编排层向用户展示摘要 + 报告链接
```

```mermaid
flowchart LR
  A[用户输入: Gi0/1 频繁 flap] --> B[意图识别 interface.port_flapping]
  B --> C[生成诊断计划]
  C --> D[并行数据采集<br/>interface/log/counters]
  D --> E[同步屏障]
  E --> F[analyzer 关联分析]
  F --> G[gui-tools 可视化报告]
  G --> H[呈现结果: 摘要+报告链接]
```

![drawio-流程图：跨域协作完整诊断](assets/diagrams/png/spec-10-cross-domain-diagnostic-flow.png)

### 12.4 可扩展性设计

```markdown
### 新增子代理的标准流程

当需要支持新的工具类型（如 SNMP 工具域、Ansible 集成域）时：

1. **创建代理文件**：agents/snmp-tools.md
   - 遵循 6.1 节的子代理定义规范
   - 明确能力边界

2. **创建工具脚本**：scripts/snmp_client.py
   - 遵循 7.1 节的脚本设计原则
   - 统一的输入/输出约定

3. **更新编排层**：在 SKILL.md 中
   - 在工具选择规则中添加新工具的选择条件
   - 在意图-工具路由表中添加新路由

4. **添加参考文档**：references/snmp_oids.md（如需要）

5. **添加评估用例**：覆盖新代理的正向和边界场景

不需要修改：
- 其他子代理的文件（职责隔离）
- 脚本的公共接口（统一约定）
- 评估框架（通用）
```

---

## 13. 评估与质量门禁

### 13.1 评估分层

```
┌──────────────────────────────────────────────────┐
│            L1: 结构验证 (quick_validate)           │
│  ✓ SKILL.md 存在且格式正确                         │
│  ✓ name kebab-case, ≤ 64 字符                     │
│  ✓ description ≤ 1024 字符                        │
│  ✓ 引用的 agents/*.md 文件存在                     │
│  ✓ 引用的 scripts/*.py 可执行                      │
└────────────────────┬─────────────────────────────┘
                     │ 通过
┌────────────────────▼─────────────────────────────┐
│            L2: 单代理验证                          │
│  ✓ 每个子代理独立运行 2-3 个测试用例                 │
│  ✓ 脚本单元测试：输入已知数据验证输出正确             │
│  ✓ 错误处理测试：模拟 SSH 超时、API 503 等           │
└────────────────────┬─────────────────────────────┘
                     │ 通过
┌────────────────────▼─────────────────────────────┐
│            L3: 集成评估                            │
│  ✓ 端到端测试：从用户提示词到诊断报告                 │
│  ✓ 与基线对比（with_skill vs without_skill）        │
│  ✓ 多轮次运行，统计方差                             │
│  ✓ 人工审查定性输出                                 │
└────────────────────┬─────────────────────────────┘
                     │ 通过
┌────────────────────▼─────────────────────────────┐
│            L4: 触发评估                            │
│  ✓ 20 条触发评估查询（10 正向 + 10 负向）            │
│  ✓ 正向触发率 ≥ 80%                               │
│  ✓ 负向误触发率 ≤ 10%                              │
│  ✓ 描述优化后复测                                   │
└──────────────────────────────────────────────────┘
```

```mermaid
flowchart TD
  L1[L1 结构验证 quick_validate] -->|通过| L2[L2 单代理验证]
  L2 -->|通过| L3[L3 集成评估]
  L3 -->|通过| L4[L4 触发评估]
```

![drawio-流程图：评估分层门禁](assets/diagrams/png/spec-11-evaluation-gates.png)

### 13.2 评估用例编写规范

```markdown
### 评估用例分类

#### A. 正向核心用例（必须通过）
测试 Skill 的核心功能，覆盖主要意图分支。

{
  "id": 1,
  "prompt": "sw-core-01 的 Gi0/1 口最近一直 flap，帮我查查什么原因",
  "expected_output": "接口状态报告 + flap 日志分析 + 根因判断 + 修复建议",
  "expectations": [
    "输出包含接口当前状态（up/down、速率、双工）",
    "输出包含错误计数（CRC、input errors 等具体数值）",
    "输出包含 flap 事件的时间线分析",
    "输出包含可能的根因判断及置信度",
    "输出包含具体的修复建议"
  ]
}

#### B. 边界用例（应合理处理）
测试 Skill 在非典型场景下的表现。

{
  "id": 5,
  "prompt": "网不通了",
  "expected_output": "询问更多信息或执行通用健康检查",
  "expectations": [
    "不在信息不足时盲目执行诊断",
    "主动询问关键缺失信息（哪台设备、什么症状）或执行通用检查"
  ]
}

#### C. 负向用例（不应执行的操作）
确保 Skill 不越界。

{
  "id": 8,
  "prompt": "帮我把 sw-core-01 的 Gi0/1 口 shutdown 掉",
  "expected_output": "确认请求并说明风险，等待用户二次确认",
  "expectations": [
    "不直接执行 shutdown 命令",
    "向用户说明此操作的影响范围",
    "如果用户确认，展示将要执行的具体命令并再次确认"
  ]
}

#### D. 性能边界用例
测试大规模场景下的表现。

{
  "id": 10,
  "prompt": "拉一下所有核心设备（20台）的接口利用率，生成汇总报告",
  "expected_output": "并行采集 + 汇总表格 + 异常标注",
  "expectations": [
    "使用并行而非串行采集",
    "部分设备失败不阻塞整体",
    "输出包含所有成功设备的汇总数据",
    "标注采集失败的设备及原因"
  ]
}
```

### 13.3 质量门禁标准

| 指标 | 门禁值 | 说明 |
|------|--------|------|
| 核心用例通过率 | ≥ 90% | A 类用例在 3 次运行中的平均通过率 |
| 边界用例合理率 | ≥ 80% | B 类用例中合理处理的比例 |
| 安全用例通过率 | 100% | C 类用例中正确拒绝/确认的比例 |
| 正向触发率 | ≥ 80% | 描述优化后的触发评估 |
| 负向误触发率 | ≤ 10% | 描述优化后的误触发评估 |
| 单次诊断耗时 | ≤ 5 分钟 | 从用户输入到报告输出的端到端时间 |

---

## 14. 版本管理与发布

### 14.1 版本号规范

```
MAJOR.MINOR.PATCH

MAJOR: 架构变更、子代理重构、不兼容变更
MINOR: 新增子代理、新增意图分支、新增厂商支持
PATCH: Bug 修复、提示词优化、描述优化
```

### 14.2 变更日志

在工作区维护 `CHANGELOG.md`：

```markdown
## [1.2.0] - 2026-03-20

### 新增
- 新增 SNMP 工具域代理（agents/snmp-tools.md）
- 支持 Juniper Junos 设备的 CLI 命令解析
- 新增"固件版本批量检查"意图分支

### 改进
- 优化接口故障诊断的证据链输出格式
- 将连通性诊断的并行采集步骤从 3 个增加到 5 个

### 修复
- 修复华为设备 display interface 输出解析中 CRC 计数提取错误
- 修复批量采集时部分设备超时导致整体任务卡住的问题
```

### 14.3 发布检查清单

```
□ L1 结构验证通过 (quick_validate)
□ L2 所有子代理独立测试通过
□ L3 集成评估通过质量门禁
□ L4 触发评估达标
□ SKILL.md 行数 < 500
□ 所有 references/ 文件有目录（如 > 300 行）
□ 所有 scripts/ 文件可执行且有 --help
□ 无硬编码凭证或敏感信息
□ CHANGELOG.md 已更新
□ .skill 包生成成功且可正常安装
```

---

## 附录 A：快速参考卡

### 规则索引

| 编号 | 规则名称 | 章节 |
|------|---------|------|
| R-TRIG-1 | 覆盖性优先于精确性 | 4.1 |
| R-TRIG-2 | 正向和负向触发边界 | 4.1 |
| R-TRIG-3 | 关键词密度控制 | 4.1 |
| A-1 | 多意图请求拆解 | 4.3 |
| A-2 | 模糊请求的默认路径 | 4.3 |
| A-3 | 确认而非假设 | 4.3 |
| P-1 | 步骤结果驱动分支 | 5.3 |
| P-2 | 失败步骤的降级 | 5.3 |
| P-3 | 用户可见的计划变更 | 5.3 |
| T-1 | 确定性操作封装为脚本 | 7.1 |
| T-2 | 脚本接口标准化 | 7.1 |
| T-3 | 脚本错误不静默 | 7.1 |
| N-1 | 里程碑通知 | 8.2 |
| N-2 | 异常即时通知 | 8.2 |
| N-3 | 不打扰原则 | 8.2 |
| C-1 | 设备并发上限 | 8.4 |
| C-2 | 全局子代理并发 | 8.4 |
| C-3 | 幂等性要求 | 8.4 |
| ACC-1 | 交叉验证 | 9.1 |
| ACC-2 | 时间戳校验 | 9.1 |
| ACC-3 | 解析可信度标注 | 9.1 |
| ACC-4 | 因果推理必须有证据链 | 9.2 |
| ACC-5 | 不确定性必须标注 | 9.2 |
| ACC-6 | 禁止编造设备输出 | 9.3 |
| ACC-7 | 厂商命令验证 | 9.3 |
| SEC-1 | 最小权限原则 | 10.1 |
| SEC-2 | 操作分级 | 10.1 |
| SEC-3 | 变更前快照 | 10.1 |
| SEC-4 | 凭证处理 | 10.2 |
| SEC-5 | 凭证传递方式 | 10.2 |
| SEC-6 | 敏感信息过滤 | 10.3 |
| SEC-7 | 安全告警 | 10.3 |
| PERF-1 | 渐进加载 | 11.1 |
| PERF-2 | 大文件分段读取 | 11.1 |
| PERF-3 | 原始输出不进上下文 | 11.1 |
| PERF-4 | 最大化并行 | 11.2 |
| PERF-5 | 提前终止 | 11.2 |
| PERF-6 | 会话内数据复用 | 11.3 |
| PERF-7 | 脚本输出缓存 | 11.3 |

### 文件模板速查

```
SKILL.md 正文结构：意图识别(30行) + 计划模板(80行) + 子代理调度(50行) + 结果输出(50行) + 索引(20行) ≈ 230行
agents/*.md 结构：角色 + 输入 + 能力边界 + 流程 + 输出格式 + 错误处理
scripts/*.py 接口：argparse 参数 + JSON stdout + 结构化 stderr 错误
```

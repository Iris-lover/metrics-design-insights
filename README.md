# Metrics Design Insights / 指标驱动设计洞察

[中文](#中文说明) · [English](#english)

## 中文说明

`metrics-design-insights` 是一个面向产品、业务与设计团队的 Codex Skill。它通过结构化问答、实时竞品 Benchmark 调研和指标拆解，生成可执行的「核心指标体系 + 设计优化方向」。

### 主要能力

- 用 4 轮问答明确业务、模式、竞品和目标地区
- 实时检索竞品 Benchmark，并按 A/B/C 三档标记可信度
- 建立北极星指标、分层指标体系和监控优先级
- 从数据差距推导 P0/P1/P2 设计优化项目
- 同时输出飞书文档与本地 Markdown 副本

### 适用场景

- 拆解某项业务的核心指标或北极星指标
- 编写业务指标体系文档
- 调研竞品数据与行业 Benchmark
- 从指标差距寻找产品与设计优化方向

适用于 B 端与 C 端业务，包括金融、电商、SaaS、工具及内容社区。

### 安装

将仓库目录复制或克隆到你的 Skills 目录：

```bash
git clone https://github.com/Iris-lover/metrics-design-insights.git ~/.claude/skills/metrics-design-insights
```

若你的 Codex Skills 目录是 `~/.codex/skills`，请确认它已映射到 `~/.claude/skills`，或直接安装到相应目录。重新打开对话后即可使用。

### 使用示例

```text
使用 $metrics-design-insights 帮我拆解跨境电商购物车业务的核心指标，并从指标中找设计优化方向。
```

执行过程中，Skill 会依次询问业务名称、业务模式、对标竞品和主战场地区。Benchmark 必须实时检索；没有可靠公开数据时会明确标注，而不是补造数字。

### 依赖

- 网络搜索能力，用于实时 Benchmark 调研
- 飞书文档能力（`lark-cli docs` 或等价工具），用于创建在线文档
- 本地文件写入能力，用于保存 Markdown 副本

## English

`metrics-design-insights` is a Codex Skill for product, business, and design teams. It combines a structured discovery flow, live competitor benchmarking, and metric decomposition to produce an actionable core-metrics framework with design optimization opportunities.

### What it does

- Collects business context through four guided questions
- Researches live competitor benchmarks and grades source confidence as A/B/C
- Defines a north-star metric, layered metric system, and monitoring priorities
- Converts measurable gaps into P0/P1/P2 product and design initiatives
- Produces both a Lark document and a local Markdown copy

### Use cases

- Break down the core or north-star metrics for a business
- Draft a complete business metrics framework
- Research competitor and industry benchmarks
- Identify product and design opportunities from metric gaps

It supports B2B and B2C businesses across finance, commerce, SaaS, utilities, and content communities.

### Installation

Clone or copy this repository into your Skills directory:

```bash
git clone https://github.com/Iris-lover/metrics-design-insights.git ~/.claude/skills/metrics-design-insights
```

If Codex discovers skills from `~/.codex/skills`, make sure that directory maps to `~/.claude/skills`, or install the repository there directly. Start a new conversation after installation.

### Example

```text
Use $metrics-design-insights to break down the core metrics for a cross-border ecommerce cart and identify design opportunities.
```

The Skill asks for the business name, business model, competitors, and target region in sequence. Benchmarks must be researched live; unavailable public data is explicitly marked instead of fabricated.

### Requirements

- Web research access for live benchmark discovery
- Lark Docs access (`lark-cli docs` or an equivalent tool) for the online deliverable
- Local file access for the Markdown copy

## Repository structure

```text
metrics-design-insights/
├── SKILL.md
├── README.md
└── agents/
    └── openai.yaml
```

## License

No license has been specified. Add one before inviting external contributions or reuse.

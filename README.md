# OpenClaw Gold News Sentiment

English | [中文](#中文说明)

`openclaw-gold-news-sentiment` is an OpenClaw skill for pulling recent global gold-related news and turning it into a structured market sentiment view such as `bullish`, `bearish`, or `wait-and-see`.

It is designed to connect recent news flow with the macro drivers that usually matter for gold:

- Fed expectations
- U.S. Treasury yields
- USD strength
- inflation
- safe-haven demand
- central-bank buying
- ETF flows

The skill is intended for market-sentiment analysis support. It does not provide investment advice.

## Features

- Pulls recent gold-related news from lightweight RSS-style providers
- Filters repeated headlines and low-signal noise
- Maps news items to macro drivers that matter for gold
- Produces structured output with:
  - top-line conclusion
  - short-term and medium-term bias
  - confidence
  - key drivers
  - major news items
  - invalidation risks
- Supports cached snapshots for faster answers
- Works well with recurring automations

## Repository Layout

```text
openclaw-gold-news-sentiment/
├── README.md
├── SKILL.md
├── agents/
│   └── openai.yaml
├── references/
│   ├── automation-template.md
│   ├── scoring-rules.md
│   └── source-list.md
├── scripts/
│   ├── fetch_news.py
│   └── update_snapshot.py
└── data/
    └── .gitkeep
```

## How It Works

### 1. Fresh-cache first

If a recent snapshot already exists, the skill can answer from cached files first:

- `data/latest_sentiment.md`
- `data/latest_digest.md`
- `data/latest_news.json`

This keeps interactive responses fast.

### 2. News retrieval

The bundled fetcher pulls recent gold-relevant headlines from lightweight RSS-style endpoints:

```bash
python3 scripts/fetch_news.py --hours 48 --limit 40 --pretty
```

You can narrow the retrieval with custom query buckets:

```bash
python3 scripts/fetch_news.py \
  --query "gold price" \
  --query "Fed rates gold" \
  --query "gold ETF flows" \
  --hours 48 \
  --limit 30 \
  --pretty
```

### 3. Snapshot refresh

To generate reusable cache files:

```bash
python3 scripts/update_snapshot.py --hours 48 --limit 50
```

This writes:

- `data/latest_news.json`
- `data/latest_digest.md`

An automation or agent can then write:

- `data/latest_sentiment.md`

## Typical Output Shape

```markdown
Conclusion: wait-and-see

Bias:
- short term: mildly bullish
- medium term: neutral

Confidence: medium

Core drivers:
- falling yields support gold
- stronger USD caps upside
- geopolitical risk adds safe-haven demand

Why not a stronger call:
- key drivers are still mixed

Risks:
- upcoming CPI or Fed event could change the view quickly
```

## Automation

This skill is designed to work well with recurring automations.

Recommended automation flow:

1. Run `python3 scripts/update_snapshot.py --hours 48 --limit 50`
2. Read `data/latest_digest.md` and `data/latest_news.json`
3. Generate one structured gold sentiment report
4. Write the result to `data/latest_sentiment.md`

See [references/automation-template.md](references/automation-template.md) for a ready-to-adapt template.

## Installation

Copy or install this skill into your OpenClaw skills directory so it is available to the agent runtime.

At minimum, keep these files together:

- `SKILL.md`
- `agents/openai.yaml`
- `references/*`
- `scripts/*`
- `data/.gitkeep`

If your workflow uses automation, make sure the automation runs from this repository root.

## Publishing Notes

This repository is meant to be publishable as a standalone skill package for GitHub or ClawHub.

Before publishing, verify:

- `README.md` matches the actual skill behavior
- `SKILL.md` clearly states the scope and limits
- runtime artifacts under `data/` are not committed
- no stale cached output is included
- the default prompt in `agents/openai.yaml` is aligned with the repository description

## Limitations

- RSS-style news retrieval can fail because of networking, TLS, rate limits, or provider-side changes
- repeated headlines can still show up and need model-side judgment
- market sentiment is not the same as a guaranteed price direction
- this project should not be treated as financial advice

## 中文说明

`openclaw-gold-news-sentiment` 是一个用于 OpenClaw 的黄金资讯情绪分析 skill。它会拉取近期全球黄金相关资讯，并结合黄金更敏感的宏观驱动因素，输出结构化判断，例如 `看涨`、`看跌` 或 `观望`。

它重点关注这些对黄金较关键的因素：

- 美联储政策预期
- 美国国债收益率
- 美元强弱
- 通胀变化
- 避险情绪
- 央行购金
- ETF 资金流向

这个 skill 的定位是市场情绪分析辅助，不构成投资建议。

## 功能特点

- 拉取近期全球黄金相关资讯
- 过滤重复标题和低质量噪音
- 将新闻映射到黄金相关的宏观驱动因子
- 输出结构化分析结果，包括：
  - 顶层结论
  - 短线和中线偏向
  - 置信度
  - 核心驱动
  - 关键新闻
  - 风险提示
- 支持本地快照缓存，减少重复抓取等待时间
- 适合搭配 automation 定时生成黄金情绪快报

## 使用方式

拉取近期资讯：

```bash
python3 scripts/fetch_news.py --hours 48 --limit 40 --pretty
```

按主题缩小范围：

```bash
python3 scripts/fetch_news.py \
  --query "gold price" \
  --query "Fed rates gold" \
  --query "gold ETF flows" \
  --hours 48 \
  --limit 30 \
  --pretty
```

生成本地快照：

```bash
python3 scripts/update_snapshot.py --hours 48 --limit 50
```

这会写入：

- `data/latest_news.json`
- `data/latest_digest.md`

后续 automation 或 agent 可以继续生成：

- `data/latest_sentiment.md`

## 自动化建议

推荐把这个 skill 配成定时任务：

1. 运行 `python3 scripts/update_snapshot.py --hours 48 --limit 50`
2. 读取 `data/latest_digest.md` 和 `data/latest_news.json`
3. 生成一份新的黄金情绪报告
4. 将结果写入 `data/latest_sentiment.md`

这样用户下一次查询时，可以优先读取缓存结果，而不是现场等待重新抓取。

参考模板见 [references/automation-template.md](references/automation-template.md)。

## 发布前检查

发布到 GitHub 或 ClawHub 前，建议确认：

- `README.md` 与实际功能一致
- `SKILL.md` 已清楚说明边界和限制
- `data/` 目录下没有提交运行产物
- 默认 prompt 与项目介绍一致
- 脚本无需额外三方依赖即可运行

## 风险与限制

- RSS 抓取可能因为网络、TLS、限流或源站变化而失败
- 重复报道仍然需要模型进一步判断和去重
- 市场情绪不等于确定的价格方向
- 本项目不构成投资建议

# Hermes Skills

A collection of custom [Hermes Agent](https://github.com/NousResearch/hermes-agent) skills covering A-share quantitative investing, insurance operations, market research, Hermes DevOps, and Chinese writing.

## Structure

```
hermes-skills/
├── investing/   # A-share investing & quantitative trading (28 skills)
│   ├── b1-screening-workflow/        # B1 bottom-reversal screening (strict)
│   ├── b1-loose-screening/           # B1 bottom-reversal screening (loose criteria)
│   ├── b2-pullback-screening/        # B2 strong-trend pullback screening
│   ├── b2-strong-pullback-screening/ # B2 pullback screening (bull market variant)
│   ├── bottleneck-atlas/             # Serenity Bayesian investing framework
│   ├── bottleneck-investing/         # Serenity-style chokepoint investing
│   ├── ai-supply-chain-bottleneck-hunter/ # AI supply-chain bottleneck screening
│   ├── multi-sector-bottleneck-ranking/   # Multi-sector bottleneck ranking
│   ├── quant-backtest-workflow/      # End-to-end quant strategy backtesting
│   ├── quant-model-development/      # ML/DL model dev on quant base
│   ├── quant-tool-discovery/         # Discover/evaluate quant tools on GitHub
│   ├── quant-data-integrity-check/   # Local SQLite market data integrity check
│   ├── etf-rotation/                 # ETF rotation strategies (FLRT/momentum/style)
│   ├── kronos-kline-model/           # Kronos K-line foundation model
│   ├── kronos-model/                 # Kronos financial model usage
│   ├── kronos-prediction/            # Kronos A-share prediction setup
│   ├── kronos-financial-model/       # Kronos financial K-line model (GPU env)
│   ├── tdx-quant-platform/           # 通达信 TDX/TdxQuant quant API
│   ├── tushare-data/                 # Tushare natural-language data research
│   ├── eastmoney-stock-data/         # Real-time A-share data via 东方财富 APIs
│   ├── ashare-industry-chain-mapping/# A-share industry supply chain mapping
│   ├── market-briefing/              # Daily A-share market briefing
│   ├── research-report-analysis/     # 券商研报深度分析 (bottleneck lens)
│   ├── data-driven-claim-verification/ # Verify research claims with Tushare
│   ├── stock-individual-analysis/    # Individual stock deep-dive
│   ├── stock-screening-b1/           # B1 screening orchestrator
│   ├── national-team-etf-monitor/    # 国家队 ETF share monitoring
│   └── investment-data-verification/ # Multi-source investment data validation
├── insurance/    # Insurance operations (11 skills)
│   ├── insurance-sales-analytics/    # Sales team performance analysis
│   ├── social-insurance-calculation/ # 五险一金 contribution calculations
│   ├── product-launch-briefing/      # Product launch docs & morning scripts
│   ├── feasibility-report/           # Structured feasibility reports
│   ├── report-logic-audit/           # Report logic consistency audit
│   ├── insurance-disclosure-download/# 年度信息披露报告 download
│   ├── insurance-disclosure-crawler/ # Insurance annual disclosure PDF crawler
│   ├── insurance-disclosure-company-patterns/ # Company URL pattern reference
│   ├── corporate-website-disclosure-crawling/ # Website disclosure PDF crawling
│   ├── product-price-monitor/        # Product price watch
│   └── wechat-document-delivery/     # WeChat document delivery workflow
├── research/     # Data collection & research (5 skills)
│   ├── wechat-batch-fetch/           # Batch download WeChat article
│   ├── wechat-article-extraction/    # Extract/archive WeChat OA articles
│   ├── competitor-news-monitor/      # Named-company material news watch
│   ├── competitive-market-research/  # Structured competitive research
│   └── chinese-corporate-disclosure/ # Regulatory disclosure retrieval
├── devops/       # Hermes environment operations (4 skills)
│   ├── china-dev-network/            # China mirror & acceleration for GitHub/PyPI
│   ├── gateway-troubleshooting/      # Hermes Gateway (WeChat) diagnostics
│   ├── hermes-auxiliary-vision-config/# Vision model (Kimi) config
│   └── hermes-cron-administration/   # Cron job model/schedule management
├── writing/      # Chinese writing (3 skills)
│   ├── human-writing/                # 通用中文创作与改稿 (活人感写作)
│   ├── vault-assisted-writing/       # Obsidian vault context injection
│   └── social-media-investment-writing/ # 公众号投资类爆款写作
└── misc/         # Other (1 skill)
    └── yuanbao/                      # Yuanbao (元宝) group interaction
```

## Installation

Each skill can be installed individually:

```bash
# Copy to Hermes skills directory
cp -r investing/bottleneck-investing ~/.hermes/skills/data-science/
```

Or clone the whole repo and symlink:

```bash
git clone https://github.com/East-erhuan/hermes-skills.git
ln -s $(pwd)/hermes-skills/investing/* ~/.hermes/skills/data-science/
ln -s $(pwd)/hermes-skills/insurance/* ~/.hermes/skills/productivity/
```

## Usage

Once installed, skills auto-load when triggered by keywords. Just ask naturally:

- "分析一下机器人的供应链瓶颈" → loads `bottleneck-investing`
- "B1选股" / "筛选底部反转" → loads `b1-screening-workflow`
- "社保补缴测算" → loads `social-insurance-calculation`
- "今日市场简报" → loads `market-briefing`
- "回测这个策略" → loads `quant-backtest-workflow`

No manual loading needed.

## License

MIT

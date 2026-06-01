# Hermes Skills

A collection of custom [Hermes Agent](https://github.com/NousResearch/hermes-agent) skills covering A-share quantitative investing and insurance operations.

## Structure

```
hermes-skills/
├── investing/          # A-share stock research & quantitative screening
│   ├── bottleneck-investing/        # Serenity-style chokepoint investing framework
│   ├── b1-screening-workflow/       # B1 bottom-reversal screening (strict)
│   ├── b1-loose-screening/          # B1 bottom-reversal screening (loose criteria)
│   ├── b2-pullback-screening/       # B2 strong-trend pullback screening
│   ├── b2-strong-pullback-screening/# B2 pullback screening (bull market variant)
│   ├── stock-screening-b1/          # B1 screening orchestrator
│   ├── stock-individual-analysis/   # Individual stock deep-dive analysis
│   ├── ashare-industry-chain-mapping/# A-share industry supply chain mapping
│   ├── eastmoney-stock-data/        # Real-time A-share data via 东方财富/Tencent APIs
│   └── tushare/                     # Tushare data platform integration
└── insurance/         # Insurance operations tools
    ├── social-insurance-calculation/ # 五险一金 contribution calculations
    ├── competitive-market-research/  # Insurance product competitive research
    ├── feasibility-report/          # Structured feasibility report generation
    └── product-launch-briefing/     # Product launch documents & morning meeting scripts
```

## Installation

Each skill can be installed individually:

```bash
# Copy to Hermes skills directory
cp -r investing/bottleneck-investing ~/.hermes/skills/data-science/
```

Or clone the whole repo and symlink:

```bash
git clone https://github.com/<your-username>/hermes-skills.git
ln -s $(pwd)/hermes-skills/investing/* ~/.hermes/skills/data-science/
ln -s $(pwd)/hermes-skills/insurance/* ~/.hermes/skills/productivity/
```

## Usage

Once installed, skills auto-load when triggered by keywords. Just ask naturally:

- "分析一下机器人的供应链瓶颈" → loads `bottleneck-investing`
- "B1选股" / "筛选底部反转" → loads `b1-screening-workflow`
- "社保补缴测算" → loads `social-insurance-calculation`

No manual loading needed.

## License

MIT

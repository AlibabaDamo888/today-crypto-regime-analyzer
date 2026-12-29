---
name: crypto-regime-analyzer
description: "加密货币市场状态打分：用免费、免 key 的 CoinGecko + Binance 资金费率数据，从 6 个维度算 0–100 综合分（100 = 风险偏好高）并给 posture 建议。用户说「现在是不是山寨季」时用。"
metadata:
  version: "today.1"
  today:
    category: finance
    include_in_prompt: [interaction, execution]
allowed-tools: "Read, Bash, WebFetch"
---

# crypto-regime-analyzer（Today 改造版）

完整上游流程见 `references/upstream-skill.md`。本版脚本在 `scripts/`。

## 何时用 / 何时不用

- **用**：「现在是不是山寨季」「BTC 市况健康吗」「币圈风险偏好怎么样」
- **不用**：无来源的喊单
- **不用**：杠杆与合约下单
- **不用**：链上数据深度分析

## 怎么做

1. `python3 scripts/crypto_regime_analyzer.py`（见 `--help`；可 `--input-json` 用离线数据）。
2. 输出 6 个分项分数 + 综合分 + posture（进攻/中性/防守）。
3. 把分数翻成人话：现在适合加风险还是收着点，并列出分数里最弱的一项。

## 规则

- 分数来自脚本输出，不手改。
- 接口不通时说明并给「上次/离线」结果，不假装实时。

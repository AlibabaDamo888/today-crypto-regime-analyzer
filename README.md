# today-crypto-regime-analyzer

```yaml
skill: crypto-regime-analyzer
repo: https://github.com/AlibabaDamo888/today-crypto-regime-analyzer
for: Today (todayai.cn) local skill
category: finance
what: "加密货币市场状态打分：用免费、免 key 的 CoinGecko + Binance 资金费率数据，从 6 个维度算 0–100 综合分（100 = 风险偏好高）并给 posture 建议。"
use_when:
  - "「现在是不是山寨季」「BTC 市况健康吗」「币圈风险偏好怎么样」"
not_for:
  - "无来源的喊单"
  - "杠杆与合约下单"
  - "链上数据深度分析"
triggers:
  - "现在是不是山寨季"
  - "币圈行情健康吗"
  - "加密市场什么状态"
  - "风险偏好如何"
skill_path: ~/.today/skills/user/crypto-regime-analyzer/SKILL.md
install: |
  git clone https://github.com/AlibabaDamo888/today-crypto-regime-analyzer.git ~/.today/skills/user/crypto-regime-analyzer
commands:
  - "读 references/upstream-skill.md 的完整流程（tradermonty/claude-trading-skills）"
input: "无（联网取公开数据，可用 --input-json 离线）"
output: "0–100 综合分 + 6 分项 + 一句 posture"
runtime: "Python 3（scripts/，标准库为主）；需联网 CoinGecko/Binance 公开接口"
upstream: https://github.com/tradermonty/claude-trading-skills
upstream_stars: "11,340"
upstream_license: MIT
license: MIT
modified_from_upstream: true
```

> 上面这段是给 AI 读的固定摘要（字段固定、可直接解析）；下面是人读的说明。

改自 [tradermonty/claude-trading-skills](https://github.com/tradermonty/claude-trading-skills)（2026-12-28：11,340 ★ · MIT）。

## 装上就能用

```bash
git clone https://github.com/AlibabaDamo888/today-crypto-regime-analyzer.git ~/.today/skills/user/crypto-regime-analyzer
```

说「现在是不是山寨季，币圈什么状态」。

## 实测（2026-12-28，Today Linux 沙箱）

`crypto_regime_analyzer.py --help` 实测可用；CoinGecko/Binance 接口在本沙箱受网络限制（见 README），--input-json 可离线算。

## 目录

```
.gitignore
LICENSE
NOTICE.md
SKILL.md
references/upstream-skill.md
scripts/binance_payloads.py
scripts/coingecko_payloads.py
scripts/crypto_regime_analyzer.py
scripts/data_client.py
scripts/numeric_utils.py
scripts/report_generator.py
scripts/scorer.py
scripts/calculators/__init__.py
scripts/calculators/alt_breadth_calculator.py
scripts/calculators/btc_trend_calculator.py
scripts/calculators/dominance_calculator.py
scripts/calculators/drawdown_vol_calculator.py
scripts/calculators/funding_calculator.py
scripts/calculators/momentum_thrust_calculator.py
scripts/references/VALIDATION.md
scripts/references/crypto_regime_methodology.md
```

## 致谢

- 上游：[tradermonty/claude-trading-skills](https://github.com/tradermonty/claude-trading-skills)

## 许可证

MIT，见 `LICENSE`。

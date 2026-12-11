# QCOM Scoring Explanation

> このスコアは投資判断ではありません。Compassが追加調査の論点を整理するための説明可能な評価です。

## Summary

- Company: QUALCOMM Incorporated
- Total Score: 62 / 100
- Confidence: Medium
- Signal Strength: Moderate
- Evidence: Company, Events, Financials, Knowledge, News, Prices

## Confidence

Medium

理由

- 利用可能な主要データ領域は5領域中 5 領域です。
- 欠損または計算不可の項目数は 1 件です。
- 主要データは一定程度ありますが、欠損や未取得項目が残っています。
- Confidenceはデータ充足度のみの評価で、シグナルの強弱はSignal Strengthに分離しています。

## Signal Strength

Moderate

理由

- データが確認できた 100 点満点のうち 62 点を獲得し、シグナル充足率は 62.0% です。
- シグナル強度は Moderate(Strong: 65%以上 / Moderate: 40%以上)です。

## Growth

16点

理由

- revenue_growth(直近4四半期平均) は 1.96% で、プラス成長を維持しています。
- eps_growth(直近4四半期平均) は 44.36% で、+30%以上の高成長です。
- eps_growth は直近四半期が前四半期より -196.07pt 低く、成長の減速に注意が必要です。
- 純利益 がプラスで確認できるため加点しています。
- 営業利益 がプラスで確認できるため加点しています。
- 研究開発費が確認でき、将来成長への投資が続いています。
- 売上規模データが取得できないため、規模項目は加点していません。

Evidence

- Financials
- Knowledge

使用データ

- total_revenue: N/A
- eps: 13.0500
- net_income: 13,628,000,000.0000
- operating_income: 8,658,000,000.0000
- research_and_development: 10,207,000,000.0000
- revenue_yoy_growth: -4.0300
- eps_yoy_growth: -23.0500
- revenue_yoy_growth_avg: 1.9600
- eps_yoy_growth_avg: 44.3600
- revenue_growth_quarters: ['2026-Q2', '2026-Q1', '2025-Q4', '2025-Q2']
- eps_growth_quarters: ['2026-Q2', '2026-Q1', '2025-Q4', '2025-Q2']

欠損・計算不可

- total_revenue

## Financial Health

18点

理由

- 現金 がプラスで確認できるため加点しています。
- 自己資本がプラスで、財務基盤を確認できます。
- 総負債/自己資本が 1.00 倍で、負債負担は中程度です。
- 長期債務が総負債に対して過度に大きくないため加点しています。
- Current Ratio が 1.86 で、短期支払余力が確認できます。

Evidence

- Financials
- Knowledge

使用データ

- cash: 4,636,000,000.0000
- total_liabilities: 30,428,000,000.0000
- shareholders_equity: 30,401,000,000.0000
- long_term_debt: 12,620,000,000.0000
- current_ratio: 1.8594

## Valuation

14点

理由

- PER はセクター内 14.29 パーセンタイル / 母数 15 で、相対的に割安寄りです。
- Forward PER はセクター内 46.67 パーセンタイル / 母数 16 で、中位レンジです。
- PEG はセクター内 28.57 パーセンタイル / 母数 15 で、中位レンジです。
- PBR はセクター内 26.67 パーセンタイル / 母数 16 で、中位レンジです。
- バリュエーションは割安判断ではなく、追加調査のための相対評価です。

Evidence

- Company
- Knowledge

使用データ

- trailing_pe: 11.6444
- forward_pe: 12.5142
- peg_ratio: 1.2200
- price_to_book: 5.3584
- sector_peer_count: 16
- trailing_pe_percentile: 14.2900
- trailing_pe_peer_count: 15
- forward_pe_percentile: 46.6700
- forward_pe_peer_count: 16
- peg_ratio_percentile: 28.5700
- peg_ratio_peer_count: 15
- price_to_book_percentile: 26.6700
- price_to_book_peer_count: 16

## Momentum

3点

理由

- 1M の対SPY超過リターンは -5.75pt と、市場を小幅に下回っています。
- 3M の対SPY超過リターンは -8.30pt と、市場を小幅に下回っています。
- 6M の対SPY超過リターンは -20.14pt と、市場を大きく下回っています。
- 1Y の対SPY超過リターンは -15.93pt と、市場を大きく下回っています。
- 直近出来高が30日平均の 0.70 倍で、市場関心はやや弱めです。

Evidence

- Prices
- Knowledge

使用データ

- 1M: -11.9439
- 3M: -16.0280
- 6M: -24.3026
- 1Y: -11.8222
- benchmark: SPY
- benchmark_returns: {'1M': -6.19, '3M': -7.73, '6M': -4.16, '1Y': 4.11}
- excess_returns: {'1M': -5.75, '3M': -8.3, '6M': -20.14, '1Y': -15.93}
- latest_volume: 9,700,300.0000
- average_volume_30d: 13,946,793.3333

## News

11点

理由

- ニュース件数は 10 件で、情報量に応じて 3.0 点を加点しています。
- ニュース見出し・要約の簡易分類では、好材料 8 件、悪材料 1 件(純比率 +0.78)で、センチメントは 7.1 点です。
- イベント後の平均株価反応が -5.60% と弱く、注意が必要です。

Evidence

- News
- Events
- Knowledge

使用データ

- news_count: 10
- positive_count: 8
- negative_count: 1
- sentiment_net_ratio: 0.7800
- event_count: 10
- events_with_price_reaction: 7

## Note

CompassはランキングAIではありません。点数は調査候補を整理するための補助情報であり、理由・根拠・欠損状況と一緒に確認してください。

# AMD Scoring Explanation

> このスコアは投資判断ではありません。Compassが追加調査の論点を整理するための説明可能な評価です。

## Summary

- Company: Advanced Micro Devices, Inc.
- Total Score: 51 / 100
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

- データが確認できた 100 点満点のうち 51 点を獲得し、シグナル充足率は 51.0% です。
- シグナル強度は Moderate(Strong: 65%以上 / Moderate: 40%以上)です。

## Growth

19点

理由

- revenue_growth(直近4四半期平均) は 42.06% で、+30%以上の高成長です。
- eps_growth(直近4四半期平均) は 100.18% で、+30%以上の高成長です。
- revenue_growth は直近四半期が前四半期より -5.43pt 低く、成長の減速に注意が必要です。
- eps_growth は直近四半期が前四半期より -60.89pt 低く、成長の減速に注意が必要です。
- 純利益 がプラスで確認できるため加点しています。
- 営業利益 がプラスで確認できるため加点しています。
- 研究開発費が確認でき、将来成長への投資が続いています。
- 売上規模データが取得できないため、規模項目は加点していません。

Evidence

- Financials
- Knowledge

使用データ

- total_revenue: N/A
- eps: 4.6800
- net_income: 4,335,000,000.0000
- operating_income: 3,694,000,000.0000
- research_and_development: 8,091,000,000.0000
- revenue_yoy_growth: 44.6800
- eps_yoy_growth: 94.6700
- revenue_yoy_growth_avg: 42.0600
- eps_yoy_growth_avg: 100.1800
- revenue_growth_quarters: ['2026-Q3', '2026-Q2', '2026-Q1', '2025-Q3']
- eps_growth_quarters: ['2026-Q3', '2026-Q2', '2026-Q1', '2025-Q3']

欠損・計算不可

- total_revenue

## Financial Health

20点

理由

- 現金 がプラスで確認できるため加点しています。
- 自己資本がプラスで、財務基盤を確認できます。
- 総負債/自己資本が 0.22 倍で、負債負担は相対的に抑えられています。
- 長期債務が総負債に対して過度に大きくないため加点しています。
- Current Ratio が 2.85 で、短期支払余力が確認できます。

Evidence

- Financials
- Knowledge

使用データ

- cash: 5,539,000,000.0000
- total_liabilities: 13,927,000,000.0000
- shareholders_equity: 62,999,000,000.0000
- long_term_debt: 2,348,000,000.0000
- current_ratio: 2.8500

## Valuation

3点

理由

- PER はセクター内 100.00 パーセンタイル / 母数 15 で、相対的な加点は抑えています。
- Forward PER はセクター内 86.67 パーセンタイル / 母数 16 で、相対的な加点は抑えています。
- PEG はセクター内 92.86 パーセンタイル / 母数 15 で、相対的な加点は抑えています。
- PBR はセクター内 73.33 パーセンタイル / 母数 16 で、中位レンジです。
- バリュエーションは割安判断ではなく、追加調査のための相対評価です。

Evidence

- Company
- Knowledge

使用データ

- trailing_pe: 87.0620
- forward_pe: 23.1425
- peg_ratio: 12.1100
- price_to_book: 9.7707
- sector_peer_count: 16
- trailing_pe_percentile: 100
- trailing_pe_peer_count: 15
- forward_pe_percentile: 86.6700
- forward_pe_peer_count: 16
- peg_ratio_percentile: 92.8600
- peg_ratio_peer_count: 15
- price_to_book_percentile: 73.3300
- price_to_book_peer_count: 16

## Momentum

5点

理由

- 1M の対SPY超過リターンは -14.73pt と、市場を大きく下回っています。
- 3M の対SPY超過リターンは -13.33pt と、市場を大きく下回っています。
- 6M の対SPY超過リターンは -12.42pt と、市場を大きく下回っています。
- 1Y の対SPY超過リターンが +79.74pt と、市場を大きく上回っています。
- 直近出来高が30日平均の 0.66 倍で、市場関心はやや弱めです。

Evidence

- Prices
- Knowledge

使用データ

- 1M: -20.9157
- 3M: -21.0567
- 6M: -16.5831
- 1Y: 83.8507
- benchmark: SPY
- benchmark_returns: {'1M': -6.19, '3M': -7.73, '6M': -4.16, '1Y': 4.11}
- excess_returns: {'1M': -14.73, '3M': -13.33, '6M': -12.42, '1Y': 79.74}
- latest_volume: 26,625,400.0000
- average_volume_30d: 40,065,180.0000

## News

4点

理由

- ニュース件数は 10 件で、情報量に応じて 3.0 点を加点しています。
- ニュース見出し・要約の簡易分類では、好材料 0 件、悪材料 4 件(純比率 -1.00)で、センチメントは 0.0 点です。
- イベント後の平均株価反応が -6.94% と弱く、注意が必要です。

Evidence

- News
- Events
- Knowledge

使用データ

- news_count: 10
- positive_count: 0
- negative_count: 4
- sentiment_net_ratio: -1.0000
- event_count: 10
- events_with_price_reaction: 1

## Note

CompassはランキングAIではありません。点数は調査候補を整理するための補助情報であり、理由・根拠・欠損状況と一緒に確認してください。

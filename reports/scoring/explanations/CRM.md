# CRM Scoring Explanation

> このスコアは投資判断ではありません。Compassが追加調査の論点を整理するための説明可能な評価です。

## Summary

- Company: Salesforce, Inc.
- Total Score: 71 / 100
- Confidence: High
- Signal Strength: Strong
- Evidence: Company, Events, Financials, Knowledge, News, Prices

## Confidence

High

理由

- 利用可能な主要データ領域は5領域中 5 領域です。
- 欠損または計算不可の項目数は 0 件です。
- 主要データが比較的そろっており、説明可能性は高めです。
- Confidenceはデータ充足度のみの評価で、シグナルの強弱はSignal Strengthに分離しています。

## Signal Strength

Strong

理由

- データが確認できた 100 点満点のうち 71 点を獲得し、シグナル充足率は 71.0% です。
- シグナル強度は Strong(Strong: 65%以上 / Moderate: 40%以上)です。

## Growth

17点

理由

- revenue_growth(直近4四半期平均) は 11.52% で、プラス成長を維持しています。
- eps_growth(直近4四半期平均) は 55.62% で、+30%以上の高成長です。
- eps_growth は直近四半期が前四半期より -106.09pt 低く、成長の減速に注意が必要です。
- 純利益 がプラスで確認できるため加点しています。
- 営業利益 がプラスで確認できるため加点しています。
- 研究開発費が確認でき、将来成長への投資が続いています。
- 売上がプラスで確認できます。

Evidence

- Financials
- Knowledge

使用データ

- total_revenue: 41,525,000,000.0000
- eps: 7.8500
- net_income: 7,457,000,000.0000
- operating_income: 8,917,000,000.0000
- research_and_development: 5,993,000,000.0000
- revenue_yoy_growth: 13.3600
- eps_yoy_growth: 12.7900
- revenue_yoy_growth_avg: 11.5200
- eps_yoy_growth_avg: 55.6200
- revenue_growth_quarters: ['2026-Q4', '2026-Q3', '2026-Q2', '2025-Q4']
- eps_growth_quarters: ['2026-Q4', '2026-Q3', '2026-Q2', '2025-Q4']

## Financial Health

16点

理由

- 現金 がプラスで確認できるため加点しています。
- 自己資本がプラスで、財務基盤を確認できます。
- 総負債/自己資本が 0.90 倍で、負債負担は相対的に抑えられています。
- 長期債務が総負債に対して過度に大きくないため加点しています。
- Current Ratio が 0.76 で、短期支払余力は追加確認が必要です。

Evidence

- Financials
- Knowledge

使用データ

- cash: 7,327,000,000.0000
- total_liabilities: 53,163,000,000.0000
- shareholders_equity: 59,142,000,000.0000
- long_term_debt: 10,439,000,000.0000
- current_ratio: 0.7603

## Valuation

20点

理由

- PER はセクター内 21.43 パーセンタイル / 母数 15 で、相対的に割安寄りです。
- Forward PER はセクター内 20.00 パーセンタイル / 母数 16 で、相対的に割安寄りです。
- PEG はセクター内 14.29 パーセンタイル / 母数 15 で、相対的に割安寄りです。
- PBR はセクター内 6.67 パーセンタイル / 母数 16 で、相対的に割安寄りです。
- バリュエーションは割安判断ではなく、追加調査のための相対評価です。

Evidence

- Company
- Knowledge

使用データ

- trailing_pe: 13.9635
- forward_pe: 9.7291
- peg_ratio: 0.3200
- price_to_book: 3.0444
- sector_peer_count: 16
- trailing_pe_percentile: 21.4300
- trailing_pe_peer_count: 15
- forward_pe_percentile: 20.0000
- forward_pe_peer_count: 16
- peg_ratio_percentile: 14.2900
- peg_ratio_peer_count: 15
- price_to_book_percentile: 6.6700
- price_to_book_peer_count: 16

## Momentum

2点

理由

- 1M の対SPY超過リターンは -22.02pt と、市場を大きく下回っています。
- 3M の対SPY超過リターンは -29.14pt と、市場を大きく下回っています。
- 6M の対SPY超過リターンは -2.75pt と、市場を小幅に下回っています。
- 1Y の対SPY超過リターンは -48.74pt と、市場を大きく下回っています。
- 直近出来高が30日平均の 0.43 倍で、市場関心はやや弱めです。

Evidence

- Prices
- Knowledge

使用データ

- 1M: -18.7049
- 3M: -32.8643
- 6M: -0.6205
- 1Y: -39.9506
- benchmark: SPY
- benchmark_returns: {'1M': 3.32, '3M': -3.72, '6M': 2.13, '1Y': 8.79}
- excess_returns: {'1M': -22.02, '3M': -29.14, '6M': -2.75, '1Y': -48.74}
- latest_volume: 3,993,800.0000
- average_volume_30d: 9,345,246.6667

## News

16点

理由

- ニュース件数は 10 件で、情報量に応じて 3.0 点を加点しています。
- ニュース見出し・要約の簡易分類では、好材料 5 件、悪材料 1 件(純比率 +0.67)で、センチメントは 6.7 点です。
- イベント後の平均株価反応が 1.87% とプラスです。

Evidence

- News
- Events
- Knowledge

使用データ

- news_count: 10
- positive_count: 5
- negative_count: 1
- sentiment_net_ratio: 0.6700
- event_count: 10
- events_with_price_reaction: 8

## Note

CompassはランキングAIではありません。点数は調査候補を整理するための補助情報であり、理由・根拠・欠損状況と一緒に確認してください。

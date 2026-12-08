# CRM Scoring Explanation

> このスコアは投資判断ではありません。Compassが追加調査の論点を整理するための説明可能な評価です。

## Summary

- Company: Salesforce, Inc.
- Total Score: 68 / 100
- Confidence: Medium
- Signal Strength: Strong
- Evidence: Company, Events, Financials, Knowledge, News, Prices

## Confidence

Medium

理由

- 利用可能な主要データ領域は5領域中 5 領域です。
- 欠損または計算不可の項目数は 1 件です。
- 主要データは一定程度ありますが、欠損や未取得項目が残っています。
- Confidenceはデータ充足度のみの評価で、シグナルの強弱はSignal Strengthに分離しています。

## Signal Strength

Strong

理由

- データが確認できた 100 点満点のうち 68 点を獲得し、シグナル充足率は 68.0% です。
- シグナル強度は Strong(Strong: 65%以上 / Moderate: 40%以上)です。

## Growth

16点

理由

- revenue_growth(直近4四半期平均) は 11.52% で、プラス成長を維持しています。
- eps_growth(直近4四半期平均) は 55.62% で、+30%以上の高成長です。
- eps_growth は直近四半期が前四半期より -106.09pt 低く、成長の減速に注意が必要です。
- 純利益 がプラスで確認できるため加点しています。
- 営業利益 がプラスで確認できるため加点しています。
- 研究開発費が確認でき、将来成長への投資が続いています。
- 売上規模データが取得できないため、規模項目は加点していません。

Evidence

- Financials
- Knowledge

使用データ

- total_revenue: N/A
- eps: 10.9900
- net_income: 7,457,000,000.0000
- operating_income: 8,917,000,000.0000
- research_and_development: 5,993,000,000.0000
- revenue_yoy_growth: 13.3600
- eps_yoy_growth: 12.7900
- revenue_yoy_growth_avg: 11.5200
- eps_yoy_growth_avg: 55.6200
- revenue_growth_quarters: ['2026-Q4', '2026-Q3', '2026-Q2', '2025-Q4']
- eps_growth_quarters: ['2026-Q4', '2026-Q3', '2026-Q2', '2025-Q4']

欠損・計算不可

- total_revenue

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

16点

理由

- PER はセクター内 35.71 パーセンタイル / 母数 15 で、中位レンジです。
- Forward PER はセクター内 26.67 パーセンタイル / 母数 16 で、中位レンジです。
- PEG はセクター内 14.29 パーセンタイル / 母数 15 で、相対的に割安寄りです。
- PBR はセクター内 6.67 パーセンタイル / 母数 16 で、相対的に割安寄りです。
- バリュエーションは割安判断ではなく、追加調査のための相対評価です。

Evidence

- Company
- Knowledge

使用データ

- trailing_pe: 16.3976
- forward_pe: 11.2394
- peg_ratio: 0.3700
- price_to_book: 3.8645
- sector_peer_count: 16
- trailing_pe_percentile: 35.7100
- trailing_pe_peer_count: 15
- forward_pe_percentile: 26.6700
- forward_pe_peer_count: 16
- peg_ratio_percentile: 14.2900
- peg_ratio_peer_count: 15
- price_to_book_percentile: 6.6700
- price_to_book_peer_count: 16

## Momentum

6点

理由

- 1M の対SPY超過リターンは -17.36pt と、市場を大きく下回っています。
- 3M の対SPY超過リターンは -21.92pt と、市場を大きく下回っています。
- 6M の対SPY超過リターンは +1.10pt で、市場並み以上です。
- 1Y の対SPY超過リターンは -33.06pt と、市場を大きく下回っています。
- 直近出来高が30日平均の 0.83 倍で、通常水準の流動性があります。

Evidence

- Prices
- Knowledge

使用データ

- 1M: -18.9740
- 3M: -27.5341
- 6M: -0.8529
- 1Y: -26.5584
- benchmark: SPY
- benchmark_returns: {'1M': -1.62, '3M': -5.62, '6M': -1.95, '1Y': 6.51}
- excess_returns: {'1M': -17.36, '3M': -21.92, '6M': 1.1, '1Y': -33.06}
- latest_volume: 6,816,800.0000
- average_volume_30d: 8,204,713.3333

## News

14点

理由

- ニュース件数は 10 件で、情報量に応じて 3.0 点を加点しています。
- ニュース見出し・要約の簡易分類では、好材料 5 件、悪材料 1 件(純比率 +0.67)で、センチメントは 6.7 点です。
- イベント後の平均株価反応が -0.01% と中立圏です。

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

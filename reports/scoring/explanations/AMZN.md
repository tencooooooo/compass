# AMZN Scoring Explanation

> このスコアは投資判断ではありません。Compassが追加調査の論点を整理するための説明可能な評価です。

## Summary

- Company: Amazon.com, Inc.
- Total Score: 71 / 100
- Confidence: Medium
- Signal Strength: Strong
- Evidence: Company, Events, Financials, Knowledge, News, Prices

## Confidence

Medium

理由

- 利用可能な主要データ領域は5領域中 5 領域です。
- 欠損または計算不可の項目数は 2 件です。
- 主要データは一定程度ありますが、欠損や未取得項目が残っています。
- Confidenceはデータ充足度のみの評価で、シグナルの強弱はSignal Strengthに分離しています。

## Signal Strength

Strong

理由

- データが確認できた 100 点満点のうち 71 点を獲得し、シグナル充足率は 71.0% です。
- シグナル強度は Strong(Strong: 65%以上 / Moderate: 40%以上)です。

## Growth

13点

理由

- revenue_growth(直近4四半期平均) は 15.43% で、+15%以上の成長です。
- eps_growth(直近4四半期平均) は 87.59% で、+30%以上の高成長です。
- revenue_growth は直近四半期が前四半期より -7.53pt 低く、成長の減速に注意が必要です。
- eps_growth は直近四半期が前四半期より -245.34pt 低く、成長の減速に注意が必要です。
- 純利益 がプラスで確認できるため加点しています。
- 営業利益 がプラスで確認できるため加点しています。
- 研究開発費が取得できないため、R&D項目は加点していません。
- 売上規模データが取得できないため、規模項目は加点していません。

Evidence

- Financials
- Knowledge

使用データ

- total_revenue: N/A
- eps: 12.3700
- net_income: 77,670,000,000.0000
- operating_income: 79,975,000,000.0000
- research_and_development: N/A
- revenue_yoy_growth: 12.0900
- eps_yoy_growth: -3.0800
- revenue_yoy_growth_avg: 15.4300
- eps_yoy_growth_avg: 87.5900
- revenue_growth_quarters: ['2026-Q3', '2026-Q2', '2026-Q1', '2025-Q3']
- eps_growth_quarters: ['2026-Q3', '2026-Q2', '2026-Q1', '2025-Q3']

欠損・計算不可

- research_and_development
- total_revenue

## Financial Health

18点

理由

- 現金 がプラスで確認できるため加点しています。
- 自己資本がプラスで、財務基盤を確認できます。
- 総負債/自己資本が 0.99 倍で、負債負担は相対的に抑えられています。
- 長期債務が総負債に対して過度に大きくないため加点しています。
- Current Ratio が 1.05 で、最低限の短期支払余力があります。

Evidence

- Financials
- Knowledge

使用データ

- cash: 86,810,000,000.0000
- total_liabilities: 406,977,000,000.0000
- shareholders_equity: 411,065,000,000.0000
- long_term_debt: 65,648,000,000.0000
- current_ratio: 1.0508

## Valuation

16点

理由

- PER はセクター内 33.33 パーセンタイル / 母数 10 で、中位レンジです。
- Forward PER はセクター内 44.44 パーセンタイル / 母数 10 で、中位レンジです。
- PEG はセクター内 11.11 パーセンタイル / 母数 10 で、相対的に割安寄りです。
- PBR はセクター内 25.00 パーセンタイル / 母数 5 で、相対的に割安寄りです。
- バリュエーションは割安判断ではなく、追加調査のための相対評価です。

Evidence

- Company
- Knowledge

使用データ

- trailing_pe: 20.9725
- forward_pe: 23.7327
- peg_ratio: 0.5500
- price_to_book: 4.5709
- sector_peer_count: 10
- trailing_pe_percentile: 33.3300
- trailing_pe_peer_count: 10
- forward_pe_percentile: 44.4400
- forward_pe_peer_count: 10
- peg_ratio_percentile: 11.1100
- peg_ratio_peer_count: 10
- price_to_book_percentile: 25.0000
- price_to_book_peer_count: 5

## Momentum

11点

理由

- 1M の対SPY超過リターンは +1.54pt で、市場並み以上です。
- 3M の対SPY超過リターンは +7.54pt で、市場並み以上です。
- 6M の対SPY超過リターンは +7.46pt で、市場並み以上です。
- 1Y の対SPY超過リターンは +6.25pt で、市場並み以上です。
- 直近出来高が30日平均の 0.62 倍で、市場関心はやや弱めです。

Evidence

- Prices
- Knowledge

使用データ

- 1M: 0.0501
- 3M: 2.7853
- 6M: 6.2410
- 1Y: 13.0266
- benchmark: SPY
- benchmark_returns: {'1M': -1.49, '3M': -4.75, '6M': -1.22, '1Y': 6.78}
- excess_returns: {'1M': 1.54, '3M': 7.54, '6M': 7.46, '1Y': 6.25}
- latest_volume: 30,928,700.0000
- average_volume_30d: 49,892,173.3333

## News

13点

理由

- ニュース件数は 10 件で、情報量に応じて 3.0 点を加点しています。
- 見出し・要約から好悪材料を分類できなかったため、センチメントは中立の4.0点としています。
- イベント後の平均株価反応が 1.63% とプラスです。

Evidence

- News
- Events
- Knowledge

使用データ

- news_count: 10
- positive_count: 0
- negative_count: 0
- sentiment_net_ratio: N/A
- event_count: 10
- events_with_price_reaction: 4

## Note

CompassはランキングAIではありません。点数は調査候補を整理するための補助情報であり、理由・根拠・欠損状況と一緒に確認してください。

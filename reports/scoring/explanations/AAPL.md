# AAPL Scoring Explanation

> このスコアは投資判断ではありません。Compassが追加調査の論点を整理するための説明可能な評価です。

## Summary

- Company: Apple Inc.
- Total Score: 57 / 100
- Confidence: Medium
- Signal Strength: Moderate
- Evidence: Company, Events, Financials, Knowledge, News, Prices

## Confidence

Medium

理由

- 利用可能な主要データ領域は5領域中 5 領域です。
- 欠損または計算不可の項目数は 2 件です。
- 主要データは一定程度ありますが、欠損や未取得項目が残っています。
- イベントDBの株価反応が不足しているため、ConfidenceをHighにはしていません。
- Confidenceはデータ充足度のみの評価で、シグナルの強弱はSignal Strengthに分離しています。

## Signal Strength

Moderate

理由

- データが確認できた 100 点満点のうち 57 点を獲得し、シグナル充足率は 57.0% です。
- シグナル強度は Moderate(Strong: 65%以上 / Moderate: 40%以上)です。

## Growth

14点

理由

- revenue_growth(直近4四半期平均) は 14.56% で、プラス成長を維持しています。
- eps_growth(直近4四半期平均) は 20.24% で、+15%以上の成長です。
- eps_growth は直近四半期が前四半期より +6.84pt 高く、成長の加速がみられます。
- 純利益 がプラスで確認できるため加点しています。
- 営業利益 がプラスで確認できるため加点しています。
- 研究開発費が確認でき、将来成長への投資が続いています。
- 売上規模データが取得できないため、規模項目は加点していません。

Evidence

- Financials
- Knowledge

使用データ

- total_revenue: N/A
- eps: 8.8500
- net_income: 132,175,000,000.0000
- operating_income: 158,063,000,000.0000
- research_and_development: 45,765,000,000.0000
- revenue_yoy_growth: 16.3600
- eps_yoy_growth: 28.6600
- revenue_yoy_growth_avg: 14.5600
- eps_yoy_growth_avg: 20.2400
- revenue_growth_quarters: ['2026-Q2', '2026-Q1', '2025-Q4', '2025-Q2']
- eps_growth_quarters: ['2026-Q2', '2026-Q1', '2025-Q4', '2025-Q2']

欠損・計算不可

- total_revenue

## Financial Health

14点

理由

- 現金 がプラスで確認できるため加点しています。
- 自己資本がプラスで、財務基盤を確認できます。
- 総負債/自己資本が 2.61 倍で、負債負担の確認が必要です。
- 長期債務が総負債に対して過度に大きくないため加点しています。
- Current Ratio が 1.02 で、最低限の短期支払余力があります。

Evidence

- Financials
- Knowledge

使用データ

- cash: 36,305,000,000.0000
- total_liabilities: 292,455,000,000.0000
- shareholders_equity: 112,093,000,000.0000
- long_term_debt: 68,208,000,000.0000
- current_ratio: 1.0232

## Valuation

0点

理由

- PER はセクター内 78.57 パーセンタイル / 母数 15 で、相対的な加点は抑えています。
- Forward PER はセクター内 100.00 パーセンタイル / 母数 16 で、相対的な加点は抑えています。
- PEG はセクター内 78.57 パーセンタイル / 母数 15 で、相対的な加点は抑えています。
- PBR はセクター内 100.00 パーセンタイル / 母数 16 で、相対的な加点は抑えています。
- バリュエーションは割安判断ではなく、追加調査のための相対評価です。

Evidence

- Company
- Knowledge

使用データ

- trailing_pe: 36.9006
- forward_pe: 30.8873
- peg_ratio: 3.7500
- price_to_book: 42.3402
- sector_peer_count: 16
- trailing_pe_percentile: 78.5700
- trailing_pe_peer_count: 15
- forward_pe_percentile: 100
- forward_pe_peer_count: 16
- peg_ratio_percentile: 78.5700
- peg_ratio_peer_count: 15
- price_to_book_percentile: 100
- price_to_book_peer_count: 16

## Momentum

16点

理由

- 1M の対SPY超過リターンは +0.70pt で、市場並み以上です。
- 3M の対SPY超過リターンは +7.11pt で、市場並み以上です。
- 6M の対SPY超過リターンが +17.45pt と、市場を大きく上回っています。
- 1Y の対SPY超過リターンが +16.07pt と、市場を大きく上回っています。
- 直近出来高が30日平均の 0.89 倍で、通常水準の流動性があります。

Evidence

- Prices
- Knowledge

使用データ

- 1M: -8.0248
- 3M: -1.3480
- 6M: 9.6818
- 1Y: 18.1621
- benchmark: SPY
- benchmark_returns: {'1M': -8.72, '3M': -8.46, '6M': -7.77, '1Y': 2.09}
- excess_returns: {'1M': 0.7, '3M': 7.11, '6M': 17.45, '1Y': 16.07}
- latest_volume: 39,987,700.0000
- average_volume_30d: 44,867,320.0000

## News

13点

理由

- ニュース件数は 10 件で、情報量に応じて 3.0 点を加点しています。
- ニュース見出し・要約の簡易分類では、好材料 1 件、悪材料 0 件(純比率 +1.00)で、センチメントは 8.0 点です。
- イベントDBはありますが、株価反応が未取得のため、イベント評価は限定的です。

Evidence

- News
- Events
- Knowledge

使用データ

- news_count: 10
- positive_count: 1
- negative_count: 0
- sentiment_net_ratio: 1.0000
- event_count: 10
- events_with_price_reaction: 0

欠損・計算不可

- event_price_reaction

## Note

CompassはランキングAIではありません。点数は調査候補を整理するための補助情報であり、理由・根拠・欠損状況と一緒に確認してください。

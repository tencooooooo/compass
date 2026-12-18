# AMD Scoring Explanation

> このスコアは投資判断ではありません。Compassが追加調査の論点を整理するための説明可能な評価です。

## Summary

- Company: Advanced Micro Devices, Inc.
- Total Score: 61 / 100
- Confidence: Medium
- Signal Strength: Moderate
- Evidence: Company, Events, Financials, Knowledge, News, Prices

## Confidence

Medium

理由

- 利用可能な主要データ領域は5領域中 5 領域です。
- 欠損または計算不可の項目数は 1 件です。
- 主要データは一定程度ありますが、欠損や未取得項目が残っています。
- イベントDBの株価反応が不足しているため、ConfidenceをHighにはしていません。
- Confidenceはデータ充足度のみの評価で、シグナルの強弱はSignal Strengthに分離しています。

## Signal Strength

Moderate

理由

- データが確認できた 100 点満点のうち 61 点を獲得し、シグナル充足率は 61.0% です。
- シグナル強度は Moderate(Strong: 65%以上 / Moderate: 40%以上)です。

## Growth

20点

理由

- revenue_growth(直近4四半期平均) は 42.06% で、+30%以上の高成長です。
- eps_growth(直近4四半期平均) は 100.18% で、+30%以上の高成長です。
- revenue_growth は直近四半期が前四半期より -5.43pt 低く、成長の減速に注意が必要です。
- eps_growth は直近四半期が前四半期より -60.89pt 低く、成長の減速に注意が必要です。
- 純利益 がプラスで確認できるため加点しています。
- 営業利益 がプラスで確認できるため加点しています。
- 研究開発費が確認でき、将来成長への投資が続いています。
- 売上がプラスで確認できます。

Evidence

- Financials
- Knowledge

使用データ

- total_revenue: 34,639,000,000.0000
- eps: 2.6700
- net_income: 4,335,000,000.0000
- operating_income: 3,694,000,000.0000
- research_and_development: 8,091,000,000.0000
- revenue_yoy_growth: 44.6800
- eps_yoy_growth: 94.6700
- revenue_yoy_growth_avg: 42.0600
- eps_yoy_growth_avg: 100.1800
- revenue_growth_quarters: ['2026-Q3', '2026-Q2', '2026-Q1', '2025-Q3']
- eps_growth_quarters: ['2026-Q3', '2026-Q2', '2026-Q1', '2025-Q3']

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

- trailing_pe: 108.3718
- forward_pe: 28.8070
- peg_ratio: 12.8400
- price_to_book: 12.1623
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

8点

理由

- 1M の対SPY超過リターンは -3.96pt と、市場を小幅に下回っています。
- 3M の対SPY超過リターンは -8.14pt と、市場を小幅に下回っています。
- 6M の対SPY超過リターンは -5.75pt と、市場を小幅に下回っています。
- 1Y の対SPY超過リターンが +115.56pt と、市場を大きく上回っています。
- 直近出来高が30日平均の 0.77 倍で、市場関心はやや弱めです。

Evidence

- Prices
- Knowledge

使用データ

- 1M: -9.8814
- 3M: -16.6284
- 6M: -11.3234
- 1Y: 118.9276
- benchmark: SPY
- benchmark_returns: {'1M': -5.92, '3M': -8.49, '6M': -5.57, '1Y': 3.37}
- excess_returns: {'1M': -3.96, '3M': -8.14, '6M': -5.75, '1Y': 115.56}
- latest_volume: 30,240,500.0000
- average_volume_30d: 39,300,946.6667

## News

10点

理由

- ニュース件数は 10 件で、情報量に応じて 3.0 点を加点しています。
- ニュース見出し・要約の簡易分類では、好材料 4 件、悪材料 2 件(純比率 +0.33)で、センチメントは 5.3 点です。
- イベントDBはありますが、株価反応が未取得のため、イベント評価は限定的です。

Evidence

- News
- Events
- Knowledge

使用データ

- news_count: 10
- positive_count: 4
- negative_count: 2
- sentiment_net_ratio: 0.3300
- event_count: 10
- events_with_price_reaction: 0

欠損・計算不可

- event_price_reaction

## Note

CompassはランキングAIではありません。点数は調査候補を整理するための補助情報であり、理由・根拠・欠損状況と一緒に確認してください。

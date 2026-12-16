# MSFT Scoring Explanation

> このスコアは投資判断ではありません。Compassが追加調査の論点を整理するための説明可能な評価です。

## Summary

- Company: Microsoft Corporation
- Total Score: 62 / 100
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

- データが確認できた 100 点満点のうち 62 点を獲得し、シグナル充足率は 62.0% です。
- シグナル強度は Moderate(Strong: 65%以上 / Moderate: 40%以上)です。

## Growth

17点

理由

- revenue_growth(直近4四半期平均) は 18.06% で、+15%以上の成長です。
- eps_growth(直近4四半期平均) は 32.04% で、+30%以上の高成長です。
- eps_growth は直近四半期が前四半期より +8.85pt 高く、成長の加速がみられます。
- 純利益 がプラスで確認できるため加点しています。
- 営業利益 がプラスで確認できるため加点しています。
- 研究開発費が確認でき、将来成長への投資が続いています。
- 売上規模データが取得できないため、規模項目は加点していません。

Evidence

- Financials
- Knowledge

使用データ

- total_revenue: N/A
- eps: 19.1600
- net_income: 133,749,000,000.0000
- operating_income: 155,237,000,000.0000
- research_and_development: 35,562,000,000.0000
- revenue_yoy_growth: 18.8000
- eps_yoy_growth: 32.2600
- revenue_yoy_growth_avg: 18.0600
- eps_yoy_growth_avg: 32.0400
- revenue_growth_quarters: ['2026-Q3', '2026-Q1', '2025-Q4', '2025-Q3']
- eps_growth_quarters: ['2026-Q3', '2026-Q1', '2025-Q4', '2025-Q3']

欠損・計算不可

- total_revenue

## Financial Health

18点

理由

- 現金 がプラスで確認できるため加点しています。
- 自己資本がプラスで、財務基盤を確認できます。
- 総負債/自己資本が 0.71 倍で、負債負担は相対的に抑えられています。
- 長期債務が総負債に対して過度に大きくないため加点しています。
- Current Ratio が 1.23 で、最低限の短期支払余力があります。

Evidence

- Financials
- Knowledge

使用データ

- cash: 20,935,000,000.0000
- total_liabilities: 315,989,000,000.0000
- shareholders_equity: 442,387,000,000.0000
- long_term_debt: 31,067,000,000.0000
- current_ratio: 1.2303

## Valuation

12点

理由

- PER はセクター内 50.00 パーセンタイル / 母数 15 で、中位レンジです。
- Forward PER はセクター内 66.67 パーセンタイル / 母数 16 で、中位レンジです。
- PEG はセクター内 50.00 パーセンタイル / 母数 15 で、中位レンジです。
- PBR はセクター内 53.33 パーセンタイル / 母数 16 で、中位レンジです。
- バリュエーションは割安判断ではなく、追加調査のための相対評価です。

Evidence

- Company
- Knowledge

使用データ

- trailing_pe: 22.0397
- forward_pe: 17.4469
- peg_ratio: 1.3600
- price_to_book: 6.6657
- sector_peer_count: 16
- trailing_pe_percentile: 50.0000
- trailing_pe_peer_count: 15
- forward_pe_percentile: 66.6700
- forward_pe_peer_count: 16
- peg_ratio_percentile: 50.0000
- peg_ratio_peer_count: 15
- price_to_book_percentile: 53.3300
- price_to_book_peer_count: 16

## Momentum

6点

理由

- 1M の対SPY超過リターンは -10.17pt と、市場を大きく下回っています。
- 3M の対SPY超過リターンは -4.82pt と、市場を小幅に下回っています。
- 6M の対SPY超過リターンが +16.12pt と、市場を大きく上回っています。
- 1Y の対SPY超過リターンは -12.74pt と、市場を大きく下回っています。
- 直近出来高が30日平均の 0.22 倍で、市場関心はやや弱めです。

Evidence

- Prices
- Knowledge

使用データ

- 1M: -18.0886
- 3M: -12.4786
- 6M: 9.1652
- 1Y: -9.7570
- benchmark: SPY
- benchmark_returns: {'1M': -7.92, '3M': -7.65, '6M': -6.96, '1Y': 2.98}
- excess_returns: {'1M': -10.17, '3M': -4.82, '6M': 16.12, '1Y': -12.74}
- latest_volume: 6,154,642.0000
- average_volume_30d: 27,483,278.0667

## News

9点

理由

- ニュース件数は 10 件で、情報量に応じて 3.0 点を加点しています。
- ニュース見出し・要約の簡易分類では、好材料 2 件、悪材料 2 件(純比率 +0.00)で、センチメントは 4.0 点です。
- イベントDBはありますが、株価反応が未取得のため、イベント評価は限定的です。

Evidence

- News
- Events
- Knowledge

使用データ

- news_count: 10
- positive_count: 2
- negative_count: 2
- sentiment_net_ratio: 0.0000
- event_count: 10
- events_with_price_reaction: 0

欠損・計算不可

- event_price_reaction

## Note

CompassはランキングAIではありません。点数は調査候補を整理するための補助情報であり、理由・根拠・欠損状況と一緒に確認してください。

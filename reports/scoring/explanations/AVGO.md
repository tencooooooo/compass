# AVGO Scoring Explanation

> このスコアは投資判断ではありません。Compassが追加調査の論点を整理するための説明可能な評価です。

## Summary

- Company: Broadcom Inc.
- Total Score: 63 / 100
- Confidence: Medium
- Signal Strength: Moderate
- Evidence: Company, Events, Financials, Knowledge, News, Prices

## Confidence

Medium

理由

- 利用可能な主要データ領域は5領域中 5 領域です。
- 欠損または計算不可の項目数は 4 件です。
- 主要データは一定程度ありますが、欠損や未取得項目が残っています。
- イベントDBの株価反応が不足しているため、ConfidenceをHighにはしていません。
- Confidenceはデータ充足度のみの評価で、シグナルの強弱はSignal Strengthに分離しています。

## Signal Strength

Moderate

理由

- データが確認できた 100 点満点のうち 63 点を獲得し、シグナル充足率は 63.0% です。
- シグナル強度は Moderate(Strong: 65%以上 / Moderate: 40%以上)です。

## Growth

13点

理由

- revenue_growth(直近4四半期平均) は 46.22% で、+30%以上の高成長です。
- eps_growth(直近4四半期平均) は 161.20% で、+30%以上の高成長です。
- revenue_growth は直近四半期が前四半期より +37.63pt 高く、成長の加速がみられます。
- eps_growth は直近四半期が前四半期より +129.85pt 高く、成長の加速がみられます。
- 純利益 が取得できないため、この項目は加点していません。
- 営業利益 が取得できないため、この項目は加点していません。
- 研究開発費が取得できないため、R&D項目は加点していません。
- 売上規模が大きく、事業規模の強さが確認できます。

Evidence

- Financials
- Knowledge

使用データ

- total_revenue: 106,531,000,000.0000
- eps: 9.5600
- net_income: N/A
- operating_income: N/A
- research_and_development: N/A
- revenue_yoy_growth: 85.5000
- eps_yoy_growth: 215.2900
- revenue_yoy_growth_avg: 46.2200
- eps_yoy_growth_avg: 161.2000
- revenue_growth_quarters: ['2026-Q3', '2026-Q2', '2026-Q1', '2025-Q3']
- eps_growth_quarters: ['2026-Q3', '2026-Q2', '2026-Q1', '2025-Q3']

欠損・計算不可

- 純利益
- 営業利益
- research_and_development

## Financial Health

17点

理由

- 現金 がプラスで確認できるため加点しています。
- 自己資本がプラスで、財務基盤を確認できます。
- 総負債/自己資本が 1.10 倍で、負債負担は中程度です。
- 長期債務が確認できるため、返済負担の継続確認が必要です。
- Current Ratio が 1.71 で、短期支払余力が確認できます。

Evidence

- Financials
- Knowledge

使用データ

- cash: 16,178,000,000.0000
- total_liabilities: 89,800,000,000.0000
- shareholders_equity: 81,292,000,000.0000
- long_term_debt: 61,984,000,000.0000
- current_ratio: 1.7054

## Valuation

6点

理由

- PER はセクター内 85.71 パーセンタイル / 母数 15 で、相対的な加点は抑えています。
- Forward PER はセクター内 40.00 パーセンタイル / 母数 16 で、中位レンジです。
- PEG はセクター内 28.57 パーセンタイル / 母数 15 で、中位レンジです。
- PBR はセクター内 93.33 パーセンタイル / 母数 16 で、相対的な加点は抑えています。
- バリュエーションは割安判断ではなく、追加調査のための相対評価です。

Evidence

- Company
- Knowledge

使用データ

- trailing_pe: 41.7766
- forward_pe: 12.6244
- peg_ratio: 0.9700
- price_to_book: 16.5415
- sector_peer_count: 16
- trailing_pe_percentile: 85.7100
- trailing_pe_peer_count: 15
- forward_pe_percentile: 40.0000
- forward_pe_peer_count: 16
- peg_ratio_percentile: 28.5700
- peg_ratio_peer_count: 15
- price_to_book_percentile: 93.3300
- price_to_book_peer_count: 16

## Momentum

18点

理由

- 1M の対SPY超過リターンが +13.03pt と、市場を大きく上回っています。
- 3M の対SPY超過リターンが +14.98pt と、市場を大きく上回っています。
- 6M の対SPY超過リターンは +5.26pt で、市場並み以上です。
- 1Y の対SPY超過リターンが +12.66pt と、市場を大きく上回っています。
- 直近出来高が30日平均の 0.81 倍で、通常水準の流動性があります。

Evidence

- Prices
- Knowledge

使用データ

- 1M: 15.5423
- 3M: 9.8720
- 6M: 5.5522
- 1Y: 22.3189
- benchmark: SPY
- benchmark_returns: {'1M': 2.51, '3M': -5.11, '6M': 0.29, '1Y': 9.65}
- excess_returns: {'1M': 13.03, '3M': 14.98, '6M': 5.26, '1Y': 12.66}
- latest_volume: 28,989,400.0000
- average_volume_30d: 35,610,026.6667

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

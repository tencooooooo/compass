# NKE Scoring Explanation

> このスコアは投資判断ではありません。Compassが追加調査の論点を整理するための説明可能な評価です。

## Summary

- Company: NIKE, Inc.
- Total Score: 50 / 100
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

- データが確認できた 100 点満点のうち 50 点を獲得し、シグナル充足率は 50.0% です。
- シグナル強度は Moderate(Strong: 65%以上 / Moderate: 40%以上)です。

## Growth

6点

理由

- revenue_growth(直近4四半期平均) は -3.74% で、前年同期比ではマイナスです。
- eps_growth(直近4四半期平均) は -24.87% で、前年同期比ではマイナスです。
- revenue_growth は直近四半期が前四半期より -6.97pt 低く、成長の減速に注意が必要です。
- eps_growth は直近四半期が前四半期より -28.15pt 低く、成長の減速に注意が必要です。
- 純利益 がプラスで確認できるため加点しています。
- 営業利益 がプラスで確認できるため加点しています。
- 研究開発費が取得できないため、R&D項目は加点していません。
- 売上がプラスで確認できます。

Evidence

- Financials
- Knowledge

使用データ

- total_revenue: 46,398,000,000.0000
- eps: 2.1000
- net_income: 3,108,000,000.0000
- operating_income: 3,797,000,000.0000
- research_and_development: N/A
- revenue_yoy_growth: -11.3000
- eps_yoy_growth: -30.1900
- revenue_yoy_growth_avg: -3.7400
- eps_yoy_growth_avg: -24.8700
- revenue_growth_quarters: ['2026-Q4', '2026-Q3', '2026-Q1', '2025-Q4']
- eps_growth_quarters: ['2026-Q4', '2026-Q3', '2026-Q1', '2025-Q4']

欠損・計算不可

- research_and_development

## Financial Health

18点

理由

- 現金 がプラスで確認できるため加点しています。
- 自己資本がプラスで、財務基盤を確認できます。
- 総負債/自己資本が 1.58 倍で、負債負担は中程度です。
- 長期債務が総負債に対して過度に大きくないため加点しています。
- Current Ratio が 1.96 で、短期支払余力が確認できます。

Evidence

- Financials
- Knowledge

使用データ

- cash: 7,563,000,000.0000
- total_liabilities: 23,545,000,000.0000
- shareholders_equity: 14,865,000,000.0000
- long_term_debt: 5,942,000,000.0000
- current_ratio: 1.9609

## Valuation

13点

理由

- PER はセクター内 22.22 パーセンタイル / 母数 10 で、相対的に割安寄りです。
- Forward PER はセクター内 77.78 パーセンタイル / 母数 10 で、相対的な加点は抑えています。
- PEG はセクター内 66.67 パーセンタイル / 母数 10 で、中位レンジです。
- PBR はセクター内 0.00 パーセンタイル / 母数 5 で、相対的に割安寄りです。
- バリュエーションは割安判断ではなく、追加調査のための相対評価です。

Evidence

- Company
- Knowledge

使用データ

- trailing_pe: 18.2416
- forward_pe: 25.3302
- peg_ratio: 6.0300
- price_to_book: 3.1033
- sector_peer_count: 10
- trailing_pe_percentile: 22.2200
- trailing_pe_peer_count: 10
- forward_pe_percentile: 77.7800
- forward_pe_peer_count: 10
- peg_ratio_percentile: 66.6700
- peg_ratio_peer_count: 10
- price_to_book_percentile: 0
- price_to_book_peer_count: 5

## Momentum

2点

理由

- 1M の対SPY超過リターンは -10.85pt と、市場を大きく下回っています。
- 3M の対SPY超過リターンは -2.35pt と、市場を小幅に下回っています。
- 6M の対SPY超過リターンは -15.94pt と、市場を大きく下回っています。
- 1Y の対SPY超過リターンは -50.90pt と、市場を大きく下回っています。
- 直近出来高が30日平均の 0.63 倍で、市場関心はやや弱めです。

Evidence

- Prices
- Knowledge

使用データ

- 1M: -9.4263
- 3M: -5.6861
- 6M: -16.7828
- 1Y: -43.0574
- benchmark: SPY
- benchmark_returns: {'1M': 1.42, '3M': -3.34, '6M': -0.84, '1Y': 7.84}
- excess_returns: {'1M': -10.85, '3M': -2.35, '6M': -15.94, '1Y': -50.9}
- latest_volume: 16,932,600.0000
- average_volume_30d: 26,730,786.6667

## News

11点

理由

- ニュース件数は 10 件で、情報量に応じて 3.0 点を加点しています。
- ニュース見出し・要約の簡易分類では、好材料 2 件、悪材料 2 件(純比率 +0.00)で、センチメントは 4.0 点です。
- イベント後の平均株価反応が -0.80% と中立圏です。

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
- events_with_price_reaction: 3

## Note

CompassはランキングAIではありません。点数は調査候補を整理するための補助情報であり、理由・根拠・欠損状況と一緒に確認してください。

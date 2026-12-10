# Feedback Summary

> このレポートはKnowledgeを自動更新しません。Validation結果から改善候補を人間へ提示するためのFeedbackです。

## Overview

- 生成日時: 2026-12-10T05:06:02.797245-05:00
- Validation件数: 5010
- 完了済みValidation: 2140
- 未完了Validation: 2870
- 成功率: 43.74%
- 失敗率: 45.05%
- Result Counts(期間完了分): {'Excellent': 718, 'Poor': 964, 'Neutral': 240, 'Good': 218}

## Discovery Accuracy

| Result | Total | Completed | Success Rate | Failure Rate |
| --- | --- | --- | --- | --- |
| Excellent | 718 | 718 | 100.00% | 0.00% |
| Good | 218 | 218 | 100.00% | 0.00% |
| Neutral | 3110 | 240 | 0.00% | 0.00% |
| Poor | 964 | 964 | 0.00% | 100.00% |

## Score Accuracy

| Score Bucket | Total | Completed | Result Counts |
| --- | --- | --- | --- |
| High Score (75+) | 0 | 0 | {'Excellent': 0, 'Good': 0, 'Neutral': 0, 'Poor': 0, 'Unknown': 0, 'Pending': 0} |
| Mid Score (60-74) | 3415 | 1412 | {'Excellent': 488, 'Good': 137, 'Neutral': 153, 'Poor': 634, 'Unknown': 0, 'Pending': 2003} |
| Low Score (<60) | 1595 | 728 | {'Excellent': 230, 'Good': 81, 'Neutral': 87, 'Poor': 330, 'Unknown': 0, 'Pending': 867} |
| Unknown | 0 | 0 | {'Excellent': 0, 'Good': 0, 'Neutral': 0, 'Poor': 0, 'Unknown': 0, 'Pending': 0} |

## Confidence Accuracy

| Confidence | Total | Completed | Success Rate | Failure Rate | Neutral |
| --- | --- | --- | --- | --- | --- |
| High | 2785 | 1267 | 50.20% | 40.57% | 117 |
| Medium | 2225 | 873 | 34.36% | 51.55% | 123 |

## Signal Strength Accuracy

Confidence(データ充足度)と分離したシグナル強度別の成績です。分離導入前の検証行はUnknownに集計されます。

| Signal Strength | Total | Completed | Success Rate | Failure Rate | Neutral |
| --- | --- | --- | --- | --- | --- |
| Strong | 3745 | 1555 | 41.93% | 46.62% | 178 |
| Moderate | 805 | 309 | 46.28% | 42.39% | 35 |
| Unknown | 460 | 276 | 51.09% | 39.13% | 27 |

## Sector Accuracy

| Sector | Total | Completed | Success Rate | Failure Rate | Neutral |
| --- | --- | --- | --- | --- | --- |
| Communication Services | 995 | 436 | 39.68% | 49.08% | 49 |
| Consumer Cyclical | 425 | 162 | 29.01% | 50.62% | 33 |
| Technology | 3590 | 1542 | 46.43% | 43.32% | 158 |

## Event Accuracy

| Event Bucket | Total | Completed | Result Counts |
| --- | --- | --- | --- |
| Has Events | 5010 | 2140 | {'Excellent': 718, 'Good': 218, 'Neutral': 240, 'Poor': 964, 'Unknown': 0, 'Pending': 2870} |
| No Events | 0 | 0 | {'Excellent': 0, 'Good': 0, 'Neutral': 0, 'Poor': 0, 'Unknown': 0, 'Pending': 0} |

## Success Patterns

- Momentum: 2876 件 / 例: 1Mモメンタムは -3.89% と弱めですが、大きな崩れではありません。
- Growth: 2808 件 / 例: Scoring EngineのGrowthが 20/20 で、成長性の基礎条件が確認できます。
- Financial Health: 1869 件 / 例: Financial Healthが 12/20 で、継続調査に必要な財務基盤を評価しています。
- News: 936 件 / 例: Newsスコアが 16/20 で、材料の量と市場関心を候補評価に反映しています。
- R&D: 871 件 / 例: 研究開発費が確認でき、将来成長への投資シグナルがあります。

## Failure Patterns

- Momentum: 3001 件 / 例: 1Mモメンタムが 6.03% とプラス圏です。
- Growth: 2892 件 / 例: Scoring EngineのGrowthが 18/20 で、成長性の基礎条件が確認できます。
- Financial Health: 1911 件 / 例: Financial Healthが 20/20 で、継続調査に必要な財務基盤を評価しています。
- News: 964 件 / 例: Newsスコアが 12/20 で、材料の量と市場関心を候補評価に反映しています。
- R&D: 872 件 / 例: 研究開発費が確認でき、将来成長への投資シグナルがあります。

## Notes

Feedback EngineはLearning Engineではありません。改善候補を生成し、Knowledge更新は人間のレビュー後に行います。

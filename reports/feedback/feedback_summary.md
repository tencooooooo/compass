# Feedback Summary

> このレポートはKnowledgeを自動更新しません。Validation結果から改善候補を人間へ提示するためのFeedbackです。

## Overview

- 生成日時: 2026-12-29T21:22:09.352564-05:00
- Validation件数: 5815
- 完了済みValidation: 2604
- 未完了Validation: 3211
- 成功率: 43.43%
- 失敗率: 46.74%
- Result Counts(期間完了分): {'Excellent': 867, 'Poor': 1217, 'Neutral': 256, 'Good': 264}

## Discovery Accuracy

| Result | Total | Completed | Success Rate | Failure Rate |
| --- | --- | --- | --- | --- |
| Excellent | 867 | 867 | 100.00% | 0.00% |
| Good | 264 | 264 | 100.00% | 0.00% |
| Neutral | 3467 | 256 | 0.00% | 0.00% |
| Poor | 1217 | 1217 | 0.00% | 100.00% |

## Score Accuracy

| Score Bucket | Total | Completed | Result Counts |
| --- | --- | --- | --- |
| High Score (75+) | 0 | 0 | {'Excellent': 0, 'Good': 0, 'Neutral': 0, 'Poor': 0, 'Unknown': 0, 'Pending': 0} |
| Mid Score (60-74) | 3215 | 1343 | {'Excellent': 520, 'Good': 135, 'Neutral': 135, 'Poor': 553, 'Unknown': 0, 'Pending': 1872} |
| Low Score (<60) | 2600 | 1261 | {'Excellent': 347, 'Good': 129, 'Neutral': 121, 'Poor': 664, 'Unknown': 0, 'Pending': 1339} |
| Unknown | 0 | 0 | {'Excellent': 0, 'Good': 0, 'Neutral': 0, 'Poor': 0, 'Unknown': 0, 'Pending': 0} |

## Confidence Accuracy

| Confidence | Total | Completed | Success Rate | Failure Rate | Neutral |
| --- | --- | --- | --- | --- | --- |
| High | 3020 | 1496 | 47.39% | 44.05% | 128 |
| Medium | 2795 | 1108 | 38.09% | 50.36% | 128 |

## Signal Strength Accuracy

Confidence(データ充足度)と分離したシグナル強度別の成績です。分離導入前の検証行はUnknownに集計されます。

| Signal Strength | Total | Completed | Success Rate | Failure Rate | Neutral |
| --- | --- | --- | --- | --- | --- |
| Strong | 4365 | 1914 | 41.85% | 48.07% | 193 |
| Moderate | 990 | 406 | 45.57% | 45.57% | 36 |
| Unknown | 460 | 284 | 51.06% | 39.44% | 27 |

## Sector Accuracy

| Sector | Total | Completed | Success Rate | Failure Rate | Neutral |
| --- | --- | --- | --- | --- | --- |
| Communication Services | 1205 | 532 | 45.68% | 44.17% | 54 |
| Consumer Cyclical | 505 | 211 | 37.44% | 45.97% | 35 |
| Technology | 4105 | 1861 | 43.47% | 47.56% | 167 |

## Event Accuracy

| Event Bucket | Total | Completed | Result Counts |
| --- | --- | --- | --- |
| Has Events | 5815 | 2604 | {'Excellent': 867, 'Good': 264, 'Neutral': 256, 'Poor': 1217, 'Unknown': 0, 'Pending': 3211} |
| No Events | 0 | 0 | {'Excellent': 0, 'Good': 0, 'Neutral': 0, 'Poor': 0, 'Unknown': 0, 'Pending': 0} |

## Success Patterns

- Momentum: 3562 件 / 例: 1Mモメンタムは -3.89% と弱めですが、大きな崩れではありません。
- Growth: 3344 件 / 例: Scoring EngineのGrowthが 20/20 で、成長性の基礎条件が確認できます。
- Financial Health: 2258 件 / 例: Financial Healthが 12/20 で、継続調査に必要な財務基盤を評価しています。
- News: 1146 件 / 例: Newsスコアが 16/20 で、材料の量と市場関心を候補評価に反映しています。
- R&D: 1000 件 / 例: 研究開発費が確認でき、将来成長への投資シグナルがあります。

## Failure Patterns

- Momentum: 3802 件 / 例: 1Mモメンタムが 6.03% とプラス圏です。
- Growth: 3624 件 / 例: Scoring EngineのGrowthが 18/20 で、成長性の基礎条件が確認できます。
- Financial Health: 2412 件 / 例: Financial Healthが 20/20 で、継続調査に必要な財務基盤を評価しています。
- News: 1223 件 / 例: Newsスコアが 12/20 で、材料の量と市場関心を候補評価に反映しています。
- R&D: 1109 件 / 例: 研究開発費が確認でき、将来成長への投資シグナルがあります。

## Notes

Feedback EngineはLearning Engineではありません。改善候補を生成し、Knowledge更新は人間のレビュー後に行います。

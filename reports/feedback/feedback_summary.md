# Feedback Summary

> このレポートはKnowledgeを自動更新しません。Validation結果から改善候補を人間へ提示するためのFeedbackです。

## Overview

- 生成日時: 2026-12-17T20:07:09.693248-05:00
- Validation件数: 5290
- 完了済みValidation: 2313
- 未完了Validation: 2977
- 成功率: 42.97%
- 失敗率: 46.65%
- Result Counts(期間完了分): {'Excellent': 762, 'Poor': 1079, 'Neutral': 240, 'Good': 232}

## Discovery Accuracy

| Result | Total | Completed | Success Rate | Failure Rate |
| --- | --- | --- | --- | --- |
| Excellent | 762 | 762 | 100.00% | 0.00% |
| Good | 232 | 232 | 100.00% | 0.00% |
| Neutral | 3217 | 240 | 0.00% | 0.00% |
| Poor | 1079 | 1079 | 0.00% | 100.00% |

## Score Accuracy

| Score Bucket | Total | Completed | Result Counts |
| --- | --- | --- | --- |
| High Score (75+) | 330 | 140 | {'Excellent': 17, 'Good': 31, 'Neutral': 29, 'Poor': 63, 'Unknown': 0, 'Pending': 190} |
| Mid Score (60-74) | 4215 | 1829 | {'Excellent': 642, 'Good': 166, 'Neutral': 180, 'Poor': 841, 'Unknown': 0, 'Pending': 2386} |
| Low Score (<60) | 745 | 344 | {'Excellent': 103, 'Good': 35, 'Neutral': 31, 'Poor': 175, 'Unknown': 0, 'Pending': 401} |
| Unknown | 0 | 0 | {'Excellent': 0, 'Good': 0, 'Neutral': 0, 'Poor': 0, 'Unknown': 0, 'Pending': 0} |

## Confidence Accuracy

| Confidence | Total | Completed | Success Rate | Failure Rate | Neutral |
| --- | --- | --- | --- | --- | --- |
| High | 2805 | 1366 | 48.39% | 43.05% | 117 |
| Medium | 2485 | 947 | 35.16% | 51.85% | 123 |

## Signal Strength Accuracy

Confidence(データ充足度)と分離したシグナル強度別の成績です。分離導入前の検証行はUnknownに集計されます。

| Signal Strength | Total | Completed | Success Rate | Failure Rate | Neutral |
| --- | --- | --- | --- | --- | --- |
| Strong | 3925 | 1691 | 41.16% | 48.31% | 178 |
| Moderate | 905 | 346 | 45.38% | 44.51% | 35 |
| Unknown | 460 | 276 | 51.09% | 39.13% | 27 |

## Sector Accuracy

| Sector | Total | Completed | Success Rate | Failure Rate | Neutral |
| --- | --- | --- | --- | --- | --- |
| Communication Services | 1060 | 472 | 42.58% | 47.03% | 49 |
| Consumer Cyclical | 455 | 177 | 32.20% | 49.15% | 33 |
| Technology | 3775 | 1664 | 44.23% | 46.27% | 158 |

## Event Accuracy

| Event Bucket | Total | Completed | Result Counts |
| --- | --- | --- | --- |
| Has Events | 5290 | 2313 | {'Excellent': 762, 'Good': 232, 'Neutral': 240, 'Poor': 1079, 'Unknown': 0, 'Pending': 2977} |
| No Events | 0 | 0 | {'Excellent': 0, 'Good': 0, 'Neutral': 0, 'Poor': 0, 'Unknown': 0, 'Pending': 0} |

## Success Patterns

- Momentum: 3078 件 / 例: 1Mモメンタムは -3.89% と弱めですが、大きな崩れではありません。
- Growth: 2976 件 / 例: Scoring EngineのGrowthが 20/20 で、成長性の基礎条件が確認できます。
- Financial Health: 1985 件 / 例: Financial Healthが 12/20 で、継続調査に必要な財務基盤を評価しています。
- News: 997 件 / 例: Newsスコアが 16/20 で、材料の量と市場関心を候補評価に反映しています。
- R&D: 904 件 / 例: 研究開発費が確認でき、将来成長への投資シグナルがあります。

## Failure Patterns

- Momentum: 3369 件 / 例: 1Mモメンタムが 6.03% とプラス圏です。
- Growth: 3221 件 / 例: Scoring EngineのGrowthが 18/20 で、成長性の基礎条件が確認できます。
- Financial Health: 2137 件 / 例: Financial Healthが 20/20 で、継続調査に必要な財務基盤を評価しています。
- News: 1082 件 / 例: Newsスコアが 12/20 で、材料の量と市場関心を候補評価に反映しています。
- R&D: 981 件 / 例: 研究開発費が確認でき、将来成長への投資シグナルがあります。

## Notes

Feedback EngineはLearning Engineではありません。改善候補を生成し、Knowledge更新は人間のレビュー後に行います。

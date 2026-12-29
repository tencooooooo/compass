# Feedback Summary

> このレポートはKnowledgeを自動更新しません。Validation結果から改善候補を人間へ提示するためのFeedbackです。

## Overview

- 生成日時: 2026-12-28T23:06:37.044213-05:00
- Validation件数: 5760
- 完了済みValidation: 2604
- 未完了Validation: 3156
- 成功率: 43.43%
- 失敗率: 46.74%
- Result Counts(期間完了分): {'Excellent': 867, 'Poor': 1217, 'Neutral': 256, 'Good': 264}

## Discovery Accuracy

| Result | Total | Completed | Success Rate | Failure Rate |
| --- | --- | --- | --- | --- |
| Excellent | 867 | 867 | 100.00% | 0.00% |
| Good | 264 | 264 | 100.00% | 0.00% |
| Neutral | 3412 | 256 | 0.00% | 0.00% |
| Poor | 1217 | 1217 | 0.00% | 100.00% |

## Score Accuracy

| Score Bucket | Total | Completed | Result Counts |
| --- | --- | --- | --- |
| High Score (75+) | 365 | 161 | {'Excellent': 34, 'Good': 34, 'Neutral': 30, 'Poor': 63, 'Unknown': 0, 'Pending': 204} |
| Mid Score (60-74) | 3260 | 1413 | {'Excellent': 558, 'Good': 131, 'Neutral': 128, 'Poor': 596, 'Unknown': 0, 'Pending': 1847} |
| Low Score (<60) | 2135 | 1030 | {'Excellent': 275, 'Good': 99, 'Neutral': 98, 'Poor': 558, 'Unknown': 0, 'Pending': 1105} |
| Unknown | 0 | 0 | {'Excellent': 0, 'Good': 0, 'Neutral': 0, 'Poor': 0, 'Unknown': 0, 'Pending': 0} |

## Confidence Accuracy

| Confidence | Total | Completed | Success Rate | Failure Rate | Neutral |
| --- | --- | --- | --- | --- | --- |
| High | 3005 | 1496 | 47.39% | 44.05% | 128 |
| Medium | 2755 | 1108 | 38.09% | 50.36% | 128 |

## Signal Strength Accuracy

Confidence(データ充足度)と分離したシグナル強度別の成績です。分離導入前の検証行はUnknownに集計されます。

| Signal Strength | Total | Completed | Success Rate | Failure Rate | Neutral |
| --- | --- | --- | --- | --- | --- |
| Strong | 4320 | 1914 | 41.85% | 48.07% | 193 |
| Moderate | 980 | 406 | 45.57% | 45.57% | 36 |
| Unknown | 460 | 284 | 51.06% | 39.44% | 27 |

## Sector Accuracy

| Sector | Total | Completed | Success Rate | Failure Rate | Neutral |
| --- | --- | --- | --- | --- | --- |
| Communication Services | 1190 | 532 | 45.68% | 44.17% | 54 |
| Consumer Cyclical | 500 | 211 | 37.44% | 45.97% | 35 |
| Technology | 4070 | 1861 | 43.47% | 47.56% | 167 |

## Event Accuracy

| Event Bucket | Total | Completed | Result Counts |
| --- | --- | --- | --- |
| Has Events | 5760 | 2604 | {'Excellent': 867, 'Good': 264, 'Neutral': 256, 'Poor': 1217, 'Unknown': 0, 'Pending': 3156} |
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

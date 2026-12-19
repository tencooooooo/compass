# Feedback Summary

> このレポートはKnowledgeを自動更新しません。Validation結果から改善候補を人間へ提示するためのFeedbackです。

## Overview

- 生成日時: 2026-12-18T20:00:09.982563-05:00
- Validation件数: 5375
- 完了済みValidation: 2379
- 未完了Validation: 2996
- 成功率: 43.38%
- 失敗率: 46.36%
- Result Counts(期間完了分): {'Excellent': 792, 'Poor': 1103, 'Neutral': 244, 'Good': 240}

## Discovery Accuracy

| Result | Total | Completed | Success Rate | Failure Rate |
| --- | --- | --- | --- | --- |
| Excellent | 792 | 792 | 100.00% | 0.00% |
| Good | 240 | 240 | 100.00% | 0.00% |
| Neutral | 3240 | 244 | 0.00% | 0.00% |
| Poor | 1103 | 1103 | 0.00% | 100.00% |

## Score Accuracy

| Score Bucket | Total | Completed | Result Counts |
| --- | --- | --- | --- |
| High Score (75+) | 875 | 389 | {'Excellent': 122, 'Good': 59, 'Neutral': 70, 'Poor': 138, 'Unknown': 0, 'Pending': 486} |
| Mid Score (60-74) | 4325 | 1912 | {'Excellent': 645, 'Good': 177, 'Neutral': 168, 'Poor': 922, 'Unknown': 0, 'Pending': 2413} |
| Low Score (<60) | 175 | 78 | {'Excellent': 25, 'Good': 4, 'Neutral': 6, 'Poor': 43, 'Unknown': 0, 'Pending': 97} |
| Unknown | 0 | 0 | {'Excellent': 0, 'Good': 0, 'Neutral': 0, 'Poor': 0, 'Unknown': 0, 'Pending': 0} |

## Confidence Accuracy

| Confidence | Total | Completed | Success Rate | Failure Rate | Neutral |
| --- | --- | --- | --- | --- | --- |
| High | 2855 | 1394 | 48.28% | 43.11% | 120 |
| Medium | 2520 | 985 | 36.45% | 50.96% | 124 |

## Signal Strength Accuracy

Confidence(データ充足度)と分離したシグナル強度別の成績です。分離導入前の検証行はUnknownに集計されます。

| Signal Strength | Total | Completed | Success Rate | Failure Rate | Neutral |
| --- | --- | --- | --- | --- | --- |
| Strong | 3995 | 1742 | 41.68% | 47.93% | 181 |
| Moderate | 920 | 361 | 45.71% | 44.32% | 36 |
| Unknown | 460 | 276 | 51.09% | 39.13% | 27 |

## Sector Accuracy

| Sector | Total | Completed | Success Rate | Failure Rate | Neutral |
| --- | --- | --- | --- | --- | --- |
| Communication Services | 1080 | 483 | 43.06% | 46.79% | 49 |
| Consumer Cyclical | 465 | 185 | 34.05% | 47.03% | 35 |
| Technology | 3830 | 1711 | 44.48% | 46.17% | 160 |

## Event Accuracy

| Event Bucket | Total | Completed | Result Counts |
| --- | --- | --- | --- |
| Has Events | 5375 | 2379 | {'Excellent': 792, 'Good': 240, 'Neutral': 244, 'Poor': 1103, 'Unknown': 0, 'Pending': 2996} |
| No Events | 0 | 0 | {'Excellent': 0, 'Good': 0, 'Neutral': 0, 'Poor': 0, 'Unknown': 0, 'Pending': 0} |

## Success Patterns

- Momentum: 3218 件 / 例: 1Mモメンタムは -3.89% と弱めですが、大きな崩れではありません。
- Growth: 3069 件 / 例: Scoring EngineのGrowthが 20/20 で、成長性の基礎条件が確認できます。
- Financial Health: 2060 件 / 例: Financial Healthが 12/20 で、継続調査に必要な財務基盤を評価しています。
- News: 1038 件 / 例: Newsスコアが 16/20 で、材料の量と市場関心を候補評価に反映しています。
- R&D: 935 件 / 例: 研究開発費が確認でき、将来成長への投資シグナルがあります。

## Failure Patterns

- Momentum: 3450 件 / 例: 1Mモメンタムが 6.03% とプラス圏です。
- Growth: 3284 件 / 例: Scoring EngineのGrowthが 18/20 で、成長性の基礎条件が確認できます。
- Financial Health: 2185 件 / 例: Financial Healthが 20/20 で、継続調査に必要な財務基盤を評価しています。
- News: 1109 件 / 例: Newsスコアが 12/20 で、材料の量と市場関心を候補評価に反映しています。
- R&D: 1002 件 / 例: 研究開発費が確認でき、将来成長への投資シグナルがあります。

## Notes

Feedback EngineはLearning Engineではありません。改善候補を生成し、Knowledge更新は人間のレビュー後に行います。

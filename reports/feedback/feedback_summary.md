# Feedback Summary

> このレポートはKnowledgeを自動更新しません。Validation結果から改善候補を人間へ提示するためのFeedbackです。

## Overview

- 生成日時: 2026-12-11T06:17:57.865890-05:00
- Validation件数: 5060
- 完了済みValidation: 2180
- 未完了Validation: 2880
- 成功率: 43.58%
- 失敗率: 45.41%
- Result Counts(期間完了分): {'Excellent': 729, 'Poor': 990, 'Neutral': 240, 'Good': 221}

## Discovery Accuracy

| Result | Total | Completed | Success Rate | Failure Rate |
| --- | --- | --- | --- | --- |
| Excellent | 729 | 729 | 100.00% | 0.00% |
| Good | 221 | 221 | 100.00% | 0.00% |
| Neutral | 3120 | 240 | 0.00% | 0.00% |
| Poor | 990 | 990 | 0.00% | 100.00% |

## Score Accuracy

| Score Bucket | Total | Completed | Result Counts |
| --- | --- | --- | --- |
| High Score (75+) | 0 | 0 | {'Excellent': 0, 'Good': 0, 'Neutral': 0, 'Poor': 0, 'Unknown': 0, 'Pending': 0} |
| Mid Score (60-74) | 2720 | 1152 | {'Excellent': 351, 'Good': 118, 'Neutral': 139, 'Poor': 544, 'Unknown': 0, 'Pending': 1568} |
| Low Score (<60) | 2340 | 1028 | {'Excellent': 378, 'Good': 103, 'Neutral': 101, 'Poor': 446, 'Unknown': 0, 'Pending': 1312} |
| Unknown | 0 | 0 | {'Excellent': 0, 'Good': 0, 'Neutral': 0, 'Poor': 0, 'Unknown': 0, 'Pending': 0} |

## Confidence Accuracy

| Confidence | Total | Completed | Success Rate | Failure Rate | Neutral |
| --- | --- | --- | --- | --- | --- |
| High | 2785 | 1296 | 49.61% | 41.36% | 117 |
| Medium | 2275 | 884 | 34.73% | 51.36% | 123 |

## Signal Strength Accuracy

Confidence(データ充足度)と分離したシグナル強度別の成績です。分離導入前の検証行はUnknownに集計されます。

| Signal Strength | Total | Completed | Success Rate | Failure Rate | Neutral |
| --- | --- | --- | --- | --- | --- |
| Strong | 3770 | 1586 | 41.68% | 47.10% | 178 |
| Moderate | 830 | 318 | 46.54% | 42.45% | 35 |
| Unknown | 460 | 276 | 51.09% | 39.13% | 27 |

## Sector Accuracy

| Sector | Total | Completed | Success Rate | Failure Rate | Neutral |
| --- | --- | --- | --- | --- | --- |
| Communication Services | 1005 | 445 | 40.45% | 48.54% | 49 |
| Consumer Cyclical | 430 | 166 | 29.52% | 50.60% | 33 |
| Technology | 3625 | 1569 | 45.95% | 43.98% | 158 |

## Event Accuracy

| Event Bucket | Total | Completed | Result Counts |
| --- | --- | --- | --- |
| Has Events | 5060 | 2180 | {'Excellent': 729, 'Good': 221, 'Neutral': 240, 'Poor': 990, 'Unknown': 0, 'Pending': 2880} |
| No Events | 0 | 0 | {'Excellent': 0, 'Good': 0, 'Neutral': 0, 'Poor': 0, 'Unknown': 0, 'Pending': 0} |

## Success Patterns

- Momentum: 2924 件 / 例: 1Mモメンタムは -3.89% と弱めですが、大きな崩れではありません。
- Growth: 2850 件 / 例: Scoring EngineのGrowthが 20/20 で、成長性の基礎条件が確認できます。
- Financial Health: 1897 件 / 例: Financial Healthが 12/20 で、継続調査に必要な財務基盤を評価しています。
- News: 950 件 / 例: Newsスコアが 16/20 で、材料の量と市場関心を候補評価に反映しています。
- R&D: 879 件 / 例: 研究開発費が確認でき、将来成長への投資シグナルがあります。

## Failure Patterns

- Momentum: 3081 件 / 例: 1Mモメンタムが 6.03% とプラス圏です。
- Growth: 2970 件 / 例: Scoring EngineのGrowthが 18/20 で、成長性の基礎条件が確認できます。
- Financial Health: 1962 件 / 例: Financial Healthが 20/20 で、継続調査に必要な財務基盤を評価しています。
- News: 990 件 / 例: Newsスコアが 12/20 で、材料の量と市場関心を候補評価に反映しています。
- R&D: 897 件 / 例: 研究開発費が確認でき、将来成長への投資シグナルがあります。

## Notes

Feedback EngineはLearning Engineではありません。改善候補を生成し、Knowledge更新は人間のレビュー後に行います。

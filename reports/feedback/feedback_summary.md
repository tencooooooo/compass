# Feedback Summary

> このレポートはKnowledgeを自動更新しません。Validation結果から改善候補を人間へ提示するためのFeedbackです。

## Overview

- 生成日時: 2026-12-04T22:15:31.234500-05:00
- Validation件数: 4850
- 完了済みValidation: 2058
- 未完了Validation: 2792
- 成功率: 44.17%
- 失敗率: 44.41%
- Result Counts(期間完了分): {'Excellent': 697, 'Poor': 914, 'Neutral': 235, 'Good': 212}

## Discovery Accuracy

| Result | Total | Completed | Success Rate | Failure Rate |
| --- | --- | --- | --- | --- |
| Excellent | 697 | 697 | 100.00% | 0.00% |
| Good | 212 | 212 | 100.00% | 0.00% |
| Neutral | 3027 | 235 | 0.00% | 0.00% |
| Poor | 914 | 914 | 0.00% | 100.00% |

## Score Accuracy

| Score Bucket | Total | Completed | Result Counts |
| --- | --- | --- | --- |
| High Score (75+) | 0 | 0 | {'Excellent': 0, 'Good': 0, 'Neutral': 0, 'Poor': 0, 'Unknown': 0, 'Pending': 0} |
| Mid Score (60-74) | 3110 | 1315 | {'Excellent': 504, 'Good': 156, 'Neutral': 159, 'Poor': 496, 'Unknown': 0, 'Pending': 1795} |
| Low Score (<60) | 1740 | 743 | {'Excellent': 193, 'Good': 56, 'Neutral': 76, 'Poor': 418, 'Unknown': 0, 'Pending': 997} |
| Unknown | 0 | 0 | {'Excellent': 0, 'Good': 0, 'Neutral': 0, 'Poor': 0, 'Unknown': 0, 'Pending': 0} |

## Confidence Accuracy

| Confidence | Total | Completed | Success Rate | Failure Rate | Neutral |
| --- | --- | --- | --- | --- | --- |
| High | 2785 | 1209 | 51.12% | 39.37% | 115 |
| Medium | 2065 | 849 | 34.28% | 51.59% | 120 |

## Signal Strength Accuracy

Confidence(データ充足度)と分離したシグナル強度別の成績です。分離導入前の検証行はUnknownに集計されます。

| Signal Strength | Total | Completed | Success Rate | Failure Rate | Neutral |
| --- | --- | --- | --- | --- | --- |
| Strong | 3610 | 1489 | 42.31% | 46.00% | 174 |
| Moderate | 780 | 293 | 47.10% | 41.30% | 34 |
| Unknown | 460 | 276 | 51.09% | 39.13% | 27 |

## Sector Accuracy

| Sector | Total | Completed | Success Rate | Failure Rate | Neutral |
| --- | --- | --- | --- | --- | --- |
| Communication Services | 965 | 421 | 38.24% | 50.12% | 49 |
| Consumer Cyclical | 410 | 154 | 29.22% | 51.30% | 30 |
| Technology | 3475 | 1483 | 47.40% | 42.08% | 156 |

## Event Accuracy

| Event Bucket | Total | Completed | Result Counts |
| --- | --- | --- | --- |
| Has Events | 4850 | 2058 | {'Excellent': 697, 'Good': 212, 'Neutral': 235, 'Poor': 914, 'Unknown': 0, 'Pending': 2792} |
| No Events | 0 | 0 | {'Excellent': 0, 'Good': 0, 'Neutral': 0, 'Poor': 0, 'Unknown': 0, 'Pending': 0} |

## Success Patterns

- Momentum: 2788 件 / 例: 1Mモメンタムは -3.89% と弱めですが、大きな崩れではありません。
- Growth: 2727 件 / 例: Scoring EngineのGrowthが 20/20 で、成長性の基礎条件が確認できます。
- Financial Health: 1815 件 / 例: Financial Healthが 12/20 で、継続調査に必要な財務基盤を評価しています。
- News: 909 件 / 例: Newsスコアが 16/20 で、材料の量と市場関心を候補評価に反映しています。
- R&D: 851 件 / 例: 研究開発費が確認でき、将来成長への投資シグナルがあります。

## Failure Patterns

- Momentum: 2848 件 / 例: 1Mモメンタムが 6.03% とプラス圏です。
- Growth: 2742 件 / 例: Scoring EngineのGrowthが 18/20 で、成長性の基礎条件が確認できます。
- Financial Health: 1812 件 / 例: Financial Healthが 20/20 で、継続調査に必要な財務基盤を評価しています。
- News: 914 件 / 例: Newsスコアが 12/20 で、材料の量と市場関心を候補評価に反映しています。
- R&D: 824 件 / 例: 研究開発費が確認でき、将来成長への投資シグナルがあります。

## Notes

Feedback EngineはLearning Engineではありません。改善候補を生成し、Knowledge更新は人間のレビュー後に行います。

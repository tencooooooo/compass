# Feedback Summary

> このレポートはKnowledgeを自動更新しません。Validation結果から改善候補を人間へ提示するためのFeedbackです。

## Overview

- 生成日時: 2026-12-15T10:53:57.401785-05:00
- Validation件数: 5170
- 完了済みValidation: 2277
- 未完了Validation: 2893
- 成功率: 43.13%
- 失敗率: 46.33%
- Result Counts(期間完了分): {'Excellent': 754, 'Poor': 1055, 'Neutral': 240, 'Good': 228}

## Discovery Accuracy

| Result | Total | Completed | Success Rate | Failure Rate |
| --- | --- | --- | --- | --- |
| Excellent | 754 | 754 | 100.00% | 0.00% |
| Good | 228 | 228 | 100.00% | 0.00% |
| Neutral | 3133 | 240 | 0.00% | 0.00% |
| Poor | 1055 | 1055 | 0.00% | 100.00% |

## Score Accuracy

| Score Bucket | Total | Completed | Result Counts |
| --- | --- | --- | --- |
| High Score (75+) | 0 | 0 | {'Excellent': 0, 'Good': 0, 'Neutral': 0, 'Poor': 0, 'Unknown': 0, 'Pending': 0} |
| Mid Score (60-74) | 3075 | 1334 | {'Excellent': 464, 'Good': 133, 'Neutral': 145, 'Poor': 592, 'Unknown': 0, 'Pending': 1741} |
| Low Score (<60) | 2095 | 943 | {'Excellent': 290, 'Good': 95, 'Neutral': 95, 'Poor': 463, 'Unknown': 0, 'Pending': 1152} |
| Unknown | 0 | 0 | {'Excellent': 0, 'Good': 0, 'Neutral': 0, 'Poor': 0, 'Unknown': 0, 'Pending': 0} |

## Confidence Accuracy

| Confidence | Total | Completed | Success Rate | Failure Rate | Neutral |
| --- | --- | --- | --- | --- | --- |
| High | 2785 | 1347 | 48.70% | 42.61% | 117 |
| Medium | 2385 | 930 | 35.05% | 51.72% | 123 |

## Signal Strength Accuracy

Confidence(データ充足度)と分離したシグナル強度別の成績です。分離導入前の検証行はUnknownに集計されます。

| Signal Strength | Total | Completed | Success Rate | Failure Rate | Neutral |
| --- | --- | --- | --- | --- | --- |
| Strong | 3845 | 1660 | 41.27% | 48.01% | 178 |
| Moderate | 865 | 341 | 45.75% | 43.99% | 35 |
| Unknown | 460 | 276 | 51.09% | 39.13% | 27 |

## Sector Accuracy

| Sector | Total | Completed | Success Rate | Failure Rate | Neutral |
| --- | --- | --- | --- | --- | --- |
| Communication Services | 1030 | 464 | 42.24% | 47.20% | 49 |
| Consumer Cyclical | 445 | 174 | 31.03% | 50.00% | 33 |
| Technology | 3695 | 1639 | 44.66% | 45.70% | 158 |

## Event Accuracy

| Event Bucket | Total | Completed | Result Counts |
| --- | --- | --- | --- |
| Has Events | 5170 | 2277 | {'Excellent': 754, 'Good': 228, 'Neutral': 240, 'Poor': 1055, 'Unknown': 0, 'Pending': 2893} |
| No Events | 0 | 0 | {'Excellent': 0, 'Good': 0, 'Neutral': 0, 'Poor': 0, 'Unknown': 0, 'Pending': 0} |

## Success Patterns

- Momentum: 3035 件 / 例: 1Mモメンタムは -3.89% と弱めですが、大きな崩れではありません。
- Growth: 2943 件 / 例: Scoring EngineのGrowthが 20/20 で、成長性の基礎条件が確認できます。
- Financial Health: 1961 件 / 例: Financial Healthが 12/20 で、継続調査に必要な財務基盤を評価しています。
- News: 984 件 / 例: Newsスコアが 16/20 で、材料の量と市場関心を候補評価に反映しています。
- R&D: 897 件 / 例: 研究開発費が確認でき、将来成長への投資シグナルがあります。

## Failure Patterns

- Momentum: 3288 件 / 例: 1Mモメンタムが 6.03% とプラス圏です。
- Growth: 3157 件 / 例: Scoring EngineのGrowthが 18/20 で、成長性の基礎条件が確認できます。
- Financial Health: 2090 件 / 例: Financial Healthが 20/20 で、継続調査に必要な財務基盤を評価しています。
- News: 1056 件 / 例: Newsスコアが 12/20 で、材料の量と市場関心を候補評価に反映しています。
- R&D: 959 件 / 例: 研究開発費が確認でき、将来成長への投資シグナルがあります。

## Notes

Feedback EngineはLearning Engineではありません。改善候補を生成し、Knowledge更新は人間のレビュー後に行います。

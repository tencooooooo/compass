# Feedback Summary

> このレポートはKnowledgeを自動更新しません。Validation結果から改善候補を人間へ提示するためのFeedbackです。

## Overview

- 生成日時: 2026-12-16T21:01:32.391380-05:00
- Validation件数: 5230
- 完了済みValidation: 2277
- 未完了Validation: 2953
- 成功率: 43.13%
- 失敗率: 46.33%
- Result Counts(期間完了分): {'Excellent': 754, 'Poor': 1055, 'Neutral': 240, 'Good': 228}

## Discovery Accuracy

| Result | Total | Completed | Success Rate | Failure Rate |
| --- | --- | --- | --- | --- |
| Excellent | 754 | 754 | 100.00% | 0.00% |
| Good | 228 | 228 | 100.00% | 0.00% |
| Neutral | 3193 | 240 | 0.00% | 0.00% |
| Poor | 1055 | 1055 | 0.00% | 100.00% |

## Score Accuracy

| Score Bucket | Total | Completed | Result Counts |
| --- | --- | --- | --- |
| High Score (75+) | 0 | 0 | {'Excellent': 0, 'Good': 0, 'Neutral': 0, 'Poor': 0, 'Unknown': 0, 'Pending': 0} |
| Mid Score (60-74) | 2230 | 924 | {'Excellent': 245, 'Good': 83, 'Neutral': 106, 'Poor': 490, 'Unknown': 0, 'Pending': 1306} |
| Low Score (<60) | 3000 | 1353 | {'Excellent': 509, 'Good': 145, 'Neutral': 134, 'Poor': 565, 'Unknown': 0, 'Pending': 1647} |
| Unknown | 0 | 0 | {'Excellent': 0, 'Good': 0, 'Neutral': 0, 'Poor': 0, 'Unknown': 0, 'Pending': 0} |

## Confidence Accuracy

| Confidence | Total | Completed | Success Rate | Failure Rate | Neutral |
| --- | --- | --- | --- | --- | --- |
| High | 2785 | 1347 | 48.70% | 42.61% | 117 |
| Medium | 2445 | 930 | 35.05% | 51.72% | 123 |

## Signal Strength Accuracy

Confidence(データ充足度)と分離したシグナル強度別の成績です。分離導入前の検証行はUnknownに集計されます。

| Signal Strength | Total | Completed | Success Rate | Failure Rate | Neutral |
| --- | --- | --- | --- | --- | --- |
| Strong | 3875 | 1660 | 41.27% | 48.01% | 178 |
| Moderate | 895 | 341 | 45.75% | 43.99% | 35 |
| Unknown | 460 | 276 | 51.09% | 39.13% | 27 |

## Sector Accuracy

| Sector | Total | Completed | Success Rate | Failure Rate | Neutral |
| --- | --- | --- | --- | --- | --- |
| Communication Services | 1045 | 464 | 42.24% | 47.20% | 49 |
| Consumer Cyclical | 450 | 174 | 31.03% | 50.00% | 33 |
| Technology | 3735 | 1639 | 44.66% | 45.70% | 158 |

## Event Accuracy

| Event Bucket | Total | Completed | Result Counts |
| --- | --- | --- | --- |
| Has Events | 5230 | 2277 | {'Excellent': 754, 'Good': 228, 'Neutral': 240, 'Poor': 1055, 'Unknown': 0, 'Pending': 2953} |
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

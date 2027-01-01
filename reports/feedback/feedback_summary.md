# Feedback Summary

> このレポートはKnowledgeを自動更新しません。Validation結果から改善候補を人間へ提示するためのFeedbackです。

## Overview

- 生成日時: 2026-12-31T21:22:00.366221-05:00
- Validation件数: 5925
- 完了済みValidation: 2670
- 未完了Validation: 3255
- 成功率: 43.15%
- 失敗率: 46.78%
- Result Counts(期間完了分): {'Excellent': 882, 'Poor': 1249, 'Neutral': 269, 'Good': 270}

## Discovery Accuracy

| Result | Total | Completed | Success Rate | Failure Rate |
| --- | --- | --- | --- | --- |
| Excellent | 882 | 882 | 100.00% | 0.00% |
| Good | 270 | 270 | 100.00% | 0.00% |
| Neutral | 3524 | 269 | 0.00% | 0.00% |
| Poor | 1249 | 1249 | 0.00% | 100.00% |

## Score Accuracy

| Score Bucket | Total | Completed | Result Counts |
| --- | --- | --- | --- |
| High Score (75+) | 380 | 165 | {'Excellent': 36, 'Good': 34, 'Neutral': 32, 'Poor': 63, 'Unknown': 0, 'Pending': 215} |
| Mid Score (60-74) | 2995 | 1328 | {'Excellent': 452, 'Good': 114, 'Neutral': 138, 'Poor': 624, 'Unknown': 0, 'Pending': 1667} |
| Low Score (<60) | 2550 | 1177 | {'Excellent': 394, 'Good': 122, 'Neutral': 99, 'Poor': 562, 'Unknown': 0, 'Pending': 1373} |
| Unknown | 0 | 0 | {'Excellent': 0, 'Good': 0, 'Neutral': 0, 'Poor': 0, 'Unknown': 0, 'Pending': 0} |

## Confidence Accuracy

| Confidence | Total | Completed | Success Rate | Failure Rate | Neutral |
| --- | --- | --- | --- | --- | --- |
| High | 3045 | 1505 | 47.24% | 44.19% | 129 |
| Medium | 2880 | 1165 | 37.85% | 50.13% | 140 |

## Signal Strength Accuracy

Confidence(データ充足度)と分離したシグナル強度別の成績です。分離導入前の検証行はUnknownに集計されます。

| Signal Strength | Total | Completed | Success Rate | Failure Rate | Neutral |
| --- | --- | --- | --- | --- | --- |
| Strong | 4455 | 1950 | 41.44% | 48.05% | 205 |
| Moderate | 1010 | 411 | 45.50% | 45.74% | 36 |
| Unknown | 460 | 309 | 50.81% | 40.13% | 28 |

## Sector Accuracy

| Sector | Total | Completed | Success Rate | Failure Rate | Neutral |
| --- | --- | --- | --- | --- | --- |
| Communication Services | 1235 | 548 | 45.26% | 44.53% | 56 |
| Consumer Cyclical | 520 | 216 | 37.50% | 44.91% | 38 |
| Technology | 4170 | 1906 | 43.18% | 47.64% | 175 |

## Event Accuracy

| Event Bucket | Total | Completed | Result Counts |
| --- | --- | --- | --- |
| Has Events | 5925 | 2670 | {'Excellent': 882, 'Good': 270, 'Neutral': 269, 'Poor': 1249, 'Unknown': 0, 'Pending': 3255} |
| No Events | 0 | 0 | {'Excellent': 0, 'Good': 0, 'Neutral': 0, 'Poor': 0, 'Unknown': 0, 'Pending': 0} |

## Success Patterns

- Momentum: 3630 件 / 例: 1Mモメンタムは -3.89% と弱めですが、大きな崩れではありません。
- Growth: 3406 件 / 例: Scoring EngineのGrowthが 20/20 で、成長性の基礎条件が確認できます。
- Financial Health: 2300 件 / 例: Financial Healthが 12/20 で、継続調査に必要な財務基盤を評価しています。
- News: 1168 件 / 例: Newsスコアが 16/20 で、材料の量と市場関心を候補評価に反映しています。
- R&D: 1016 件 / 例: 研究開発費が確認でき、将来成長への投資シグナルがあります。

## Failure Patterns

- Momentum: 3898 件 / 例: 1Mモメンタムが 6.03% とプラス圏です。
- Growth: 3720 件 / 例: Scoring EngineのGrowthが 18/20 で、成長性の基礎条件が確認できます。
- Financial Health: 2476 件 / 例: Financial Healthが 20/20 で、継続調査に必要な財務基盤を評価しています。
- News: 1255 件 / 例: Newsスコアが 12/20 で、材料の量と市場関心を候補評価に反映しています。
- R&D: 1141 件 / 例: 研究開発費が確認でき、将来成長への投資シグナルがあります。

## Notes

Feedback EngineはLearning Engineではありません。改善候補を生成し、Knowledge更新は人間のレビュー後に行います。

# Feedback Summary

> このレポートはKnowledgeを自動更新しません。Validation結果から改善候補を人間へ提示するためのFeedbackです。

## Overview

- 生成日時: 2026-12-30T21:04:35.102631-05:00
- Validation件数: 5870
- 完了済みValidation: 2652
- 未完了Validation: 3218
- 成功率: 43.33%
- 失敗率: 46.72%
- Result Counts(期間完了分): {'Excellent': 882, 'Poor': 1239, 'Neutral': 264, 'Good': 267}

## Discovery Accuracy

| Result | Total | Completed | Success Rate | Failure Rate |
| --- | --- | --- | --- | --- |
| Excellent | 882 | 882 | 100.00% | 0.00% |
| Good | 267 | 267 | 100.00% | 0.00% |
| Neutral | 3482 | 264 | 0.00% | 0.00% |
| Poor | 1239 | 1239 | 0.00% | 100.00% |

## Score Accuracy

| Score Bucket | Total | Completed | Result Counts |
| --- | --- | --- | --- |
| High Score (75+) | 375 | 164 | {'Excellent': 36, 'Good': 34, 'Neutral': 31, 'Poor': 63, 'Unknown': 0, 'Pending': 211} |
| Mid Score (60-74) | 3310 | 1411 | {'Excellent': 587, 'Good': 118, 'Neutral': 122, 'Poor': 584, 'Unknown': 0, 'Pending': 1899} |
| Low Score (<60) | 2185 | 1077 | {'Excellent': 259, 'Good': 115, 'Neutral': 111, 'Poor': 592, 'Unknown': 0, 'Pending': 1108} |
| Unknown | 0 | 0 | {'Excellent': 0, 'Good': 0, 'Neutral': 0, 'Poor': 0, 'Unknown': 0, 'Pending': 0} |

## Confidence Accuracy

| Confidence | Total | Completed | Success Rate | Failure Rate | Neutral |
| --- | --- | --- | --- | --- | --- |
| High | 3030 | 1503 | 47.31% | 44.11% | 129 |
| Medium | 2840 | 1149 | 38.12% | 50.13% | 135 |

## Signal Strength Accuracy

Confidence(データ充足度)と分離したシグナル強度別の成績です。分離導入前の検証行はUnknownに集計されます。

| Signal Strength | Total | Completed | Success Rate | Failure Rate | Neutral |
| --- | --- | --- | --- | --- | --- |
| Strong | 4415 | 1934 | 41.68% | 47.98% | 200 |
| Moderate | 995 | 409 | 45.48% | 45.72% | 36 |
| Unknown | 460 | 309 | 50.81% | 40.13% | 28 |

## Sector Accuracy

| Sector | Total | Completed | Success Rate | Failure Rate | Neutral |
| --- | --- | --- | --- | --- | --- |
| Communication Services | 1220 | 543 | 45.49% | 44.38% | 55 |
| Consumer Cyclical | 510 | 215 | 37.67% | 45.12% | 37 |
| Technology | 4140 | 1894 | 43.35% | 47.57% | 172 |

## Event Accuracy

| Event Bucket | Total | Completed | Result Counts |
| --- | --- | --- | --- |
| Has Events | 5870 | 2652 | {'Excellent': 882, 'Good': 267, 'Neutral': 264, 'Poor': 1239, 'Unknown': 0, 'Pending': 3218} |
| No Events | 0 | 0 | {'Excellent': 0, 'Good': 0, 'Neutral': 0, 'Poor': 0, 'Unknown': 0, 'Pending': 0} |

## Success Patterns

- Momentum: 3620 件 / 例: 1Mモメンタムは -3.89% と弱めですが、大きな崩れではありません。
- Growth: 3397 件 / 例: Scoring EngineのGrowthが 20/20 で、成長性の基礎条件が確認できます。
- Financial Health: 2294 件 / 例: Financial Healthが 12/20 で、継続調査に必要な財務基盤を評価しています。
- News: 1165 件 / 例: Newsスコアが 16/20 で、材料の量と市場関心を候補評価に反映しています。
- R&D: 1014 件 / 例: 研究開発費が確認でき、将来成長への投資シグナルがあります。

## Failure Patterns

- Momentum: 3868 件 / 例: 1Mモメンタムが 6.03% とプラス圏です。
- Growth: 3690 件 / 例: Scoring EngineのGrowthが 18/20 で、成長性の基礎条件が確認できます。
- Financial Health: 2456 件 / 例: Financial Healthが 20/20 で、継続調査に必要な財務基盤を評価しています。
- News: 1245 件 / 例: Newsスコアが 12/20 で、材料の量と市場関心を候補評価に反映しています。
- R&D: 1131 件 / 例: 研究開発費が確認でき、将来成長への投資シグナルがあります。

## Notes

Feedback EngineはLearning Engineではありません。改善候補を生成し、Knowledge更新は人間のレビュー後に行います。

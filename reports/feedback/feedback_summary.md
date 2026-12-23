# Feedback Summary

> このレポートはKnowledgeを自動更新しません。Validation結果から改善候補を人間へ提示するためのFeedbackです。

## Overview

- 生成日時: 2026-12-22T20:55:39.451551-05:00
- Validation件数: 5495
- 完了済みValidation: 2426
- 未完了Validation: 3069
- 成功率: 43.32%
- 失敗率: 46.54%
- Result Counts(期間完了分): {'Excellent': 805, 'Poor': 1129, 'Neutral': 246, 'Good': 246}

## Discovery Accuracy

| Result | Total | Completed | Success Rate | Failure Rate |
| --- | --- | --- | --- | --- |
| Excellent | 805 | 805 | 100.00% | 0.00% |
| Good | 246 | 246 | 100.00% | 0.00% |
| Neutral | 3315 | 246 | 0.00% | 0.00% |
| Poor | 1129 | 1129 | 0.00% | 100.00% |

## Score Accuracy

| Score Bucket | Total | Completed | Result Counts |
| --- | --- | --- | --- |
| High Score (75+) | 345 | 150 | {'Excellent': 24, 'Good': 33, 'Neutral': 30, 'Poor': 63, 'Unknown': 0, 'Pending': 195} |
| Mid Score (60-74) | 4325 | 1910 | {'Excellent': 660, 'Good': 167, 'Neutral': 171, 'Poor': 912, 'Unknown': 0, 'Pending': 2415} |
| Low Score (<60) | 825 | 366 | {'Excellent': 121, 'Good': 46, 'Neutral': 45, 'Poor': 154, 'Unknown': 0, 'Pending': 459} |
| Unknown | 0 | 0 | {'Excellent': 0, 'Good': 0, 'Neutral': 0, 'Poor': 0, 'Unknown': 0, 'Pending': 0} |

## Confidence Accuracy

| Confidence | Total | Completed | Success Rate | Failure Rate | Neutral |
| --- | --- | --- | --- | --- | --- |
| High | 2910 | 1421 | 48.14% | 43.35% | 121 |
| Medium | 2585 | 1005 | 36.52% | 51.04% | 125 |

## Signal Strength Accuracy

Confidence(データ充足度)と分離したシグナル強度別の成績です。分離導入前の検証行はUnknownに集計されます。

| Signal Strength | Total | Completed | Success Rate | Failure Rate | Neutral |
| --- | --- | --- | --- | --- | --- |
| Strong | 4100 | 1779 | 41.77% | 47.95% | 183 |
| Moderate | 935 | 371 | 45.01% | 45.28% | 36 |
| Unknown | 460 | 276 | 51.09% | 39.13% | 27 |

## Sector Accuracy

| Sector | Total | Completed | Success Rate | Failure Rate | Neutral |
| --- | --- | --- | --- | --- | --- |
| Communication Services | 1115 | 491 | 43.38% | 46.44% | 50 |
| Consumer Cyclical | 480 | 191 | 35.08% | 46.60% | 35 |
| Technology | 3900 | 1744 | 44.21% | 46.56% | 161 |

## Event Accuracy

| Event Bucket | Total | Completed | Result Counts |
| --- | --- | --- | --- |
| Has Events | 5495 | 2426 | {'Excellent': 805, 'Good': 246, 'Neutral': 246, 'Poor': 1129, 'Unknown': 0, 'Pending': 3069} |
| No Events | 0 | 0 | {'Excellent': 0, 'Good': 0, 'Neutral': 0, 'Poor': 0, 'Unknown': 0, 'Pending': 0} |

## Success Patterns

- Momentum: 3281 件 / 例: 1Mモメンタムは -3.89% と弱めですが、大きな崩れではありません。
- Growth: 3126 件 / 例: Scoring EngineのGrowthが 20/20 で、成長性の基礎条件が確認できます。
- Financial Health: 2098 件 / 例: Financial Healthが 12/20 で、継続調査に必要な財務基盤を評価しています。
- News: 1057 件 / 例: Newsスコアが 16/20 で、材料の量と市場関心を候補評価に反映しています。
- R&D: 948 件 / 例: 研究開発費が確認でき、将来成長への投資シグナルがあります。

## Failure Patterns

- Momentum: 3530 件 / 例: 1Mモメンタムが 6.03% とプラス圏です。
- Growth: 3362 件 / 例: Scoring EngineのGrowthが 18/20 で、成長性の基礎条件が確認できます。
- Financial Health: 2237 件 / 例: Financial Healthが 20/20 で、継続調査に必要な財務基盤を評価しています。
- News: 1135 件 / 例: Newsスコアが 12/20 で、材料の量と市場関心を候補評価に反映しています。
- R&D: 1026 件 / 例: 研究開発費が確認でき、将来成長への投資シグナルがあります。

## Notes

Feedback EngineはLearning Engineではありません。改善候補を生成し、Knowledge更新は人間のレビュー後に行います。

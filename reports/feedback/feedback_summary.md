# Feedback Summary

> このレポートはKnowledgeを自動更新しません。Validation結果から改善候補を人間へ提示するためのFeedbackです。

## Overview

- 生成日時: 2026-12-04T05:54:29.841058-05:00
- Validation件数: 4845
- 完了済みValidation: 2041
- 未完了Validation: 2804
- 成功率: 44.29%
- 失敗率: 44.39%
- Result Counts(期間完了分): {'Excellent': 693, 'Poor': 906, 'Neutral': 231, 'Good': 211}

## Discovery Accuracy

| Result | Total | Completed | Success Rate | Failure Rate |
| --- | --- | --- | --- | --- |
| Excellent | 693 | 693 | 100.00% | 0.00% |
| Good | 211 | 211 | 100.00% | 0.00% |
| Neutral | 3035 | 231 | 0.00% | 0.00% |
| Poor | 906 | 906 | 0.00% | 100.00% |

## Score Accuracy

| Score Bucket | Total | Completed | Result Counts |
| --- | --- | --- | --- |
| High Score (75+) | 0 | 0 | {'Excellent': 0, 'Good': 0, 'Neutral': 0, 'Poor': 0, 'Unknown': 0, 'Pending': 0} |
| Mid Score (60-74) | 3660 | 1536 | {'Excellent': 491, 'Good': 155, 'Neutral': 179, 'Poor': 711, 'Unknown': 0, 'Pending': 2124} |
| Low Score (<60) | 1185 | 505 | {'Excellent': 202, 'Good': 56, 'Neutral': 52, 'Poor': 195, 'Unknown': 0, 'Pending': 680} |
| Unknown | 0 | 0 | {'Excellent': 0, 'Good': 0, 'Neutral': 0, 'Poor': 0, 'Unknown': 0, 'Pending': 0} |

## Confidence Accuracy

| Confidence | Total | Completed | Success Rate | Failure Rate | Neutral |
| --- | --- | --- | --- | --- | --- |
| High | 2780 | 1197 | 51.38% | 39.18% | 113 |
| Medium | 2065 | 844 | 34.24% | 51.78% | 118 |

## Signal Strength Accuracy

Confidence(データ充足度)と分離したシグナル強度別の成績です。分離導入前の検証行はUnknownに集計されます。

| Signal Strength | Total | Completed | Success Rate | Failure Rate | Neutral |
| --- | --- | --- | --- | --- | --- |
| Strong | 3605 | 1478 | 42.49% | 45.94% | 171 |
| Moderate | 780 | 287 | 47.04% | 41.46% | 33 |
| Unknown | 460 | 276 | 51.09% | 39.13% | 27 |

## Sector Accuracy

| Sector | Total | Completed | Success Rate | Failure Rate | Neutral |
| --- | --- | --- | --- | --- | --- |
| Communication Services | 965 | 416 | 38.22% | 50.24% | 48 |
| Consumer Cyclical | 405 | 151 | 29.14% | 52.32% | 28 |
| Technology | 3475 | 1474 | 47.56% | 41.93% | 155 |

## Event Accuracy

| Event Bucket | Total | Completed | Result Counts |
| --- | --- | --- | --- |
| Has Events | 4845 | 2041 | {'Excellent': 693, 'Good': 211, 'Neutral': 231, 'Poor': 906, 'Unknown': 0, 'Pending': 2804} |
| No Events | 0 | 0 | {'Excellent': 0, 'Good': 0, 'Neutral': 0, 'Poor': 0, 'Unknown': 0, 'Pending': 0} |

## Success Patterns

- Momentum: 2772 件 / 例: 1Mモメンタムは -3.89% と弱めですが、大きな崩れではありません。
- Growth: 2712 件 / 例: Scoring EngineのGrowthが 20/20 で、成長性の基礎条件が確認できます。
- Financial Health: 1805 件 / 例: Financial Healthが 12/20 で、継続調査に必要な財務基盤を評価しています。
- News: 904 件 / 例: Newsスコアが 16/20 で、材料の量と市場関心を候補評価に反映しています。
- R&D: 847 件 / 例: 研究開発費が確認でき、将来成長への投資シグナルがあります。

## Failure Patterns

- Momentum: 2823 件 / 例: 1Mモメンタムが 6.03% とプラス圏です。
- Growth: 2718 件 / 例: Scoring EngineのGrowthが 18/20 で、成長性の基礎条件が確認できます。
- Financial Health: 1796 件 / 例: Financial Healthが 20/20 で、継続調査に必要な財務基盤を評価しています。
- News: 906 件 / 例: Newsスコアが 12/20 で、材料の量と市場関心を候補評価に反映しています。
- R&D: 817 件 / 例: 研究開発費が確認でき、将来成長への投資シグナルがあります。

## Notes

Feedback EngineはLearning Engineではありません。改善候補を生成し、Knowledge更新は人間のレビュー後に行います。

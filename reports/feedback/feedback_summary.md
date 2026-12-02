# Feedback Summary

> このレポートはKnowledgeを自動更新しません。Validation結果から改善候補を人間へ提示するためのFeedbackです。

## Overview

- 生成日時: 2026-12-02T12:10:06.013713-05:00
- Validation件数: 4710
- 完了済みValidation: 2018
- 未完了Validation: 2692
- 成功率: 44.25%
- 失敗率: 44.35%
- Result Counts(期間完了分): {'Excellent': 689, 'Poor': 895, 'Neutral': 230, 'Good': 204}

## Discovery Accuracy

| Result | Total | Completed | Success Rate | Failure Rate |
| --- | --- | --- | --- | --- |
| Excellent | 689 | 689 | 100.00% | 0.00% |
| Good | 204 | 204 | 100.00% | 0.00% |
| Neutral | 2922 | 230 | 0.00% | 0.00% |
| Poor | 895 | 895 | 0.00% | 100.00% |

## Score Accuracy

| Score Bucket | Total | Completed | Result Counts |
| --- | --- | --- | --- |
| High Score (75+) | 280 | 122 | {'Excellent': 15, 'Good': 22, 'Neutral': 26, 'Poor': 59, 'Unknown': 0, 'Pending': 158} |
| Mid Score (60-74) | 3215 | 1344 | {'Excellent': 548, 'Good': 119, 'Neutral': 128, 'Poor': 549, 'Unknown': 0, 'Pending': 1871} |
| Low Score (<60) | 1215 | 552 | {'Excellent': 126, 'Good': 63, 'Neutral': 76, 'Poor': 287, 'Unknown': 0, 'Pending': 663} |
| Unknown | 0 | 0 | {'Excellent': 0, 'Good': 0, 'Neutral': 0, 'Poor': 0, 'Unknown': 0, 'Pending': 0} |

## Confidence Accuracy

| Confidence | Total | Completed | Success Rate | Failure Rate | Neutral |
| --- | --- | --- | --- | --- | --- |
| High | 2685 | 1185 | 51.39% | 39.16% | 112 |
| Medium | 2025 | 833 | 34.09% | 51.74% | 118 |

## Signal Strength Accuracy

Confidence(データ充足度)と分離したシグナル強度別の成績です。分離導入前の検証行はUnknownに集計されます。

| Signal Strength | Total | Completed | Success Rate | Failure Rate | Neutral |
| --- | --- | --- | --- | --- | --- |
| Strong | 3515 | 1461 | 42.44% | 45.86% | 171 |
| Moderate | 735 | 281 | 46.98% | 41.64% | 32 |
| Unknown | 460 | 276 | 51.09% | 39.13% | 27 |

## Sector Accuracy

| Sector | Total | Completed | Success Rate | Failure Rate | Neutral |
| --- | --- | --- | --- | --- | --- |
| Communication Services | 935 | 412 | 38.11% | 50.24% | 48 |
| Consumer Cyclical | 385 | 150 | 28.67% | 52.67% | 28 |
| Technology | 3390 | 1456 | 47.60% | 41.83% | 154 |

## Event Accuracy

| Event Bucket | Total | Completed | Result Counts |
| --- | --- | --- | --- |
| Has Events | 4710 | 2018 | {'Excellent': 689, 'Good': 204, 'Neutral': 230, 'Poor': 895, 'Unknown': 0, 'Pending': 2692} |
| No Events | 0 | 0 | {'Excellent': 0, 'Good': 0, 'Neutral': 0, 'Poor': 0, 'Unknown': 0, 'Pending': 0} |

## Success Patterns

- Momentum: 2738 件 / 例: 1Mモメンタムは -3.89% と弱めですが、大きな崩れではありません。
- Growth: 2679 件 / 例: Scoring EngineのGrowthが 20/20 で、成長性の基礎条件が確認できます。
- Financial Health: 1783 件 / 例: Financial Healthが 12/20 で、継続調査に必要な財務基盤を評価しています。
- News: 893 件 / 例: Newsスコアが 16/20 で、材料の量と市場関心を候補評価に反映しています。
- R&D: 837 件 / 例: 研究開発費が確認でき、将来成長への投資シグナルがあります。

## Failure Patterns

- Momentum: 2790 件 / 例: 1Mモメンタムが 6.03% とプラス圏です。
- Growth: 2685 件 / 例: Scoring EngineのGrowthが 18/20 で、成長性の基礎条件が確認できます。
- Financial Health: 1774 件 / 例: Financial Healthが 20/20 で、継続調査に必要な財務基盤を評価しています。
- News: 895 件 / 例: Newsスコアが 12/20 で、材料の量と市場関心を候補評価に反映しています。
- R&D: 806 件 / 例: 研究開発費が確認でき、将来成長への投資シグナルがあります。

## Notes

Feedback EngineはLearning Engineではありません。改善候補を生成し、Knowledge更新は人間のレビュー後に行います。

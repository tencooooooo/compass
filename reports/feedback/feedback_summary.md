# Feedback Summary

> このレポートはKnowledgeを自動更新しません。Validation結果から改善候補を人間へ提示するためのFeedbackです。

## Overview

- 生成日時: 2026-12-12T06:39:46.764281-05:00
- Validation件数: 5110
- 完了済みValidation: 2207
- 未完了Validation: 2903
- 成功率: 43.50%
- 失敗率: 45.63%
- Result Counts(期間完了分): {'Excellent': 737, 'Poor': 1007, 'Neutral': 240, 'Good': 223}

## Discovery Accuracy

| Result | Total | Completed | Success Rate | Failure Rate |
| --- | --- | --- | --- | --- |
| Excellent | 737 | 737 | 100.00% | 0.00% |
| Good | 223 | 223 | 100.00% | 0.00% |
| Neutral | 3143 | 240 | 0.00% | 0.00% |
| Poor | 1007 | 1007 | 0.00% | 100.00% |

## Score Accuracy

| Score Bucket | Total | Completed | Result Counts |
| --- | --- | --- | --- |
| High Score (75+) | 0 | 0 | {'Excellent': 0, 'Good': 0, 'Neutral': 0, 'Poor': 0, 'Unknown': 0, 'Pending': 0} |
| Mid Score (60-74) | 3870 | 1633 | {'Excellent': 597, 'Good': 160, 'Neutral': 158, 'Poor': 718, 'Unknown': 0, 'Pending': 2237} |
| Low Score (<60) | 1240 | 574 | {'Excellent': 140, 'Good': 63, 'Neutral': 82, 'Poor': 289, 'Unknown': 0, 'Pending': 666} |
| Unknown | 0 | 0 | {'Excellent': 0, 'Good': 0, 'Neutral': 0, 'Poor': 0, 'Unknown': 0, 'Pending': 0} |

## Confidence Accuracy

| Confidence | Total | Completed | Success Rate | Failure Rate | Neutral |
| --- | --- | --- | --- | --- | --- |
| High | 2785 | 1315 | 49.28% | 41.83% | 117 |
| Medium | 2325 | 892 | 34.98% | 51.23% | 123 |

## Signal Strength Accuracy

Confidence(データ充足度)と分離したシグナル強度別の成績です。分離導入前の検証行はUnknownに集計されます。

| Signal Strength | Total | Completed | Success Rate | Failure Rate | Neutral |
| --- | --- | --- | --- | --- | --- |
| Strong | 3810 | 1603 | 41.61% | 47.29% | 178 |
| Moderate | 840 | 328 | 46.34% | 42.99% | 35 |
| Unknown | 460 | 276 | 51.09% | 39.13% | 27 |

## Sector Accuracy

| Sector | Total | Completed | Success Rate | Failure Rate | Neutral |
| --- | --- | --- | --- | --- | --- |
| Communication Services | 1015 | 450 | 41.11% | 48.00% | 49 |
| Consumer Cyclical | 435 | 171 | 29.82% | 50.88% | 33 |
| Technology | 3660 | 1586 | 45.65% | 44.39% | 158 |

## Event Accuracy

| Event Bucket | Total | Completed | Result Counts |
| --- | --- | --- | --- |
| Has Events | 5110 | 2207 | {'Excellent': 737, 'Good': 223, 'Neutral': 240, 'Poor': 1007, 'Unknown': 0, 'Pending': 2903} |
| No Events | 0 | 0 | {'Excellent': 0, 'Good': 0, 'Neutral': 0, 'Poor': 0, 'Unknown': 0, 'Pending': 0} |

## Success Patterns

- Momentum: 2959 件 / 例: 1Mモメンタムは -3.89% と弱めですが、大きな崩れではありません。
- Growth: 2880 件 / 例: Scoring EngineのGrowthが 20/20 で、成長性の基礎条件が確認できます。
- Financial Health: 1917 件 / 例: Financial Healthが 12/20 で、継続調査に必要な財務基盤を評価しています。
- News: 960 件 / 例: Newsスコアが 16/20 で、材料の量と市場関心を候補評価に反映しています。
- R&D: 884 件 / 例: 研究開発費が確認でき、将来成長への投資シグナルがあります。

## Failure Patterns

- Momentum: 3135 件 / 例: 1Mモメンタムが 6.03% とプラス圏です。
- Growth: 3021 件 / 例: Scoring EngineのGrowthが 18/20 で、成長性の基礎条件が確認できます。
- Financial Health: 1995 件 / 例: Financial Healthが 20/20 で、継続調査に必要な財務基盤を評価しています。
- News: 1007 件 / 例: Newsスコアが 12/20 で、材料の量と市場関心を候補評価に反映しています。
- R&D: 912 件 / 例: 研究開発費が確認でき、将来成長への投資シグナルがあります。

## Notes

Feedback EngineはLearning Engineではありません。改善候補を生成し、Knowledge更新は人間のレビュー後に行います。

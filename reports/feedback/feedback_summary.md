# Feedback Summary

> このレポートはKnowledgeを自動更新しません。Validation結果から改善候補を人間へ提示するためのFeedbackです。

## Overview

- 生成日時: 2026-12-01T05:20:06.186436-05:00
- Validation件数: 4655
- 完了済みValidation: 1953
- 未完了Validation: 2702
- 成功率: 44.24%
- 失敗率: 44.14%
- Result Counts(期間完了分): {'Excellent': 667, 'Poor': 862, 'Neutral': 227, 'Good': 197}

## Discovery Accuracy

| Result | Total | Completed | Success Rate | Failure Rate |
| --- | --- | --- | --- | --- |
| Excellent | 667 | 667 | 100.00% | 0.00% |
| Good | 197 | 197 | 100.00% | 0.00% |
| Neutral | 2929 | 227 | 0.00% | 0.00% |
| Poor | 862 | 862 | 0.00% | 100.00% |

## Score Accuracy

| Score Bucket | Total | Completed | Result Counts |
| --- | --- | --- | --- |
| High Score (75+) | 0 | 0 | {'Excellent': 0, 'Good': 0, 'Neutral': 0, 'Poor': 0, 'Unknown': 0, 'Pending': 0} |
| Mid Score (60-74) | 3770 | 1579 | {'Excellent': 542, 'Good': 156, 'Neutral': 182, 'Poor': 699, 'Unknown': 0, 'Pending': 2191} |
| Low Score (<60) | 885 | 374 | {'Excellent': 125, 'Good': 41, 'Neutral': 45, 'Poor': 163, 'Unknown': 0, 'Pending': 511} |
| Unknown | 0 | 0 | {'Excellent': 0, 'Good': 0, 'Neutral': 0, 'Poor': 0, 'Unknown': 0, 'Pending': 0} |

## Confidence Accuracy

| Confidence | Total | Completed | Success Rate | Failure Rate | Neutral |
| --- | --- | --- | --- | --- | --- |
| High | 2645 | 1143 | 51.71% | 38.58% | 111 |
| Medium | 2010 | 810 | 33.70% | 51.98% | 116 |

## Signal Strength Accuracy

Confidence(データ充足度)と分離したシグナル強度別の成績です。分離導入前の検証行はUnknownに集計されます。

| Signal Strength | Total | Completed | Success Rate | Failure Rate | Neutral |
| --- | --- | --- | --- | --- | --- |
| Strong | 3470 | 1411 | 42.31% | 45.64% | 170 |
| Moderate | 725 | 266 | 47.37% | 41.35% | 30 |
| Unknown | 460 | 276 | 51.09% | 39.13% | 27 |

## Sector Accuracy

| Sector | Total | Completed | Success Rate | Failure Rate | Neutral |
| --- | --- | --- | --- | --- | --- |
| Communication Services | 925 | 399 | 37.59% | 50.88% | 46 |
| Consumer Cyclical | 375 | 141 | 26.24% | 53.90% | 28 |
| Technology | 3355 | 1413 | 47.91% | 41.26% | 153 |

## Event Accuracy

| Event Bucket | Total | Completed | Result Counts |
| --- | --- | --- | --- |
| Has Events | 4655 | 1953 | {'Excellent': 667, 'Good': 197, 'Neutral': 227, 'Poor': 862, 'Unknown': 0, 'Pending': 2702} |
| No Events | 0 | 0 | {'Excellent': 0, 'Good': 0, 'Neutral': 0, 'Poor': 0, 'Unknown': 0, 'Pending': 0} |

## Success Patterns

- Momentum: 2643 件 / 例: 1Mモメンタムは -3.89% と弱めですが、大きな崩れではありません。
- Growth: 2592 件 / 例: Scoring EngineのGrowthが 20/20 で、成長性の基礎条件が確認できます。
- Financial Health: 1725 件 / 例: Financial Healthが 12/20 で、継続調査に必要な財務基盤を評価しています。
- News: 864 件 / 例: Newsスコアが 16/20 で、材料の量と市場関心を候補評価に反映しています。
- R&D: 816 件 / 例: 研究開発費が確認でき、将来成長への投資シグナルがあります。

## Failure Patterns

- Momentum: 2685 件 / 例: 1Mモメンタムが 6.03% とプラス圏です。
- Growth: 2586 件 / 例: Scoring EngineのGrowthが 18/20 で、成長性の基礎条件が確認できます。
- Financial Health: 1710 件 / 例: Financial Healthが 20/20 で、継続調査に必要な財務基盤を評価しています。
- News: 862 件 / 例: Newsスコアが 12/20 で、材料の量と市場関心を候補評価に反映しています。
- R&D: 777 件 / 例: 研究開発費が確認でき、将来成長への投資シグナルがあります。

## Notes

Feedback EngineはLearning Engineではありません。改善候補を生成し、Knowledge更新は人間のレビュー後に行います。

# Feedback Summary

> このレポートはKnowledgeを自動更新しません。Validation結果から改善候補を人間へ提示するためのFeedbackです。

## Overview

- 生成日時: 2026-12-09T01:19:09.525833-05:00
- Validation件数: 4960
- 完了済みValidation: 2105
- 未完了Validation: 2855
- 成功率: 43.90%
- 失敗率: 44.75%
- Result Counts(期間完了分): {'Excellent': 710, 'Poor': 942, 'Neutral': 239, 'Good': 214}

## Discovery Accuracy

| Result | Total | Completed | Success Rate | Failure Rate |
| --- | --- | --- | --- | --- |
| Excellent | 710 | 710 | 100.00% | 0.00% |
| Good | 214 | 214 | 100.00% | 0.00% |
| Neutral | 3094 | 239 | 0.00% | 0.00% |
| Poor | 942 | 942 | 0.00% | 100.00% |

## Score Accuracy

| Score Bucket | Total | Completed | Result Counts |
| --- | --- | --- | --- |
| High Score (75+) | 505 | 220 | {'Excellent': 101, 'Good': 25, 'Neutral': 40, 'Poor': 54, 'Unknown': 0, 'Pending': 285} |
| Mid Score (60-74) | 3265 | 1341 | {'Excellent': 472, 'Good': 147, 'Neutral': 144, 'Poor': 578, 'Unknown': 0, 'Pending': 1924} |
| Low Score (<60) | 1190 | 544 | {'Excellent': 137, 'Good': 42, 'Neutral': 55, 'Poor': 310, 'Unknown': 0, 'Pending': 646} |
| Unknown | 0 | 0 | {'Excellent': 0, 'Good': 0, 'Neutral': 0, 'Poor': 0, 'Unknown': 0, 'Pending': 0} |

## Confidence Accuracy

| Confidence | Total | Completed | Success Rate | Failure Rate | Neutral |
| --- | --- | --- | --- | --- | --- |
| High | 2785 | 1240 | 50.56% | 40.00% | 117 |
| Medium | 2175 | 865 | 34.34% | 51.56% | 122 |

## Signal Strength Accuracy

Confidence(データ充足度)と分離したシグナル強度別の成績です。分離導入前の検証行はUnknownに集計されます。

| Signal Strength | Total | Completed | Success Rate | Failure Rate | Neutral |
| --- | --- | --- | --- | --- | --- |
| Strong | 3700 | 1525 | 42.10% | 46.23% | 178 |
| Moderate | 800 | 304 | 46.38% | 42.43% | 34 |
| Unknown | 460 | 276 | 51.09% | 39.13% | 27 |

## Sector Accuracy

| Sector | Total | Completed | Success Rate | Failure Rate | Neutral |
| --- | --- | --- | --- | --- | --- |
| Communication Services | 990 | 430 | 39.07% | 49.53% | 49 |
| Consumer Cyclical | 420 | 158 | 29.11% | 50.63% | 32 |
| Technology | 3550 | 1517 | 46.80% | 42.78% | 158 |

## Event Accuracy

| Event Bucket | Total | Completed | Result Counts |
| --- | --- | --- | --- |
| Has Events | 4960 | 2105 | {'Excellent': 710, 'Good': 214, 'Neutral': 239, 'Poor': 942, 'Unknown': 0, 'Pending': 2855} |
| No Events | 0 | 0 | {'Excellent': 0, 'Good': 0, 'Neutral': 0, 'Poor': 0, 'Unknown': 0, 'Pending': 0} |

## Success Patterns

- Momentum: 2837 件 / 例: 1Mモメンタムは -3.89% と弱めですが、大きな崩れではありません。
- Growth: 2772 件 / 例: Scoring EngineのGrowthが 20/20 で、成長性の基礎条件が確認できます。
- Financial Health: 1845 件 / 例: Financial Healthが 12/20 で、継続調査に必要な財務基盤を評価しています。
- News: 924 件 / 例: Newsスコアが 16/20 で、材料の量と市場関心を候補評価に反映しています。
- R&D: 862 件 / 例: 研究開発費が確認でき、将来成長への投資シグナルがあります。

## Failure Patterns

- Momentum: 2933 件 / 例: 1Mモメンタムが 6.03% とプラス圏です。
- Growth: 2826 件 / 例: Scoring EngineのGrowthが 18/20 で、成長性の基礎条件が確認できます。
- Financial Health: 1867 件 / 例: Financial Healthが 20/20 で、継続調査に必要な財務基盤を評価しています。
- News: 942 件 / 例: Newsスコアが 12/20 で、材料の量と市場関心を候補評価に反映しています。
- R&D: 852 件 / 例: 研究開発費が確認でき、将来成長への投資シグナルがあります。

## Notes

Feedback EngineはLearning Engineではありません。改善候補を生成し、Knowledge更新は人間のレビュー後に行います。

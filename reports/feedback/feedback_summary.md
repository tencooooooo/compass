# Feedback Summary

> このレポートはKnowledgeを自動更新しません。Validation結果から改善候補を人間へ提示するためのFeedbackです。

## Overview

- 生成日時: 2026-12-23T21:07:14.769297-05:00
- Validation件数: 5555
- 完了済みValidation: 2449
- 未完了Validation: 3106
- 成功率: 43.49%
- 失敗率: 46.47%
- Result Counts(期間完了分): {'Excellent': 816, 'Poor': 1138, 'Neutral': 246, 'Good': 249}

## Discovery Accuracy

| Result | Total | Completed | Success Rate | Failure Rate |
| --- | --- | --- | --- | --- |
| Excellent | 816 | 816 | 100.00% | 0.00% |
| Good | 249 | 249 | 100.00% | 0.00% |
| Neutral | 3352 | 246 | 0.00% | 0.00% |
| Poor | 1138 | 1138 | 0.00% | 100.00% |

## Score Accuracy

| Score Bucket | Total | Completed | Result Counts |
| --- | --- | --- | --- |
| High Score (75+) | 350 | 151 | {'Excellent': 25, 'Good': 33, 'Neutral': 30, 'Poor': 63, 'Unknown': 0, 'Pending': 199} |
| Mid Score (60-74) | 3240 | 1411 | {'Excellent': 471, 'Good': 119, 'Neutral': 132, 'Poor': 689, 'Unknown': 0, 'Pending': 1829} |
| Low Score (<60) | 1965 | 887 | {'Excellent': 320, 'Good': 97, 'Neutral': 84, 'Poor': 386, 'Unknown': 0, 'Pending': 1078} |
| Unknown | 0 | 0 | {'Excellent': 0, 'Good': 0, 'Neutral': 0, 'Poor': 0, 'Unknown': 0, 'Pending': 0} |

## Confidence Accuracy

| Confidence | Total | Completed | Success Rate | Failure Rate | Neutral |
| --- | --- | --- | --- | --- | --- |
| High | 2920 | 1424 | 48.10% | 43.40% | 121 |
| Medium | 2635 | 1025 | 37.07% | 50.73% | 125 |

## Signal Strength Accuracy

Confidence(データ充足度)と分離したシグナル強度別の成績です。分離導入前の検証行はUnknownに集計されます。

| Signal Strength | Total | Completed | Success Rate | Failure Rate | Neutral |
| --- | --- | --- | --- | --- | --- |
| Strong | 4150 | 1796 | 41.93% | 47.88% | 183 |
| Moderate | 945 | 377 | 45.36% | 45.09% | 36 |
| Unknown | 460 | 276 | 51.09% | 39.13% | 27 |

## Sector Accuracy

| Sector | Total | Completed | Success Rate | Failure Rate | Neutral |
| --- | --- | --- | --- | --- | --- |
| Communication Services | 1135 | 496 | 43.75% | 46.17% | 50 |
| Consumer Cyclical | 485 | 193 | 35.75% | 46.11% | 35 |
| Technology | 3935 | 1760 | 44.26% | 46.59% | 161 |

## Event Accuracy

| Event Bucket | Total | Completed | Result Counts |
| --- | --- | --- | --- |
| Has Events | 5555 | 2449 | {'Excellent': 816, 'Good': 249, 'Neutral': 246, 'Poor': 1138, 'Unknown': 0, 'Pending': 3106} |
| No Events | 0 | 0 | {'Excellent': 0, 'Good': 0, 'Neutral': 0, 'Poor': 0, 'Unknown': 0, 'Pending': 0} |

## Success Patterns

- Momentum: 3334 件 / 例: 1Mモメンタムは -3.89% と弱めですが、大きな崩れではありません。
- Growth: 3157 件 / 例: Scoring EngineのGrowthが 20/20 で、成長性の基礎条件が確認できます。
- Financial Health: 2126 件 / 例: Financial Healthが 12/20 で、継続調査に必要な財務基盤を評価しています。
- News: 1074 件 / 例: Newsスコアが 16/20 で、材料の量と市場関心を候補評価に反映しています。
- R&D: 959 件 / 例: 研究開発費が確認でき、将来成長への投資シグナルがあります。

## Failure Patterns

- Momentum: 3558 件 / 例: 1Mモメンタムが 6.03% とプラス圏です。
- Growth: 3388 件 / 例: Scoring EngineのGrowthが 18/20 で、成長性の基礎条件が確認できます。
- Financial Health: 2255 件 / 例: Financial Healthが 20/20 で、継続調査に必要な財務基盤を評価しています。
- News: 1144 件 / 例: Newsスコアが 12/20 で、材料の量と市場関心を候補評価に反映しています。
- R&D: 1035 件 / 例: 研究開発費が確認でき、将来成長への投資シグナルがあります。

## Notes

Feedback EngineはLearning Engineではありません。改善候補を生成し、Knowledge更新は人間のレビュー後に行います。

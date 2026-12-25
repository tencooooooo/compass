# Feedback Summary

> このレポートはKnowledgeを自動更新しません。Validation結果から改善候補を人間へ提示するためのFeedbackです。

## Overview

- 生成日時: 2026-12-24T21:01:45.930786-05:00
- Validation件数: 5620
- 完了済みValidation: 2470
- 未完了Validation: 3150
- 成功率: 43.52%
- 失敗率: 46.52%
- Result Counts(期間完了分): {'Excellent': 825, 'Poor': 1149, 'Neutral': 246, 'Good': 250}

## Discovery Accuracy

| Result | Total | Completed | Success Rate | Failure Rate |
| --- | --- | --- | --- | --- |
| Excellent | 825 | 825 | 100.00% | 0.00% |
| Good | 250 | 250 | 100.00% | 0.00% |
| Neutral | 3396 | 246 | 0.00% | 0.00% |
| Poor | 1149 | 1149 | 0.00% | 100.00% |

## Score Accuracy

| Score Bucket | Total | Completed | Result Counts |
| --- | --- | --- | --- |
| High Score (75+) | 355 | 152 | {'Excellent': 26, 'Good': 33, 'Neutral': 30, 'Poor': 63, 'Unknown': 0, 'Pending': 203} |
| Mid Score (60-74) | 3785 | 1618 | {'Excellent': 630, 'Good': 143, 'Neutral': 136, 'Poor': 709, 'Unknown': 0, 'Pending': 2167} |
| Low Score (<60) | 1480 | 700 | {'Excellent': 169, 'Good': 74, 'Neutral': 80, 'Poor': 377, 'Unknown': 0, 'Pending': 780} |
| Unknown | 0 | 0 | {'Excellent': 0, 'Good': 0, 'Neutral': 0, 'Poor': 0, 'Unknown': 0, 'Pending': 0} |

## Confidence Accuracy

| Confidence | Total | Completed | Success Rate | Failure Rate | Neutral |
| --- | --- | --- | --- | --- | --- |
| High | 2940 | 1427 | 48.07% | 43.45% | 121 |
| Medium | 2680 | 1043 | 37.30% | 50.72% | 125 |

## Signal Strength Accuracy

Confidence(データ充足度)と分離したシグナル強度別の成績です。分離導入前の検証行はUnknownに集計されます。

| Signal Strength | Total | Completed | Success Rate | Failure Rate | Neutral |
| --- | --- | --- | --- | --- | --- |
| Strong | 4205 | 1812 | 41.89% | 48.01% | 183 |
| Moderate | 955 | 382 | 45.81% | 44.76% | 36 |
| Unknown | 460 | 276 | 51.09% | 39.13% | 27 |

## Sector Accuracy

| Sector | Total | Completed | Success Rate | Failure Rate | Neutral |
| --- | --- | --- | --- | --- | --- |
| Communication Services | 1150 | 501 | 43.91% | 46.11% | 50 |
| Consumer Cyclical | 490 | 194 | 36.08% | 45.88% | 35 |
| Technology | 3980 | 1775 | 44.23% | 46.70% | 161 |

## Event Accuracy

| Event Bucket | Total | Completed | Result Counts |
| --- | --- | --- | --- |
| Has Events | 5620 | 2470 | {'Excellent': 825, 'Good': 250, 'Neutral': 246, 'Poor': 1149, 'Unknown': 0, 'Pending': 3150} |
| No Events | 0 | 0 | {'Excellent': 0, 'Good': 0, 'Neutral': 0, 'Poor': 0, 'Unknown': 0, 'Pending': 0} |

## Success Patterns

- Momentum: 3372 件 / 例: 1Mモメンタムは -3.89% と弱めですが、大きな崩れではありません。
- Growth: 3179 件 / 例: Scoring EngineのGrowthが 20/20 で、成長性の基礎条件が確認できます。
- Financial Health: 2146 件 / 例: Financial Healthが 12/20 で、継続調査に必要な財務基盤を評価しています。
- News: 1087 件 / 例: Newsスコアが 16/20 で、材料の量と市場関心を候補評価に反映しています。
- R&D: 966 件 / 例: 研究開発費が確認でき、将来成長への投資シグナルがあります。

## Failure Patterns

- Momentum: 3592 件 / 例: 1Mモメンタムが 6.03% とプラス圏です。
- Growth: 3420 件 / 例: Scoring EngineのGrowthが 18/20 で、成長性の基礎条件が確認できます。
- Financial Health: 2277 件 / 例: Financial Healthが 20/20 で、継続調査に必要な財務基盤を評価しています。
- News: 1155 件 / 例: Newsスコアが 12/20 で、材料の量と市場関心を候補評価に反映しています。
- R&D: 1046 件 / 例: 研究開発費が確認でき、将来成長への投資シグナルがあります。

## Notes

Feedback EngineはLearning Engineではありません。改善候補を生成し、Knowledge更新は人間のレビュー後に行います。

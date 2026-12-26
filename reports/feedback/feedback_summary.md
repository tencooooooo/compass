# Feedback Summary

> このレポートはKnowledgeを自動更新しません。Validation結果から改善候補を人間へ提示するためのFeedbackです。

## Overview

- 生成日時: 2026-12-25T20:58:24.675419-05:00
- Validation件数: 5690
- 完了済みValidation: 2504
- 未完了Validation: 3186
- 成功率: 43.49%
- 失敗率: 46.65%
- Result Counts(期間完了分): {'Excellent': 837, 'Poor': 1168, 'Neutral': 247, 'Good': 252}

## Discovery Accuracy

| Result | Total | Completed | Success Rate | Failure Rate |
| --- | --- | --- | --- | --- |
| Excellent | 837 | 837 | 100.00% | 0.00% |
| Good | 252 | 252 | 100.00% | 0.00% |
| Neutral | 3433 | 247 | 0.00% | 0.00% |
| Poor | 1168 | 1168 | 0.00% | 100.00% |

## Score Accuracy

| Score Bucket | Total | Completed | Result Counts |
| --- | --- | --- | --- |
| High Score (75+) | 360 | 154 | {'Excellent': 28, 'Good': 33, 'Neutral': 30, 'Poor': 63, 'Unknown': 0, 'Pending': 206} |
| Mid Score (60-74) | 3845 | 1643 | {'Excellent': 639, 'Good': 144, 'Neutral': 137, 'Poor': 723, 'Unknown': 0, 'Pending': 2202} |
| Low Score (<60) | 1485 | 707 | {'Excellent': 170, 'Good': 75, 'Neutral': 80, 'Poor': 382, 'Unknown': 0, 'Pending': 778} |
| Unknown | 0 | 0 | {'Excellent': 0, 'Good': 0, 'Neutral': 0, 'Poor': 0, 'Unknown': 0, 'Pending': 0} |

## Confidence Accuracy

| Confidence | Total | Completed | Success Rate | Failure Rate | Neutral |
| --- | --- | --- | --- | --- | --- |
| High | 2965 | 1444 | 47.85% | 43.70% | 122 |
| Medium | 2725 | 1060 | 37.55% | 50.66% | 125 |

## Signal Strength Accuracy

Confidence(データ充足度)と分離したシグナル強度別の成績です。分離導入前の検証行はUnknownに集計されます。

| Signal Strength | Total | Completed | Success Rate | Failure Rate | Neutral |
| --- | --- | --- | --- | --- | --- |
| Strong | 4265 | 1838 | 41.89% | 48.10% | 184 |
| Moderate | 965 | 390 | 45.64% | 45.13% | 36 |
| Unknown | 460 | 276 | 51.09% | 39.13% | 27 |

## Sector Accuracy

| Sector | Total | Completed | Success Rate | Failure Rate | Neutral |
| --- | --- | --- | --- | --- | --- |
| Communication Services | 1170 | 507 | 44.18% | 45.76% | 51 |
| Consumer Cyclical | 495 | 197 | 36.55% | 45.69% | 35 |
| Technology | 4025 | 1800 | 44.06% | 47.00% | 161 |

## Event Accuracy

| Event Bucket | Total | Completed | Result Counts |
| --- | --- | --- | --- |
| Has Events | 5690 | 2504 | {'Excellent': 837, 'Good': 252, 'Neutral': 247, 'Poor': 1168, 'Unknown': 0, 'Pending': 3186} |
| No Events | 0 | 0 | {'Excellent': 0, 'Good': 0, 'Neutral': 0, 'Poor': 0, 'Unknown': 0, 'Pending': 0} |

## Success Patterns

- Momentum: 3419 件 / 例: 1Mモメンタムは -3.89% と弱めですが、大きな崩れではありません。
- Growth: 3220 件 / 例: Scoring EngineのGrowthが 20/20 で、成長性の基礎条件が確認できます。
- Financial Health: 2174 件 / 例: Financial Healthが 12/20 で、継続調査に必要な財務基盤を評価しています。
- News: 1102 件 / 例: Newsスコアが 16/20 で、材料の量と市場関心を候補評価に反映しています。
- R&D: 975 件 / 例: 研究開発費が確認でき、将来成長への投資シグナルがあります。

## Failure Patterns

- Momentum: 3650 件 / 例: 1Mモメンタムが 6.03% とプラス圏です。
- Growth: 3477 件 / 例: Scoring EngineのGrowthが 18/20 で、成長性の基礎条件が確認できます。
- Financial Health: 2315 件 / 例: Financial Healthが 20/20 で、継続調査に必要な財務基盤を評価しています。
- News: 1174 件 / 例: Newsスコアが 12/20 で、材料の量と市場関心を候補評価に反映しています。
- R&D: 1064 件 / 例: 研究開発費が確認でき、将来成長への投資シグナルがあります。

## Notes

Feedback EngineはLearning Engineではありません。改善候補を生成し、Knowledge更新は人間のレビュー後に行います。

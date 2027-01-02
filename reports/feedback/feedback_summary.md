# Feedback Summary

> このレポートはKnowledgeを自動更新しません。Validation結果から改善候補を人間へ提示するためのFeedbackです。

## Overview

- 生成日時: 2027-01-01T21:23:02.446767-05:00
- Validation件数: 5975
- 完了済みValidation: 2717
- 未完了Validation: 3258
- 成功率: 42.69%
- 失敗率: 47.37%
- Result Counts(期間完了分): {'Excellent': 887, 'Poor': 1287, 'Neutral': 270, 'Good': 273}

## Discovery Accuracy

| Result | Total | Completed | Success Rate | Failure Rate |
| --- | --- | --- | --- | --- |
| Excellent | 887 | 887 | 100.00% | 0.00% |
| Good | 273 | 273 | 100.00% | 0.00% |
| Neutral | 3528 | 270 | 0.00% | 0.00% |
| Poor | 1287 | 1287 | 0.00% | 100.00% |

## Score Accuracy

| Score Bucket | Total | Completed | Result Counts |
| --- | --- | --- | --- |
| High Score (75+) | 0 | 0 | {'Excellent': 0, 'Good': 0, 'Neutral': 0, 'Poor': 0, 'Unknown': 0, 'Pending': 0} |
| Mid Score (60-74) | 3460 | 1482 | {'Excellent': 582, 'Good': 145, 'Neutral': 152, 'Poor': 603, 'Unknown': 0, 'Pending': 1978} |
| Low Score (<60) | 2515 | 1235 | {'Excellent': 305, 'Good': 128, 'Neutral': 118, 'Poor': 684, 'Unknown': 0, 'Pending': 1280} |
| Unknown | 0 | 0 | {'Excellent': 0, 'Good': 0, 'Neutral': 0, 'Poor': 0, 'Unknown': 0, 'Pending': 0} |

## Confidence Accuracy

| Confidence | Total | Completed | Success Rate | Failure Rate | Neutral |
| --- | --- | --- | --- | --- | --- |
| High | 3055 | 1523 | 46.88% | 44.65% | 129 |
| Medium | 2920 | 1194 | 37.35% | 50.84% | 141 |

## Signal Strength Accuracy

Confidence(データ充足度)と分離したシグナル強度別の成績です。分離導入前の検証行はUnknownに集計されます。

| Signal Strength | Total | Completed | Success Rate | Failure Rate | Neutral |
| --- | --- | --- | --- | --- | --- |
| Strong | 4500 | 1987 | 40.87% | 48.77% | 206 |
| Moderate | 1015 | 421 | 45.37% | 46.08% | 36 |
| Unknown | 460 | 309 | 50.81% | 40.13% | 28 |

## Sector Accuracy

| Sector | Total | Completed | Success Rate | Failure Rate | Neutral |
| --- | --- | --- | --- | --- | --- |
| Communication Services | 1250 | 559 | 45.26% | 44.72% | 56 |
| Consumer Cyclical | 525 | 220 | 37.27% | 45.45% | 38 |
| Technology | 4200 | 1938 | 42.57% | 48.35% | 176 |

## Event Accuracy

| Event Bucket | Total | Completed | Result Counts |
| --- | --- | --- | --- |
| Has Events | 5975 | 2717 | {'Excellent': 887, 'Good': 273, 'Neutral': 270, 'Poor': 1287, 'Unknown': 0, 'Pending': 3258} |
| No Events | 0 | 0 | {'Excellent': 0, 'Good': 0, 'Neutral': 0, 'Poor': 0, 'Unknown': 0, 'Pending': 0} |

## Success Patterns

- Momentum: 3659 件 / 例: 1Mモメンタムは -3.89% と弱めですが、大きな崩れではありません。
- Growth: 3430 件 / 例: Scoring EngineのGrowthが 20/20 で、成長性の基礎条件が確認できます。
- Financial Health: 2316 件 / 例: Financial Healthが 12/20 で、継続調査に必要な財務基盤を評価しています。
- News: 1176 件 / 例: Newsスコアが 16/20 で、材料の量と市場関心を候補評価に反映しています。
- R&D: 1019 件 / 例: 研究開発費が確認でき、将来成長への投資シグナルがあります。

## Failure Patterns

- Momentum: 4018 件 / 例: 1Mモメンタムが 6.03% とプラス圏です。
- Growth: 3832 件 / 例: Scoring EngineのGrowthが 18/20 で、成長性の基礎条件が確認できます。
- Financial Health: 2552 件 / 例: Financial Healthが 20/20 で、継続調査に必要な財務基盤を評価しています。
- News: 1295 件 / 例: Newsスコアが 12/20 で、材料の量と市場関心を候補評価に反映しています。
- R&D: 1173 件 / 例: 研究開発費が確認でき、将来成長への投資シグナルがあります。

## Notes

Feedback EngineはLearning Engineではありません。改善候補を生成し、Knowledge更新は人間のレビュー後に行います。

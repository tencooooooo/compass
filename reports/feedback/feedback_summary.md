# Feedback Summary

> このレポートはKnowledgeを自動更新しません。Validation結果から改善候補を人間へ提示するためのFeedbackです。

## Overview

- 生成日時: 2026-12-08T02:22:58.781139-05:00
- Validation件数: 4905
- 完了済みValidation: 2081
- 未完了Validation: 2824
- 成功率: 44.02%
- 失敗率: 44.59%
- Result Counts(期間完了分): {'Excellent': 703, 'Poor': 928, 'Neutral': 237, 'Good': 213}

## Discovery Accuracy

| Result | Total | Completed | Success Rate | Failure Rate |
| --- | --- | --- | --- | --- |
| Excellent | 703 | 703 | 100.00% | 0.00% |
| Good | 213 | 213 | 100.00% | 0.00% |
| Neutral | 3061 | 237 | 0.00% | 0.00% |
| Poor | 928 | 928 | 0.00% | 100.00% |

## Score Accuracy

| Score Bucket | Total | Completed | Result Counts |
| --- | --- | --- | --- |
| High Score (75+) | 0 | 0 | {'Excellent': 0, 'Good': 0, 'Neutral': 0, 'Poor': 0, 'Unknown': 0, 'Pending': 0} |
| Mid Score (60-74) | 2580 | 1049 | {'Excellent': 378, 'Good': 115, 'Neutral': 125, 'Poor': 431, 'Unknown': 0, 'Pending': 1531} |
| Low Score (<60) | 2325 | 1032 | {'Excellent': 325, 'Good': 98, 'Neutral': 112, 'Poor': 497, 'Unknown': 0, 'Pending': 1293} |
| Unknown | 0 | 0 | {'Excellent': 0, 'Good': 0, 'Neutral': 0, 'Poor': 0, 'Unknown': 0, 'Pending': 0} |

## Confidence Accuracy

| Confidence | Total | Completed | Success Rate | Failure Rate | Neutral |
| --- | --- | --- | --- | --- | --- |
| High | 2785 | 1222 | 50.82% | 39.69% | 116 |
| Medium | 2120 | 859 | 34.34% | 51.57% | 121 |

## Signal Strength Accuracy

Confidence(データ充足度)と分離したシグナル強度別の成績です。分離導入前の検証行はUnknownに集計されます。

| Signal Strength | Total | Completed | Success Rate | Failure Rate | Neutral |
| --- | --- | --- | --- | --- | --- |
| Strong | 3650 | 1508 | 42.18% | 46.15% | 176 |
| Moderate | 795 | 297 | 46.80% | 41.75% | 34 |
| Unknown | 460 | 276 | 51.09% | 39.13% | 27 |

## Sector Accuracy

| Sector | Total | Completed | Success Rate | Failure Rate | Neutral |
| --- | --- | --- | --- | --- | --- |
| Communication Services | 975 | 425 | 38.59% | 49.88% | 49 |
| Consumer Cyclical | 415 | 156 | 29.49% | 50.64% | 31 |
| Technology | 3515 | 1500 | 47.07% | 42.47% | 157 |

## Event Accuracy

| Event Bucket | Total | Completed | Result Counts |
| --- | --- | --- | --- |
| Has Events | 4905 | 2081 | {'Excellent': 703, 'Good': 213, 'Neutral': 237, 'Poor': 928, 'Unknown': 0, 'Pending': 2824} |
| No Events | 0 | 0 | {'Excellent': 0, 'Good': 0, 'Neutral': 0, 'Poor': 0, 'Unknown': 0, 'Pending': 0} |

## Success Patterns

- Momentum: 2811 件 / 例: 1Mモメンタムは -3.89% と弱めですが、大きな崩れではありません。
- Growth: 2748 件 / 例: Scoring EngineのGrowthが 20/20 で、成長性の基礎条件が確認できます。
- Financial Health: 1829 件 / 例: Financial Healthが 12/20 で、継続調査に必要な財務基盤を評価しています。
- News: 916 件 / 例: Newsスコアが 16/20 で、材料の量と市場関心を候補評価に反映しています。
- R&D: 856 件 / 例: 研究開発費が確認でき、将来成長への投資シグナルがあります。

## Failure Patterns

- Momentum: 2891 件 / 例: 1Mモメンタムが 6.03% とプラス圏です。
- Growth: 2784 件 / 例: Scoring EngineのGrowthが 18/20 で、成長性の基礎条件が確認できます。
- Financial Health: 1839 件 / 例: Financial Healthが 20/20 で、継続調査に必要な財務基盤を評価しています。
- News: 928 件 / 例: Newsスコアが 12/20 で、材料の量と市場関心を候補評価に反映しています。
- R&D: 838 件 / 例: 研究開発費が確認でき、将来成長への投資シグナルがあります。

## Notes

Feedback EngineはLearning Engineではありません。改善候補を生成し、Knowledge更新は人間のレビュー後に行います。

# はじめに

## 一文で言うと

`audit-closed-ai-scientist` は、AI scientist が適応的に仮説や実験条件を探索するとき、発見の「採択」が統計的に破綻していないか、また後から第三者が同じ判断を再現できるかを評価するための Python ベンチマークです。

性能の高い仮説生成器を作ること自体が目的ではありません。重要なのは、候補を大量に試す、途中で有意になったら止める、都合のよい結果だけを報告する、といった操作が見かけの発見を増やす状況で、判断過程を検査可能に保てるかです。

## まず試す

リポジトリを取得してから、短時間の smoke check には `quick`、報告用の標準実行には `standard` を使います。

```bash
git clone https://github.com/kadubon/audit-closed-ai-scientist
cd audit-closed-ai-scientist
python -m pip install -r requirements.txt
python run_all_experiments.py --profile quick
```

標準プロファイルは次のとおりです。

```bash
python run_all_experiments.py --profile standard
```

主要な出力は `results/experiment_results.json` です。数値の要約は `result_summary.md`、図の再生成は `regenerate_figures.py`、テストは `python -m unittest discover -s tests -p "test_*.py"` で行います。詳細は [再現性と適用範囲](Scope-and-Reproducibility) を参照してください。

## 出力を読むときの三つの質問

1. **候補は評価前に固定されたか。**
   候補集合を評価後に選べるなら、よい結果だけを残せます。監査閉包では `candidate_commitment` を先に記録します。
2. **停止規則は逐次検定として妥当か。**
   通常の固定時点 p 値を途中で繰り返し見ると、名目水準より偽陽性が増えます。ここでは always-valid な e-process を用います。
3. **判断をログから再計算できるか。**
   最終の `accepted` が隠れたメモリ、非公開の試行、未記録の乱数に依存していないかを、ログの完全性検査と `replay_epoch` で確かめます。

## 重要な区別

| 用語 | 意味 |
| --- | --- |
| 候補 | まだ採択されていない仮説・モデル・実験設計 |
| 証拠 | 候補を評価した統計量や e 値の記録 |
| 受理 | 宣言済みの規則の下で閾値を通過した、というプロトコル上の判定 |
| 真理 | 現実世界で仮説が正しいこと。受理からは直接導けない |

このプロジェクトは三番目を厳密にするためのものです。したがって `accepted=True` は、物理的な真実、再現の保証、または無条件の実験実行許可を意味しません。

## 次に読むページ

- 判断の構成要素を知る: [中心モデル](Core-Model)
- 具体的なログ順序を知る: [判断ライフサイクル](Decision-Lifecycle)
- 統計的な理由を知る: [逐次推論と e 値](Sequential-Inference)

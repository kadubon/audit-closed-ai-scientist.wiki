# 逐次推論と e 値

## なぜ通常の p 値だけでは足りないのか

固定した時点で 1 回だけ検定する設計では、p 値の有意水準解釈に明確な前提があります。しかし自律エージェントは、データが 1 件増えるごとに成績を見て、たまたま `p < alpha` になった瞬間に停止できます。この optional stopping は、固定時点 p 値をそのまま繰り返し見ると偽陽性を増やします。

このリポジトリの optional-stopping simulation は、peeking p 値、固定時点 p 値、逐次 e 値を比較します。結果は特定の乱数設定・モデル・サンプルサイズにおけるベンチマーク結果であり、全ての実験分野に共通する実測値ではありません。

## e 値の直感

e 値は、帰無仮説の下で期待値が高くならないように構成される非負の証拠量です。逐次 e-process `E_t` が有効なら、任意の停止時点を含めて概ね次の境界を使えます。

```text
P_null(sup_t E_t >= 1 / alpha) <= alpha
```

この実装では、有界化した improvement increment から複数のベッティング強度を混ぜる grid-mixture e-process を使います。概念的には、各強度 `lambda_j` の積過程を固定重み `pi_j` で混合します。

```text
E_n^(lambda_j) = product_i (1 + lambda_j X_i)
E_n = sum_j pi_j E_n^(lambda_j)
```

ここで `X_i` は、あらかじめ宣言した有界範囲と帰無マージンに対して正規化した増分です。実装上はデータ準備時の clip bound が Genesis に残されます。

## 複数候補と alpha spending

同じエポックに `m` 個の候補を試す場合、候補ごとの受理閾値は次です。

```text
e_j >= m / alpha_epoch
```

この形は候補数を明示するため、候補を増やして最良値だけを報告する操作を難しくします。さらにエポックをまたぐとき、`AlphaSpendingSchedule` は幾何的な budget を配分します。

```text
alpha_t = alpha_total * (1 - decay) * decay^t
```

このスケジュールでは全エポックの配分和が `alpha_total` を超えません。既定設定の `total_alpha=0.05`、`alpha_decay=0.5` は実装の既定値であり、普遍的な選択ではありません。変更するなら Genesis に固定し、判断と同時に監査可能にする必要があります。

## 有効性に必要な前提

e 値は魔法の安全装置ではありません。少なくとも次が必要です。

- 帰無仮説に対する increment の条件付き期待値と有界性の設計が妥当であること。
- 候補集合、データ役割、停止・評価 transcript が完全に記録されること。
- 実装したスコアや simulator が、対象分野の科学的・測定学的妥当性を持つこと。
- 物理世界のデータなら、デジタルな provenance だけでなく独立した測定・校正・不確実性評価があること。

したがって e 値の閾値通過は、「宣言された統計モデルの下でのプロトコル上の証拠」であって、真理や因果効果の自動証明ではありません。

## 関連する実験

- `simulations/optional_stopping.py`: peeking の較正ずれを比較する。
- `simulations/p_hacking_simulation.py`: 多数仮説での min-p 選択を比較する。
- `simulations/candidate_shopping.py`: 複数設計からの選択を比較する。
- `simulations/power_curve.py`: 効果量に対する検出挙動を比較する。

具体的な結果の読み方は [ベンチマークと結果](Benchmarks-and-Results) を参照してください。

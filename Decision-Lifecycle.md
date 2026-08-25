# 判断ライフサイクル

このページは、`AuditClosedScientist.evaluate_epoch` が 1 エポックで行うことを、監査の観点から追います。実装は [`audit_protocol/audit_closed_update.py`](https://github.com/kadubon/audit-closed-ai-scientist/blob/main/audit_protocol/audit_closed_update.py) にあります。

## 1. Genesis を記録する

`AuditClosedScientist` の初期化時に、総 alpha、減衰、e-process パラメータ、訓練分割、クリッピング境界を `genesis` イベントに書き込みます。この記録は、後段の受理計算で参照する設定の基準点です。

## 2. 候補集合を評価前にコミットする

エポック番号、候補名、候補数、データ digest を `candidate_commitment` として書き込みます。候補数は後段の閾値に使われるため、結果を見た後で候補を追加・削除すると整合性が壊れます。

## 3. 候補を評価して transcript を残す

各候補について、準備済みの bounded increment stream から grid-mixture e-test を実行します。ログに残す代表的な項目は次です。

- `final_e_value`: 最終 e 値
- `crossed_threshold` と `stopping_time`: 逐次閾値に達したか、その時点はいつか
- `mean_improvement` と `mean_increment`: スコア要約
- `alpha_epoch` と `batch_threshold`: その評価で使用した監査対象の閾値情報

評価時に早期停止しても、e-process の条件が満たされていれば停止規則を事前に固定する必要はありません。ただし、increment の有界性、帰無仮説に対する条件付き期待値、ログ完全性などの前提は残ります。

## 4. 公開ログから判断を再計算する

`acceptance_from_public_log` は、入力ログだけから以下を検査・計算します。

1. ハッシュ鎖の連結と各 entry hash を再計算する。
2. Genesis の設定を読み、外部から渡された設定と一致するか確認する。
3. 当該エポックに候補コミットメントが 1 個だけ存在するか確認する。
4. 各コミット済み候補がちょうど 1 回評価されたか確認する。
5. alpha schedule と `m / alpha_epoch` を再計算する。
6. 最大 e 値を候補数補正済み閾値と比較する。

条件を満たさないログは「弱い証拠」ではなく、判断不能な不正 transcript として例外になります。これは監査経路を都合よく欠落させる攻撃を防ぐためです。

## 5. 決定をログへ追記する

成功した再計算結果を `epoch_decision` として記録します。出力には、`accepted`、勝者候補、勝者 e 値、候補数、評価数、`alpha_epoch`、閾値が含まれます。

## 6. 再生する

`replay_epoch` はログから同じ判断を再計算し、記録済みの決定と一致するかを返します。ここでの一致は「ログに表現された判断が再現可能」という意味であり、実験が物理的に正しかった、または仮説が真であることを意味しません。

## 監査者用チェックリスト

- [ ] 実行前の Genesis と profile/config hash が保存されている。
- [ ] 候補集合は評価前にコミットされている。
- [ ] すべての評価に候補 ID、alpha、閾値、e 値がある。
- [ ] ハッシュ鎖と checkpoint が検証されている。
- [ ] 最終判断はログから再計算できる。
- [ ] checkpoint が独立した証人へ anchor されている（本番運用の場合）。

より広い失敗モードとの対応は [失敗モードと対策](Failure-Modes-and-Controls) を参照してください。

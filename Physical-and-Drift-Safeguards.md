# 物理計測・ドリフト保護

## 論文の位置付け

原著論文は、デジタル署名付きの記録だけでは物理世界の正しさを証明しないと明示します。attestation は device ID、firmware、校正、protocol、nonce、payload digest、署名などの**デジタル provenance** を結びますが、センサーが正しい物理量を測ったこと自体は別の仮定です。

そのため論文は、多センサーの物理整合 witness、primary/secondary sentinel、校正遷移、ドリフト mode、外生的な root-memory decay を提案します。

## このリポジトリで実装していること

### センチネル階層の分岐

[`evaluate_hierarchical_sentinels`](https://github.com/kadubon/audit-closed-ai-scientist/blob/main/audit_protocol/physical_sentinels.py) は、spoof score、primary / secondary sentinel の health score、sensor residual、両 sentinel の差を受け、次のような監査分岐を返すベンチマーク抽象化です。

- `spoofing`: 即時 reject / escalation。sensor の再校正は許可しない。
- `sentinel_maintenance`: primary 側の異常では sensor 再校正を凍結し、sentinel 保守へ進む。
- `aging`: primary が健全で sensor 側の drift が示される場合のみ再校正候補とする。
- `quarantine_review`: sensor と sentinel の異常が混在するときは、独立 holdout を取り直して再検査する。
- `healthy`: 校正変更を行わない。

重要なのは、sensor と基準器のどちらが劣化したかを単一の signal から断定しないことです。実装のスコアや閾値は simulation 用の contract であり、実ラボの校正基準そのものではありません。

### ドリフトの局所化

[`localize_drift_mode`](https://github.com/kadubon/audit-closed-ai-scientist/blob/main/audit_protocol/drift_localization.py) は、まず global e-value が `1 / alpha_drift` を超えたかで drift mode を開始します。開始後は、各 subgraph の local e-value に対して closed-testing 型の判定を行います。

- ドリフトが棄却された subgraph は quarantine 対象。
- 棄却されなかった subgraph は exemption 候補。
- 小規模なら交差仮説を列挙して closed testing を行い、大規模なら依存に頑健な Bonferroni fallback を使う。

全体 freeze と比べ、影響のない領域を不用意に停止させないことが目的です。ただし、局所化の検出力・誤隔離率は、local e-value を構成する測定モデルに依存します。

### 証明書の最小スキーマ

[`certificate_schema.py`](https://github.com/kadubon/audit-closed-ai-scientist/blob/main/audit_protocol/certificate_schema.py) は、Genesis、候補集合、interface、provenance、データ digest、coherence / safety / integrity / physical / progress / drift / novelty gates を含む最小 incorporation certificate を構造検査します。

これは Appendix の概念に対応する schema-level validation です。署名検証、ハードウェア保管、チャレンジ nonce の完全なライフサイクルを代替するものではありません。

## 実装されていない重要部分

このリポジトリは物理プロトコルの運用システムではありません。少なくとも次は完全実装されていません。

- 現場デバイスの attestation nonce / signature lifecycle
- hardware-in-the-loop での primary / secondary sentinel 運用
- `m_ext` と `kappa_t` を含む root-memory erosion 対策の完全な遷移制御
- 付録レベルの証明書に対する完全な暗号検証 stack
- Byzantine 多エージェント証拠集約の実験

この区別は結果を解釈するときに不可欠です。シミュレーションで分岐ロジックが有効だったことは、任意の物理装置での安全性を実証するものではありません。

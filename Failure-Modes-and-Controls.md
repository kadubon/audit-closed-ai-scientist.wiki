# 失敗モードと対策

自律研究システムでは、仮説生成、実験選択、統計判断が適応的に結び付くため、通常の一回限りの解析よりも多くの失敗経路があります。このベンチマークは、代表的な失敗モードを明示し、単に「精度が高いか」ではなく「どの条件で誤採択が起きるか」を測ります。

| 失敗モード | 何が起きるか | ベンチマーク上の主な対策 | 対応する実装 |
| --- | --- | --- | --- |
| Optional stopping / peeking | 有意になるまで途中結果を見続ける | always-valid e-process | `simulations/optional_stopping.py` |
| 多数仮説・p-hacking | 大量候補の最小 p 値だけを報告する | 候補集合の固定、e 値ベースの制御 | `simulations/p_hacking_simulation.py` |
| Candidate shopping | 多数の設計から成功例だけを選ぶ | 評価前コミット、候補数補正閾値 | `simulations/candidate_shopping.py` |
| データ役割 leakage | 同じデータを fit・選択・評価に反復使用する | 役割別データ partition と digest | `audit_protocol/audit_closed_update.py` |
| 非再生可能な判断 | 隠れた試行や乱数が受理に影響する | 公開ログ、決定論的 replay | `audit_protocol/transparency_log.py` |
| 改ざん・未記録の候補 | payload、候補、alpha を後から書き換える | ハッシュ鎖、Merkle checkpoint、fail-closed 検査 | `tests/test_security_audit_protocol.py` |
| 敵対的な提出・候補 spam | 偽データや大量候補で選択を誘導する | integrity gate、commitment、再生検査 | `simulations/adversarial_agents.py` |
| センチネルの曖昧性 | sensor aging と sentinel aging を取り違える | primary/secondary sentinel の分岐 | `simulations/sentinel_hierarchy.py` |
| 全体 quarantine による停止 | 一部のドリフトで全サブグラフを止める | closed-testing 型の局所化 | `simulations/drift_localization_simulation.py` |

## fail-closed が重要な理由

監査の欠落を「少し弱い証拠」と扱うと、攻撃者や不具合が最も不利な記録だけを消す余地が生まれます。そこでコア実装は、候補の重複・欠落、未コミット評価、Genesis と一致しない alpha、ハッシュ鎖不整合を受理可能な状態に変換せず、例外として拒否します。

これは可用性とのトレードオフです。厳格にしすぎると有用な更新まで止まり得ます。原著論文はこの問題を two-tier acceptance、非致命的 witness の中立化、局所的なドリフト除外などで扱いますが、本リポジトリでの検証は限定された benchmark abstraction です。

## 脅威モデル外のもの

次は、このコードだけでは解決しません。

- 実験データが実際に物理世界から正しく取得されたこと
- ログと全ての checkpoint を同時に書き換えられる強い攻撃者
- 未モデル化の交絡、測定バイアス、分布外での科学的妥当性
- 悪意ある多数エージェントの Byzantine 集約

このような限界は「失敗」ではなく、結論に必要な追加の信頼仮定です。物理境界とドリフト管理については [物理計測・ドリフト保護](Physical-and-Drift-Safeguards) を参照してください。

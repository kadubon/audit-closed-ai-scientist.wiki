# 再現性と適用範囲

## 再現実行

```bash
git clone https://github.com/kadubon/audit-closed-ai-scientist
cd audit-closed-ai-scientist
python -m pip install -r requirements.txt
python run_all_experiments.py --profile standard
python regenerate_figures.py
python -m unittest discover -s tests -p "test_*.py"
```

Conda を使う場合は `environment.yml`、Make を使う場合は `make reproduce`、`make benchmark`、`make figures`、`make test` が用意されています。

## 何が記録されるか

再現性のため、実行出力には以下を記録します。

- seed registry
- sample-size manifest
- 実行 profile と config の SHA-256
- コア source file の SHA-256 manifest
- benchmark 結果 JSON と再生成可能な図

custom config を使う場合も、実際に使用した config を保存し digest を監査記録と結び付けてください。可変な設定は、単に README に書くのではなく、実行ごとに固定・記録される必要があります。

## 論文とコードの対応範囲

| 項目 | 状態 |
| --- | --- |
| `Accept_t = f(Log_0:t)`、候補コミット、fail-closed replay | 実装・テスト済み（benchmark form） |
| ハッシュ鎖、Merkle checkpoint、payload 検査 | 実装・テスト済み（独立 anchoring は運用側の責務） |
| optional stopping、多重候補、candidate shopping、敵対的提出 | シミュレーションで評価済み |
| hierarchical sentinels、drift localization、certificate schema | 実装・評価済みの benchmark abstraction |
| 物理 attestation の完全 lifecycle、hardware-in-the-loop sentinel | 未実装 |
| root-memory erosion の完全 transition controller | 未実装 |
| Appendix レベルの完全な暗号証明書検証 | 未実装 |
| Byzantine 多エージェント証拠集約 | このリポジトリでは未ベンチマーク |

この表は「未実装」を弱点として隠すためではなく、科学的な主張の範囲を明示するためのものです。論文の提案とリポジトリの評価済み機能を混同しないでください。

## 本番・実ラボに進む前の最低条件

1. 対象ドメインの measurement model と不確実性評価を独立にレビューする。
2. candidate generation、データ役割、停止規則、score を事前登録・ログ化する。
3. 透明性ログの checkpoint を独立 witness と不変ストレージへ anchor する。
4. device identity、firmware、calibration、nonce、署名を実際の信頼基盤で検証する。
5. 検証失敗時の quarantine、保守、operator escalation を運用手順として定義する。
6. 外的妥当性、倫理、法規制、物理安全を、統計的採択とは別の gate として扱う。

詳しい paper-to-code 対応と残余リスクは [`docs/paper_alignment_audit.md`](https://github.com/kadubon/audit-closed-ai-scientist/blob/main/docs/paper_alignment_audit.md) および [`docs/security_audit.md`](https://github.com/kadubon/audit-closed-ai-scientist/blob/main/docs/security_audit.md) を参照してください。

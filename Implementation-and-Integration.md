# 実装と統合

## リポジトリ構成

| 場所 | 役割 |
| --- | --- |
| `audit_protocol/transparency_log.py` | ハッシュ鎖、Merkle checkpoint、直列化 payload の整合性検査 |
| `audit_protocol/audit_closed_update.py` | 候補コミット、逐次評価、公開ログからの受理再計算、replay |
| `audit_protocol/e_process.py` / `sequential_tests.py` | e-process と alpha spending |
| `audit_protocol/physical_sentinels.py` | センチネル階層の benchmark 分岐 |
| `audit_protocol/drift_localization.py` | subgraph-local drift localization |
| `audit_protocol/certificate_schema.py` | 最小 incorporation certificate の schema 検査 |
| `simulations/` | 各 failure mode の比較実験 |
| `benchmarks/` | baseline と audit-closed を比較する統合 harness |
| `tests/` | fail-closed、改ざん、拡張モジュールの検査 |

## 最小の統合パターン

外部の AI scientist を評価するときは、仮説生成器をこのプロトコルに置き換える必要はありません。候補と評価を、監査可能な interface で囲みます。

```python
from audit_protocol import AuditClosedScientist, AuditClosedConfig

scientist = AuditClosedScientist(
    AuditClosedConfig(total_alpha=0.05, alpha_decay=0.5),
    seed=42,
)

# candidates, x, y は呼び出し側が用意する。
decision = scientist.evaluate_epoch(
    epoch=0,
    candidates=candidates,
    x=x,
    y=y,
)
replay = scientist.replay_epoch(epoch=0)
assert replay["replay_matches"]
assert replay["log_integrity_ok"]
```

実際の候補生成器、実験シミュレータ、score はドメインごとに差し替えます。ただし、差し替えてよいことと、監査契約を外してよいことは別です。

## 統合時に維持する契約

1. 候補 ID と候補数を、評価前にコミットする。
2. すべての疑似乱数の seed と実行 config を記録する。
3. fit、選択、評価のデータ役割を分ける。
4. 増分 score の範囲と帰無仮説を明示し、e-process の前提を点検する。
5. 各評価に `alpha_epoch` と `batch_threshold` を残す。
6. replay と log integrity の失敗を受理に変換しない。
7. production では checkpoint を独立した証人・署名・不変ストレージへ anchor する。

## 外部ベンチマーク API

README で案内されている `benchmarks.benchmark.evaluate(my_ai_scientist)` は、外部 adapter を null world と signal world で評価します。最小の出力契約は次です。

```text
{"accepted": bool, "winner": str | None}
```

推奨される adapter 入力は `candidates`、`x`、`y`、`alpha`、`seed`、`signal` です。返却される false discovery rate や replication probability は、当該 harness のデータ生成・評価規則に対する値です。別の科学分野での妥当性を主張する前に、データ生成、score、候補空間、運用上の脅威モデルを再定義してください。

## 実装確認

```bash
python -m unittest discover -s tests -p "test_*.py"
```

特に `tests/test_security_audit_protocol.py` は payload、`prev_hash`、commitment、`alpha_epoch`、entry deletion の改ざんに対する fail-closed 挙動を確認します。

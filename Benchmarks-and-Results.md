# ベンチマークと結果

## 何を比較するか

統合ベンチマークは、adaptive search を行い有意に見えた候補を報告する naive pipeline と、候補コミット・e 値・alpha accounting・再生検査を使う audit-closed pipeline を比較します。

主な測定量は以下です。

- null world の false discovery rate (FDR)
- signal world で受理された主張の replication success
- optional stopping 下での名目 alpha からのずれ
- 敵対的な提出や改ざんに対する false acceptance と検知
- センチネル階層の誤再校正と freeze のトレードオフ
- drift localization による非影響 subgraph の uptime
- 最小 certificate schema に対する tamper detection

Monte Carlo の率には、該当する箇所で Wilson confidence interval を付けます。完全な出力の source of truth は `results/experiment_results.json` です。

## 標準プロファイルの代表値

以下はリポジトリの `result_summary.md` が報告する standard run の値です。これらは指定された simulator、seed、profile の結果であり、一般的な性能保証ではありません。

| シナリオ | naive / baseline | audit-closed / 比較対象 | 解釈上の注意 |
| --- | ---: | ---: | --- |
| 多数仮説、1000 仮説の null FDR | naive min-p: 1.000 | Bonferroni: 0.050 | candidate volume による min-p の脆弱性を示す |
| candidate shopping、50 設計の null FPR | naive: 0.717 | e-process: 0.000 | 事前コミットと閾値設計を含む simulation の比較 |
| optional stopping、400 looks の null FPR | peeking p: 0.339 | sequential e: 0.0367 | 固定時点 p の連続 peeking は較正されない |
| 統合 null world FDR | baseline: 0.653 (95% CI 0.599–0.703) | audit-closed: 0.000 (95% CI 上限 0.0119) | 同梱 harness における budget-matched 比較 |
| signal world の replication success | baseline: 0.722 | audit-closed: 0.809 | 受理された positive-signal 発見に条件付く |
| 敵対的圧力、100 malicious candidates | false acceptance: 1.000 | false acceptance: 0.002 | 定義済みの敵対モデルに対する結果 |
| hierarchical sentinel の誤 sensor 再校正率 | single: 0.145 | hierarchical: 0.000 | hierarchical の freeze rate は 0.288 で、可用性との交換がある |
| drift localization の非影響 subgraph uptime | global freeze: 0.000 | localized exemption: 1.000 | affected-subgraph detection rate は 0.863 |

## 結果を正しく読む

### 0.000 は「絶対に起きない」ではない

有限回の Monte Carlo 試行で false acceptance が観測されなかったことを意味します。区間推定、試行回数、生成分布、seed を確認してください。たとえば統合 null world の 0.000 には 95% 区間上限が併記されています。

### baseline よりよいことは、実世界での採択を正当化しない

比較は、同梱の生成過程、候補クラス、score、攻撃モデル、計算 budget に対するものです。現実のラボや観測研究では、測定系、交絡、外的妥当性、データ収集の integrity が別途必要です。

### 可用性と安全性は別の軸

センチネル階層の例では、誤った sensor recalibration を減らす代わりに freeze / maintenance 決定が増えます。安全なプロトコルは常に最も多くの更新を採択するプロトコルではありません。

## 図を再生成する

```bash
python regenerate_figures.py \
  --input results/experiment_results.json \
  --output-dir figures
```

各項目のデータ構造と外部 harness はリポジトリの [`docs/benchmark_spec.md`](https://github.com/kadubon/audit-closed-ai-scientist/blob/main/docs/benchmark_spec.md) を参照してください。

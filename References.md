# 参考文献とトレーサビリティ

## 一次資料

1. Takahashi, K. (2026). *Audit-Closed AI Scientist Protocol: Trustworthy Autonomous Scientific Discovery for Self-Driving Laboratories*. Zenodo. [doi:10.5281/zenodo.18728589](https://doi.org/10.5281/zenodo.18728589)
   - 監査閉包、透明性ログ、typed observable semantics、e-process、物理 provenance、sentinel、drift、証明書に関する提案の一次資料です。
2. Takahashi, K. (2026). *audit-closed-ai-scientist* (v0.1.0). Zenodo. [doi:10.5281/zenodo.18870261](https://doi.org/10.5281/zenodo.18870261)
   - このベンチマーク実装のソフトウェア引用です。

## リポジトリ内の対応資料

| 読みたいこと | 主な資料 |
| --- | --- |
| プロジェクトの目的、実行方法、API | [README](https://github.com/kadubon/audit-closed-ai-scientist/blob/main/README.md) |
| 論文本文と章構成 | [LaTeX manuscript](https://github.com/kadubon/audit-closed-ai-scientist/blob/main/paper/audit_closed_ai_scientist_protocol.tex) |
| 論文概念と実装の対応・未実装範囲 | [Paper alignment audit](https://github.com/kadubon/audit-closed-ai-scientist/blob/main/docs/paper_alignment_audit.md) |
| 脅威、残余リスク、運用上の勧告 | [Security audit](https://github.com/kadubon/audit-closed-ai-scientist/blob/main/docs/security_audit.md) |
| 指標、比較対象、出力 contract | [Benchmark specification](https://github.com/kadubon/audit-closed-ai-scientist/blob/main/docs/benchmark_spec.md) |
| 実行済み benchmark の保守的な要約 | [Result summary](https://github.com/kadubon/audit-closed-ai-scientist/blob/main/result_summary.md) |
| seed、config hash、コード manifest | [Reproducibility guide](https://github.com/kadubon/audit-closed-ai-scientist/blob/main/docs/reproducibility.md) |
| 外部 AI scientist の adapter 契約 | [Integration guide](https://github.com/kadubon/audit-closed-ai-scientist/blob/main/docs/integration_with_ai_scientist_systems.md) |

## この Wiki の記述方針

- **論文が提案する内容**と、**リポジトリが実装・評価する内容**を区別します。
- 統計的な結果は、profile、simulator、候補空間、score、乱数設定に条件付く benchmark 値として記述します。
- `accepted`、replay 一致、ハッシュ整合性は、物理的真理や実世界への安全な実行を意味しないものとして扱います。
- 実ラボや高リスクな意思決定に適用する場合は、ここにないドメイン固有の安全性・倫理・法規制・測定学の review が必要です。

## 引用方法

プロトコル上の主張を引用する場合は原著論文を、ベンチマーク実装や再現結果を引用する場合はソフトウェア DOI とリポジトリの該当 commit / release を引用してください。機械可読な書誌情報は [`CITATION.cff`](https://github.com/kadubon/audit-closed-ai-scientist/blob/main/CITATION.cff) にあります。

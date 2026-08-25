# 用語集

| 用語 | この Wiki での意味 |
| --- | --- |
| AI scientist | 仮説生成、実験選択、評価、報告の一部または全部を自律化するシステム。真理性を前提とする名称ではない。 |
| Audit-closed | 採択判断が公開ログの接頭辞だけの決定論的関数である性質。 |
| Transparency log | 監査者が読める append-only のイベント列。実装ではハッシュ鎖と Merkle checkpoint を使う。 |
| Genesis | 実行の初期コミットメント。alpha、減衰、seed 関連設定、score の境界などの基準となる。 |
| Candidate commitment | 結果を見る前に候補 ID の集合を記録するイベント。candidate shopping を検出可能にする。 |
| Transcript | 判断に使われる一連の記録。候補、評価、alpha、閾値、決定を含む。 |
| Replay | 保存された transcript から判断を再計算すること。判断の再現性であり、物理的真実の再現性とは異なる。 |
| Fail-closed | 必須の検証が失敗・欠落したら、受理ではなく拒否または判断不能にする設計。 |
| Fail-soft | 非致命的な失敗を中立的寄与として記録し、受理の根拠を強めない設計。 |
| e-value | 帰無仮説の下で期待値が制御された、非負の証拠量。e-process の一時点の値。 |
| e-process | 逐次的に更新する e 値の過程。適切な条件下で optional stopping に対して有効。 |
| Optional stopping | 途中結果を見ながら、都合のよい時点で解析や実験を止めること。 |
| Alpha spending | 全期間の誤り予算をエポックごとに配分する方法。ここでは幾何スケジュールを用いる。 |
| Multiplicity | 多数の候補・仮説・設計を試すことで偽陽性機会が増える問題。 |
| Data-role leakage | fit、選択、評価などに同じデータを不適切に再利用すること。 |
| Checkpoint | ある時点のログ全体を要約する integrity record。実装では Merkle root を含む。 |
| Sentinel | 物理計測・校正の健全性を監視する基準器または参照経路。 |
| Drift localization | global な変化の兆候を、影響を受けた subgraph に局所化する手続き。 |
| Incorporation certificate | 更新の入力・provenance・data roles・gates を束ねる監査記録。 |
| Benchmark abstraction | 本番物理系の完全な運用ではなく、論文上の概念を測定可能な simulator / contract として表したもの。 |

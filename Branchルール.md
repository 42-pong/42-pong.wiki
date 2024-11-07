## ブランチ戦略図
```mermaid
flowchart LR
  A[main]
  B[dev]
  C[backend/feature/'作業名']
  D[backend/feature/'作業名']
  E[etc ...]
  F[workflow/'action名']

  A -->|派生| B
  B -->|マージ|A
  A -->|派生| F
  F -->|マージ| A

  subgraph phase
  B -->|派生| C
  B -->|派生| D
  B -->|派生| E
  C -->|マージ| B
  D -->|マージ| B
  E -->|マージ| B
  end
```


## 各ブランチのルール
|branch名 | 役割| 派生元/マージ先| 命名規則| reviewする人| マージ方法
|-- | --| --| --| --| --
| main| 本番環境用。ここで直接作業しない。| なし| なし| なし| なし
| dev| 統合ブランチ。統合テストを行うブランチ| main| "dev/`phase名`"| PRでフェーズ内容まとめる| commit mergeのみ
| feature| 作業ブランチ。| dev| "`team名`/feature/`作業名`"| teamメンバー全員と別メンバーをランダムに1人選ぶ| rebase/squash/commit mergeを使い分ける
| workflow| phaseとは関係ない作業を行うブランチ| main| "workflow/`action名`"| ランダムに2人| commit mergeのみ
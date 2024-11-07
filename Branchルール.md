## ブランチ戦略図
```mermaid
flowchart LR
  A[main]
  B[dev]
  C[feature/'team名'/'作業名']
  D[feature/'team名'/'作業名']
  E[etc ...]
  F[workflow/'作業名']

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
|branch名 | 役割| 派生元/マージ先| マージ方法| 命名規則| reviewする人
|-- | --| --| --| --| --
| main| デフォルトブランチ。<br>ここで直接作業しない。| なし| なし| なし| なし
| dev| 統合ブランチ。<br>統合テストが走るブランチ<br>phaseごとに作成する| main| commit mergeのみ| "dev/`phase番号`/`phase名`"<br>ex) dev/0/startup, dev/1/authentication| PRにフェーズ内容まとめる。<br>実質的なレビューは発生しない。
| feature| 作業ブランチ。<br>team名に従って単体テストが走る| dev| rebase/squash/commit mergeを使い分ける| "feature/`team名`/`作業名`"<br>ex) feature/backend/dockerfile,<br> feature/frontend/login-page| teamメンバー全員と別メンバーをランダムに1人選ぶ
| workflow| phaseとは関係ない作業を行うブランチ| main| commit mergeのみ| "workflow/`作業名`"<br>ex) workflow/discussion-notification| ランダムに2人
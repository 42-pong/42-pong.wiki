[#11 Branchルールについて](https://github.com/orgs/42-pong/discussions/11)

## 各ブランチのルール
- main
  - 役割: デフォルトブランチ。ここで直接作業しない。
  - 派生元/マージ先: なし
  - マージ方法: なし
  - 命名規則: なし
  - レビュー担当: なし
- dev
  - 役割: 統合ブランチ。統合テストが走るブランチ。フェーズごとに作成する。
  - 派生元/マージ先: main
  - マージ方法: commit merge のみ
  - 命名規則: dev/`phase番号`/`phase名`（例: dev/0/startup, dev/1/authentication）
  - レビュー担当: PRにフェーズ内容をまとめる。実質的なレビューは発生しない。
- feature
  - 役割: 作業ブランチ。team名に従って単体テストが走る。
  - 派生元/マージ先: dev
  - マージ方法: rebase / squash / commit merge を使い分ける
  - 命名規則: feature/`team名`/`作業名`（例: feature/backend/dockerfile, feature/frontend/login-page）
  - レビュー担当: teamメンバー全員と別メンバーをランダムに1人選ぶ
- workflow
  - 役割: phaseとは関係ない作業を行うブランチ。
  - 派生元/マージ先: main
  - マージ方法: commit merge のみ
  - 命名規則: workflow/`作業名`（例: workflow/discussion-notification）
  - レビュー担当: ランダムに2人（全員をレビュワーに登録して、早くレビューした2人）

## 図 ver.
```mermaid
flowchart LR
  A[main]
  B[dev/'phase番号'/'phase名']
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


## 表 ver.
|branch名 | 役割| 派生元/マージ先| マージ方法| 命名規則| reviewする人
|-- | --| --| --| --| --
| main| デフォルトブランチ。<br>ここで直接作業しない。| なし| なし| なし| なし
| dev| 統合ブランチ。<br>統合テストが走るブランチ<br>phaseごとに作成する| main| commit mergeのみ| "dev/`phase番号`/`phase名`"<br>ex) dev/0/startup, dev/1/authentication| PRにフェーズ内容まとめる。<br>実質的なレビューは発生しない。
| feature| 作業ブランチ。<br>team名に従って単体テストが走る| dev| rebase/squash/commit mergeを使い分ける| "feature/`team名`/`作業名`"<br>ex) feature/backend/dockerfile,<br> feature/frontend/login-page| teamメンバー全員と別メンバーをランダムに1人選ぶ
| workflow| phaseとは関係ない作業を行うブランチ| main| commit mergeのみ| "workflow/`作業名`"<br>ex) workflow/discussion-notification| ランダムに2人
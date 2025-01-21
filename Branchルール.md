[#11 Branchルールについて](https://github.com/orgs/42-pong/discussions/11)

## 各ブランチのルール
- main
  - 役割: デフォルトブランチ。ここで直接作業しない。
  - 派生元/マージ先: なし
  - マージ方法: なし
  - 命名規則: なし
  - レビュー担当: なし
- dev
  - 役割: 開発の中心となるブランチ。統合テストもここで走る。これは削除せずにずっと使う。機能ごとにmainにマージするが、ここからはmainに直接マージしない。
  - 派生元/マージ先: main/なし 
  - マージ方法: commit merge のみ。
  - 命名規則: なし
  - レビュー担当: なし
- feature
  - 役割: 作業ブランチ。team名に従って単体テストが走る。
  - 派生元/マージ先: dev or feature(depth 2まで)/dev
  - マージ方法: rebase / squash / commit merge を使い分ける。レビュー作成者がマージする。
  - 命名規則: feature-`team名`-`作業名`（例: feature-backend-dockerfile, feature-frontend-login_page）
  - レビュー担当: teamメンバー全員と別メンバーをランダムに1人選ぶ

## 図 ver.
```mermaid
flowchart LR
  A[main]
  B[dev]
  C[feature-'team名'-'作業名']
  D[feature-'team名'-'作業名']
  E[etc ...]

  A -->|派生| B

  B -->|派生| C
  B -->|派生| D
  B -->|派生| E
  C -->|マージ| B
  D -->|マージ| B
  E -->|マージ| B
```


## 表 ver.
|branch名 | 役割| 派生元/マージ先| マージ方法| 命名規則| reviewする人
|-- | --| --| --| --| --
| main| デフォルトブランチ。<br>ここで直接作業しない。| なし| なし| なし| なし
| dev| 統合ブランチ。<br>統合テストが走るブランチ<br>| main/なし| なし| なし| なし
| feature| 作業ブランチ。<br>team名に従って単体テストが走る| dev/dev| rebase/squash/commit mergeを使い分ける。<br>レビュー作成者がマージする| "feature-`team名`-`作業名`"<br>ex) feature-backend-dockerfile,<br> feature-frontend-login_page| teamメンバー全員と別メンバーをランダムに1人選ぶ
| mainへのマージ用ブランチ| dev/main| commit mergeのみ<br>レビュー作成者がマージする| なし |全員が確認する。<br>PRにフェーズ内容まとめる。<br>実質的なレビューは発生しない。| 全員
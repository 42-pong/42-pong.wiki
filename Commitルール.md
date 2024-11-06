[Discussion link](https://github.com/orgs/42-pong/discussions/12)

## commit 単位
1 commit は独立した変更となるよう単位にする
- commit のタイトルに合わない commit を混ぜない
- commit message が多くなりすぎるようなら commit 単位が大きすぎる可能性があるので分けることを検討する

<br>

## commit の format
- 1 行目は MUST：`Prefix (gitmoji)` とタイトル
  - 変更の概要と目的を 1 行 (大体 `50 文字以内`) にまとめた説明を書く
  - 目的は 1 行目に入らなければ 2 行目以降に書く
- 2 行目以降：あれば書く・特になければ不要・細かい決まりはなし
  - より詳しく、そのコミットの動機・目的・説明などがあれば 1 行の空行を入れて書く
  - 更に link などある場合は 1 行の空行を入れて link を書く (紐づけたい・経緯が分かる Discussion 番号など)
- 基本的に日本語で書き分かりやすさを優先する。英語で書きたい場合は英語でも全然問題なし。

Format
```
${Prefix} [実装の概要・目的]
(空行)
- 実装の目的・理由 (why)
- より詳しい変更点についての説明
(空行)
- link
```
Prefix
```
🌱 :seedling: Add new files/directories.
🔥 :fire: Remove files/directories.
🐛 :bug: Fix a bug.
⚡️ :zap: Improve performance or feature.
🚧 :construction: Work in progress.
✅ :white_check_mark: pass tests
🗑️ :wastebasket: delete dead code/file
♻️ :recycle: refactoring
📄 :page_facing_up: add/update documentation
```
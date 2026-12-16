# shio-no-nai-hoshi-web

『星の届く場所』開発試遊版

- [監督試遊版を起動（/develop/）](https://ymmtnk-sec-mail.github.io/shio-no-nai-hoshi-web/develop/)
- 掲載確認版：Build `24384b0`（第3章監督試遊版、2026-12-16 JST）

## 章切替試遊用セーブ

保存済みの試遊データから、章の境界を確認できます。下記の JSON は本体リポジトリの固定コミットを参照します。

| 開始地点 | セーブデータ | 説明 |
| --- | --- | --- |
| 第1章完了状態 | [JSON取得](https://github.com/ymmtnk-sec-mail/shio-no-nai-hoshi/blob/e4b8d6342cc5f3b7f45f0fd60201fcd26a431dfe/shio-no-nai-hoshi/tools/rebuild/fixtures/ch01-end.json?raw=1) | 既存章末検査用データ。現行Buildでの取込・章切替の再確認を依頼中。 |
| 第2章・南門到着直前 | 整備中 | 南門の手前から通常入力で移動し、到着・章切替を確認できるデータを追加予定。 |
| 第2章完了・第3章切替直前 | [JSON取得](https://github.com/ymmtnk-sec-mail/shio-no-nai-hoshi/blob/e4b8d6342cc5f3b7f45f0fd60201fcd26a431dfe/shio-no-nai-hoshi/tools/rebuild/fixtures/ch02-end.json?raw=1) | 南門到着後、通常決定操作で章切替確認を開く。第3章進行検査に使用済み。 |

### 使用手順

1. 対象JSONを取得する。
2. ゲームの「記録」で空いている手動保存枠を選択する。
3. JSON取込・確認の後、同じ枠を読み込む。
4. 指定の通常操作で次章への移行を確認する。

既存のプレイ記録を上書きしないよう、空き枠を使ってください。未実装章への移行はできません。

### 更新方針

各章の試遊版配布時に、前章からの切替直前の正常セーブを追加し、現行Buildで取込・読込・通常操作による章移行を確認します。新規の確認用データは動作確認後に掲載します。

[整備指示・進捗（PR #106）](https://github.com/ymmtnk-sec-mail/shio-no-nai-hoshi/pull/106#issuecomment-7754907894)

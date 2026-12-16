# shio-no-nai-hoshi-web

『星の届く場所』開発試遊版

- [監督試遊版を起動（/develop/）](https://ymmtnk-sec-mail.github.io/shio-no-nai-hoshi-web/develop/)
- 掲載確認版：Build `24384b0`（第3章監督試遊版、2026-12-16 JST）

## 章末の少し手前から試遊するセーブ

監督試遊用は章切替確認の少し手前から開始し、章末の残りの通常移動・会話・演出などを経て次章へ進めるようにします。切替処理自体は開発側で検査済みです。既存の切替直前・章末検査用セーブは補助資料として区別します。目安は短時間で章末に到達できる自然な保存地点です。下記の JSON は本体リポジトリの固定コミットを参照します。

| 開始地点 | セーブデータ | 説明 |
| --- | --- | --- |
| 第1章・章末少し手前 | 整備予定 | 章末の通常操作から第2章へ進める地点。 |
| 第1章完了状態（補助） | [JSON取得](https://github.com/ymmtnk-sec-mail/shio-no-nai-hoshi/blob/e4b8d6342cc5f3b7f45f0fd60201fcd26a431dfe/shio-no-nai-hoshi/tools/rebuild/fixtures/ch01-end.json?raw=1) | 既存章末検査用データ。現行Buildでの取込・章切替の再確認を依頼中。 |
| 第2章・南門到着の少し手前 | 整備中 | 南門の手前から通常入力で移動し、到着・章切替を確認できるデータを追加予定。 |
| 第2章完了・第3章切替直前（補助） | [JSON取得](https://github.com/ymmtnk-sec-mail/shio-no-nai-hoshi/blob/e4b8d6342cc5f3b7f45f0fd60201fcd26a431dfe/shio-no-nai-hoshi/tools/rebuild/fixtures/ch02-end.json?raw=1) | 南門到着後、通常決定操作で章切替確認を開く。第3章進行検査に使用済み。 |

## PA（プライベートアクション）試遊用セーブ

主線を最初から進めず、各PAの開始直前から確認できます。取込手順は章切替用と共通です。

| 章・PA | セーブデータ | 読込後の操作 |
| --- | --- | --- |
| 第1章 PA01-01 食堂 | [JSON取得](https://github.com/ymmtnk-sec-mail/shio-no-nai-hoshi/blob/e4b8d6342cc5f3b7f45f0fd60201fcd26a431dfe/shio-no-nai-hoshi/docs/rebuild/06-implementation/pa01-acceptance/saves/PA01-01-before-lana.json?raw=1) | ラナの帳場で決定→魚料理の話を聞く→味見する |
| 第1章 PA01-02 宿屋 | [JSON取得](https://github.com/ymmtnk-sec-mail/shio-no-nai-hoshi/blob/e4b8d6342cc5f3b7f45f0fd60201fcd26a431dfe/shio-no-nai-hoshi/docs/rebuild/06-implementation/pa01-acceptance/saves/PA01-02-before-lamp.json?raw=1) | 紋章灯を調べ、リュネに聞く |
| 第1章 PA01-03 市場 | [JSON取得](https://github.com/ymmtnk-sec-mail/shio-no-nai-hoshi/blob/e4b8d6342cc5f3b7f45f0fd60201fcd26a431dfe/shio-no-nai-hoshi/docs/rebuild/06-implementation/pa01-acceptance/saves/PA01-03-before-fish-stall.json?raw=1) | 魚台で品定め後、ダリオと会話して会計 |
| 第2章 PA | 整備状況確認中 | 各PAの開始条件・操作を確認し、未整備分を追加予定 |
| 第3章 PA03-01 | [JSON取得](https://github.com/ymmtnk-sec-mail/shio-no-nai-hoshi/blob/e4b8d6342cc5f3b7f45f0fd60201fcd26a431dfe/shio-no-nai-hoshi/docs/rebuild/06-implementation/ch03-acceptance/saves/pa03-01-before.json?raw=1) | 学院の掲示物を調べる |
| 第3章 PA03-02 | [JSON取得](https://github.com/ymmtnk-sec-mail/shio-no-nai-hoshi/blob/e4b8d6342cc5f3b7f45f0fd60201fcd26a431dfe/shio-no-nai-hoshi/docs/rebuild/06-implementation/ch03-acceptance/saves/pa03-02-before.json?raw=1) | 甘味店の席を調べる |
| 第3章 PA03-03 | [JSON取得](https://github.com/ymmtnk-sec-mail/shio-no-nai-hoshi/blob/e4b8d6342cc5f3b7f45f0fd60201fcd26a431dfe/shio-no-nai-hoshi/docs/rebuild/06-implementation/ch03-acceptance/saves/pa03-03-before.json?raw=1) | 詰所の練習用木剣を調べる |
| 第3章 PA03-04 | [JSON取得](https://github.com/ymmtnk-sec-mail/shio-no-nai-hoshi/blob/e4b8d6342cc5f3b7f45f0fd60201fcd26a431dfe/shio-no-nai-hoshi/docs/rebuild/06-implementation/ch03-acceptance/saves/pa03-04-before.json?raw=1) | 見晴らし台の観察点を調べる |

第1章3件は第1章PA受入版 Build `45cc768` の確認証跡を参照しています（現行Buildでの個別再確認は未実施）。第3章4件は Build `24384b0` で取込・発火・完了保存を確認済みです。

[第1章PAの詳細操作手順](https://github.com/ymmtnk-sec-mail/shio-no-nai-hoshi/blob/e4b8d6342cc5f3b7f45f0fd60201fcd26a431dfe/shio-no-nai-hoshi/docs/rebuild/06-implementation/pa01-acceptance/final/README.md) ／ [第3章PAの詳細操作手順](https://github.com/ymmtnk-sec-mail/shio-no-nai-hoshi/blob/e4b8d6342cc5f3b7f45f0fd60201fcd26a431dfe/shio-no-nai-hoshi/docs/rebuild/06-implementation/ch03-acceptance/README.md#pa確認用セーブ)

### 使用手順

1. 対象JSONを取得する。
2. ゲームの「記録」で空いている手動保存枠を選択する。
3. JSON取込・確認の後、同じ枠を読み込む。
4. 指定の通常操作で次章への移行を確認する。

既存のプレイ記録を上書きしないよう、空き枠を使ってください。未実装章への移行はできません。

### 更新方針

各章の試遊版配布時に、前章の章末・切替の少し手前の正常セーブと各PAの開始直前セーブを追加し、現行Buildで取込・読込・通常操作による章移行を確認します。新規の確認用データは動作確認後に掲載します。

[整備指示・進捗（PR #106）](https://github.com/ymmtnk-sec-mail/shio-no-nai-hoshi/pull/106#issuecomment-7754907894)

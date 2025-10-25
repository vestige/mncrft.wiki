Welcome to the mncrft wiki!

- [[FlowerGarden]]
- [[BuildHouse]]   
   - [[BuildHouse2]] ... 中級向け 
***

↓は中級向け
## 自動木こりマシン
**体験テーマ：自動化／繰り返し処理**
* コマンドブロックや /fill /setblock を使って木をまとめて切ったり、苗を植えたりする。
* 「植える → 成長 → 伐採」のサイクルを作れるようになると超満足！
* 例： /fill ~1 ~ ~1 ~3 ~5 ~3 air で一気に木を伐採するエリアを空ける。

## 自動防衛基地
**体験テーマ：条件分岐・イベントトリガー**
* モンスターが近づいたら矢を撃つ、ライトが点く、トラップが作動する！
* /execute コマンドで「敵を検知 → 反応する」動きをプログラム。
* 例： /execute @e[type=zombie,distance=..5] ~ ~ ~ setblock ~ ~1 ~ redstone_block

## 自動かまど＆採掘場
**体験テーマ：リソース管理・順番の制御**
* /fill で採掘場を作り、スイッチで丸石を再生。
* /clone を使えば、掘ってもボタンで元通り。
*「燃料を入れて、鉱石を焼く」をレッドストーンやコマンドで自動化。

## 自動ダンジョン生成マシン
**体験テーマ：ランダム性・生成アルゴリズム**
* ボタンを押すたびに構造物が変わる。
* /fill＋/setblock＋/clone に random を絡めて遊ぶ。
* 例： /setblock ~ ~ ~ stone_bricks[random.int(0,2)]

## 勇者の修行プログラム
**体験テーマ：ゲーム設計・スコア管理**
* /scoreboard 機能で「ゾンビを倒した数」「時間経過」「レベルアップ」を管理。
* 目標：プログラミングで“ミニRPG”を作る。
* 例： /scoreboard objectives add KillCount minecraft.killed:minecraft.zombie

# キーボードコマンド対応表

Rogue 5.4.4 の原作キー、Rogue V5 on Pyxel の現在実装、ゲームパッド操作の対応表。

はじめて遊ぶ場合は、まず [攻略ガイド](Game-Guide-ja) を見てください。このページは暗記用ではなく、原作キーの対応状況を確認するためのリファレンスです。

![キーボードコマンド対応表](images/keyboard-commands-ja.svg)

状態:

- **実装済**: Rogue V5 on Pyxel で操作可能
- **差分あり**: 目的は近いが、原作と操作感・意味が異なる
- **未実装**: 現時点では未対応

## Move

| 分類 | 原作キー | Rogue 5.4.4 | Rogue V5 on Pyxel 現状 | Gamepad対応 | 状態 |
|---|---|---|---|---|---|
| 移動 | <kbd>h</kbd> <kbd>j</kbd> <kbd>k</kbd> <kbd>l</kbd> / 矢印 | 上下左右移動 | 実装済 | D-pad | **実装済** |
| 斜め | <kbd>y</kbd> <kbd>u</kbd> <kbd>b</kbd> <kbd>n</kbd> | 斜め移動 | 実装済 | D-pad同時押し / Start補助 | **実装済** |
| Run | <kbd>H</kbd> <kbd>J</kbd> <kbd>K</kbd> <kbd>L</kbd> <kbd>Y</kbd> <kbd>U</kbd> <kbd>B</kbd> <kbd>N</kbd> | 指定方向へ走る | Shift+方向でDash | B長押し+D-pad | **差分あり** |
| 通路Run | <kbd>Ctrl</kbd>+方向 | 通路で曲がりも追うRun | Dashで近似 | B長押し+D-pad | **差分あり** |

## Basic Actions

| 分類 | 原作キー | Rogue 5.4.4 | Rogue V5 on Pyxel 現状 | Gamepad対応 | 状態 |
|---|---|---|---|---|---|
| 休む | <kbd>.</kbd> | 1ターン待機 | 実装済 | A+B | **実装済** |
| 拾う | <kbd>,</kbd> | 足元のものを拾う | 実装済 | A | **実装済** |
| 階段 | <kbd>&gt;</kbd> / <kbd>&lt;</kbd> | 降りる / 登る | 実装済 | A | **実装済** |
| 決定 | - | 原作なし | Enterで決定 / 拾う / 階段 | A | **実装済** |
| Info | - | 原作なし | TabでInfo | Select | **実装済** |

## Explore / Combat

| 分類 | 原作キー | Rogue 5.4.4 | Rogue V5 on Pyxel 現状 | Gamepad対応 | 状態 |
|---|---|---|---|---|---|
| 探索 | <kbd>s</kbd> | 周囲をsearch | 実装済 | Select+B / Menu Search | **実装済** |
| 罠確認 | <kbd>^</kbd> + 方向 | 発見済み罠の種類確認 | 実装済 | Select+D-pad / Menu Trap | **実装済** |
| 投げる | <kbd>t</kbd> + 方向 | 投擲 | 実装済 | Select+A / Menu Throw | **実装済** |
| Zap | <kbd>z</kbd> + 方向 | wand/staff使用 | 実装済 | Menu Zap | **実装済** |
| Fight | <kbd>f</kbd> / <kbd>F</kbd> | 戦闘継続 / 死ぬまで戦闘 | 実装済 | なし | **実装済** |
| Move onto | <kbd>m</kbd> | 拾わずに移動 | 実装済 | なし | **実装済** |

## Items

| 分類 | 原作キー | Rogue 5.4.4 | Rogue V5 on Pyxel 現状 | Gamepad対応 | 状態 |
|---|---|---|---|---|---|
| 消耗品 | <kbd>q</kbd> <kbd>r</kbd> <kbd>e</kbd> | 飲む / 読む / 食べる | 実装済 | Menu | **実装済** |
| 装備 | <kbd>w</kbd> <kbd>W</kbd> <kbd>T</kbd> <kbd>P</kbd> <kbd>R</kbd> | 武器 / 鎧 / 鎧を脱ぐ / 指輪 / 指輪を外す | 実装済 | Menu | **実装済** |
| 捨てる | <kbd>d</kbd> | アイテムを落とす | 実装済 | Menu Drop | **実装済** |
| 命名 | <kbd>c</kbd> | call命名 | 実装済 | Menu Call | **実装済** |

## Info

| 分類 | 原作キー | Rogue 5.4.4 | Rogue V5 on Pyxel 現状 | Gamepad対応 | 状態 |
|---|---|---|---|---|---|
| 一覧 | <kbd>i</kbd> | Inventory | 実装済 | Select | **実装済** |
| 単品一覧 | <kbd>I</kbd> | Selective inventory | 実装済 | なし | **実装済** |
| 発見済み | <kbd>D</kbd> | Discoveries | 実装済 | Menu Discoveries | **実装済** |
| Help | <kbd>?</kbd> | Help | 実装済 | Info Help | **実装済** |
| 記号識別 | <kbd>/</kbd> | 画面記号の説明 | 実装済 | なし | **実装済** |
| 装備表示 | <kbd>)</kbd> <kbd>]</kbd> <kbd>=</kbd> <kbd>@</kbd> | 武器 / 鎧 / 指輪 / status | 実装済 | なし | **実装済** |
| メッセージ | <kbd>Ctrl</kbd>+<kbd>P</kbd> | 前メッセージ再表示 | 実装済 | Log | **実装済** |
| 再描画 | <kbd>Ctrl</kbd>+<kbd>R</kbd> | 画面再描画 | 実装済 | なし | **実装済** |
| Version | <kbd>v</kbd> | version表示 | 実装済 | なし | **実装済** |

## Meta / Special

| 分類 | 原作キー | Rogue 5.4.4 | Rogue V5 on Pyxel 現状 | Gamepad対応 | 状態 |
|---|---|---|---|---|---|
| Options | <kbd>o</kbd> | options | Settingsを開く | Info Settings | **実装済** |
| Quit | <kbd>Q</kbd> | 終了 | 実装済 | Menu Quit | **実装済** |
| Again | <kbd>a</kbd> | 直前コマンド再実行 | 実装済 | なし | **実装済** |
| Count | <kbd>0</kbd>-<kbd>9</kbd> | 回数prefix | search / 待機 / 移動 / move_on / again対応 | なし | **実装済** |
| Cancel | <kbd>Esc</kbd> | キャンセル | 実装済 | B | **実装済** |
| Legal no-op | <kbd>Space</kbd> | 合法な非コマンド | 斜め補助に割当 | Start | **差分あり** |
| Save | <kbd>S</kbd> | ゲーム保存 | 未実装 | なし | **未実装** |
| Shell | <kbd>!</kbd> | shellへ抜ける | 未実装 | なし | **未実装** |
| Wizard | <kbd>+</kbd> / Ctrl系 | Wizard/debugコマンド | 未実装 | なし | **未実装** |

参照: Rogue 5.4.4 `command.c` / 付属マニュアル、Rogue V5 on Pyxel `rogue.py` / 操作ドキュメント。

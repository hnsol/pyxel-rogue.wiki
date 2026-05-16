# 攻略ガイド

このページはゲーム本体のテーブルから生成しています。数値は現在の実装と同期します。

## はじめての探索

最初は表を読むより、詰まりやすい操作だけ覚えるのがおすすめです。

### まず覚える操作

| 操作 | 使いどころ |
| --- | --- |
| D-pad | 8方向に移動。敵に向かって移動すると近接攻撃。 |
| A | 決定、拾う、階段を使う。 |
| B長押し + D-pad | 走る。壁、扉、敵、分岐、アイテム、罠、階段などで止まる。 |
| Select+B | 周囲8マスを探す。隠し扉、隠し通路、隠れた罠を見つける。 |
| A+B | 1ターン足踏み。安全な場所でHP回復を待つ時に使う。 |
| Select | 持ちもの、ログ、設定、ヘルプを開く。 |

### 詰まりやすい場面

| 場面 | 対処 |
| --- | --- |
| 出口がない | 壁沿いを歩き、怪しい場所で Select+B を数回使う。1回で見つからないことは普通。 |
| 通路が行き止まり | 先端や近くの壁に隠し扉があることがある。 |
| 階段が見つからない | 未探索の部屋、隠し扉、隠し通路を疑う。 |
| HPが減った | 敵が来ない場所で A+B。空腹が進むので待ちすぎない。 |

### 最初の方針

| 項目 | 方針 |
| --- | --- |
| 1階 | 見えるものは拾い、戦闘・拾得・階段の流れに慣れる。 |
| 薬と巻物 | 効果はプレイごとに外見が変わる。安全な時に試し、ログで覚える。 |
| 走る | 通路移動を短縮する操作。敵から逃げる万能手段ではない。 |
| 探す | ターンと食料を使う。行き止まり、部屋の壁、未踏破感がある時に絞って使う。 |

## フロア別モンスター出現率

Rogue 5.4.4 `randmonster()` と `LEVEL_MONSTERS` から計算した理論値。

![Monster appearance heatmap](Monster-Appearance-ja.svg)

K: 大はやぶさ, E: 大うずら, B: 大こうもり, S: へび, H: 小鬼, I: 氷の怪物, R: がらがらへび, O: 欲ばり鬼, Z: ゾンビ, L: 金持ち妖精, C: ケンタウロス, Q: 大つのじか, A: 水ごけの怪物, N: ニンフ, Y: 雪男, F: はえとりぐさ, T: 巨人, W: 死霊, P: 幽霊, X: 物まねの怪物, U: 一角獣, M: メデューサ, V: バンパイア, G: 翼ライオン, J: 巨大トカゲ, D: ドラゴン

## ドロップ期待値表

通常の床落ちと宝物部屋を含む理論期待値です。怪物の所持品・シミュレーションは含みません。各階と到達時累計は図にまとめています。

![Drop rate reference](Drop-Rate-Reference-ja.svg)

## 武器一覧（弱い順）

主用途ごとに、期待ダメージが低いものから並べています。投擲武器は投擲平均で並べます。Rogue2.Official では mace は「ほこ」。spear は区別しやすいよう「槍」としています。

| 用途 | 名前 | Name | 近接 | 投擲 | 近接平均 | 投擲平均 | 出現率 | 価値 |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| 近接 | 弓 | short bow | 1x1 | 1x1 | 1.0 | 1.0 | 12% | 15 |
| 近接 | ほこ | mace | 2x4 | 1x3 | 5.0 | 2.0 | 11% | 8 |
| 近接 | 長い剣 | long sword | 3x4 | 1x2 | 7.5 | 1.5 | 11% | 15 |
| 近接 | 大きな剣 | two-handed sword | 4x4 | 1x2 | 10.0 | 1.5 | 10% | 75 |
| 投擲 | 投げ矢 | dart | 1x1 | 1x3 | 1.0 | 2.0 | 12% | 2 |
| 投擲 | 短剣 | dagger | 1x6 | 1x4 | 3.5 | 2.5 | 8% | 3 |
| 投擲 | 槍 | spear | 2x3 | 1x6 | 4.0 | 3.5 | 12% | 5 |
| 投擲 | 手裏剣 | shuriken | 1x2 | 2x4 | 1.5 | 5.0 | 12% | 5 |
| 弾 | 矢 | arrow | 1x1 | 2x3 | 1.0 | 4.0 | 12% | 1 |

## よろい一覧（弱い順）

| 名前 | Name | AC | 出現率 | 価値 |
| --- | --- | --- | --- | --- |
| 革のよろい | leather armor | 8 | 20% | 5 |
| かたびら | ring mail | 7 | 15% | 30 |
| 鋲打ち革のよろい | studded leather | 7 | 15% | 15 |
| うろこのよろい | scale mail | 6 | 13% | 3 |
| 鎖かたびら | chain mail | 5 | 12% | 75 |
| 延金のよろい | splint mail | 4 | 10% | 80 |
| 帯金のよろい | banded mail | 4 | 10% | 90 |
| 鋼鉄のよろい | plate mail | 3 | 5% | 150 |

## ポーション一覧（価値の低い順）

| 外見 | 名前 | Name | 出現率 | 価値 | 使用メッセージ | Use message |
| --- | --- | --- | --- | --- | --- | --- |
| 赤い | 幻覚をおこす | hallucination | 8% | 5 | ふにゃ？ 何もかもが虹色にみえるなあ？ | Oh, wow!  Everything seems so cosmic! |
| 緑の | 毒の | poison | 8% | 5 | この水薬は毒だった！ | you feel very sick now |
| 青い | 頭が混乱する | confusion | 7% | 5 | あれ？ ここはどこ？ 私はだれ？ | wait, what's going on here. Huh? What? Who? |
| 黒い | 目が見えなくなる | blindness | 5% | 5 | 深い暗闇のとばりがあたりをおおってゆく | a cloak of darkness falls around you |
| 橙色の | 空中に浮きあがる | levitation | 6% | 75 | 体が宙に浮いてしまった！ | you start to float in the air |
| 茶色の | 見えないものが見える | see invisible | 3% | 100 | この水薬はこけももジュースのような味がする | this potion tastes like slime-mold juice |
| 白い | 遠くのものがわかる | magic detection | 6% | 105 | 魔法の気配を感じた | you sense magic |
| 透明な | 体力が回復する | healing | 13% | 130 | 気分がよくなった！ | you begin to feel better |
| 琥珀色の | 強さが元にもどる | restore strength | 13% | 130 | これはうまい！ からだがポカポカしてきた | hey, this tastes great.  It make you feel warm all over |
| ピンクの | 遠くの怪物がわかる | monster detection | 6% | 130 | 怪物の気配を感じた | you sense monsters |
| 灰色の | 強さが増す | gain strength | 13% | 150 | 何だか、力がわいてくるぞ！ | you feel stronger, now.  What bulging muscles! |
| 水色の | 素早くなる | haste self | 5% | 190 | 体が素早く動くようになった！ | you feel yourself moving much faster |
| 黄色い | 体力がとても回復する | extra healing | 5% | 200 | とても気分がよくなった！ | you begin to feel much better |
| 紫の | 経験が増す | raise level | 2% | 250 | 急に腕前が上がったような気がした | you suddenly feel much more skillful |

## 巻き物一覧（価値の低い順）

Normal は `identify` 巻き物を使う調整配列。0%の旧個別鑑定巻き物は表から省略します。Classic/Strict は Rogue 5.4.4 配列。

### Normal

| 名前 | Name | 出現率 | 価値 | 使用メッセージ | Use message |
| --- | --- | --- | --- | --- | --- |
| 眠りにおちる | sleep | 5% | 5 | 知らないうちに眠り込んでしまった | you fall asleep |
| 怪物を怒らせる | aggravate monsters | 4% | 20 | どこからか、かん高いうなり声が聞こえてくる | you hear a high pitched humming noise |
| 食料を探す | food detection | 4% | 50 | 鼻がむずむずし、食料のにおいがした | your nose tingles and you smell food |
| 怪物を作りだす | create monster | 5% | 75 | 遠くから、かすかな怒りの叫びが聞こえる | you hear a faint cry of anguish in the distance |
| 鑑定の | identify | 27% | 100 | これは鑑定のを調べる巻き物だった | this scroll is an identify scroll |
| のろいを解く | remove curse | 8% | 105 | ふっと、誰かに見つめられているような気がした | you feel as if somebody is watching over you |
| 怪物を混乱させる | monster confusion | 8% | 140 | 手が赤く輝きはじめた | your hands begin to glow red |
| 武器に魔法をかける | enchant weapon | 10% | 150 | 手に持った赤が、ほんの少し青輝きに包まれた | your red glows blue for a moment |
| 魔法の地図の | magic mapping | 5% | 150 | おや、この巻き物には地図が書いてある！ | oh, now this scroll has a map on it |
| よろいに魔法をかける | enchant armor | 8% | 160 | 着ているよろいが、ほんの少し赤の輝きに包まれた | your armor glows red for a moment |
| テレポートする | teleportation | 7% | 165 | - | - |
| 怪物を封じこめる | hold monster | 3% | 180 | 怪物どもは動けなくなった！ | the monsters around you freeze |
| 怪物を近寄せない | scare monster | 4% | 200 | 遠くから、狂ったような笑い声が聞こえてくる | you hear maniacal laughter in the distance |
| よろいを守る | protect armor | 2% | 250 | 着ているよろいは、輝く赤の光に守られた | your armor is covered by a shimmering red shield |

### Classic / Strict

| 名前 | Name | 出現率 | 価値 | 使用メッセージ | Use message |
| --- | --- | --- | --- | --- | --- |
| 眠りにおちる | sleep | 3% | 5 | 知らないうちに眠り込んでしまった | you fall asleep |
| 怪物を怒らせる | aggravate monsters | 3% | 20 | どこからか、かん高いうなり声が聞こえてくる | you hear a high pitched humming noise |
| 食料を探す | food detection | 2% | 60 | 鼻がむずむずし、食料のにおいがした | your nose tingles and you smell food |
| 怪物を作りだす | create monster | 4% | 75 | 遠くから、かすかな怒りの叫びが聞こえる | you hear a faint cry of anguish in the distance |
| 水薬がわかる | identify potion | 10% | 80 | これは水薬がわかるを調べる巻き物だった | this scroll is an identify potion scroll |
| 巻き物がわかる | identify scroll | 10% | 80 | これは巻き物がわかるを調べる巻き物だった | this scroll is an identify scroll scroll |
| 武器がわかる | identify weapon | 6% | 80 | これは武器がわかるを調べる巻き物だった | this scroll is an identify weapon scroll |
| よろいがわかる | identify armor | 7% | 100 | これはよろいがわかるを調べる巻き物だった | this scroll is an identify armor scroll |
| のろいを解く | remove curse | 7% | 105 | ふっと、誰かに見つめられているような気がした | you feel as if somebody is watching over you |
| 指輪や杖がわかる | identify ring, wand or staff | 10% | 115 | これは指輪や杖がわかるを調べる巻き物だった | this scroll is an identify ring, wand or staff scroll |
| 怪物を混乱させる | monster confusion | 7% | 140 | 手が赤く輝きはじめた | your hands begin to glow red |
| 武器に魔法をかける | enchant weapon | 8% | 150 | 手に持った赤が、ほんの少し青輝きに包まれた | your red glows blue for a moment |
| 魔法の地図の | magic mapping | 4% | 150 | おや、この巻き物には地図が書いてある！ | oh, now this scroll has a map on it |
| よろいに魔法をかける | enchant armor | 7% | 160 | 着ているよろいが、ほんの少し赤の輝きに包まれた | your armor glows red for a moment |
| テレポートする | teleportation | 5% | 165 | - | - |
| 怪物を封じこめる | hold monster | 2% | 180 | 怪物どもは動けなくなった！ | the monsters around you freeze |
| 怪物を近寄せない | scare monster | 3% | 200 | 遠くから、狂ったような笑い声が聞こえてくる | you hear maniacal laughter in the distance |
| よろいを守る | protect armor | 2% | 250 | 着ているよろいは、輝く赤の光に守られた | your armor is covered by a shimmering red shield |

## 指輪一覧（価値の低い順）

食糧消費補正は装備中の追加消費です。「低確率」はその割合で1消費、「節約」はその割合で1消費ぶん戻します。

| 名前 | Name | 出現率 | 価値 | 食糧消費補正 |
| --- | --- | --- | --- | --- |
| 怪物を怒らせる | aggravate monster | 10% | 10 | なし |
| 飾りものの | adornment | 1% | 10 | なし |
| テレポートする | teleportation | 5% | 30 | なし |
| 食べものが長持ちする | slow digestion | 9% | 240 | 1/2節約 |
| 強さが減らない | sustain strength | 5% | 280 | +1 |
| 見えないものが見える | see invisible | 10% | 310 | 1/5低確率 |
| よろいが丈夫になる | maintain armor | 5% | 380 | +1 |
| 守りの | protection | 9% | 400 | +1 |
| 強さが増す | add strength | 9% | 400 | +1 |
| ダメージを増やす | increase damage | 8% | 400 | 1/3低確率 |
| 隠れたものを見つける | searching | 10% | 420 | 1/3低確率 |
| 機敏になる | dexterity | 8% | 440 | 1/3低確率 |
| 体力が復活する | regeneration | 4% | 460 | +2 |
| 身を隠す | stealth | 7% | 470 | +1 |

## 杖一覧（価値の低い順）

| 名前 | Name | 出現率 | 価値 | 初期チャージ |
| --- | --- | --- | --- | --- |
| 怪物を素早くする | haste monster | 10% | 5 | haste monster: 3-7 |
| 怪物を見えなくする | invisibility | 6% | 5 | invisibility: 3-7 |
| 役に立たない | nothing | 1% | 5 | nothing: 3-7 |
| 近くへ飛ばす | teleport to | 6% | 50 | teleport to: 3-7 |
| 魔法のミサイルの | magic missile | 10% | 170 | magic missile: 3-7 |
| 明かりの | light | 12% | 250 | light: 10-19 |
| 魔法を打ち消す | cancellation | 5% | 280 | cancellation: 3-7 |
| 生命を吸い取る | drain life | 9% | 300 | drain life: 3-7 |
| ほかの怪物にする | polymorph | 15% | 310 | polymorph: 3-7 |
| 稲妻の | lightning | 3% | 330 | lightning: 3-7 |
| 火炎の | fire | 3% | 330 | fire: 3-7 |
| 冷気の | cold | 3% | 330 | cold: 3-7 |
| 怪物を遠くに飛ばす | teleport away | 6% | 340 | teleport away: 3-7 |
| 怪物を遅くする | slow monster | 11% | 350 | slow monster: 3-7 |

## 罠一覧

| 名前 | 効果 |
| --- | --- |
| 落とし穴 | 次の階へ落とされる。 |
| 矢の罠 | 矢の攻撃を受ける。 |
| 眠りガスの罠 | 眠って行動不能になる。 |
| くくり罠 | その場に足止めされる。 |
| テレポートの罠 | 別の場所へ飛ばされる。 |
| 毒矢の罠 | 毒矢の攻撃を受ける。 |
| さびの罠 | 防護なしの装備中よろいが錆びる。 |
| 不思議な罠 | 不思議なメッセージ効果が起きる。 |

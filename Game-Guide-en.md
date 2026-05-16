# Game Guide

This page is generated from the game source tables, so the values track the current implementation.

## First Exploration

Before reading the tables, learn the few actions that prevent early confusion.

### Essential Controls

| Control | Use |
| --- | --- |
| D-pad | Move in 8 directions. Moving into a monster attacks it. |
| A | Confirm, pick up items, or use stairs. |
| Hold B + D-pad | Run. Stops at walls, doors, monsters, branches, items, traps, stairs, and similar points. |
| Select+B | Search all 8 neighboring tiles for secret doors, secret passages, and hidden traps. |
| A+B | Wait one turn. Use it in a safe place to recover HP. |
| Select | Open inventory, log, settings, and help. |

### Common Sticking Points

| Situation | What to do |
| --- | --- |
| No exit | Walk along walls and use Select+B several times on suspicious spots. One search often fails. |
| Dead-end corridor | Search the tip and nearby walls for a secret door. |
| No staircase | Look for unexplored rooms, secret doors, or secret passages. |
| Low HP | Use A+B in a safe place. Waiting still costs hunger. |

### First Goals

| Topic | Guideline |
| --- | --- |
| Floor 1 | Pick up visible items and learn the rhythm of fighting, collecting, and finding stairs. |
| Potions and scrolls | Appearances change each run. Try them when safe and use the log to remember results. |
| Running | A travel shortcut for corridors, not a universal escape tool. |
| Searching | Costs turns and food. Use it when a dead end, wall, or incomplete floor feels suspicious. |

## Monster Appearance by Floor

Theoretical values from Rogue 5.4.4 `randmonster()` and `LEVEL_MONSTERS`.

![Monster appearance heatmap](Monster-Appearance-en.svg)

K: kestrel, E: emu, B: bat, S: snake, H: hobgoblin, I: ice monster, R: rattlesnake, O: orc, Z: zombie, L: leprechaun, C: centaur, Q: quagga, A: aquator, N: nymph, Y: yeti, F: venus flytrap, T: troll, W: wraith, P: phantom, X: xeroc, U: black unicorn, M: medusa, V: vampire, G: griffin, J: jabberwock, D: dragon

## Drop Rate Reference

Theoretical expected values including normal floor drops and treasure rooms. Monster-carried items and simulation are not included. Per-floor and cumulative values are summarized in the figure.

![Drop rate reference](Drop-Rate-Reference-en.svg)

## Weapons from Weak to Strong

Sorted from lower to higher expected damage within each role. Thrown weapons use thrown average damage. Japanese names are shown for reference.

| Role | Name | Japanese | Melee | Thrown | Melee avg | Thrown avg | Chance | Worth |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| melee | short bow | 弓 | 1x1 | 1x1 | 1.0 | 1.0 | 12% | 15 |
| melee | mace | ほこ | 2x4 | 1x3 | 5.0 | 2.0 | 11% | 8 |
| melee | long sword | 長い剣 | 3x4 | 1x2 | 7.5 | 1.5 | 11% | 15 |
| melee | two-handed sword | 大きな剣 | 4x4 | 1x2 | 10.0 | 1.5 | 10% | 75 |
| throw | dart | 投げ矢 | 1x1 | 1x3 | 1.0 | 2.0 | 12% | 2 |
| throw | dagger | 短剣 | 1x6 | 1x4 | 3.5 | 2.5 | 8% | 3 |
| throw | spear | 槍 | 2x3 | 1x6 | 4.0 | 3.5 | 12% | 5 |
| throw | shuriken | 手裏剣 | 1x2 | 2x4 | 1.5 | 5.0 | 12% | 5 |
| missile | arrow | 矢 | 1x1 | 2x3 | 1.0 | 4.0 | 12% | 1 |

## Armors from Weak to Strong

| Name | Japanese | AC | Chance | Worth |
| --- | --- | --- | --- | --- |
| leather armor | 革のよろい | 8 | 20% | 5 |
| ring mail | かたびら | 7 | 15% | 30 |
| studded leather | 鋲打ち革のよろい | 7 | 15% | 15 |
| scale mail | うろこのよろい | 6 | 13% | 3 |
| chain mail | 鎖かたびら | 5 | 12% | 75 |
| splint mail | 延金のよろい | 4 | 10% | 80 |
| banded mail | 帯金のよろい | 4 | 10% | 90 |
| plate mail | 鋼鉄のよろい | 3 | 5% | 150 |

## Potions by Worth, Low to High

| Appearance | Name | Japanese | Chance | Worth | Use message | 使用メッセージ |
| --- | --- | --- | --- | --- | --- | --- |
| red | hallucination | 幻覚をおこす | 8% | 5 | Oh, wow!  Everything seems so cosmic! | ふにゃ？ 何もかもが虹色にみえるなあ？ |
| green | poison | 毒の | 8% | 5 | you feel very sick now | この水薬は毒だった！ |
| blue | confusion | 頭が混乱する | 7% | 5 | wait, what's going on here. Huh? What? Who? | あれ？ ここはどこ？ 私はだれ？ |
| black | blindness | 目が見えなくなる | 5% | 5 | a cloak of darkness falls around you | 深い暗闇のとばりがあたりをおおってゆく |
| orange | levitation | 空中に浮きあがる | 6% | 75 | you start to float in the air | 体が宙に浮いてしまった！ |
| brown | see invisible | 見えないものが見える | 3% | 100 | this potion tastes like slime-mold juice | この水薬はこけももジュースのような味がする |
| white | magic detection | 遠くのものがわかる | 6% | 105 | you sense magic | 魔法の気配を感じた |
| clear | healing | 体力が回復する | 13% | 130 | you begin to feel better | 気分がよくなった！ |
| amber | restore strength | 強さが元にもどる | 13% | 130 | hey, this tastes great.  It make you feel warm all over | これはうまい！ からだがポカポカしてきた |
| pink | monster detection | 遠くの怪物がわかる | 6% | 130 | you sense monsters | 怪物の気配を感じた |
| grey | gain strength | 強さが増す | 13% | 150 | you feel stronger, now.  What bulging muscles! | 何だか、力がわいてくるぞ！ |
| plaid | haste self | 素早くなる | 5% | 190 | you feel yourself moving much faster | 体が素早く動くようになった！ |
| yellow | extra healing | 体力がとても回復する | 5% | 200 | you begin to feel much better | とても気分がよくなった！ |
| purple | raise level | 経験が増す | 2% | 250 | you suddenly feel much more skillful | 急に腕前が上がったような気がした |

## Scrolls by Worth, Low to High

Normal uses the adjusted `identify` scroll table. Old 0% individual identify scrolls are omitted. Classic/Strict use the Rogue 5.4.4 table.

### Normal

| Name | Japanese | Chance | Worth | Use message | 使用メッセージ |
| --- | --- | --- | --- | --- | --- |
| sleep | 眠りにおちる | 5% | 5 | you fall asleep | 知らないうちに眠り込んでしまった |
| aggravate monsters | 怪物を怒らせる | 4% | 20 | you hear a high pitched humming noise | どこからか、かん高いうなり声が聞こえてくる |
| food detection | 食料を探す | 4% | 50 | your nose tingles and you smell food | 鼻がむずむずし、食料のにおいがした |
| create monster | 怪物を作りだす | 5% | 75 | you hear a faint cry of anguish in the distance | 遠くから、かすかな怒りの叫びが聞こえる |
| identify | 鑑定の | 27% | 100 | this scroll is an identify scroll | これは鑑定のを調べる巻き物だった |
| remove curse | のろいを解く | 8% | 105 | you feel as if somebody is watching over you | ふっと、誰かに見つめられているような気がした |
| monster confusion | 怪物を混乱させる | 8% | 140 | your hands begin to glow red | 手が赤く輝きはじめた |
| enchant weapon | 武器に魔法をかける | 10% | 150 | your red glows blue for a moment | 手に持った赤が、ほんの少し青輝きに包まれた |
| magic mapping | 魔法の地図の | 5% | 150 | oh, now this scroll has a map on it | おや、この巻き物には地図が書いてある！ |
| enchant armor | よろいに魔法をかける | 8% | 160 | your armor glows red for a moment | 着ているよろいが、ほんの少し赤の輝きに包まれた |
| teleportation | テレポートする | 7% | 165 | - | - |
| hold monster | 怪物を封じこめる | 3% | 180 | the monsters around you freeze | 怪物どもは動けなくなった！ |
| scare monster | 怪物を近寄せない | 4% | 200 | you hear maniacal laughter in the distance | 遠くから、狂ったような笑い声が聞こえてくる |
| protect armor | よろいを守る | 2% | 250 | your armor is covered by a shimmering red shield | 着ているよろいは、輝く赤の光に守られた |

### Classic / Strict

| Name | Japanese | Chance | Worth | Use message | 使用メッセージ |
| --- | --- | --- | --- | --- | --- |
| sleep | 眠りにおちる | 3% | 5 | you fall asleep | 知らないうちに眠り込んでしまった |
| aggravate monsters | 怪物を怒らせる | 3% | 20 | you hear a high pitched humming noise | どこからか、かん高いうなり声が聞こえてくる |
| food detection | 食料を探す | 2% | 60 | your nose tingles and you smell food | 鼻がむずむずし、食料のにおいがした |
| create monster | 怪物を作りだす | 4% | 75 | you hear a faint cry of anguish in the distance | 遠くから、かすかな怒りの叫びが聞こえる |
| identify potion | 水薬がわかる | 10% | 80 | this scroll is an identify potion scroll | これは水薬がわかるを調べる巻き物だった |
| identify scroll | 巻き物がわかる | 10% | 80 | this scroll is an identify scroll scroll | これは巻き物がわかるを調べる巻き物だった |
| identify weapon | 武器がわかる | 6% | 80 | this scroll is an identify weapon scroll | これは武器がわかるを調べる巻き物だった |
| identify armor | よろいがわかる | 7% | 100 | this scroll is an identify armor scroll | これはよろいがわかるを調べる巻き物だった |
| remove curse | のろいを解く | 7% | 105 | you feel as if somebody is watching over you | ふっと、誰かに見つめられているような気がした |
| identify ring, wand or staff | 指輪や杖がわかる | 10% | 115 | this scroll is an identify ring, wand or staff scroll | これは指輪や杖がわかるを調べる巻き物だった |
| monster confusion | 怪物を混乱させる | 7% | 140 | your hands begin to glow red | 手が赤く輝きはじめた |
| enchant weapon | 武器に魔法をかける | 8% | 150 | your red glows blue for a moment | 手に持った赤が、ほんの少し青輝きに包まれた |
| magic mapping | 魔法の地図の | 4% | 150 | oh, now this scroll has a map on it | おや、この巻き物には地図が書いてある！ |
| enchant armor | よろいに魔法をかける | 7% | 160 | your armor glows red for a moment | 着ているよろいが、ほんの少し赤の輝きに包まれた |
| teleportation | テレポートする | 5% | 165 | - | - |
| hold monster | 怪物を封じこめる | 2% | 180 | the monsters around you freeze | 怪物どもは動けなくなった！ |
| scare monster | 怪物を近寄せない | 3% | 200 | you hear maniacal laughter in the distance | 遠くから、狂ったような笑い声が聞こえてくる |
| protect armor | よろいを守る | 2% | 250 | your armor is covered by a shimmering red shield | 着ているよろいは、輝く赤の光に守られた |

## Rings by Worth, Low to High

Food-use modifier is extra hunger while worn. Chance means one extra use at that odds; saving means one use is refunded at that odds.

| Name | Japanese | Chance | Worth | Food-use modifier |
| --- | --- | --- | --- | --- |
| aggravate monster | 怪物を怒らせる | 10% | 10 | none |
| adornment | 飾りものの | 1% | 10 | none |
| teleportation | テレポートする | 5% | 30 | none |
| slow digestion | 食べものが長持ちする | 9% | 240 | save 1/2 |
| sustain strength | 強さが減らない | 5% | 280 | +1 |
| see invisible | 見えないものが見える | 10% | 310 | +1 at 1/5 |
| maintain armor | よろいが丈夫になる | 5% | 380 | +1 |
| protection | 守りの | 9% | 400 | +1 |
| add strength | 強さが増す | 9% | 400 | +1 |
| increase damage | ダメージを増やす | 8% | 400 | +1 at 1/3 |
| searching | 隠れたものを見つける | 10% | 420 | +1 at 1/3 |
| dexterity | 機敏になる | 8% | 440 | +1 at 1/3 |
| regeneration | 体力が復活する | 4% | 460 | +2 |
| stealth | 身を隠す | 7% | 470 | +1 |

## Wands and Staves by Worth, Low to High

| Name | Japanese | Chance | Worth | Initial charges |
| --- | --- | --- | --- | --- |
| haste monster | 怪物を素早くする | 10% | 5 | haste monster: 3-7 |
| invisibility | 怪物を見えなくする | 6% | 5 | invisibility: 3-7 |
| nothing | 役に立たない | 1% | 5 | nothing: 3-7 |
| teleport to | 近くへ飛ばす | 6% | 50 | teleport to: 3-7 |
| magic missile | 魔法のミサイルの | 10% | 170 | magic missile: 3-7 |
| light | 明かりの | 12% | 250 | light: 10-19 |
| cancellation | 魔法を打ち消す | 5% | 280 | cancellation: 3-7 |
| drain life | 生命を吸い取る | 9% | 300 | drain life: 3-7 |
| polymorph | ほかの怪物にする | 15% | 310 | polymorph: 3-7 |
| lightning | 稲妻の | 3% | 330 | lightning: 3-7 |
| fire | 火炎の | 3% | 330 | fire: 3-7 |
| cold | 冷気の | 3% | 330 | cold: 3-7 |
| teleport away | 怪物を遠くに飛ばす | 6% | 340 | teleport away: 3-7 |
| slow monster | 怪物を遅くする | 11% | 350 | slow monster: 3-7 |

## Traps

| Name | Effect |
| --- | --- |
| trap door | Drops the hero to the next level. |
| arrow trap | Fires an arrow attack. |
| sleeping gas trap | Puts the hero to sleep. |
| bear trap | Pins the hero in place. |
| teleport trap | Teleports the hero. |
| dart trap | Fires a poison dart. |
| rust trap | Rusts worn armor unless protected. |
| mysterious trap | Triggers one of several strange messages. |

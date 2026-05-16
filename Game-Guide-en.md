# Game Guide

This page is generated from the game source tables, so the values track the current implementation.

## Monster Appearance by Floor

Theoretical values from Rogue 5.4.4 `randmonster()` and `LEVEL_MONSTERS`. The full matrix is shown as an image, followed by compact top candidates.

![Monster appearance heatmap](Monster-Appearance-en.svg)

K: kestrel, E: emu, B: bat, S: snake, H: hobgoblin, I: ice monster, R: rattlesnake, O: orc, Z: zombie, L: leprechaun, C: centaur, Q: quagga, A: aquator, N: nymph, Y: yeti, F: venus flytrap, T: troll, W: wraith, P: phantom, X: xeroc, U: black unicorn, M: medusa, V: vampire, G: griffin, J: jabberwock, D: dragon

| Floor | Top candidates | Names |
| --- | --- | --- |
| 1 | K 20%, E 20%, B 20%, S 20%, H 20% | kestrel, emu, bat, snake, hobgoblin |
| 2 | K 18%, E 18%, B 18%, S 18%, H 18% | kestrel, emu, bat, snake, hobgoblin |
| 3 | K 16%, E 16%, B 16%, S 16%, H 16% | kestrel, emu, bat, snake, hobgoblin |
| 4 | K 14%, E 14%, B 14%, S 14%, H 14% | kestrel, emu, bat, snake, hobgoblin |
| 5 | K 12%, E 12%, B 12%, S 12%, H 12% | kestrel, emu, bat, snake, hobgoblin |
| 6 | K 10%, E 10%, B 10%, S 10%, H 10% | kestrel, emu, bat, snake, hobgoblin |
| 7 | E 10%, B 10%, S 10%, H 10%, I 10% | emu, bat, snake, hobgoblin, ice monster |
| 8 | B 10%, S 10%, H 10%, I 10%, R 10% | bat, snake, hobgoblin, ice monster, rattlesnake |
| 9 | S 10%, H 10%, I 10%, R 10%, O 10% | snake, hobgoblin, ice monster, rattlesnake, orc |
| 10 | H 10%, I 10%, R 10%, O 10%, Z 10% | hobgoblin, ice monster, rattlesnake, orc, zombie |
| 11 | I 10%, R 10%, O 10%, Z 10%, L 10% | ice monster, rattlesnake, orc, zombie, leprechaun |
| 12 | R 10%, O 10%, Z 10%, L 10%, C 10% | rattlesnake, orc, zombie, leprechaun, centaur |
| 13 | O 10%, Z 10%, L 10%, C 10%, Q 10% | orc, zombie, leprechaun, centaur, quagga |
| 14 | Z 10%, L 10%, C 10%, Q 10%, A 10% | zombie, leprechaun, centaur, quagga, aquator |
| 15 | L 10%, C 10%, Q 10%, A 10%, N 10% | leprechaun, centaur, quagga, aquator, nymph |
| 16 | C 10%, Q 10%, A 10%, N 10%, Y 10% | centaur, quagga, aquator, nymph, yeti |
| 17 | Q 10%, A 10%, N 10%, Y 10%, F 10% | quagga, aquator, nymph, yeti, venus flytrap |
| 18 | A 10%, N 10%, Y 10%, F 10%, T 10% | aquator, nymph, yeti, venus flytrap, troll |
| 19 | N 10%, Y 10%, F 10%, T 10%, W 10% | nymph, yeti, venus flytrap, troll, wraith |
| 20 | Y 10%, F 10%, T 10%, W 10%, P 10% | yeti, venus flytrap, troll, wraith, phantom |
| 21 | F 10%, T 10%, W 10%, P 10%, X 10% | venus flytrap, troll, wraith, phantom, xeroc |
| 22 | T 10%, W 10%, P 10%, X 10%, U 10% | troll, wraith, phantom, xeroc, black unicorn |
| 23 | M 12%, V 12%, G 12%, J 12%, D 12% | medusa, vampire, griffin, jabberwock, dragon |
| 24 | M 14%, V 14%, G 14%, J 14%, D 14% | medusa, vampire, griffin, jabberwock, dragon |
| 25 | M 16%, V 16%, G 16%, J 16%, D 16% | medusa, vampire, griffin, jabberwock, dragon |
| 26 | M 18%, V 18%, G 18%, J 18%, D 18% | medusa, vampire, griffin, jabberwock, dragon |

## Drop Rate Reference

Theoretical expected values including normal floor drops and treasure rooms. Monster-carried items and simulation are not included.

![Drop rate reference](Drop-Rate-Reference-en.svg)

### Per Floor

| Floor | Weapon | Armor | Scroll | Potion | Ring | Stick | Subtotal | Food | GOLD |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| 1 | 0.2 | 0.2 | 1.3 | 0.9 | 0.1 | 0.1 | 3.5 | 0.6 | 118.1 |
| 2 | 0.2 | 0.2 | 1.3 | 0.9 | 0.1 | 0.1 | 3.5 | 0.6 | 136.9 |
| 3 | 0.2 | 0.2 | 1.3 | 0.9 | 0.1 | 0.1 | 3.5 | 0.6 | 155.6 |
| 4 | 0.2 | 0.2 | 1.2 | 0.9 | 0.1 | 0.1 | 3.5 | 0.7 | 174.4 |
| 5 | 0.2 | 0.2 | 1.2 | 0.9 | 0.1 | 0.1 | 3.5 | 0.6 | 193.1 |
| 6 | 0.2 | 0.2 | 1.2 | 0.9 | 0.1 | 0.1 | 3.5 | 0.6 | 211.9 |
| 7 | 0.2 | 0.2 | 1.2 | 0.9 | 0.1 | 0.1 | 3.5 | 0.6 | 230.6 |
| 8 | 0.2 | 0.2 | 1.2 | 0.9 | 0.1 | 0.1 | 3.5 | 0.6 | 249.4 |
| 9 | 0.2 | 0.2 | 1.2 | 0.9 | 0.1 | 0.1 | 3.5 | 0.6 | 268.1 |

### Cumulative on Arrival

| Floor | Weapon | Armor | Scroll | Potion | Ring | Stick | Subtotal | Food | GOLD |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| Floor 2 | 0.2 | 0.2 | 1.3 | 0.9 | 0.1 | 0.1 | 3.5 | 0.6 | 118.1 |
| Floor 3 | 0.5 | 0.5 | 2.5 | 1.8 | 0.3 | 0.3 | 7.0 | 1.1 | 255.0 |
| Floor 4 | 0.7 | 0.7 | 3.8 | 2.7 | 0.4 | 0.4 | 10.5 | 1.7 | 410.6 |
| Floor 5 | 1.0 | 1.0 | 5.0 | 3.6 | 0.6 | 0.6 | 14.1 | 2.4 | 585.0 |
| Floor 6 | 1.2 | 1.2 | 6.2 | 4.5 | 0.7 | 0.7 | 17.6 | 3.0 | 778.1 |
| Floor 7 | 1.5 | 1.5 | 7.5 | 5.4 | 0.8 | 0.8 | 21.1 | 3.7 | 990.0 |
| Floor 8 | 1.7 | 1.7 | 8.7 | 6.3 | 1.0 | 1.0 | 24.6 | 4.3 | 1220.6 |
| Floor 9 | 1.9 | 1.9 | 9.9 | 7.2 | 1.1 | 1.1 | 28.1 | 4.9 | 1470.0 |
| Floor 10 | 2.2 | 2.2 | 11.2 | 8.1 | 1.2 | 1.2 | 31.6 | 5.6 | 1738.1 |

## Weapons from Weak to Strong

Sorted from lower to higher expected damage within each role. Japanese names are shown for reference.

| Role | Name | Japanese | Melee | Thrown | Melee avg | Thrown avg | Chance | Worth |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| melee | short bow | 弓 | 1x1 | 1x1 | 1.0 | 1.0 | 12% | 15 |
| melee | mace | ほこ | 2x4 | 1x3 | 5.0 | 2.0 | 11% | 8 |
| melee | long sword | 長い剣 | 3x4 | 1x2 | 7.5 | 1.5 | 11% | 15 |
| melee | two-handed sword | 大きな剣 | 4x4 | 1x2 | 10.0 | 1.5 | 10% | 75 |
| throw | dart | 投げ矢 | 1x1 | 1x3 | 1.0 | 2.0 | 12% | 2 |
| throw | shuriken | 手裏剣 | 1x2 | 2x4 | 1.5 | 5.0 | 12% | 5 |
| throw | dagger | 短剣 | 1x6 | 1x4 | 3.5 | 2.5 | 8% | 3 |
| throw | spear | ほこ | 2x3 | 1x6 | 4.0 | 3.5 | 12% | 5 |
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

## Potions by Worth

| Appearance | Name | Japanese | Chance | Worth | Use message |
| --- | --- | --- | --- | --- | --- |
| purple | raise level | 経験が増す | 2% | 250 | you suddenly feel much more skillful |
| yellow | extra healing | 体力がとても回復する | 5% | 200 | you begin to feel much better |
| plaid | haste self | 素早くなる | 5% | 190 | you feel yourself moving much faster |
| grey | gain strength | 強さが増す | 13% | 150 | you feel stronger, now.  What bulging muscles! |
| clear | healing | 体力が回復する | 13% | 130 | you begin to feel better |
| amber | restore strength | 強さが元にもどる | 13% | 130 | hey, this tastes great.  It make you feel warm all over |
| pink | monster detection | 遠くの怪物がわかる | 6% | 130 | you sense monsters |
| white | magic detection | 遠くのものがわかる | 6% | 105 | you sense magic |
| brown | see invisible | 見えないものが見える | 3% | 100 | this potion tastes like slime-mold juice |
| orange | levitation | 空中に浮きあがる | 6% | 75 | you start to float in the air |
| red | hallucination | 幻覚をおこす | 8% | 5 | Oh, wow!  Everything seems so cosmic! |
| green | poison | 毒の | 8% | 5 | you feel very sick now |
| blue | confusion | 頭が混乱する | 7% | 5 | wait, what's going on here. Huh? What? Who? |
| black | blindness | 目が見えなくなる | 5% | 5 | a cloak of darkness falls around you |

## Scrolls by Worth

Normal uses the adjusted `identify` scroll table. Old 0% individual identify scrolls are omitted. Classic/Strict use the Rogue 5.4.4 table.

### Normal

| Name | Japanese | Chance | Worth | Use message |
| --- | --- | --- | --- | --- |
| protect armor | よろいを守る | 2% | 250 | your armor is covered by a shimmering red shield |
| scare monster | 怪物を近寄せない | 4% | 200 | you hear maniacal laughter in the distance |
| hold monster | 怪物を封じこめる | 3% | 180 | the monsters around you freeze |
| teleportation | テレポートする | 7% | 165 | - |
| enchant armor | よろいに魔法をかける | 8% | 160 | your armor glows red for a moment |
| enchant weapon | 武器に魔法をかける | 10% | 150 | your red glows blue for a moment |
| magic mapping | 魔法の地図の | 5% | 150 | oh, now this scroll has a map on it |
| monster confusion | 怪物を混乱させる | 8% | 140 | your hands begin to glow red |
| remove curse | のろいを解く | 8% | 105 | you feel as if somebody is watching over you |
| identify | 鑑定の | 27% | 100 | this scroll is an identify scroll |
| create monster | 怪物を作りだす | 5% | 75 | you hear a faint cry of anguish in the distance |
| food detection | 食料を探す | 4% | 50 | your nose tingles and you smell food |
| aggravate monsters | 怪物を怒らせる | 4% | 20 | you hear a high pitched humming noise |
| sleep | 眠りにおちる | 5% | 5 | you fall asleep |

### Classic / Strict

| Name | Japanese | Chance | Worth | Use message |
| --- | --- | --- | --- | --- |
| protect armor | よろいを守る | 2% | 250 | your armor is covered by a shimmering red shield |
| scare monster | 怪物を近寄せない | 3% | 200 | you hear maniacal laughter in the distance |
| hold monster | 怪物を封じこめる | 2% | 180 | the monsters around you freeze |
| teleportation | テレポートする | 5% | 165 | - |
| enchant armor | よろいに魔法をかける | 7% | 160 | your armor glows red for a moment |
| enchant weapon | 武器に魔法をかける | 8% | 150 | your red glows blue for a moment |
| magic mapping | 魔法の地図の | 4% | 150 | oh, now this scroll has a map on it |
| monster confusion | 怪物を混乱させる | 7% | 140 | your hands begin to glow red |
| identify ring, wand or staff | 指輪や杖がわかる | 10% | 115 | this scroll is an identify ring, wand or staff scroll |
| remove curse | のろいを解く | 7% | 105 | you feel as if somebody is watching over you |
| identify armor | よろいがわかる | 7% | 100 | this scroll is an identify armor scroll |
| identify potion | 水薬がわかる | 10% | 80 | this scroll is an identify potion scroll |
| identify scroll | 巻き物がわかる | 10% | 80 | this scroll is an identify scroll scroll |
| identify weapon | 武器がわかる | 6% | 80 | this scroll is an identify weapon scroll |
| create monster | 怪物を作りだす | 4% | 75 | you hear a faint cry of anguish in the distance |
| food detection | 食料を探す | 2% | 60 | your nose tingles and you smell food |
| aggravate monsters | 怪物を怒らせる | 3% | 20 | you hear a high pitched humming noise |
| sleep | 眠りにおちる | 3% | 5 | you fall asleep |

## Rings by Worth

| Name | Japanese | Chance | Worth | Food use |
| --- | --- | --- | --- | --- |
| stealth | 身を隠す | 7% | 470 | 1 |
| regeneration | 体力が復活する | 4% | 460 | 2 |
| dexterity | 機敏になる | 8% | 440 | -3 |
| searching | 隠れたものを見つける | 10% | 420 | -3 |
| protection | 守りの | 9% | 400 | 1 |
| add strength | 強さが増す | 9% | 400 | 1 |
| increase damage | ダメージを増やす | 8% | 400 | -3 |
| maintain armor | よろいが丈夫になる | 5% | 380 | 1 |
| see invisible | 見えないものが見える | 10% | 310 | -5 |
| sustain strength | 強さが減らない | 5% | 280 | 1 |
| slow digestion | 食べものが長持ちする | 9% | 240 | -2 |
| teleportation | テレポートする | 5% | 30 | 0 |
| aggravate monster | 怪物を怒らせる | 10% | 10 | 0 |
| adornment | 飾りものの | 1% | 10 | 0 |

## Wands and Staves by Worth

| Name | Japanese | Chance | Worth | Initial charges |
| --- | --- | --- | --- | --- |
| slow monster | 怪物を遅くする | 11% | 350 | slow monster: 3-7 |
| teleport away | 怪物を遠くに飛ばす | 6% | 340 | teleport away: 3-7 |
| lightning | 稲妻の | 3% | 330 | lightning: 3-7 |
| fire | 火炎の | 3% | 330 | fire: 3-7 |
| cold | 冷気の | 3% | 330 | cold: 3-7 |
| polymorph | ほかの怪物にする | 15% | 310 | polymorph: 3-7 |
| drain life | 生命を吸い取る | 9% | 300 | drain life: 3-7 |
| cancellation | 魔法を打ち消す | 5% | 280 | cancellation: 3-7 |
| light | 明かりの | 12% | 250 | light: 10-19 |
| magic missile | 魔法のミサイルの | 10% | 170 | magic missile: 3-7 |
| teleport to | 近くへ飛ばす | 6% | 50 | teleport to: 3-7 |
| haste monster | 怪物を素早くする | 10% | 5 | haste monster: 3-7 |
| invisibility | 怪物を見えなくする | 6% | 5 | invisibility: 3-7 |
| nothing | 役に立たない | 1% | 5 | nothing: 3-7 |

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

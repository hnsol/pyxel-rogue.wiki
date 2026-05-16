# Game Guide

This page is generated from the game source tables, so the values track the current implementation.

## Monster Appearance by Floor

Theoretical values from Rogue 5.4.4 `randmonster()` and `LEVEL_MONSTERS`. Values at 20% or higher are bold.

K: kestrel, E: emu, B: bat, S: snake, H: hobgoblin, I: ice monster, R: rattlesnake, O: orc, Z: zombie, L: leprechaun, C: centaur, Q: quagga, A: aquator, N: nymph, Y: yeti, F: venus flytrap, T: troll, W: wraith, P: phantom, X: xeroc, U: black unicorn, M: medusa, V: vampire, G: griffin, J: jabberwock, D: dragon

| Floor | K | E | B | S | H | I | R | O | Z | L | C | Q | A | N | Y | F | T | W | P | X | U | M | V | G | J | D |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| 1 | **20%** | **20%** | **20%** | **20%** | **20%** | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - |
| 2 | 18% | 18% | 18% | 18% | 18% | 10% | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - |
| 3 | 16% | 16% | 16% | 16% | 16% | 10% | 10% | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - |
| 4 | 14% | 14% | 14% | 14% | 14% | 10% | 10% | 10% | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - |
| 5 | 12% | 12% | 12% | 12% | 12% | 10% | 10% | 10% | 10% | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - |
| 6 | 10% | 10% | 10% | 10% | 10% | 10% | 10% | 10% | 10% | 10% | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - |
| 7 | - | 10% | 10% | 10% | 10% | 10% | 10% | 10% | 10% | 10% | 10% | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - |
| 8 | - | - | 10% | 10% | 10% | 10% | 10% | 10% | 10% | 10% | 10% | 10% | - | - | - | - | - | - | - | - | - | - | - | - | - | - |
| 9 | - | - | - | 10% | 10% | 10% | 10% | 10% | 10% | 10% | 10% | 10% | 10% | - | - | - | - | - | - | - | - | - | - | - | - | - |
| 10 | - | - | - | - | 10% | 10% | 10% | 10% | 10% | 10% | 10% | 10% | 10% | 10% | - | - | - | - | - | - | - | - | - | - | - | - |
| 11 | - | - | - | - | - | 10% | 10% | 10% | 10% | 10% | 10% | 10% | 10% | 10% | 10% | - | - | - | - | - | - | - | - | - | - | - |
| 12 | - | - | - | - | - | - | 10% | 10% | 10% | 10% | 10% | 10% | 10% | 10% | 10% | 10% | - | - | - | - | - | - | - | - | - | - |
| 13 | - | - | - | - | - | - | - | 10% | 10% | 10% | 10% | 10% | 10% | 10% | 10% | 10% | 10% | - | - | - | - | - | - | - | - | - |
| 14 | - | - | - | - | - | - | - | - | 10% | 10% | 10% | 10% | 10% | 10% | 10% | 10% | 10% | 10% | - | - | - | - | - | - | - | - |
| 15 | - | - | - | - | - | - | - | - | - | 10% | 10% | 10% | 10% | 10% | 10% | 10% | 10% | 10% | 10% | - | - | - | - | - | - | - |
| 16 | - | - | - | - | - | - | - | - | - | - | 10% | 10% | 10% | 10% | 10% | 10% | 10% | 10% | 10% | 10% | - | - | - | - | - | - |
| 17 | - | - | - | - | - | - | - | - | - | - | - | 10% | 10% | 10% | 10% | 10% | 10% | 10% | 10% | 10% | 10% | - | - | - | - | - |
| 18 | - | - | - | - | - | - | - | - | - | - | - | - | 10% | 10% | 10% | 10% | 10% | 10% | 10% | 10% | 10% | 10% | - | - | - | - |
| 19 | - | - | - | - | - | - | - | - | - | - | - | - | - | 10% | 10% | 10% | 10% | 10% | 10% | 10% | 10% | 10% | 10% | - | - | - |
| 20 | - | - | - | - | - | - | - | - | - | - | - | - | - | - | 10% | 10% | 10% | 10% | 10% | 10% | 10% | 10% | 10% | 10% | - | - |
| 21 | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | 10% | 10% | 10% | 10% | 10% | 10% | 10% | 10% | 10% | 10% | - |
| 22 | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | 10% | 10% | 10% | 10% | 10% | 10% | 10% | 10% | 10% | 10% |
| 23 | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | 10% | 10% | 10% | 10% | 12% | 12% | 12% | 12% | 12% |
| 24 | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | 10% | 10% | 10% | 14% | 14% | 14% | 14% | 14% |
| 25 | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | 10% | 10% | 16% | 16% | 16% | 16% | 16% |
| 26 | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | 10% | 18% | 18% | 18% | 18% | 18% |

## Weapons by Average Melee Damage

| Name | Japanese | Melee | Thrown | Melee avg | Chance | Worth |
| --- | --- | --- | --- | --- | --- | --- |
| two-handed sword | 大きな剣 | 4x4 | 1x2 | 10.0 | 10% | 75 |
| long sword | 長い剣 | 3x4 | 1x2 | 7.5 | 11% | 15 |
| mace | ほこ | 2x4 | 1x3 | 5.0 | 11% | 8 |
| spear | ほこ | 2x3 | 1x6 | 4.0 | 12% | 5 |
| dagger | 短剣 | 1x6 | 1x4 | 3.5 | 8% | 3 |
| shuriken | 手裏剣 | 1x2 | 2x4 | 1.5 | 12% | 5 |
| short bow | 弓 | 1x1 | 1x1 | 1.0 | 12% | 15 |
| arrow | 矢 | 1x1 | 2x3 | 1.0 | 12% | 1 |
| dart | 投げ矢 | 1x1 | 1x3 | 1.0 | 12% | 2 |

## Armors by Strength

| Name | Japanese | AC | Chance | Worth |
| --- | --- | --- | --- | --- |
| plate mail | 鋼鉄のよろい | 3 | 5% | 150 |
| splint mail | 延金のよろい | 4 | 10% | 80 |
| banded mail | 帯金のよろい | 4 | 10% | 90 |
| chain mail | 鎖かたびら | 5 | 12% | 75 |
| scale mail | うろこのよろい | 6 | 13% | 3 |
| ring mail | かたびら | 7 | 15% | 30 |
| studded leather | 鋲打ち革のよろい | 7 | 15% | 15 |
| leather armor | 革のよろい | 8 | 20% | 5 |

## Potions

| Appearance | Name | Japanese | Chance | Worth | Use message |
| --- | --- | --- | --- | --- | --- |
| grey | gain strength | 強さが増す | 13% | 150 | you feel stronger, now.  What bulging muscles! |
| clear | healing | 体力が回復する | 13% | 130 | you begin to feel better |
| amber | restore strength | 強さが元にもどる | 13% | 130 | hey, this tastes great.  It make you feel warm all over |
| red | hallucination | 幻覚をおこす | 8% | 5 | Oh, wow!  Everything seems so cosmic! |
| green | poison | 毒の | 8% | 5 | you feel very sick now |
| blue | confusion | 頭が混乱する | 7% | 5 | wait, what's going on here. Huh? What? Who? |
| pink | monster detection | 遠くの怪物がわかる | 6% | 130 | you sense monsters |
| white | magic detection | 遠くのものがわかる | 6% | 105 | you sense magic |
| orange | levitation | 空中に浮きあがる | 6% | 75 | you start to float in the air |
| yellow | extra healing | 体力がとても回復する | 5% | 200 | you begin to feel much better |
| plaid | haste self | 素早くなる | 5% | 190 | you feel yourself moving much faster |
| black | blindness | 目が見えなくなる | 5% | 5 | a cloak of darkness falls around you |
| brown | see invisible | 見えないものが見える | 3% | 100 | this potion tastes like slime-mold juice |
| purple | raise level | 経験が増す | 2% | 250 | you suddenly feel much more skillful |

## Scrolls

Normal uses the adjusted `identify` scroll table. Classic/Strict use the Rogue 5.4.4 table.

### Normal

| Name | Japanese | Chance | Worth | Use message |
| --- | --- | --- | --- | --- |
| identify | 鑑定の | 27% | 100 | this scroll is an identify scroll |
| enchant weapon | 武器に魔法をかける | 10% | 150 | your red glows blue for a moment |
| monster confusion | 怪物を混乱させる | 8% | 140 | your hands begin to glow red |
| enchant armor | よろいに魔法をかける | 8% | 160 | your armor glows red for a moment |
| remove curse | のろいを解く | 8% | 105 | you feel as if somebody is watching over you |
| teleportation | テレポートする | 7% | 165 | - |
| magic mapping | 魔法の地図の | 5% | 150 | oh, now this scroll has a map on it |
| sleep | 眠りにおちる | 5% | 5 | you fall asleep |
| create monster | 怪物を作りだす | 5% | 75 | you hear a faint cry of anguish in the distance |
| scare monster | 怪物を近寄せない | 4% | 200 | you hear maniacal laughter in the distance |
| food detection | 食料を探す | 4% | 50 | your nose tingles and you smell food |
| aggravate monsters | 怪物を怒らせる | 4% | 20 | you hear a high pitched humming noise |
| hold monster | 怪物を封じこめる | 3% | 180 | the monsters around you freeze |
| protect armor | よろいを守る | 2% | 250 | your armor is covered by a shimmering red shield |
| identify scroll | 巻き物がわかる | - | 0 | this scroll is an identify scroll scroll |
| identify weapon | 武器がわかる | - | 0 | this scroll is an identify weapon scroll |
| identify armor | よろいがわかる | - | 0 | this scroll is an identify armor scroll |
| identify ring, wand or staff | 指輪や杖がわかる | - | 0 | this scroll is an identify ring, wand or staff scroll |

### Classic / Strict

| Name | Japanese | Chance | Worth | Use message |
| --- | --- | --- | --- | --- |
| identify potion | 水薬がわかる | 10% | 80 | this scroll is an identify potion scroll |
| identify scroll | 巻き物がわかる | 10% | 80 | this scroll is an identify scroll scroll |
| identify ring, wand or staff | 指輪や杖がわかる | 10% | 115 | this scroll is an identify ring, wand or staff scroll |
| enchant weapon | 武器に魔法をかける | 8% | 150 | your red glows blue for a moment |
| monster confusion | 怪物を混乱させる | 7% | 140 | your hands begin to glow red |
| enchant armor | よろいに魔法をかける | 7% | 160 | your armor glows red for a moment |
| identify armor | よろいがわかる | 7% | 100 | this scroll is an identify armor scroll |
| remove curse | のろいを解く | 7% | 105 | you feel as if somebody is watching over you |
| identify weapon | 武器がわかる | 6% | 80 | this scroll is an identify weapon scroll |
| teleportation | テレポートする | 5% | 165 | - |
| magic mapping | 魔法の地図の | 4% | 150 | oh, now this scroll has a map on it |
| create monster | 怪物を作りだす | 4% | 75 | you hear a faint cry of anguish in the distance |
| sleep | 眠りにおちる | 3% | 5 | you fall asleep |
| scare monster | 怪物を近寄せない | 3% | 200 | you hear maniacal laughter in the distance |
| aggravate monsters | 怪物を怒らせる | 3% | 20 | you hear a high pitched humming noise |
| hold monster | 怪物を封じこめる | 2% | 180 | the monsters around you freeze |
| food detection | 食料を探す | 2% | 60 | your nose tingles and you smell food |
| protect armor | よろいを守る | 2% | 250 | your armor is covered by a shimmering red shield |

## Rings

| Name | Japanese | Chance | Worth | Food use |
| --- | --- | --- | --- | --- |
| protection | 守りの | 9% | 400 | 1 |
| add strength | 強さが増す | 9% | 400 | 1 |
| sustain strength | 強さが減らない | 5% | 280 | 1 |
| searching | 隠れたものを見つける | 10% | 420 | -3 |
| see invisible | 見えないものが見える | 10% | 310 | -5 |
| adornment | 飾りものの | 1% | 10 | 0 |
| aggravate monster | 怪物を怒らせる | 10% | 10 | 0 |
| dexterity | 機敏になる | 8% | 440 | -3 |
| increase damage | ダメージを増やす | 8% | 400 | -3 |
| regeneration | 体力が復活する | 4% | 460 | 2 |
| slow digestion | 食べものが長持ちする | 9% | 240 | -2 |
| teleportation | テレポートする | 5% | 30 | 0 |
| stealth | 身を隠す | 7% | 470 | 1 |
| maintain armor | よろいが丈夫になる | 5% | 380 | 1 |

## Wands and Staves

| Name | Japanese | Chance | Worth | Initial charges |
| --- | --- | --- | --- | --- |
| light | 明かりの | 12% | 250 | light: 10-19 |
| invisibility | 怪物を見えなくする | 6% | 5 | invisibility: 3-7 |
| lightning | 稲妻の | 3% | 330 | lightning: 3-7 |
| fire | 火炎の | 3% | 330 | fire: 3-7 |
| cold | 冷気の | 3% | 330 | cold: 3-7 |
| polymorph | ほかの怪物にする | 15% | 310 | polymorph: 3-7 |
| magic missile | 魔法のミサイルの | 10% | 170 | magic missile: 3-7 |
| haste monster | 怪物を素早くする | 10% | 5 | haste monster: 3-7 |
| slow monster | 怪物を遅くする | 11% | 350 | slow monster: 3-7 |
| drain life | 生命を吸い取る | 9% | 300 | drain life: 3-7 |
| nothing | 役に立たない | 1% | 5 | nothing: 3-7 |
| teleport away | 怪物を遠くに飛ばす | 6% | 340 | teleport away: 3-7 |
| teleport to | 近くへ飛ばす | 6% | 50 | teleport to: 3-7 |
| cancellation | 魔法を打ち消す | 5% | 280 | cancellation: 3-7 |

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

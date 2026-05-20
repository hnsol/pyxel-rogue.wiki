# Keyboard Command Reference

This page maps original Rogue 5.4.4 keyboard commands to the current Rogue V5 on Pyxel implementation and gamepad controls.

If you are playing for the first time, start with the [Game Guide](Game-Guide-en). This page is a reference for original-key coverage, not a list you need to memorize.

![Keyboard command coverage map](images/keyboard-commands-en.svg)

Status:

- **Supported**: available in Rogue V5 on Pyxel
- **Different**: similar purpose, but different behavior or control feel
- **Missing**: not implemented yet

## Move

| Category | Original key | Rogue 5.4.4 | Rogue V5 on Pyxel | Gamepad | Status |
|---|---|---|---|---|---|
| Move | <kbd>h</kbd> <kbd>j</kbd> <kbd>k</kbd> <kbd>l</kbd> / arrows | Cardinal movement | Supported | D-pad | **Supported** |
| Diagonal | <kbd>y</kbd> <kbd>u</kbd> <kbd>b</kbd> <kbd>n</kbd> | Diagonal movement | Supported | D-pad chord / Start assist | **Supported** |
| Run | <kbd>H</kbd> <kbd>J</kbd> <kbd>K</kbd> <kbd>L</kbd> <kbd>Y</kbd> <kbd>U</kbd> <kbd>B</kbd> <kbd>N</kbd> | Run in a direction | Shift+direction Dash | Hold B + D-pad | **Different** |
| Passage run | <kbd>Ctrl</kbd>+direction | Run and follow passages | Approximated by Dash | Hold B + D-pad | **Different** |

## Basic Actions

| Category | Original key | Rogue 5.4.4 | Rogue V5 on Pyxel | Gamepad | Status |
|---|---|---|---|---|---|
| Wait | <kbd>.</kbd> | Rest one turn | Supported | A+B | **Supported** |
| Pick up | <kbd>,</kbd> | Pick up what you stand on | Supported | A | **Supported** |
| Stairs | <kbd>&gt;</kbd> / <kbd>&lt;</kbd> | Go down / go up | Supported | A | **Supported** |
| Confirm | - | Not an original command | Enter confirms / picks up / uses stairs | A | **Supported** |
| Info | - | Not an original command | Tab opens Info | Select | **Supported** |

## Explore / Combat

| Category | Original key | Rogue 5.4.4 | Rogue V5 on Pyxel | Gamepad | Status |
|---|---|---|---|---|---|
| Search | <kbd>s</kbd> | Search nearby squares | Supported | Select+B / Menu Search | **Supported** |
| Trap inspect | <kbd>^</kbd> + direction | Identify a known adjacent trap | Supported | Select+D-pad / Menu Trap | **Supported** |
| Throw | <kbd>t</kbd> + direction | Throw an object | Supported | Select+A / Menu Throw | **Supported** |
| Zap | <kbd>z</kbd> + direction | Use a wand or staff | Supported | Menu Zap | **Supported** |
| Fight | <kbd>f</kbd> / <kbd>F</kbd> | Fight / fight to death | Supported | none | **Supported** |
| Move onto | <kbd>m</kbd> | Move without picking up | Supported | none | **Supported** |

## Items

| Category | Original key | Rogue 5.4.4 | Rogue V5 on Pyxel | Gamepad | Status |
|---|---|---|---|---|---|
| Consumables | <kbd>q</kbd> <kbd>r</kbd> <kbd>e</kbd> | Quaff / read / eat | Supported | Menu | **Supported** |
| Equipment | <kbd>w</kbd> <kbd>W</kbd> <kbd>T</kbd> <kbd>P</kbd> <kbd>R</kbd> | Wield / wear / take off / put on / remove ring | Supported | Menu | **Supported** |
| Drop | <kbd>d</kbd> | Drop an object | Supported | Menu Drop | **Supported** |
| Call | <kbd>c</kbd> | Name an object type | Supported | Menu Call | **Supported** |

## Info

| Category | Original key | Rogue 5.4.4 | Rogue V5 on Pyxel | Gamepad | Status |
|---|---|---|---|---|---|
| Inventory | <kbd>i</kbd> | Inventory | Supported | Select | **Supported** |
| Single item | <kbd>I</kbd> | Selective inventory | Supported | none | **Supported** |
| Discoveries | <kbd>D</kbd> | Discoveries | Supported | Menu Discoveries | **Supported** |
| Help | <kbd>?</kbd> | Help | Supported | Info Help | **Supported** |
| Identify symbol | <kbd>/</kbd> | Explain a screen symbol | Supported | none | **Supported** |
| Current gear | <kbd>)</kbd> <kbd>]</kbd> <kbd>=</kbd> <kbd>@</kbd> | Weapon / armor / rings / status | Supported | none | **Supported** |
| Message | <kbd>Ctrl</kbd>+<kbd>P</kbd> | Repeat last message | Supported | Log | **Supported** |
| Redraw | <kbd>Ctrl</kbd>+<kbd>R</kbd> | Redraw screen | Supported | none | **Supported** |
| Version | <kbd>v</kbd> | Show version | Supported | none | **Supported** |

## Meta / Special

| Category | Original key | Rogue 5.4.4 | Rogue V5 on Pyxel | Gamepad | Status |
|---|---|---|---|---|---|
| Options | <kbd>o</kbd> | Options | Opens Settings | Info Settings | **Supported** |
| Quit | <kbd>Q</kbd> | Quit | Supported | Menu Quit | **Supported** |
| Again | <kbd>a</kbd> | Repeat previous command | Supported | none | **Supported** |
| Count | <kbd>0</kbd>-<kbd>9</kbd> | Count prefix | search / wait / movement / move_on / again | none | **Supported** |
| Cancel | <kbd>Esc</kbd> | Cancel | Supported | B | **Supported** |
| Legal no-op | <kbd>Space</kbd> | Legal non-command | Diagonal assist | Start | **Different** |
| Save | <kbd>S</kbd> | Save game | Missing | none | **Missing** |
| Shell | <kbd>!</kbd> | Escape to shell | Missing | none | **Missing** |
| Wizard | <kbd>+</kbd> / Ctrl commands | Wizard/debug commands | Missing | none | **Missing** |

Sources: Rogue 5.4.4 `command.c` / manual, Rogue V5 on Pyxel `rogue.py` / control documentation.


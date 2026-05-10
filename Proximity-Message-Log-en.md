# Proximity Message Log

## Purpose

Rogue V5 on Pyxel preserves the game mechanics of Rogue 5.4.4 while adapting the display layer for modern browsers, handheld devices, and Steam Deck-like screens. Proximity Message Log is one of the representative display techniques developed for that purpose.

This page describes why the fixed bottom log was removed, how temporary messages are placed on top of the dungeon view, and how this approach relates to adjacent UI techniques.

## Current Specification

The authoritative specification is the `message toast` section in `DESIGN.md` and the current implementation. This wiki page explains the intent and should defer to those sources for exact behavior.

- Divide the `80x22` dungeon view into a `3x3` block grid
- Avoid the block containing the player `@`
- Determine movement intent from the sum of the last four valid movement vectors
- Exclude waiting, combat, menu actions, and invalid movement from movement intent
- Prefer forward candidates and avoid rear blocks by default
- Re-evaluate placement only when a new message appears or the player enters the one-cell margin around the toast block
- Show up to seven lines
- Use turn-based lifetime: bright at age 0, dimmer at ages 1-2, more faded at ages 3-4, darkest at age 5, removed at age 6
- Latch height and position so the display remains stable while older rows age out
- Keep a separate Log screen for the most recent 100 messages

## Design Notes

### Attention Ahead of Motion

A fixed log pulls the player's gaze away from the dungeon. Proximity Message Log places information where the player is likely to look next, reducing the distance between exploration and reading.

### Spatial Quantization

Directly following the player's coordinates would make the message position jitter. Quantizing placement into a `3x3` grid balances responsiveness and stability. This grid also resonates with the `3x3` sector structure used by Rogue's room generation.

### No Backward Placement

In Rogue, the player's attention usually moves from the current position toward unexplored space. Placing messages behind the player forces a backward gaze movement against that flow, so rear blocks are avoided by default.

### Auxiliary Material Placement

Reference material is often placed below or to the left of the main work area: notes on a desk, documents at hand, or calligraphy models beside the writing area. The fallback order reflects this intuition.

## Prior Art Positioning

This approach shares concerns with fixed logs, floating combat text, map overlays, and automatic speech-bubble layout. Its distinctive point in this project is the combination of movement-intent prediction, `3x3` spatial quantization, rear-block avoidance, and latched display stability for a Rogue-like UI.

This page does not claim world-first status. If prior examples are found, they should be added here.

## Writing Tasks

- Link implementation function and constant names from the text
- Keep this page synchronized with `DESIGN.md`
- Add screenshots or a short video
- Collect references such as Cogmind Map Dynamics, Floating Combat Text, and speech bubble layout
- Expand the Japanese and English pages together

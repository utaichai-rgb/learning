# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project Overview

A collection of browser-based games built with vanilla HTML5 Canvas and JavaScript. No frameworks, build tools, or external dependencies — each game is a single self-contained `.html` file.

## Files

- `tictactoe.html` — 2-player local Tic Tac Toe with score tracking
- `shooter.html` — Top-down retro shooter with levels, waves, and 3 enemy types

## Conventions

- **Single-file approach**: All HTML, CSS, and JS in one `.html` file per game
- **No external dependencies**: Everything drawn via Canvas 2D API — no image assets
- **Fixed canvas resolution**: Games use a fixed internal resolution (e.g. 800×600) scaled via CSS to fit the viewport
- **Retro pixel aesthetic**: Dark backgrounds, limited color palette, monospace fonts, CRT scanline overlay
- **Mouse coordinates**: Always convert from `getBoundingClientRect()` to canvas-space using the canvas scale ratio

## shooter.html Architecture

- **State machine**: `MENU → PLAYING → LEVEL_COMPLETE → PLAYING` (loops) or `GAME_OVER`
- **Wave system**: Each level has N waves defined in `getLevelWaves(lvl)`; levels 4+ scale procedurally
- **Enemy types**: `grunt` (red, slow), `rusher` (orange diamond, fast/zigzag), `brute` (purple, 3-hit)
- **Input**: `keys` object for keyboard state, `mouse` object for position + button state
- **Entities**: `enemies[]`, `bullets[]`, `particles[]` arrays updated each frame
- **Collision**: AABB (axis-aligned bounding box) for bullet→enemy and enemy→player

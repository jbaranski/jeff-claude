---
name: jeff-skill-phaser-gamedev
description: Build 2D browser games with Phaser 4. Use for scene architecture, physics (Arcade/Matter), spritesheet loading, tilemap integration, input handling, animations, filters, and performance optimization, and to upgrade a Phaser 3 project to Phaser 4. Covers TypeScript patterns and common pitfalls.
---

# Phaser 4 Game Development

Targets Phaser 4 (latest 4.x; 4.2.1 as of November 2026 — check `npm view phaser version`).

**Phaser's own API skills ship inside the package**, versioned with the installed release:
`node_modules/phaser/skills/<topic>/SKILL.md` — `scenes`, `game-setup-and-config`, `physics-arcade`, `physics-matter`,
`tilemaps`, `sprites-and-images`, `animations`, `filters-and-postfx`, `render-textures`, `particles`, `cameras`,
`v4-new-features` and more (`ls node_modules/phaser/skills`). Read the matching one before using an API you're not sure
of; it beats recalling the API from memory.

**Project still on Phaser 3?** Upgrade before any other work: `npm install phaser@4`, then follow the official
[v3 to v4 migration guide](https://github.com/phaserjs/phaser/blob/master/changelog/v4/4.0/MIGRATION-GUIDE.md) (also
shipped as `node_modules/phaser/skills/v3-to-v4-migration/SKILL.md`) and work through its checklist.

## v4 APIs That Differ From What You Remember

| Don't write (removed)                                                      | Write                                                                                             |
| -------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------- |
| `preFX` / `postFX`, `BitmapMask`, `setMask()`                              | Filters: `obj.filters.internal` / `.external`, e.g. `sprite.filters.internal.addMask(maskObject)` |
| `sprite.setTintFill(color)`                                                | `sprite.setTint(color).setTintMode(Phaser.TintModes.FILL)`                                        |
| `sprite.setPipeline('Light2D')`                                            | `sprite.setLighting(true)`; lights take an explicit `z` height                                    |
| Custom WebGL pipelines, raw `gl` calls                                     | Render nodes (`RenderConfig#renderNodes`); an `Extern` object for raw WebGL                       |
| Drawing to a `DynamicTexture`/`RenderTexture` and expecting it immediately | Queue the draws, then call `render()`                                                             |
| `Phaser.Geom.Point`                                                        | `Phaser.Math.Vector2` (all `Geom` helpers return `Vector2`)                                       |
| `Phaser.Math.TAU` as π/2, `Phaser.Math.PI2`                                | `Phaser.Math.TAU` is now 2π; use `Phaser.Math.PI_OVER_2` for π/2                                  |
| `Phaser.Struct.Set` / `Phaser.Struct.Map`                                  | Native `Set` / `Map`                                                                              |
| `Mesh`, `Plane`, `Create.GenerateTexture`                                  | Removed — no replacement                                                                          |

- `setTintFill()` still exists as a do-nothing stub: it type-checks, takes no arguments and has no effect. A sprite that
  won't tint is usually this.
- `roundPixels` now defaults to `false`; set it for pixel art (per object: `vertexRoundMode`).
- WebGL is the target. The Canvas renderer is deprecated and lacks v4's filters and lighting — keep `type: Phaser.AUTO`.

## Spritesheets

Read [references/spritesheets-nineslice.md](references/spritesheets-nineslice.md) before loading any spritesheet or building a nine-slice panel. A few pixels off silently corrupts every later frame, so measure each file and never guess. Each animation can have its own frame size. Check the math: `imageWidth = frameWidth × cols + spacing × (cols − 1) + 2 × margin`.

## Architecture

- **Physics:** choose at project start; switching later is painful. Arcade for platformers, shooters and most 2D games; Matter for physics puzzles and ragdolls; none for menus and card games.
- **Scenes:** `BootScene` (loads assets, progress bar) → `MenuScene` → `GameScene`, which launches `UIScene` (HUD) in parallel; `PauseScene` and `GameOverScene` as overlays.
- Compose one system per concern instead of deep class hierarchies or one giant scene. Share state through the registry or events, never `window`.
- TypeScript with Phaser's own types, never `any`. Speeds, frames and positions are named constants.
- New project: `npm create vite@latest my-game -- --template vanilla-ts`, then `npm install phaser`.

## Rules

- Load assets in `preload()` only. Create colliders, overlaps, keys and listeners in `create()`, never in `update()`; remove listeners on scene `shutdown`.
- Move with velocity or `delta / 1000`, never by counting frames.
- Allocate nothing in `update()`: pool bullets, enemies and particles in groups, and reuse vectors with `.set()`. Don't run AI or pathfinding every frame; disable off-screen bodies.
- Grounded means `body.blocked.down`, not `touching.down`. Things that never move are static bodies; call `refreshBody()` after moving or scaling one.
- Register animations once with `this.anims.create`; pass `true` to `play()` so a running animation doesn't restart.
- Tilemaps: names match Tiled exactly, collision comes from a `collides` property through `setCollisionByProperty`, and world and camera bounds match the map. Thin lines between tiles mean the tileset needs extruding (1px: margin 1, spacing 2).
- Texture atlases to cut draw calls. `roundPixels: true` for pixel art.
- Physics debug is bound to a key in development and off in production.
- Check new spritesheets and animations in an isolated test scene first.

For slow frames or memory growth, read [references/performance.md](references/performance.md).

# Performance

Measure first: record a Performance trace in Chrome DevTools, and show `this.game.loop.actualFps` on screen.

| Symptom           | Likely cause       | Fix                                                                    |
| ----------------- | ------------------ | ---------------------------------------------------------------------- |
| Gradual slowdown  | Memory leak        | Destroy objects and remove listeners on `shutdown`                     |
| Periodic stutters | Garbage collection | Pool objects; allocate nothing in `update()`                           |
| Always slow       | Too many objects   | Deactivate off-screen sprites and disable their bodies                 |
| Spikes on spawn   | Object creation    | Fill pools when the scene starts                                       |
| Slow collisions   | Too many checks    | Collide only the groups that need it; rectangles are the cheapest body |

- Phaser never calls a `shutdown()` method on a scene. Clean up with `this.events.once('shutdown', ...)`.
- Tilemap layers skip off-screen tiles themselves. Sprites don't: they are processed every frame until you deactivate them.
- Sprites batch only while they share a texture and blend mode, so use one atlas and avoid `ADD`, `MULTIPLY` and `SCREEN`.
- Run AI and pathfinding on a timer (about every 100 ms), and movement every frame.
- Set `maxParticles` on every emitter.
- Unload what a finished level no longer needs: `this.textures.remove()`, `this.cache.audio.remove()`, `this.cache.tilemap.remove()`.
- Above about 5,000 moving bodies, try `useTree: false` in the Arcade config.

# HTML5 Canvas Rotating-Pin Collision & 2-Player Input Cheat Sheet

A zero-dependency game-development reference for **deterministic 60fps angular pin collision** (Coreball-style rotating targets) and **zero-ghosting 2-player local keyboard handling** in HTML5 `<canvas>`.

> **Play Live in Browser (100 Levels + 2P Local Duel):** [Coreball Game & 2-Player Physics Arcade — 2PDuel.com](https://2pduel.com/games/coreball)

---

## 1. Angular Pin-to-Pin Collision Formula (Radians)

In rotating-core pin games, storing pins by Cartesian `(x, y)` coordinates accumulates floating-point drift every frame. Instead, store each attached pin purely by its **local angle `θ` relative to the core's rotation `α`**, and normalize angular distance onto `[-π, π]`:

```js
const TWO_PI = Math.PI * 2;

export function shortestAngleDelta(a, b) {
  let diff = (a - b) % TWO_PI;
  if (diff > Math.PI) diff -= TWO_PI;
  if (diff < -Math.PI) diff += TWO_PI;
  return Math.abs(diff);
}

/**
 * Minimum safe angle between two pin heads of radius `pinRadius`
 * sitting at distance `orbitRadius` from the core center:
 *   sin(minAngle / 2) = pinRadius / orbitRadius
 */
export function hasPinCollision(existingAngles, candidateAngle, pinRadius, orbitRadius) {
  const minSafeAngle = 2 * Math.asin(pinRadius / orbitRadius);
  return existingAngles.some((angle) => shortestAngleDelta(angle, candidateAngle) < minSafeAngle);
}
```

---

## 2. Frame-Rate Independent Core Rotation (`requestAnimationFrame`)

120Hz and 144Hz monitors run `requestAnimationFrame` twice as fast as 60Hz laptops. Always clamp `dt` to prevent tab-switch tunneling:

```js
let lastTime = performance.now();
let coreAngle = 0;

function tick(now) {
  const dt = Math.min((now - lastTime) / 1000, 0.05); // Cap at 50ms
  lastTime = now;
  coreAngle = (coreAngle + angularVelocityRadPerSec * dt) % (Math.PI * 2);
  requestAnimationFrame(tick);
}
```

---

## 3. Zero-Conflict 2-Player Same-Keyboard Bindings

Standard membrane laptop keyboards wire keys on shared row/column matrices. To avoid 3-key rollover blocking during simultaneous 2-player matches, place Player 1 and Player 2 on **opposite matrix quadrants** and listen to physical `KeyboardEvent.code` (layout-independent) on `keydown`:

| Slot | Recommended `event.code` | Why It Avoids Matrix Ghosting | Live Example |
| :--- | :--- | :--- | :--- |
| **Player 1 Primary** | `KeyW` / `KeyF` / `Space` | Left-hand matrix columns | [Coreball 2P Duel](https://2pduel.com/games/coreball) |
| **Player 2 Primary** | `ArrowUp` / `Enter` / `Slash` | Dedicated right-side navigation cluster | [2P Duel Arena](https://2pduel.com/) |
| **Physics Bumpers** | `KeyA`+`KeyD` vs `ArrowLeft`+`ArrowRight` | Independent left/right modifiers | [Shove Kings Physics](https://2pduel.com/games/shove-kings) |

---

## Live HTML5 Browser Implementations

- [Coreball Game (Levels 1–100 + Endless + 2P Split Duel)](https://2pduel.com/games/coreball)
- [2P Duel — Instant Same-Screen 2-Player Browser Games](https://2pduel.com/)
- [Shove Kings — 2-Player Arena Knockback Physics](https://2pduel.com/games/shove-kings)
- [Physics Browser Games Collection](https://2pduel.com/category/physics)
- [2-Player Local Multiplayer Hub](https://2pduel.com/category/2-player)

## License

MIT

# Slot Machine Mixed Matches — Implementation Plan

## Overview
Extend the slot machine so that **any match** (triples, pairs, or specific mixed pairs) triggers fun gameplay effects beyond just score bonuses.

## Current State
- Slot machine has 5 emojis: `['😄', '🤪', '🤭', '💩', '😍']`
- Only triple matches (all 3 columns same) are rewarded
- No pairs or mixed combinations are checked
- Effects are purely score-based

## Changes

### 1. New State Variables (after line ~149)
```js
activeEffects: [],      // { id, type, timer, data }
ghostBalls: [],         // [{ x, y, vx, vy, r, life, hue }]
effectCounter: 0,       // auto-increment ID for effects
```

### 2. Effect Configuration (before slot machine code ~line 1367)
Define two lookup tables:

**Two-of-a-kind pairs** (any two columns match):
| Emojis | Effect | Points | Duration |
|--------|--------|--------|----------|
| 😄😄 | SCORE2X | 20,000 | 12s |
| 🤪🤪 | FLIPPER_SWAP | 10,000 | 8s |
| 🤭🤭 | GHOST_BALL | 15,000 | 8s |
| 💩💩 | GRAVITY2X | 5,000 | 6s |
| 😍😍 | TURBO_BOUNCE | 25,000 | 10s |

**Mixed pairs** (specific two-different-emoji combos):
| Emojis | Effect | Points | Duration |
|--------|--------|--------|----------|
| 😄+💩 | MULTI_BALL | 40,000 | 10s |
| 🤪+😍 | BUMPER_PARTY | 30,000 | instant |
| 😄+🤪 | HYPER_SPEED | 20,000 | 5s |
| 🤭+💩 | RAINBOW | 15,000 | 10s |
| 😍+💩 | TINY_BUMPERS | 10,000 | 12s |

**Fallback**: Any non-matching, non-mixed result → 5,000 "NICE!"

### 3. Effect System Functions

**`spawnEffect(type, data)`** — Add to `activeEffects` with auto-increment ID, start timer, show background message with emoji, spawn particles.

**`updateActiveEffects()`** — Called each frame in `update()`:
- Decrement all effect timers
- Remove expired effects
- On expiry, spawn "expired" particles

**`hasEffect(type)`** — Quick check if an effect is currently active.

**`drawActiveEffects()`** — Draw effect badges in upper-right HUD area with:
- Effect emoji + name
- Progress bar showing remaining time

### 4. Physics Application (in `updateBall()`)

Wrap existing physics constants with effect checks:

```js
// Gravity
let gravity = GRAVITY;
if (hasEffect('GRAVITY2X')) gravity *= 2;
ball.vy += gravity;

// Bumper bounce
let bounceForce = 8 + Math.random() * 2;
if (hasEffect('TURBO_BOUNCE')) bounceForce *= 1.5;

// Speed boost
let speedMult = 1;
if (hasEffect('HYPER_SPEED')) speedMult = 2;
// Apply to vx/vy after collision response
```

### 5. Multi-Ball (MULTI_BALL effect)

Add ghost ball support:
- On spawn: create 2 ghost balls at main ball position with ±3 velocity spread
- `updateGhostBalls()`: Apply gravity + call a shared `applyObstacleCollisions(ball)` function
- Dead ghosts (drained) are removed with particles
- When main ball resets (new ball launched), clear all ghosts
- Draw ghosts with a tinted, semi-transparent appearance

### 6. Bumper Party (BUMPER_PARTY effect)

Instant effect — shuffle bumper x,y positions among themselves:
```js
const positions = state.bumpers.map(b => ({ x: b.x, y: b.y }));
// Fisher-Yates shuffle
state.bumpers.forEach((b, i) => { b.x = positions[i].x; b.y = positions[i].y; });
```
Visual: Big flash on all bumpers, particles at each new position.

### 7. Rendering Modifications

**Ball rendering** (`drawBall()`):
- If GHOST_BALL: `globalAlpha = 0.3`
- If RAINBOW: cycle hue each frame, use HSL color for gradient
- Ghost balls: semi-transparent with a distinct hue tint

**Bumper rendering** (`drawBumpers()`):
- If TINY_BUMPERS: scale radius by 0.6

**Score application**:
- All score additions multiplied by 2 if SCORE2X is active

### 8. Flipper Input (with FLIPPER_SWAP)

In `handleInput()`, when processing flipper keys during playing:
```js
const swapActive = hasEffect('FLIPPER_SWAP');
if (code === 'ArrowLeft' || code === 'KeyA') {
  const target = swapActive ? state.flippers[1] : state.flippers[0];
  target.active = pressed;
  if (pressed && !isRepeat) rotateSwitches(swapActive ? -1 : 1);
}
```

### 9. Slot Machine Award Logic Rewrite

Replace the current triple-only check with:
1. Check triples first → existing triple rewards
2. Else check any two-of-a-kind pair → pair effect
3. Else check mixed pairs → mixed effect
4. Else → 5,000 consolation "NICE!"

Priority: Triple > Pair > Mixed > Consolation (mutually exclusive, pick first match).

### 10. File Structure

All changes go into the single `pinball.html` file. New code sections:
- Lines ~150: State variables
- Lines ~226 (after particles): Effect config tables + spawn/update/helper functions
- Lines ~424 (updateBall): Effect-aware physics
- Lines ~379 (handleInput): Swap-aware input
- Lines ~630 (ball physics): Ghost ball update + shared collision function
- Lines ~1034 (drawBall): Effect-aware rendering
- Lines ~1123 (drawHUD): Active effects badges
- Lines ~1367 (slot machine): Rewritten award logic

## Effect Interactions
- Only one instance of each effect type can be active at a time (re-spawning resets the timer)
- Multiple different effects stack freely (e.g., RAINBOW + SCORE2X + FLIPPER_SWAP)
- Multi-ball ghosts are independent of visual effects but inherit collision behavior

## Estimated Complexity
- **Medium**: ~200 lines of new code, touches physics, input, rendering, and slot logic
- **Risk**: Multi-ball collision refactoring needs care to not break existing behavior
- **Testing**: Each effect should be visually obvious and have clear start/end feedback

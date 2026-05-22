# Player Commands and Abilities

## Overview

All player actions are handled via the **Command pattern**. `InputHandler` polls raw input every frame and returns a list of `GameCommand` objects, which `GameScreen` passes to `GameWorld.execute()`.

---

## Command Interface

```java
public interface GameCommand {
    void execute(GameWorld world, float delta);
}
```

Every command receives the current `GameWorld` and the frame delta so it can delegate work cleanly to the world.

---

## Movement

| Command | Class | Trigger |
|---------|-------|---------|
| Move | `MoveCommand` | WASD keys (held) |

- Accepts a `Vector2 direction` built from WASD input.
- Calls `world.movePlayer(direction)`.
- If time controls are reversed (e.g. active time zone effect), `Player.update()` flips the direction automatically.
- Speed is scaled by `TimeContext.playerSpeedMultiplier()` and any active `PlayerStats` decorator.

---

## Shoot

| Command | Class | Trigger |
|---------|-------|---------|
| Shoot | `ShootCommand` | Left mouse button (held) |

- Unpacks mouse position through the viewport (`viewport.unproject`) to get world-space target.
- Calls `world.playerShoot(target)`.
- Player has a `fireCooldown`:
  - Normal: **0.22 s** between shots
  - Overdrive active: **0.14 s** between shots
- Projectile speed:
  - Normal: **560 units/s**
  - Overdrive active: **680 units/s**
- Projectile radius:
  - Normal: `PROJECTILE_RADIUS`
  - Overdrive active: `PROJECTILE_RADIUS × 1.45`

---

## Dash

| Command | Class | Trigger | Cooldown |
|---------|-------|---------|----------|
| Dash | `DashCommand` | SPACE (press) | 1.25 s / 0.8 s (Overdrive) |

- One-press detection (fires only on the first frame the key is down).
- Calls `world.dashPlayer()`.
- Player is pushed **120 units** in the current movement direction; **165 units** during Overdrive.
- Requires `moveIntent` to be non-zero (must be moving to dash).

---

## Abilities (ChronoToolbelt)

All abilities are managed by `ChronoToolbelt`, which tracks active timers and cooldowns per ability.

### Blue Shield — `ShieldCommand`

| Key | Duration | Cooldown |
|-----|----------|----------|
| **E** | 5 s | 8 s |

- Calls `world.activateShield()` → `player.activateShield()` → `toolbelt.activateShield()`.
- While active: player renders a blue translucent aura and gains full damage immunity (via `ShieldStatsDecorator`).
- One-press detection (fires only on first frame).

---

### Chrono Elixir — `ChronoElixirCommand`

| Key | Duration | Cooldown |
|-----|----------|----------|
| **Q** | 6.5 s | 13 s |

- Calls `world.useChronoElixir()` → `player.useChronoElixir()` → `toolbelt.useChronoElixir()`.
- Activates two internal flags simultaneously: `chronoElixirActive` and `antiFreezeActive` (same timer).
- Effect: **reduces / neutralises** slow, freeze, and reverse control penalties from the time zone.
- Player renders a purple aura border while active.
- Triggers `ULTIMATE` animation lock for 0.24 s.

---

### Overdrive (Ultra Hero Form) — `OverdriveCommand`

| Key | Duration | Cooldown |
|-----|----------|----------|
| **R** | 6 s | 15 s |

- Calls `world.activateOverdrive()` → `player.activateOverdrive()` → `toolbelt.activateOverdrive()`.
- While active:
  - Player sprite switches to ultimate skin (`player_ultimate.png`), size **172 × 172** (vs 118).
  - Collision radius grows **× 1.35**.
  - Move speed boosted via `OverdriveStatsDecorator`.
  - Damage multiplier increased.
  - Fire rate and dash distance improved (see Shoot / Dash above).
  - Red aura rendered around player.
- Triggers `ULTIMATE` animation lock for 0.45 s.

---

### Checkpoint Rewind — `RewindCommand`

| Key | Cooldown |
|-----|----------|
| **C** | 16 s |

- Calls `world.rewindPlayer()` → `player.rewind(snapshot)`.
- Restores player's `health` and `maxHealth` from the last saved `PlayerMemento` checkpoint (created by `CheckpointCaretaker`).
- Requires `toolbelt.useRewind()` to succeed (i.e. cooldown must be 0).
- Triggers `ULTIMATE` animation lock for 0.32 s.

---

## Stat Modifiers (Decorator Pattern)

`PlayerStats` is computed fresh each frame in `Player.buildStats()`:

| Active Ability | Decorator Applied |
|----------------|-------------------|
| Shield active | `ShieldStatsDecorator` — full damage immunity |
| Overdrive active | `OverdriveStatsDecorator` — speed + damage boost |

Both decorators wrap `BasePlayerStats` and can stack.

---

## Animation States

| State | Triggered by |
|-------|-------------|
| `IDLE` | No movement, no action lock |
| `WALK` | Moving normally |
| `RUN` | Moving during Overdrive, or Dash |
| `ATTACK` | Shooting |
| `ULTIMATE` | Chrono Elixir, Overdrive, Rewind activation |
| `HURT` | Taking damage |

---

## Cooldown Summary

| Ability | Key | Duration | Cooldown |
|---------|-----|----------|----------|
| Shoot | LMB | — | 0.22 s (0.14 s Overdrive) |
| Dash | SPACE | instant | 1.25 s (0.8 s Overdrive) |
| Blue Shield | E | 5 s | 8 s |
| Chrono Elixir | Q | 6.5 s | 13 s |
| Overdrive | R | 6 s | 15 s |
| Checkpoint Rewind | C | instant | 16 s |

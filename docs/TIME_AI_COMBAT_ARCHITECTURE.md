# Time + AI + Combat Module Architecture

## 1. Module Overview

This document explains the architecture of my module in the Chrono Rift project.

My responsibility was the **Time + AI + Combat** part of the game. This module controls gameplay time effects, enemy artificial intelligence, combat damage calculation, enemy spawning, and the connection between timeline effects and enemy behavior.

The module was implemented gradually so that every step could compile and be merged safely through Pull Requests.

---

## 2. Main Responsibilities

The module is divided into five main parts:

1. Time System
2. Combat Damage Chain
3. Enemy AI System
4. Enemy Prototype Spawning
5. Timeline AI Integration

Each part has a clear responsibility and uses a suitable design pattern.

---

## 3. Time System

### Package

```text
core/src/main/java/com/chronorift/game/time/
```

### Main Classes

- `TimeState`
- `TimeContext`
- `TimeStateFactory`
- `TimeEffectType`
- `NormalTimeState`
- `SlowMotionState`
- `FrozenTimeState`
- `ReversedTimeState`
- `ZoneTimeState`
- `MixedBossTimeState`

### Responsibility

The Time System controls active gameplay time effects.

`TimeState` defines the common behavior for all time states. Concrete time states define how each timeline effect influences gameplay.

`TimeContext` stores and controls the currently active time state. It also connects time logic with `GameEventBus` and `ChronoToolbelt` effects.

### Design Pattern

This part uses the **State Pattern**.

Instead of placing many `if/else` checks inside `GameWorld`, each time behavior is separated into its own class.

### Examples

- `NormalTimeState`
- `SlowMotionState`
- `FrozenTimeState`
- `ReversedTimeState`
- `ZoneTimeState`
- `MixedBossTimeState`

---

## 4. Combat Damage Chain

### Package

```text
core/src/main/java/com/chronorift/game/combat/
```

### Main Classes

- `DamageContext`
- `DamageHandler`
- `ArmorDamageHandler`
- `MinimumDamageHandler`
- `PlayerResistanceHandler`

### Responsibility

The combat module calculates damage step by step.

`DamageContext` stores the damage source, target, and current damage value.

`DamageHandler` is the base handler in the chain. Concrete handlers apply specific damage rules:

- `ArmorDamageHandler` reduces damage using armor.
- `MinimumDamageHandler` prevents damage from becoming too low.
- `PlayerResistanceHandler` applies player resistance using the final player stats implementation.

### Design Pattern

This part uses the **Chain of Responsibility Pattern**.

Damage calculation is separated into small steps, and each handler is responsible for one rule.

---

## 5. Enemy AI System

### Package

```text
core/src/main/java/com/chronorift/game/ai/
```

### Main Classes

- `EnemyStrategy`
- `ChaseStrategy`
- `StrafeShooterStrategy`
- `ChargeStrategy`
- `PatrolStrategy`

### Responsibility

The Enemy AI system controls enemy movement and attack behavior.

`EnemyStrategy` defines the common behavior contract. Each concrete strategy represents a different enemy behavior style:

- `ChaseStrategy` makes the enemy follow the player.
- `StrafeShooterStrategy` supports ranged enemy movement and shooting.
- `ChargeStrategy` makes the enemy aggressively rush the player.
- `PatrolStrategy` provides simple patrol-like movement.

### Design Pattern

This part uses the **Strategy Pattern**.

Enemy behavior can be changed or extended without rewriting the whole `Enemy` class.

---

## 6. Enemy Entity and Boss Abilities

### Package

```text
core/src/main/java/com/chronorift/game/entity/
```

### Main Classes

- `Enemy`
- `BossAbilityType`

### Responsibility

`Enemy` connects enemy AI strategies with combat behavior, movement, shooting, boss behavior, and rendering.

`BossAbilityType` defines possible boss-related ability modes.

The enemy class was first implemented as a temporary shell so that AI strategies could compile safely. After the required systems were ready, it was completed with final combat interactions.

---

## 7. Enemy Prototype Spawning

### Package

```text
core/src/main/java/com/chronorift/game/factory/
```

### Main Class

- `EnemyPrototype`

### Responsibility

`EnemyPrototype` prepares reusable enemy configurations.

It helps create enemies without repeating the same setup logic in every timeline factory.

### Design Pattern

This part uses the **Prototype Pattern**.

Reusable enemy configurations can be copied or reused when creating timeline-specific enemies.

---

## 8. Timeline AI Integration

### Package

```text
core/src/main/java/com/chronorift/game/integration/
```

### Main Class

- `TimelineAiIntegrator`

### Responsibility

`TimelineAiIntegrator` connects timeline/time effects with enemy AI behavior.

It keeps integration logic separate from the enemy class and from the time system itself.

This makes the architecture cleaner because:

- `TimeContext` controls time state.
- `Enemy` controls enemy behavior.
- `TimelineAiIntegrator` connects them together.

---

## 9. Implementation Order

The module was implemented step by step to avoid broken builds.

Main implementation flow:

1. Time state base structure
2. Final time states
3. TimeContext integration with events and toolbelt
4. Base combat damage chain
5. Player resistance damage step
6. BossAbilityType
7. Temporary Enemy shell
8. Enemy AI strategies
9. Final Enemy combat interactions
10. EnemyPrototype
11. TimelineAiIntegrator

This order was important because some classes depended on other modules.

For example:

- `PlayerResistanceHandler` required final player stats.
- Enemy AI strategies required an `Enemy` shell.
- Final `Enemy` behavior required `GameWorld` hooks.
- `TimelineAiIntegrator` required `TimeContext`, `Enemy`, and timeline classes.

---

## 10. Design Patterns Used in This Module

| Pattern | Classes | Purpose |
|---|---|---|
| State | `TimeState`, `TimeContext`, concrete time states | Switch active time behavior cleanly |
| Chain of Responsibility | `DamageHandler` and damage handlers | Process damage step by step |
| Strategy | `EnemyStrategy` and concrete strategies | Support multiple enemy behavior types |
| Prototype | `EnemyPrototype` | Reuse enemy configurations |
| Integration Layer | `TimelineAiIntegrator` | Connect time effects with enemy AI |

---

## 11. Final Result

The Time + AI + Combat module provides:

- active time state control,
- slow/frozen/reversed/zone/boss time effects,
- combat damage processing,
- enemy AI behavior,
- boss ability support,
- reusable enemy prototype creation,
- timeline-based AI integration.

This module works together with the Player/Input module and the World/Event/Level module through `GameWorld`, `GameEventBus`, and shared entity classes.

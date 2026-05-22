Project: **Chrono Rift** — a 2D action/shooter game built with libGDX, where the player progresses through a tower/timeline structure, fights enemies, uses chrono-based tools, and clears levels with different time effects.

## 1. Project Title

Include:

- Title: **Chrono Rift**
- Team name: TriFury
- Team members: Abilov Almas,Tanirbergen Bekzhan,Estai Zhasulan
- Short game description:  
  A 2D libGDX action game about fighting through corrupted timelines and restoring the tower.

---

## 2. Gameplay Overview

Describe that the player:

- controls a **Chrono Agent**;
- progresses through several timeline zones;
- clears waves of enemies;
- fights bosses;
- uses dash, shield, chrono elixir, ultra form, and rewind;
- must adapt to different time effects.

---

## 3. Updated Level Progression

Describe the new 5-stage progression:

### Level 1: Normal Timeline / Starting Street

- The player starts on a street in front of the tower.
- There are no negative time effects.
- The player must defeat Chrono Mole Guards.
- After clearing the waves, the tower door opens.
- The player enters the glowing door marker to continue.
- 2 waves, 5 enemies per wave, no boss.

### Level 2: Slow Motion Timeline / Jungle Rift

- New gameplay addition.
- The player enters a jungle/ruin zone.
- The zone slows the player and their projectiles.
- Native jungle enemies are adapted to this zone.
- Boss: **Rootbound Iron Warden**.
- 3 waves, 5 enemies per wave.

### Level 3: Frozen Timeline / Frozen Rift Shrine

- The frozen zone heavily restricts player movement.
- Frost enemies remain dangerous and adapted to the zone.
- Boss: **Frost Fang**.
- Boss ultimate: **Frost Nova**.
- 4 waves, 6 enemies per wave.

### Level 4: Reversed Timeline / Reactor Cyber Floor

- The reversed timeline inverts player controls.
- Cyber enemies are adapted and keep their normal combat logic.
- Boss: **Chrono Enforcer**.
- Boss ultimate: **Reactor Barrage**.
- 4 waves, 5 enemies per wave.

### Final Level: Boss Timeline / Hourglass War Hall

- The final zone combines slow, frozen, reversed, and overload pulses.
- The Mixed Boss Timeline rotates through different time effects.
- Mixed enemies from different timelines appear in the final level.
- Boss: **Sunscar Time Warlord**.
- Boss ultimate: **Sands of Rage**.
- 4 waves, 7 enemies per wave.

---

## 4. What’s New / Innovations

Add a separate section called **“What’s New / Innovations”** and describe:

- timeline effects are now locked by level, not manually switched by the player;
- new Slow Motion Jungle level;
- final Mixed Boss Timeline with rotating pulses: Slow, Frozen, Reverse, Overload;
- native timeline enemy adaptation system;
- enemies outside their native timeline receive speed/damage penalties;
- Chrono Elixir reduces slow/frozen/reverse/boss penalties;
- Blue Shield gives 5 seconds of full damage immunity;
- Ultra / Overdrive temporarily upgrades the hero;
- checkpoint rewind system;
- pause menu and in-round Settings / Controls screen;
- battle log, objective tracking, boss HP display, cooldown display;
- improved enemy body collision handling so enemies do not stack on top of each other;
- animated sprite-sheet support for the player, minions, and bosses;
- HD backgrounds for active levels.

---

## 5. Controls

Include this exact controls list:

- WASD — move
- Left Mouse Button — shoot
- Space — dash
- Q — Chrono Elixir, reduces time penalties and helps against frozen-time effects
- E — Blue Shield, full damage immunity for 5 seconds
- R — Ultra hero form / Overdrive transformation
- C — rewind to saved HP checkpoint
- ESC — pause / continue
- ESC, then S — open Settings / Controls during the round
- Enter — start / restart / continue from pause

---

## 6. Assets

Mention that the project uses assets from `assets/game`, including:

### HD Backgrounds

- `bg_street_hd.png`
- `bg_jungle_floor_hd.png`
- `bg_ice_floor_hd.png`
- `bg_mech_floor_hd.png`
- `bg_orc_floor_hd.png`

### Sprite Sheets

- `player_sheet.png`
- `mole_guard_sheet.png`
- `orc_soldier_sheet.png`
- `mech_soldier_sheet.png`
- `frost_soldier_sheet.png`
- `boss_mech_sheet.png`
- `boss_ice_sheet.png`
- `boss_orc_sheet.png`

Also mention static fallback sprites and berserk boss sprites.

---

## 7. Architecture / Design Patterns

Create a section called **“Implemented Design Patterns”** and list:

- State — time states and timeline effects
- Strategy — enemy AI behaviours
- Command — input and player actions
- Abstract Factory / Factory Method — timeline factories and enemy creation
- Builder — `PlayerBuilder`
- Prototype — `EnemyPrototype`
- Observer — `GameEventBus` and HUD log
- Decorator — player stat modifiers such as shield/overdrive
- Memento — checkpoint rewind system
- Chain of Responsibility — damage handling pipeline
- Composite — level objectives
- Facade-style layer — `GameAssets` and `GameWorld`

---

## 8. Project Structure

Briefly explain the structure:

- `core/src/main/java/com/chronorift/game`
- `assets/game`
- `assets/ui`
- LWJGL3 launcher
- Gradle/libGDX setup

---

## 9. How to Run

Add build/run instructions:

- Java 17 required
- Gradle wrapper is included
- Run the desktop version with:

```bash
./gradlew lwjgl3:run
```

- On Windows:

```bash
gradlew.bat lwjgl3:run
```

- Mention that the first run may download libGDX/Gradle dependencies.

---

## 10. Final Note

End the README with a short polished paragraph explaining that **Chrono Rift** demonstrates gameplay progression, OOP design patterns, timeline-based mechanics, and libGDX asset integration.
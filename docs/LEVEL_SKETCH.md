# Updated Level Sketch

## Stage 0 - Street / Tower Gate

```text
+--------------------------------------------------+
| ruined city walls                    tower door   |
|                           mole burrow    [DOOR]   |
|                 mole burrow                      |
|        cracked street / fight zone                |
| PLAYER spawn                                      |
|                 mole burrow      mole burrow      |
+--------------------------------------------------+
```

Flow:
1. Player spawns outside the tower.
2. Mole guards emerge from burrow spawn points.
3. After all waves are defeated, the door marker opens.
4. Player enters the tower door and moves to Floor 1.

## Boss Floors

```text
+--------------------------------------------------+
| wave entry                         wave entry     |
|                                                  |
|              boss arena center                    |
|                                                  |
| wave entry                         wave entry     |
+--------------------------------------------------+
```

Flow per boss floor:
1. Player enters a unique tower floor.
2. Four waves of soldiers spawn from the four entry points.
3. Boss appears after Wave 4.
4. Boss switches to berserk mode below 30% HP.
5. Berserk mode changes the boss sprite, stats, and ultimate attack.
6. Defeating the boss restores that floor and moves to the next timeline.

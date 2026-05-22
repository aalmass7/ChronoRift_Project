# Chrono Rift — Animation and HD Map Implementation

## Implemented assets

The project now uses the generated Chrono Rift images as real gameplay assets:

- `game/player_sheet.png` — player normal + ultimate animation sheet
- `game/mole_guard_sheet.png` — mole guard animation sheet
- `game/orc_soldier_sheet.png` — orc soldier animation sheet
- `game/mech_soldier_sheet.png` — mech soldier animation sheet
- `game/frost_soldier_sheet.png` — frost soldier animation sheet
- `game/boss_mech_sheet.png` — mech boss normal + berserk sheet
- `game/boss_ice_sheet.png` — ice boss normal + berserk sheet
- `game/boss_orc_sheet.png` — orc boss normal + berserk sheet

The improved maps are also active:

- `game/bg_street_hd.png`
- `game/bg_mech_floor_hd.png`
- `game/bg_ice_floor_hd.png`
- `game/bg_orc_floor_hd.png`

## Code structure

New animation classes were added under:

`core/src/main/java/com/chronorift/game/animation`

- `AnimationState`
- `AnimationProfile`
- `AnimatedSprite`

`GameAssets` loads all static sprites, new HD maps, and new sprite sheets. It also maps old static sprite paths to animated sprite sheets, so the factory classes can keep using simple sprite names while rendering becomes animated.

## Runtime behavior

- Player idle, walk, run, shoot, hurt, and ultimate forms now use frames from `player_sheet.png`.
- Mole guards use burrow, walk, and attack-like frames.
- Soldier enemies use idle, walk, attack, and hurt frames.
- Bosses use the first two rows of their sheets in normal mode.
- Bosses use the last two rows of their sheets after entering berserk mode below 30% HP.
- Boss ultimates lock the animation to the ultimate/cast frame for a short time.
- The tower street and all 3 boss floors use the improved simplified HD maps.

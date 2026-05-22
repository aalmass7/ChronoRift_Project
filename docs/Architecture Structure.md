com/chronorift/game
│
├── Main.java
│
├── core
│ ├── GameAssets.java
│ └── GameConfig.java
│
├── world
│ └── GameWorld.java
│
├── screen
│ ├── MenuScreen.java
│ ├── GameScreen.java
│ └── EndScreen.java
│
├── event
│ ├── GameEventBus.java
│ ├── GameEvent.java
│ ├── GameEventListener.java
│ ├── GameEventType.java
│ └── HudLog.java
│
├── level
│ ├── LevelManager.java
│ ├── LevelDefinition.java
│ ├── TimelineType.java
│ │
│ └── objective
│ ├── ObjectiveComponent.java
│ ├── KillEnemiesObjective.java
│ ├── BossObjective.java
│ └── ObjectiveGroup.java
│
└── factory
├── TimelineFactory.java
├── TimelineFactoryProvider.java
├── MedievalTimelineFactory.java
├── CyberTimelineFactory.java
├── FrozenTimelineFactory.java
├── DesertTimelineFactory.java
└── StreetTimelineFactory.java
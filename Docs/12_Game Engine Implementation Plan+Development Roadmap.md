# WORLD SEED

## Game Engine Implementation Plan & Development Roadmap

**Project:** World Seed  
**Document:** Game Engine Implementation Plan & Development Roadmap  
**Version:** 1.0  
**Status:** Implementation Roadmap  
**Primary Language:** TypeScript  
**Development Platform:** macOS / Apple Silicon  
**Architecture:** Server-Authoritative, Data-Driven, Event-Driven  
**Database:** PostgreSQL + Prisma  
**Content:** TypeScript + JSON + Zod  
**Frontend:** Web-based 2D Game Interface  
**Repository:** Git

---

# 1. Purpose

This document defines the practical development roadmap for the World Seed Game Engine.

The previous documents established:

- Frontend architecture
    
- Backend architecture
    
- Database architecture
    
- Prisma schema
    
- Game data structures
    
- Content schemas
    
- Content pipeline
    
- Game engine architecture
    
- Core engine APIs
    

This document answers:

> **"What do we actually build first, and in what order?"**

The engine should not be developed by attempting to implement every system simultaneously.

Instead, development proceeds through progressively larger **vertical slices**.

---

# 2. Primary Development Philosophy

World Seed should be developed using:

```text
Architecture
    ↓
Core Infrastructure
    ↓
Minimal Vertical Slice
    ↓
Playable Prototype
    ↓
System Expansion
    ↓
Content Expansion
    ↓
Persistence Hardening
    ↓
Production
```

The goal is to prove the engine early.

---

# 3. Fundamental Development Rule

Do not build:

```text
Combat
Inventory
Quests
Dialogue
World
Skills
Evolution
Crafting
NPC AI
```

independently for months.

Instead, build a small playable loop:

```text
Create Character
      ↓
Enter World
      ↓
Find Enemy
      ↓
Combat
      ↓
Use Ability
      ↓
Defeat Enemy
      ↓
Gain XP
      ↓
Receive Loot
      ↓
Inventory
      ↓
Save
      ↓
Reload
```

Once this works, the architecture has been proven.

---

# 4. Overall Roadmap

```text
PHASE 0
Project Foundation
        ↓
PHASE 1
Engine Core
        ↓
PHASE 2
Content Runtime
        ↓
PHASE 3
Character Runtime
        ↓
PHASE 4
Combat Vertical Slice
        ↓
PHASE 5
Progression + Loot
        ↓
PHASE 6
Inventory + Equipment
        ↓
PHASE 7
World Simulation
        ↓
PHASE 8
NPC + Dialogue
        ↓
PHASE 9
Quest System
        ↓
PHASE 10
Frontend Integration
        ↓
PHASE 11
Persistence + Multiplayer Safety
        ↓
PHASE 12
Content Production
        ↓
PHASE 13
Optimization + Production Hardening
```

---

# 5. Phase 0 — Project Foundation

## Objective

Create the project structure and development environment.

---

## 5.1 Repository Structure

Target:

```text
world-seed/
│
├── apps/
│   ├── client/
│   ├── server/
│   └── tools/
│
├── packages/
│   ├── game-engine/
│   ├── game-content/
│   ├── game-types/
│   ├── validation/
│   ├── database/
│   └── shared/
│
├── content/
│   ├── races/
│   ├── classes/
│   ├── abilities/
│   ├── items/
│   ├── enemies/
│   ├── quests/
│   ├── dialogue/
│   ├── locations/
│   └── worlds/
│
├── prisma/
│   ├── schema.prisma
│   └── migrations/
│
├── scripts/
│
├── tests/
│
├── docs/
│
├── package.json
├── tsconfig.json
└── README.md
```

---

# 6. Monorepo Strategy

Recommended package boundaries:

```text
@world-seed/client
@world-seed/server
@world-seed/engine
@world-seed/content
@world-seed/types
@world-seed/database
@world-seed/validation
@world-seed/shared
```

---

# 7. Phase 0 Tasks

```text
[ ] Initialize Git repository
[ ] Initialize package manager
[ ] Configure TypeScript
[ ] Configure ESLint
[ ] Configure Prettier
[ ] Configure Vitest
[ ] Configure build system
[ ] Configure environment variables
[ ] Configure Prisma
[ ] Configure PostgreSQL connection
[ ] Create package structure
[ ] Create CI pipeline
```

---

# 8. Definition of Done — Phase 0

A developer should be able to run:

```bash
npm install
npm run build
npm test
npm run lint
```

and receive successful results.

---

# 9. Phase 1 — Engine Core

## Objective

Implement the foundational interfaces defined in:

> Game Engine Core API & Interface Specification

---

# 10. Core Files

Create:

```text
packages/game-engine/src/
│
├── core/
│   ├── engine.ts
│   ├── context.ts
│   ├── config.ts
│   ├── result.ts
│   ├── errors.ts
│   ├── logger.ts
│   ├── random.ts
│   └── clock.ts
│
├── commands/
│   ├── command.ts
│   ├── command-bus.ts
│   └── middleware.ts
│
├── queries/
│   ├── query.ts
│   └── query-bus.ts
│
├── events/
│   ├── event.ts
│   └── event-bus.ts
│
├── effects/
│   ├── effect.ts
│   └── effect-registry.ts
│
├── requirements/
│   ├── requirement.ts
│   └── requirement-registry.ts
│
└── systems/
```

---

# 11. Core Implementation Order

Implement in this order:

```text
1. Result
2. GameError
3. GameContext
4. GameCommand
5. CommandHandler
6. CommandBus
7. GameQuery
8. QueryHandler
9. QueryBus
10. GameEvent
11. EventHandler
12. EventBus
13. GameEffect
14. EffectRegistry
15. Requirement
16. RequirementRegistry
17. GameSystem
18. GameEngine
```

---

# 12. First Engine Test

Create a trivial command:

```text
PING
```

The engine should:

```text
receive command
    ↓
execute handler
    ↓
return result
```

Expected:

```ts
{
  success: true,
  value: {
    message: "World Seed Engine Online"
  }
}
```

---

# 13. Phase 1 Definition of Done

```text
[ ] Engine starts
[ ] Engine shuts down
[ ] Commands execute
[ ] Queries execute
[ ] Events publish
[ ] Middleware works
[ ] Effects register
[ ] Requirements register
[ ] Errors return correctly
[ ] Unit tests pass
```

---

# 14. Phase 2 — Content Runtime

## Objective

Make the engine capable of loading actual game definitions.

---

# 15. Content Pipeline

Implement:

```text
Content Files
      ↓
Loader
      ↓
Zod Validation
      ↓
Semantic Validation
      ↓
Content Registry
      ↓
Game Engine
```

---

# 16. First Content Definitions

Create only:

```text
Race:
Human

Class:
Adventurer

Ability:
Basic Strike

Ability:
Fireball

Enemy:
Slime

Item:
Slime Core

Item:
Health Potion

Location:
Starter Meadow
```

---

# 17. Content Registry

Implement:

```ts
content.getRace()
content.getClass()
content.getAbility()
content.getItem()
content.getEnemy()
content.getLocation()
```

---

# 18. Content Validation

The engine must reject:

```text
missing IDs
duplicate IDs
invalid references
unknown effects
unknown requirements
invalid numeric values
invalid targeting
invalid costs
```

---

# 19. Phase 2 Definition of Done

The engine can load a content package and successfully answer:

```text
What is Fireball?
What is a Slime?
What does a Health Potion do?
Where is Starter Meadow?
```

without hardcoded gameplay definitions.

---

# 20. Phase 3 — Character Runtime

## Objective

Create the first functioning player character.

---

# 21. Character System

Implement:

```text
CharacterService
CharacterRepository
CharacterFactory
CharacterValidator
```

---

# 22. Character Creation

Command:

```text
CREATE_CHARACTER
```

Payload:

```ts
{
  name: string;
  raceId: string;
  classId: string;
}
```

---

# 23. Character Creation Pipeline

```text
CREATE_CHARACTER
      ↓
Validate Name
      ↓
Validate Race
      ↓
Validate Class
      ↓
Create Base Stats
      ↓
Create Resources
      ↓
Create Skills
      ↓
Create Abilities
      ↓
Create Inventory
      ↓
Persist
      ↓
CHARACTER_CREATED
```

---

# 24. Character Runtime State

At minimum:

```text
Identity
Race
Class
Level
Experience
Attributes
Stats
Resources
Abilities
Skills
Inventory
Equipment
Location
```

---

# 25. Phase 3 Definition of Done

A character can:

```text
[ ] be created
[ ] be saved
[ ] be loaded
[ ] have stats
[ ] have abilities
[ ] have resources
[ ] exist in a world
```

---

# 26. Phase 4 — Combat Vertical Slice

## Objective

Create the first real gameplay loop.

This is the most important milestone.

---

# 27. Combat Scope

Do not implement the full combat system yet.

Implement only:

```text
Character
Enemy
Basic Attack
Fireball
HP
Mana
Damage
Death
Combat Result
```

---

# 28. Combat Flow

```text
Start Combat
      ↓
Player Turn
      ↓
Choose Ability
      ↓
Validate
      ↓
Pay Cost
      ↓
Calculate Damage
      ↓
Apply Damage
      ↓
Check Death
      ↓
Enemy Defeated
      ↓
End Combat
```

---

# 29. Combat Commands

Implement:

```text
START_COMBAT
SUBMIT_COMBAT_ACTION
```

---

# 30. Combat Events

Implement:

```text
COMBAT_STARTED
COMBAT_ACTION_SUBMITTED
ABILITY_USED
RESOURCE_CHANGED
DAMAGE_DEALT
CHARACTER_DEFEATED
ENEMY_DEFEATED
COMBAT_ENDED
```

---

# 31. Combat Effects

Implement:

```text
DAMAGE
MODIFY_RESOURCE
```

---

# 32. Combat Requirements

Implement:

```text
RESOURCE
TARGET_ALIVE
ABILITY_AVAILABLE
IN_COMBAT
```

---

# 33. Combat Test

Test:

```text
Player HP: 100
Player Mana: 100

Slime HP: 50

Fireball:
Mana Cost: 20
Damage: 60
```

Expected:

```text
Mana = 80
Slime HP = 0
Slime = Defeated
Combat = Completed
```

---

# 34. Phase 4 Definition of Done

The following must work entirely through the engine:

```text
Create character
    ↓
Enter combat
    ↓
Use Fireball
    ↓
Enemy dies
    ↓
Combat ends
```

No frontend is required yet.

---

# 35. Phase 5 — Progression + Rewards

## Objective

Make combat produce meaningful progression.

---

# 36. Experience System

Implement:

```text
ExperienceService
LevelCurve
ProgressionService
```

---

# 37. Experience Flow

```text
Enemy Defeated
      ↓
EXPERIENCE_GAINED
      ↓
Update XP
      ↓
Check Level
      ↓
Level Up
```

---

# 38. Level-Up Event

```text
LEVEL_UP
```

Payload:

```ts
{
  characterId,
  previousLevel,
  newLevel
}
```

---

# 39. Level-Up Effects

Depending on content:

```text
Increase stats
Increase resources
Unlock ability
Grant skill point
Grant attribute point
```

---

# 40. Loot

Implement:

```text
LootTable
LootService
LootGenerator
```

---

# 41. Loot Flow

```text
Enemy Defeated
      ↓
Resolve Loot Table
      ↓
Random Roll
      ↓
Generate Item
      ↓
ITEM_OBTAINED
      ↓
Inventory
```

---

# 42. Phase 5 Definition of Done

After defeating an enemy:

```text
XP increases
Loot appears
Inventory changes
Level-up works
Events are generated
```

---

# 43. Phase 6 — Inventory + Equipment

## Objective

Create the first persistent item system.

---

# 44. Inventory Features

Implement:

```text
Add Item
Remove Item
Consume Item
Stack Items
Inventory Capacity
Weight
```

---

# 45. Equipment Features

Implement:

```text
Equip
Unequip
Equipment Slots
Stat Modifiers
Item Requirements
```

---

# 46. Equipment Flow

```text
Inventory
    ↓
Select Item
    ↓
Validate
    ↓
Equip
    ↓
Update Equipment
    ↓
Recalculate Stats
    ↓
ITEM_EQUIPPED
```

---

# 47. First Equipment

Create:

```text
Iron Sword
Traveler's Cloak
Simple Ring
```

---

# 48. Phase 6 Definition of Done

A character can:

```text
obtain an item
store an item
equip an item
unequip an item
receive stat changes
save the changes
reload the character
```

---

# 49. Phase 7 — World Simulation

## Objective

Create an actual navigable game world.

---

# 50. World Scope

Initial world:

```text
Starter Village
      │
      ├── Meadow
      │
      ├── Forest
      │
      └── Cave
```

---

# 51. Location System

Implement:

```text
LocationDefinition
LocationState
WorldService
MovementService
```

---

# 52. Movement

Command:

```text
MOVE_CHARACTER
```

Payload:

```ts
{
  destinationId: string;
}
```

---

# 53. Movement Validation

Check:

```text
Location exists
Destination connected
Character alive
Required level
Required quest
Required item
```

---

# 54. World Time

Implement:

```text
GameClock
GameDate
WorldTime
```

Support:

```text
Day
Night
Season
Weather
```

---

# 55. World Events

Later:

```text
DAY_STARTED
NIGHT_STARTED
SEASON_CHANGED
WEATHER_CHANGED
WORLD_EVENT_STARTED
```

---

# 56. Phase 7 Definition of Done

A character can:

```text
move between locations
see current location
see nearby NPCs
see available encounters
experience world time
```

---

# 57. Phase 8 — NPC + Dialogue

## Objective

Create meaningful interaction with the world.

---

# 58. NPC Runtime

Implement:

```text
NPCState
NPCRepository
NPCService
NPCDisposition
```

---

# 59. NPC Data

NPCs should support:

```text
Name
Race
Location
Faction
Disposition
Dialogue
Schedule
Flags
```

---

# 60. Dialogue System

Implement:

```text
DialogueService
DialogueSession
DialogueNode
DialogueChoice
DialogueCondition
```

---

# 61. Dialogue Flow

```text
Approach NPC
      ↓
START_DIALOGUE
      ↓
Dialogue Node
      ↓
Display Choices
      ↓
Choose Response
      ↓
Evaluate Conditions
      ↓
Next Node
      ↓
Dialogue End
```

---

# 62. Dialogue Effects

Dialogue may:

```text
start quest
complete quest
change reputation
give item
remove item
change NPC disposition
unlock location
set world flag
```

But these must occur through engine effects/events rather than hardcoded dialogue logic.

---

# 63. Phase 8 Definition of Done

A player can:

```text
approach NPC
start dialogue
choose responses
receive consequences
start a quest
end dialogue
```

---

# 64. Phase 9 — Quest System

## Objective

Connect world activity into structured objectives.

---

# 65. Quest Components

Implement:

```text
QuestDefinition
QuestState
ObjectiveDefinition
ObjectiveState
QuestService
QuestProgressionService
RewardService
```

---

# 66. Initial Objective Types

Implement:

```text
KILL
COLLECT
TALK_TO
VISIT
DELIVER
USE_ABILITY
REACH_LEVEL
```

---

# 67. Quest Progression

Events should update quests.

Example:

```text
ENEMY_DEFEATED
      ↓
Quest Event Handler
      ↓
KILL objective
      ↓
Progress +1
```

---

# 68. Quest Completion

```text
Objective Complete
      ↓
All Objectives Complete?
      ↓
YES
      ↓
QUEST_COMPLETED
      ↓
Rewards
```

---

# 69. Phase 9 Definition of Done

A complete quest works:

```text
Talk to NPC
 ↓
Accept Quest
 ↓
Enter Forest
 ↓
Kill 3 Slimes
 ↓
Collect Slime Cores
 ↓
Return
 ↓
Talk to NPC
 ↓
Complete Quest
 ↓
Receive Reward
```

---

# 70. Phase 10 — Frontend Integration

## Objective

Connect the engine to the previously designed frontend.

The frontend should not contain gameplay rules.

---

# 71. Frontend Communication

Recommended:

```text
REST
+
WebSocket
```

REST is useful for:

```text
initial loading
queries
character selection
inventory
quests
```

WebSockets are useful for:

```text
combat updates
world events
notifications
NPC events
multiplayer updates
```

---

# 72. API Layer

Create:

```text
apps/server/src/
├── api/
│   ├── commands/
│   ├── queries/
│   ├── middleware/
│   └── routes/
│
└── websocket/
```

---

# 73. API Command Endpoint

Conceptually:

```text
POST /api/v1/game/commands
```

Body:

```json
{
  "type": "USE_ABILITY",
  "payload": {
    "abilityId": "fireball",
    "targetIds": ["slime-1"]
  }
}
```

---

# 74. Frontend Flow

```text
User Clicks Fireball
       ↓
Frontend Command
       ↓
API
       ↓
Game Engine
       ↓
Result
       ↓
Frontend State Update
       ↓
Animation
```

---

# 75. Frontend Never Determines Damage

Never:

```ts
damage = 60;
enemy.hp -= damage;
```

inside the frontend.

Instead:

```ts
sendCommand({
  type: "USE_ABILITY",
  ...
});
```

The server returns the result.

---

# 76. Phase 10 Definition of Done

The frontend can:

```text
create character
view character
move
open inventory
equip items
start combat
use abilities
receive rewards
view quests
talk to NPCs
```

using the real backend engine.

---

# 77. Phase 11 — Persistence Hardening

## Objective

Make the game safe against crashes, duplicate commands, and inconsistent state.

---

# 78. Transactions

Critical operations must be transactional.

Examples:

```text
Use Ability
Equip Item
Complete Quest
Loot Reward
Level Up
Purchase Item
```

---

# 79. Idempotency

Every state-changing command receives:

```text
requestId
```

Duplicate request:

```text
same requestId
```

must not execute twice.

---

# 80. Example

Without idempotency:

```text
Player clicks "Buy"
 ↓
Request sent
 ↓
Network timeout
 ↓
Player clicks again
 ↓
Two purchases
```

With idempotency:

```text
Request #123
 ↓
Processed
 ↓
Result stored

Request #123 again
 ↓
Return existing result
```

---

# 81. Persistence Events

Persist important events:

```text
CHARACTER_CREATED
ITEM_OBTAINED
ITEM_CONSUMED
ITEM_EQUIPPED
ABILITY_USED
DAMAGE_DEALT
QUEST_COMPLETED
LEVEL_UP
```

This provides an audit trail.

---

# 82. Phase 11 Definition of Done

The system survives:

```text
duplicate commands
database failures
server restart
connection loss
partial frontend requests
```

without corrupting character state.

---

# 83. Phase 12 — Content Production

## Objective

Once the engine works, begin scaling content.

---

# 84. Content Production Categories

```text
Races
Classes
Evolutions
Abilities
Skills
Items
Equipment
Enemies
NPCs
Locations
Quests
Dialogue
Factions
World Events
```

---

# 85. Content Production Rule

Do not modify engine code for ordinary content.

Adding:

```text
Fireball
Ice Spear
Healing Light
Shadow Step
Dragon Breath
```

should normally require:

```text
content definition
```

not:

```text
new engine implementation
```

---

# 86. Custom Engine Code

New engine code should only be required when introducing a genuinely new mechanic.

Example:

```text
new status system
new targeting mechanic
new resource mechanic
new combat model
new progression mechanism
```

---

# 87. Phase 13 — Optimization

## Objective

Optimize only after gameplay functionality is proven.

---

# 88. Performance Areas

Measure:

```text
Command latency
Database latency
Content loading
Combat resolution
Event processing
WebSocket throughput
Memory usage
Frontend rendering
```

---

# 89. Avoid Premature Optimization

Do not begin with:

```text
microservices
Redis
event sourcing everywhere
complex caching
distributed combat
sharding
```

unless measurements demonstrate the need.

---

# 90. Initial Architecture

Start with:

```text
Frontend
   ↓
Backend
   ↓
Game Engine
   ↓
PostgreSQL
```

This is sufficient for the first playable version.

---

# 91. Testing Strategy

World Seed requires several levels of testing.

---

# 92. Unit Tests

Test individual:

```text
Effects
Requirements
Calculations
Repositories
Services
```

Example:

```text
DamageEffect
LevelRequirement
ExperienceCurve
LootGenerator
```

---

# 93. Integration Tests

Test systems together.

Example:

```text
Ability
+
Resource
+
Combat
+
Character
```

---

# 94. End-to-End Tests

Test:

```text
Frontend
 ↓
API
 ↓
Engine
 ↓
Database
```

---

# 95. Simulation Tests

The engine should eventually support automated simulations.

Example:

```text
Spawn 1,000 Slimes
Spawn 100 Characters
Run 10,000 combats
Analyze:
    win rate
    average damage
    XP
    loot
    death rate
```

---

# 96. Deterministic Simulation

Use seeded RNG:

```ts
const random =
  new SeededRandomService(123456);
```

This makes bugs reproducible.

---

# 97. Balance Testing

Automated simulations can identify:

```text
overpowered abilities
underpowered classes
broken loot tables
bad XP curves
resource problems
combat stalls
```

---

# 98. Developer Tools

Create a development console.

Commands:

```text
spawn
give
teleport
level
learn
equip
damage
heal
complete
setflag
time
combat
```

Example:

```text
/give player potion 10
```

---

# 99. Debug Inspector

Development UI should eventually display:

```text
Character State
World State
Combat State
Quest State
Event Log
Command Log
Database IDs
```

---

# 100. Command Replay

A powerful debugging feature:

```text
Recorded Commands
       ↓
Replay
       ↓
Same Seed
       ↓
Same Result
```

This can reproduce difficult gameplay bugs.

---

# 101. Save-State Testing

The engine should support:

```text
Save State
 ↓
Execute Commands
 ↓
Reload Previous State
 ↓
Replay
```

This will become particularly valuable as World Seed becomes more complex.

---

# 102. Security Model

The client is never trusted.

Never trust:

```text
damage
XP
items
money
cooldowns
movement
quest completion
```

sent by the frontend.

The server calculates all authoritative results.

---

# 103. Server Authority

```text
CLIENT
  │
  │ Request
  ▼
SERVER
  │
  ├── Validate
  ├── Calculate
  ├── Execute
  └── Persist
  │
  ▼
CLIENT
```

---

# 104. Anti-Cheat Foundation

The architecture naturally prevents many cheats because the client cannot directly modify:

```text
HP
Mana
XP
Inventory
Stats
Quest State
Equipment
```

---

# 105. Logging

Every command should log:

```text
requestId
playerId
characterId
commandType
timestamp
result
execution time
```

Do not log sensitive authentication information.

---

# 106. Metrics

Track:

```text
command.execution.time
command.failure.rate
database.query.time
combat.duration
event.processing.time
```

---

# 107. Error Monitoring

Production errors should include:

```text
requestId
command
system
characterId
worldId
error code
stack trace
```

This makes support significantly easier.

---

# 108. Development Milestones

The roadmap should produce these milestones.

---

## Milestone 1 — Engine Boots

```text
Engine starts
Commands work
Events work
Tests work
```

---

## Milestone 2 — Character Exists

```text
Create
Save
Load
```

---

## Milestone 3 — First Combat

```text
Character
vs
Slime
```

---

## Milestone 4 — Progression

```text
Combat
 ↓
XP
 ↓
Level
```

---

## Milestone 5 — Loot

```text
Combat
 ↓
Loot
 ↓
Inventory
```

---

## Milestone 6 — Equipment

```text
Item
 ↓
Equip
 ↓
Stats
```

---

## Milestone 7 — World

```text
Village
 ↓
Meadow
 ↓
Forest
```

---

## Milestone 8 — NPC

```text
NPC
 ↓
Dialogue
```

---

## Milestone 9 — Quest

```text
NPC
 ↓
Quest
 ↓
Combat
 ↓
Reward
```

---

## Milestone 10 — Playable Prototype

The complete loop:

```text
Create Character
      ↓
Explore
      ↓
Talk
      ↓
Quest
      ↓
Combat
      ↓
Loot
      ↓
Equipment
      ↓
Progression
      ↓
Return to Town
```

---

# 109. Recommended Implementation Order by System

The definitive order is:

```text
1. Core
2. Command Bus
3. Query Bus
4. Event Bus
5. Content Registry
6. Requirements
7. Effects
8. Persistence Interfaces
9. Character
10. Resources
11. Stats
12. Abilities
13. Combat
14. Progression
15. Loot
16. Inventory
17. Equipment
18. World
19. NPC
20. Dialogue
21. Quests
22. Factions
23. Achievements
24. Crafting
25. Economy
26. Advanced AI
27. Multiplayer
28. Large-scale Simulation
```

---

# 110. What NOT to Build Yet

Do not implement these before the first vertical slice:

```text
Complex crafting
Housing
Guilds
PvP
Large-scale multiplayer
Trading
Auction house
Procedural continents
Advanced NPC AI
Massive skill trees
Dozens of races
Hundreds of classes
Thousands of items
```

The engine should prove itself first.

---

# 111. First Playable Prototype Scope

The first playable World Seed prototype should contain approximately:

```text
1 World
1 Village
3 Locations
1 Race
1 Class
1 Character
3 Enemy Types
5 Abilities
10 Items
3 Equipment Slots
3 NPCs
3 Quests
1 Dialogue Tree
1 Basic Loot Table
1 Progression Curve
```

This is intentionally small.

---

# 112. Prototype Gameplay Loop

```text
Create Character
      ↓
Choose Race
      ↓
Choose Class
      ↓
Spawn in Village
      ↓
Talk to NPC
      ↓
Accept Quest
      ↓
Travel to Meadow
      ↓
Encounter Slime
      ↓
Combat
      ↓
Use Ability
      ↓
Defeat Slime
      ↓
Gain XP
      ↓
Receive Slime Core
      ↓
Return Village
      ↓
Equip Item
      ↓
Complete Quest
      ↓
Receive Reward
      ↓
Save Character
```

---

# 113. Engine Development Rule

Every feature should answer:

### Does this belong in Content?

If it is data:

```text
Ability
Item
NPC
Quest
Race
Class
```

→ Content.

### Does this belong in the Engine?

If it is behavior:

```text
damage calculation
movement validation
quest progression
inventory management
```

→ Engine.

### Does this belong in the Database?

If it is persistent state:

```text
current HP
inventory
quest progress
character location
```

→ Database.

### Does this belong in the Frontend?

If it is presentation:

```text
buttons
panels
animations
menus
sprites
```

→ Frontend.

---

# 114. Definition of Architectural Success

World Seed's architecture is successful if developers can add:

```text
New Race
New Class
New Ability
New Enemy
New Item
New Quest
New NPC
New Location
```

without modifying unrelated systems.

For example:

Adding:

```text
Dragon Breath
```

should primarily involve:

```text
content/abilities/dragon-breath.json
```

and existing effects.

Not:

```text
combat.ts
character.ts
inventory.ts
quest.ts
frontend.ts
```

---

# 115. Final Development Architecture

The finished system should resemble:

```text
                 WORLD SEED
                     │
       ┌─────────────┴─────────────┐
       │                           │
   CONTENT                     ENGINE
       │                           │
       │                    ┌──────┴──────┐
       │                    │             │
       │                 COMMANDS      QUERIES
       │                    │             │
       │                    ▼             ▼
       │                 SYSTEMS      READ MODELS
       │                    │
       │          ┌─────────┼─────────┐
       │          │         │         │
       │       EFFECTS  REQUIREMENTS EVENTS
       │          │         │         │
       └──────────┴─────────┴─────────┘
                         │
                         ▼
                    GAME STATE
                         │
                         ▼
                    PERSISTENCE
                         │
                         ▼
                       PRISMA
                         │
                         ▼
                    POSTGRESQL
```

---

# 116. Immediate Next Implementation

The next coding task should **not** be Combat.

First implement:

```text
Game Engine Core
```

specifically:

```text
packages/game-engine/src/core/
packages/game-engine/src/commands/
packages/game-engine/src/queries/
packages/game-engine/src/events/
packages/game-engine/src/effects/
packages/game-engine/src/requirements/
```

Then create the first test:

```text
PING
 ↓
CommandBus
 ↓
Handler
 ↓
Result
```

Once that works:

```text
Content Registry
 ↓
Character Creation
 ↓
Combat
```

---

# 117. Final Roadmap

The entire World Seed development path is therefore:

```text
                    WORLD SEED
                         │
                         ▼
              ┌──────────────────┐
              │ PROJECT FOUNDATION│
              └────────┬─────────┘
                       ▼
              ┌──────────────────┐
              │   ENGINE CORE    │
              └────────┬─────────┘
                       ▼
              ┌──────────────────┐
              │ CONTENT RUNTIME  │
              └────────┬─────────┘
                       ▼
              ┌──────────────────┐
              │ CHARACTER SYSTEM │
              └────────┬─────────┘
                       ▼
              ┌──────────────────┐
              │ COMBAT VERTICAL  │
              │      SLICE       │
              └────────┬─────────┘
                       ▼
              ┌──────────────────┐
              │ PROGRESSION/LOOT │
              └────────┬─────────┘
                       ▼
              ┌──────────────────┐
              │ INVENTORY/EQUIP  │
              └────────┬─────────┘
                       ▼
              ┌──────────────────┐
              │ WORLD SIMULATION │
              └────────┬─────────┘
                       ▼
              ┌──────────────────┐
              │ NPC + DIALOGUE   │
              └────────┬─────────┘
                       ▼
              ┌──────────────────┐
              │ QUEST SYSTEM     │
              └────────┬─────────┘
                       ▼
              ┌──────────────────┐
              │ FRONTEND CONNECT │
              └────────┬─────────┘
                       ▼
              ┌──────────────────┐
              │ PERSISTENCE      │
              └────────┬─────────┘
                       ▼
              ┌──────────────────┐
              │ CONTENT EXPANSION│
              └────────┬─────────┘
                       ▼
              ┌──────────────────┐
              │ PRODUCTION BUILD │
              └──────────────────┘
```

---

# 118. Completion Criteria

The Game Engine implementation roadmap is complete when the project has:

```text
[ ] Engine Core implemented
[ ] Command Bus implemented
[ ] Query Bus implemented
[ ] Event Bus implemented
[ ] Effect System implemented
[ ] Requirement System implemented
[ ] Content Registry implemented
[ ] Character System implemented
[ ] Resource System implemented
[ ] Stat System implemented
[ ] Ability System implemented
[ ] Combat implemented
[ ] Progression implemented
[ ] Loot implemented
[ ] Inventory implemented
[ ] Equipment implemented
[ ] World implemented
[ ] NPC system implemented
[ ] Dialogue implemented
[ ] Quest system implemented
[ ] API integration implemented
[ ] Frontend integration implemented
[ ] Persistence hardened
[ ] Automated tests implemented
[ ] Deterministic simulations implemented
[ ] Developer tools implemented
[ ] First playable prototype completed
```

---

# 119. Guiding Principle

The World Seed engine should grow **from a small functioning game into a large world**, rather than attempting to construct the entire world before the game works.

The first goal is therefore not:

> "Build World Seed."

The first goal is:

> **"Build a tiny version of World Seed that proves the architecture works."**

Once that foundation is stable, the enormous amount of content planned for World Seed can be layered onto the same engine without continually rewriting its foundation.
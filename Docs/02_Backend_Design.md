# WORLD SEED

## Backend Architecture & Design Document

**Project:** World Seed  
**Document:** Backend Architecture & Design Specification  
**Version:** 1.0  
**Status:** Foundational Design  
**Platform:** MacBook Air M2 Development Environment  
**Initial Client:** Web/Desktop-capable application  
**Future Goal:** Persistent Multiplayer RPG / MMORPG Architecture

---

# 1. Purpose

The World Seed backend is responsible for creating and maintaining the actual game world.

The frontend is responsible for presenting the world to the player.

The backend is responsible for determining:

- What exists
    
- What is possible
    
- What the player owns
    
- What the player knows
    
- What the player can do
    
- What happens when an action is performed
    
- How characters evolve
    
- How combat resolves
    
- How quests progress
    
- How NPCs behave
    
- How the world changes
    
- How data persists
    
- How multiplayer interactions are synchronized
    

The fundamental rule is:

> **The client may request an action, but the backend decides whether that action is valid and what happens as a result.**

---

# 2. Core Philosophy

World Seed should be built as a **simulation-first RPG backend**.

The backend should not be a collection of UI endpoints.

Instead, it should model:

```text
WORLD
│
├── Characters
├── Creatures
├── NPCs
├── Locations
├── Items
├── Equipment
├── Quests
├── Abilities
├── Skills
├── Classes
├── Races
├── Evolutions
├── Power Systems
├── Combat
├── Economy
├── Crafting
├── Knowledge
├── Relationships
└── World Events
```

The frontend consumes this simulation.

---

# 3. Backend Design Principles

## 3.1 Server Authority

The server is authoritative over all important game state.

The client must never be trusted to determine:

```text
Damage
HP
XP
Gold
Inventory ownership
Item ownership
Ability unlocks
Quest completion
Character progression
Combat outcomes
Trading
Currency
Cooldown completion
```

The client may request:

```text
"Use Ability X"
```

The server determines:

```text
Is Ability X unlocked?
Is the character alive?
Is the ability off cooldown?
Does the character have enough resources?
Is the target valid?
Is the target within range?
What damage occurs?
What status effects occur?
What rewards result?
```

---

# 4. Backend Architecture

The initial architecture should be modular.

```text
                    CLIENT
                      │
                      ▼
                API / Gateway
                      │
          ┌───────────┼───────────┐
          ▼           ▼           ▼
     Auth Service   Game API   WebSocket
                      │
                      ▼
                Game Services
                      │
       ┌──────────────┼──────────────┐
       ▼              ▼              ▼
   Character       Combat         World
   Service         Service        Service
       │              │              │
       ├──────────────┼──────────────┤
       ▼              ▼              ▼
   Quest          Inventory      Progression
   Service        Service        Service
       │              │              │
       └──────────────┼──────────────┘
                      ▼
                 Persistence
                      │
              ┌───────┴───────┐
              ▼               ▼
          Database          Cache
```

---

# 5. Initial Technology Strategy

The backend should initially prioritize developer speed and strong typing.

Recommended foundation:

```text
Language:
TypeScript

Runtime:
Node.js

API:
REST initially

Realtime:
WebSocket

Database:
PostgreSQL

ORM:
Prisma

Validation:
Zod

Authentication:
Session / JWT-compatible architecture

Caching:
Redis-compatible architecture

Testing:
Vitest

API Testing:
Supertest / equivalent

Package Management:
npm / pnpm
```

The exact technology can change later.

The important part is maintaining clean boundaries.

---

# 6. Backend Layers

The backend should use several conceptual layers.

```text
API Layer
    ↓
Application Layer
    ↓
Domain Layer
    ↓
Data Layer
```

## API Layer

Handles:

```text
HTTP
WebSocket
Authentication
Request Parsing
Response Formatting
```

## Application Layer

Handles:

```text
Use Cases
Commands
Queries
Transactions
Permissions
```

## Domain Layer

Contains the actual game rules:

```text
Combat
Character Progression
Abilities
Inventory
Quests
Evolution
World Simulation
```

## Data Layer

Handles:

```text
Database
Cache
Persistence
Repositories
```

---

# 7. Suggested Project Structure

```text
world-seed/
│
├── apps/
│   ├── client/
│   └── server/
│
├── packages/
│   ├── shared/
│   ├── game-data/
│   ├── game-types/
│   └── validation/
│
├── server/
│   ├── src/
│   │
│   ├── api/
│   │   ├── routes/
│   │   ├── controllers/
│   │   ├── middleware/
│   │   └── websocket/
│   │
│   ├── application/
│   │   ├── commands/
│   │   ├── queries/
│   │   └── services/
│   │
│   ├── domain/
│   │   ├── character/
│   │   ├── combat/
│   │   ├── world/
│   │   ├── inventory/
│   │   ├── equipment/
│   │   ├── abilities/
│   │   ├── skills/
│   │   ├── quests/
│   │   ├── npc/
│   │   ├── progression/
│   │   └── economy/
│   │
│   ├── infrastructure/
│   │   ├── database/
│   │   ├── cache/
│   │   ├── repositories/
│   │   └── logging/
│   │
│   └── config/
│
├── prisma/
│   ├── schema.prisma
│   ├── migrations/
│   └── seed/
│
└── tests/
```

---

# 8. Core Domain Model

The backend should distinguish between:

```text
User
Player
Character
```

These are not the same entity.

---

# 9. User

A User represents an account.

```typescript
interface User {
    id: string;

    email?: string;

    username: string;

    createdAt: Date;

    lastLoginAt?: Date;
}
```

A User owns one or more Players.

---

# 10. Player

A Player represents the player's game profile.

```typescript
interface Player {
    id: string;

    userId: string;

    displayName: string;

    createdAt: Date;

    lastActiveAt: Date;
}
```

A player may eventually have:

```text
Multiple Characters
Multiple Worlds
Multiple Saves
Guild Membership
Friends
Achievements
Account Unlocks
```

---

# 11. Character

A Character represents an individual entity inside World Seed.

```typescript
interface Character {
    id: string;

    playerId?: string;

    name: string;

    raceId: string;

    level: number;

    experience: number;

    locationId: string;

    alive: boolean;
}
```

NPCs and monsters should eventually use compatible underlying entity concepts.

---

# 12. Entity Architecture

World Seed should eventually support a generalized entity model.

```text
Entity
│
├── Player Character
├── NPC
├── Monster
├── Boss
├── Summon
├── Pet
├── Companion
└── World Creature
```

This allows systems such as combat to interact with entities without requiring special logic for every creature type.

---

# 13. Entity Components

A component-oriented approach should be considered.

Example:

```text
Character
│
├── Identity
├── Attributes
├── Resources
├── Inventory
├── Equipment
├── Skills
├── Abilities
├── Status Effects
├── Progression
├── Relationships
└── Location
```

This allows entities to gain or lose capabilities dynamically.

---

# 14. Character Attributes

Attributes should be data-driven.

Example:

```typescript
interface AttributeSet {
    strength: number;
    dexterity: number;
    constitution: number;
    intelligence: number;
    wisdom: number;
    charisma: number;
    luck: number;
}
```

However, the system should eventually support custom attributes.

Examples:

```text
Strength
Mana
Soul
Perception
Willpower
Divinity
Qi Control
Magic Control
Swordsmanship
```

---

# 15. Derived Statistics

Attributes should feed into derived statistics.

```text
Strength
   ↓
Physical Damage

Constitution
   ↓
Maximum HP

Intelligence
   ↓
Magic Power

Dexterity
   ↓
Attack Speed
```

The backend should calculate these rather than storing every derived value permanently.

---

# 16. Resource System

Resources should be dynamic.

```typescript
interface Resource {
    id: string;

    type: string;

    current: number;

    maximum: number;

    regenerationRate: number;
}
```

Examples:

```text
Health
Mana
Stamina
Qi
Chakra
Cursed Energy
Spirit
Soul
Rage
Divine Energy
```

---

# 17. Stat Modifier System

Modifiers should be composable.

```text
Base Stat
    +
Equipment
    +
Class
    +
Race
    +
Buffs
    +
Debuffs
    +
Environment
    +
Temporary Effects
    =
Final Stat
```

Example:

```text
Base Strength: 20

Sword: +5
Class: +3
Buff: +10
Debuff: -2

Final:
36
```

---

# 18. Modifier Architecture

```typescript
interface StatModifier {
    id: string;

    stat: string;

    value: number;

    operation: "add" | "multiply" | "override";

    source: string;

    duration?: number;
}
```

This allows the same system to power:

```text
Equipment
Buffs
Debuffs
Classes
Race Traits
Environmental Effects
Skills
Titles
Achievements
```

---

# 19. Race System

Race should be data-driven.

```text
Human
Elf
Dwarf
Fairy
Beastfolk
Dragon
Demon
Undead
Construct
```

Each race may provide:

```text
Base Attributes
Traits
Resistances
Abilities
Evolution Paths
Environmental Affinities
```

---

# 20. Class System

Classes should not simply be hard-coded enums.

Instead:

```text
Class Definition
    ↓
Requirements
    ↓
Abilities
    ↓
Stat Modifiers
    ↓
Evolution Paths
```

Example:

```text
Warrior
├── Knight
├── Berserker
├── Sword Saint
└── Divine Warrior
```

---

# 21. Evolution System

Evolution is one of World Seed's major systems.

An evolution should be represented as a set of requirements.

```typescript
interface EvolutionRequirement {
    type: string;

    value: unknown;
}
```

Possible requirements:

```text
Level
Class
Race
Skill
Achievement
Quest
Location
Item
Stat
Affinity
Relationship
Knowledge
Event
```

---

# 22. Evolution Example

```text
Human
    ↓
Enlightened Human

Requirements:
Level >= 25
Wisdom >= 30
Mana Control >= 20
Complete "Awakening"
```

The backend determines whether the evolution is valid.

---

# 23. Skill System

Skills should be persistent character progression.

```typescript
interface Skill {
    id: string;

    characterId: string;

    skillDefinitionId: string;

    level: number;

    experience: number;
}
```

Skills can improve through:

```text
Practice
Combat
Training
Usage
Books
Teachers
Quests
Items
```

---

# 24. Ability System

Abilities represent executable actions.

```typescript
interface AbilityDefinition {
    id: string;

    name: string;

    description: string;

    category: string;

    resourceCosts: ResourceCost[];

    cooldown?: number;

    targeting: TargetingDefinition;

    effects: AbilityEffect[];
}
```

---

# 25. Ability Effects

Effects should be composable.

```text
Damage
Heal
Apply Status
Remove Status
Move
Teleport
Summon
Buff
Debuff
Transform
Create Item
Destroy Object
Modify Environment
Trigger Event
```

An ability is therefore:

```text
Ability
    ↓
Conditions
    ↓
Costs
    ↓
Targeting
    ↓
Effects
```

---

# 26. Ability Execution

Example:

```text
Player requests:

Cast Fireball
```

Backend:

```text
Validate Player
        ↓
Validate Ability
        ↓
Validate Cooldown
        ↓
Validate Resources
        ↓
Validate Target
        ↓
Calculate Effects
        ↓
Apply Effects
        ↓
Generate Events
        ↓
Persist State
        ↓
Notify Clients
```

---

# 27. Combat Engine

Combat should be its own domain module.

```text
Combat Engine
│
├── Targeting
├── Hit Calculation
├── Damage
├── Defense
├── Criticals
├── Resistances
├── Resources
├── Status Effects
├── Cooldowns
├── Movement
├── AI
└── Victory Conditions
```

---

# 28. Combat Session

```typescript
interface CombatSession {
    id: string;

    participants: string[];

    state: CombatState;

    startedAt: Date;

    currentRound?: number;
}
```

The architecture should support both:

```text
Real-time combat
```

and potentially:

```text
Turn-based / initiative combat
```

without forcing the rest of the backend to care.

---

# 29. Combat Resolution

Combat should use deterministic calculations whenever possible.

```text
Attack
+
Attacker Stats
+
Ability
+
Equipment
+
Buffs
+
Environment
-
Target Defense
-
Resistance
=
Result
```

---

# 30. Damage Pipeline

```text
Base Damage
    ↓
Ability Scaling
    ↓
Attacker Modifiers
    ↓
Critical Calculation
    ↓
Target Defense
    ↓
Elemental Resistance
    ↓
Status Modifiers
    ↓
Environmental Modifiers
    ↓
Final Damage
```

---

# 31. Damage Event

```typescript
interface DamageEvent {
    attackerId: string;

    targetId: string;

    amount: number;

    type: DamageType;

    critical: boolean;

    abilityId?: string;
}
```

The frontend consumes this event to display:

```text
-120
CRITICAL
Fire Damage
```

---

# 32. Status Effect Engine

Status effects should be first-class game objects.

```typescript
interface StatusEffect {
    id: string;

    definitionId: string;

    sourceId?: string;

    targetId: string;

    stacks: number;

    remainingDuration?: number;
}
```

---

# 33. Status Effect Types

Examples:

```text
Burning
Poison
Bleeding
Frozen
Stunned
Silenced
Haste
Regeneration
Barrier
Strengthened
Weakened
```

---

# 34. Tick-Based Effects

Effects such as poison should operate through the game simulation.

```text
Poison
    ↓
Tick
    ↓
Calculate Damage
    ↓
Apply Damage
    ↓
Generate Damage Event
    ↓
Update Duration
```

---

# 35. Cooldown System

Cooldowns should be server-controlled.

```typescript
interface Cooldown {
    abilityId: string;

    expiresAt: number;
}
```

The client may display:

```text
4.2s
```

but the server decides whether the ability is actually available.

---

# 36. Inventory System

Inventory must be authoritative.

```typescript
interface Inventory {
    id: string;

    ownerId: string;

    capacity: number;
}
```

Items should exist separately.

```typescript
interface ItemInstance {
    id: string;

    itemDefinitionId: string;

    ownerId: string;

    quantity: number;
}
```

---

# 37. Item Definitions

```typescript
interface ItemDefinition {
    id: string;

    name: string;

    category: ItemCategory;

    stackable: boolean;

    maxStack?: number;

    rarity?: string;

    properties: Record<string, unknown>;
}
```

This separates:

```text
What an item IS
```

from:

```text
Which copy the player owns
```

---

# 38. Equipment

Equipment should reference item instances.

```text
Character
    ↓
Equipment Slots
    ↓
Item Instances
    ↓
Item Definitions
```

Slots may include:

```text
Head
Chest
Hands
Legs
Feet
Weapon
Offhand
Accessory
Ring
Neck
Custom
```

---

# 39. Equipment Effects

Equipment can provide:

```text
Stats
Abilities
Resistances
Passives
Resource Bonuses
Skill Bonuses
Evolution Requirements
```

---

# 40. Durability

Durability should be optional.

```typescript
interface Durability {
    current: number;

    maximum: number;
}
```

Not every item needs durability.

---

# 41. Quest System

Quests should be represented as state machines.

```text
Quest
│
├── Locked
├── Available
├── Accepted
├── In Progress
├── Completed
├── Failed
└── Abandoned
```

---

# 42. Quest Objectives

Objectives should be modular.

```typescript
interface QuestObjective {
    id: string;

    type: string;

    target?: string;

    requiredAmount?: number;

    currentAmount: number;

    completed: boolean;
}
```

Types:

```text
Kill
Collect
Talk
Explore
Travel
Craft
Use Ability
Reach Level
Discover
Protect
Survive
Choose
```

---

# 43. Quest Event Integration

Events should automatically update quests.

Example:

```text
Combat Event
      ↓
Enemy Defeated
      ↓
Quest System
      ↓
"Kill 5 Wolves"
      ↓
4 / 5
```

The player should not need to manually update objectives.

---

# 44. NPC System

NPCs should contain:

```text
Identity
Location
Stats
Dialogue
Relationships
Faction
Inventory
Quests
Schedule
AI
Knowledge
```

---

# 45. Dialogue System

Dialogue should be data-driven.

```typescript
interface DialogueNode {
    id: string;

    speakerId: string;

    text: string;

    choices: DialogueChoice[];
}
```

Choices may have:

```text
Requirements
Consequences
Conditions
Relationships
Quest State
Character Traits
```

---

# 46. Dialogue Conditions

Example:

```text
IF:
Quest completed

THEN:
Show dialogue A
```

or:

```text
IF:
Relationship >= 50

THEN:
Unlock dialogue B
```

---

# 47. NPC Relationships

Relationships should be persistent.

```typescript
interface Relationship {
    sourceId: string;

    targetId: string;

    value: number;

    state?: string;
}
```

Potential states:

```text
Unknown
Neutral
Friendly
Trusted
Hostile
Enemy
Romantic
```

The actual relationship categories should remain data-driven.

---

# 48. World System

The World system represents the persistent game world.

```text
World
│
├── Regions
├── Locations
├── Zones
├── Instances
├── Weather
├── Time
├── NPCs
├── Creatures
├── Resources
├── Events
└── World State
```

---

# 49. World Hierarchy

```text
World
  ↓
Continent
  ↓
Region
  ↓
Zone
  ↓
Location
  ↓
Area
  ↓
Coordinates
```

This enables:

```text
World Map
Regional Map
Dungeon Map
Combat Area
NPC Location
Quest Location
```

---

# 50. Coordinates

Entities should have world positions.

```typescript
interface Position {
    worldId: string;

    zoneId: string;

    x: number;

    y: number;

    z?: number;
}
```

The backend should not assume a 2D world forever.

---

# 51. World Time

World Seed should have its own game clock.

```text
Real Time
    ↓
World Time
    ↓
Day / Night
    ↓
NPC Schedule
    ↓
Weather
    ↓
Events
```

---

# 52. Weather

Weather should be part of world state.

```text
Clear
Rain
Storm
Snow
Fog
Heat
Mana Storm
Magical Eclipse
```

Weather may affect:

```text
Combat
Travel
NPC behavior
Gathering
Magic
Visibility
Quests
Spawns
```

---

# 53. World Events

Events may be:

```text
Local
Regional
Global
Player-triggered
Time-triggered
Quest-triggered
Random
```

Example:

```text
Mana Storm
    ↓
Region affected
    ↓
Monster spawns increase
    ↓
Magic power changes
    ↓
NPC behavior changes
```

---

# 54. Spawn System

Creatures should not necessarily be stored as permanent rows in the database.

The backend may use:

```text
Spawn Definition
+
World State
+
Spawn Rules
=
Active Entity
```

This allows large numbers of creatures without permanently storing every instance.

---

# 55. Persistence Strategy

Persistent data:

```text
Characters
Inventory
Equipment
Quests
Skills
Abilities
Relationships
Achievements
Important World Changes
```

Transient data:

```text
Combat Effects
Temporary AI State
Nearby Creature Instances
Visual Effects
Short-lived Events
```

Not everything belongs in PostgreSQL.

---

# 56. Database

PostgreSQL should be the primary persistent database.

Major tables:

```text
users
players
characters

races
classes
evolutions

attributes
resources
skills
abilities

items
item_instances
inventories
equipment

quests
quest_objectives
quest_progress

npcs
dialogues
relationships

worlds
regions
zones
locations

combat_sessions
combat_participants

status_effects
cooldowns

events
achievements
```

---

# 57. IDs

All major entities should use stable unique IDs.

Recommended:

```text
UUID
```

or another collision-resistant identifier.

IDs should never encode business logic.

Avoid:

```text
WARRIOR-001
```

as a database identity.

Instead:

```text
uuid
```

while storing:

```text
definitionId = "warrior"
```

for game content.

---

# 58. Game Definitions vs Runtime State

This is one of the most important architectural separations.

## Definition

```text
Fireball
Damage:
50

Mana Cost:
20
```

## Runtime State

```text
Sébätin's Fireball

Unlocked:
Yes

Cooldown:
2.1s

Skill Level:
4
```

Definitions describe the game.

Runtime state describes the player's interaction with the game.

---

# 59. Content Database

World Seed should eventually have a content layer.

```text
game-data/
│
├── races/
├── classes/
├── abilities/
├── skills/
├── items/
├── quests/
├── npcs/
├── enemies/
├── locations/
├── evolutions/
└── power-systems/
```

This allows designers to add content without rewriting core engine logic.

---

# 60. Data-Driven Game Design

For example:

```json
{
    "id": "fireball",
    "name": "Fireball",
    "cost": {
        "mana": 20
    },
    "effects": [
        {
            "type": "damage",
            "element": "fire",
            "power": 50
        }
    ]
}
```

The combat engine interprets the definition.

---

# 61. Power System Architecture

World Seed's unusual power-system flexibility requires abstraction.

A Power System may define:

```text
Resources
Attributes
Skills
Abilities
Rules
Transformations
Limitations
Evolution
```

Examples:

```text
Magic
Qi
Chakra
Cursed Energy
Hamon
Spiritual Energy
Divine Power
```

The backend should treat these as configurable systems rather than embedding anime-specific mechanics directly into the combat engine.

---

# 62. Power System Example

```text
Power System:
Qi

Resource:
Qi

Primary Skills:
Qi Control
Qi Reinforcement

Techniques:
Iron Body
Qi Strike
Flash Step
```

Another:

```text
Power System:
Magic

Resource:
Mana

Primary Skills:
Mana Control
Spellcasting

Abilities:
Fireball
Barrier
Teleport
```

Both use the same underlying framework.

---

# 63. Knowledge System

World Seed should eventually track what a character knows.

```text
Knowledge
│
├── Creatures
├── Locations
├── Items
├── Magic
├── History
├── NPCs
├── Factions
└── Secrets
```

Knowledge can affect:

```text
Appraisal
Dialogue
Quest Solutions
Crafting
Combat
Exploration
Evolution
```

---

# 64. Discovery

Discoveries should generate events.

```text
Player enters location
        ↓
Discovery check
        ↓
New Location discovered
        ↓
Knowledge updated
        ↓
Map updated
        ↓
Quest may unlock
```

---

# 65. Economy

The backend must own all currency transactions.

```text
Purchase
    ↓
Validate Price
    ↓
Validate Funds
    ↓
Remove Currency
    ↓
Add Item
    ↓
Transaction Log
```

Never trust the client's reported balance.

---

# 66. Transaction Ledger

Important economic transactions should be logged.

```typescript
interface EconomyTransaction {
    id: string;

    actorId: string;

    type: string;

    amount: number;

    currency: string;

    source?: string;

    destination?: string;

    createdAt: Date;
}
```

This helps prevent and investigate duplication exploits.

---

# 67. Crafting

Crafting should use recipes.

```text
Recipe
    ↓
Requirements
    ↓
Materials
    ↓
Skill Check
    ↓
Output
```

Example:

```text
Iron Sword

Iron ×3
Wood ×1

Blacksmithing >= 5
```

---

# 68. Trading

Trading should be server-authoritative.

```text
Player A
   ↓
Trade Request
   ↓
Player B
   ↓
Both Confirm
   ↓
Server Validates
   ↓
Atomic Transaction
   ↓
Items Exchanged
```

---

# 69. Anti-Duplication

Inventory and currency operations must be atomic.

Never:

```text
Remove Item
    ↓
Network Request
    ↓
Add Item
```

without transactional protection.

Instead:

```text
BEGIN TRANSACTION

Validate
Remove
Add
Record

COMMIT
```

---

# 70. Authentication

Authentication should be separate from game identity.

```text
Authentication
    ↓
User
    ↓
Player
    ↓
Character
```

The backend should never accept:

```text
playerId
```

from the client as proof of ownership.

It should derive ownership from the authenticated session.

---

# 71. Authorization

Every protected action should verify:

```text
Who is making the request?
What resource are they accessing?
Do they own it?
Are they allowed to perform this action?
```

---

# 72. API Design

Initial REST endpoints may resemble:

```text
/api/auth
/api/players
/api/characters
/api/world
/api/inventory
/api/equipment
/api/quests
/api/abilities
/api/skills
/api/npcs
/api/dialogue
/api/combat
```

---

# 73. Character API

```text
GET    /characters
GET    /characters/:id
POST   /characters
PATCH  /characters/:id
```

Sensitive game-state mutations should use explicit commands rather than generic PATCH operations where possible.

---

# 74. Command API

Example:

```text
POST /characters/:id/actions/use-ability
```

Request:

```json
{
    "abilityId": "fireball",
    "targetId": "enemy-123"
}
```

Response:

```json
{
    "success": true,
    "events": []
}
```

The server decides what actually happened.

---

# 75. WebSocket Layer

Real-time gameplay should eventually use WebSockets.

Example:

```text
Client
  │
  │ use ability
  ▼
Server
  │
  ├── validate
  ├── simulate
  ├── update state
  └── broadcast
          │
          ▼
       Clients
```

---

# 76. Server Events

Example:

```text
combat.damage
combat.heal
combat.statusApplied
combat.statusRemoved
character.levelUp
quest.updated
inventory.changed
world.weatherChanged
npc.updated
```

---

# 77. Event Architecture

The backend should internally use domain events.

```text
AbilityUsed
     ↓
DamageApplied
     ↓
EnemyDefeated
     ↓
QuestProgressed
     ↓
QuestCompleted
     ↓
RewardGranted
     ↓
CharacterExperienceGained
```

This creates loose coupling between systems.

---

# 78. Event Bus

Conceptually:

```text
                    Event Bus
                       │
        ┌──────────────┼──────────────┐
        ▼              ▼              ▼
     Combat          Quest        Progression
        │              │              │
        ▼              ▼              ▼
    Inventory       Rewards       Evolution
```

---

# 79. Example Event Chain

Player defeats a boss.

```text
BossDefeated
    │
    ├── Combat System
    │
    ├── Quest System
    │
    ├── Achievement System
    │
    ├── Loot System
    │
    ├── Experience System
    │
    └── World Event System
```

No single system needs to know every other system exists.

---

# 80. Save System

Character saves should be transactional.

At minimum:

```text
Character
Inventory
Equipment
Progression
Quest State
Location
```

should remain consistent.

---

# 81. Checkpoints

The game may create checkpoints during major events.

```text
Dungeon Entry
Boss Defeat
Quest Completion
Major Evolution
World Event
```

This can assist with recovery from failures.

---

# 82. Error Handling

API errors should be structured.

```json
{
    "error": {
        "code": "INSUFFICIENT_MANA",
        "message": "Not enough mana to cast this ability."
    }
}
```

Do not expose internal stack traces to clients.

---

# 83. Validation

Use schema validation at boundaries.

```text
Network Request
      ↓
Schema Validation
      ↓
Authentication
      ↓
Authorization
      ↓
Game Rules
```

Validation should never be considered a replacement for game rules.

---

# 84. Logging

Backend logs should distinguish:

```text
INFO
WARN
ERROR
SECURITY
GAMEPLAY
ECONOMY
COMBAT
```

Example:

```text
[COMBAT]
player=123
ability=fireball
target=456
damage=84
```

---

# 85. Audit Logging

Important actions should be auditable:

```text
Currency Changes
Item Creation
Item Destruction
Character Evolution
Admin Commands
Trade
Quest Completion
Major World Changes
```

---

# 86. Testing Strategy

World Seed should heavily test the domain layer.

## Unit Tests

```text
Damage Calculation
Stat Calculation
Evolution Requirements
Ability Costs
Quest Progression
Inventory Rules
```

## Integration Tests

```text
Combat + Character
Combat + Quest
Quest + Rewards
Inventory + Equipment
Evolution + Progression
```

## End-to-End Tests

```text
Login
Create Character
Enter World
Fight Enemy
Receive XP
Loot Item
Equip Item
Complete Quest
```

---

# 87. Deterministic Testing

Random systems should support seeded randomness.

Instead of:

```typescript
Math.random()
```

use a controlled random generator.

This allows:

```text
Seed:
123456

Result:
Critical Hit
```

to be reproduced during testing.

---

# 88. Randomness

Randomness should exist inside game systems, not inside UI code.

Examples:

```text
Critical Hit
Loot
Enemy Spawn
Encounter
Weather
Crafting
Procedural Generation
```

---

# 89. Performance

The backend should distinguish between:

```text
Persistent Simulation
```

and:

```text
Active Simulation
```

Only actively relevant parts of the world should require high-frequency simulation.

---

# 90. World Sharding / Instancing

As World Seed grows, large-scale worlds may require:

```text
World Instance
Region Instance
Dungeon Instance
Combat Instance
```

This allows the server to distribute workload.

---

# 91. Multiplayer Architecture

Future multiplayer architecture:

```text
                    Gateway
                       │
                 Authentication
                       │
                Session Manager
                       │
          ┌────────────┼────────────┐
          ▼            ▼            ▼
      World Node    World Node    World Node
          │            │            │
        Region       Region       Region
```

Players can be moved between simulation instances.

---

# 92. Realtime Synchronization

The server should send state changes rather than continuously sending the entire world.

Bad:

```text
Send entire character every frame.
```

Better:

```text
character.positionChanged
character.resourceChanged
combat.damage
npc.moved
```

---

# 93. State Snapshots

Clients should periodically receive authoritative snapshots.

```text
Snapshot
+
Incremental Events
=
Client State
```

This helps recover from missed messages.

---

# 94. Reconnection

If a player disconnects:

```text
Disconnect
    ↓
Session preserved
    ↓
Character state retained
    ↓
Reconnect
    ↓
State synchronization
    ↓
Resume
```

The exact behavior during combat will depend on the game's rules.

---

# 95. Rate Limiting

Protect APIs from abuse.

Examples:

```text
Login
Character Creation
Chat
Trade
Ability Requests
Inventory Requests
```

Rate limits should be appropriate to the action.

---

# 96. Security

Never trust:

```text
Client HP
Client XP
Client Gold
Client Level
Client Inventory
Client Cooldown
Client Damage
Client Position
```

These are server-controlled values.

---

# 97. Cheat Prevention

Potential exploit categories:

```text
Speed Hacks
Damage Manipulation
Inventory Duplication
Currency Duplication
Cooldown Bypass
Teleportation
Quest Manipulation
Packet Replay
Client Modification
```

Server authority should eliminate most direct client-side manipulation.

---

# 98. Admin System

World Seed will eventually require administrative tools.

Admin capabilities may include:

```text
Inspect Character
Grant Item
Remove Item
Modify Quest
Teleport Character
Spawn Entity
Modify World
Trigger Event
Ban Account
View Logs
```

All administrative actions must be audited.

---

# 99. Content Versioning

Game definitions should be versioned.

```text
Ability:
fireball

Version:
3
```

This becomes important when abilities are changed after players already possess them.

---

# 100. Database Migrations

Schema changes must use migrations.

Never manually modify production databases.

```text
Schema Change
    ↓
Migration
    ↓
Test
    ↓
Deploy
```

---

# 101. Backup Strategy

Persistent data should have:

```text
Automated Backups
Point-in-Time Recovery
Migration Backups
Disaster Recovery
```

This becomes essential once real player data exists.

---

# 102. Development Environments

Use separate environments:

```text
Development
Testing
Staging
Production
```

Never connect local development directly to production data.

---

# 103. Local Development

The MacBook Air M2 development environment should be capable of running:

```text
Frontend
Backend
PostgreSQL
Redis
WebSocket Server
Test Runner
```

locally.

Docker can optionally be used to simplify infrastructure.

---

# 104. Backend Configuration

Environment variables should hold infrastructure configuration.

Example:

```text
DATABASE_URL
REDIS_URL
SESSION_SECRET
JWT_SECRET
PORT
NODE_ENV
```

Secrets must never be committed to Git.

---

# 105. Shared Types

The frontend and backend should share safe contracts.

```text
packages/shared/
```

Possible shared definitions:

```text
API Types
Event Types
Resource Types
Ability Types
Quest Types
Item Types
```

The shared package should contain **contracts**, not server-only logic.

---

# 106. Backend / Frontend Contract

Example:

```typescript
interface AbilityUseRequest {
    abilityId: string;
    targetId?: string;
}
```

Server response:

```typescript
interface AbilityUseResponse {
    success: boolean;

    events: GameEvent[];

    stateChanges?: StateChange[];
}
```

---

# 107. Backend State Ownership

A useful rule:

```text
Frontend:
"What does the player see?"

Backend:
"What is actually true?"
```

For example:

Frontend:

```text
Mana:
420 / 600
```

Backend:

```text
resource.current = 420
resource.maximum = 600
```

The frontend never owns the authoritative value.

---

# 108. Game Loop

The eventual real-time server loop may resemble:

```text
Receive Input
      ↓
Validate
      ↓
Update Simulation
      ↓
Resolve Events
      ↓
Update State
      ↓
Persist Important State
      ↓
Broadcast Events
      ↓
Repeat
```

The exact tick rate should be determined through profiling.

---

# 109. Simulation Ticks

Different systems may run at different frequencies.

```text
Combat:
High frequency

NPC AI:
Medium frequency

Weather:
Low frequency

World Economy:
Event-driven

Quest:
Event-driven
```

Do not run everything every tick.

---

# 110. NPC AI

NPC AI should eventually support:

```text
Idle
Schedule
Travel
Work
Socialize
Combat
Flee
Investigate
Quest
Sleep
React
```

NPC behavior should depend on world state.

---

# 111. NPC Schedules

Example:

```text
06:00
Wake

07:00
Travel to Work

08:00
Work

12:00
Lunch

13:00
Work

18:00
Return Home

22:00
Sleep
```

This should be data-driven.

---

# 112. Faction System

Factions should influence:

```text
NPC Relationships
Quest Availability
Enemy Status
Shop Access
Travel
Reputation
Dialogue
```

---

# 113. Reputation

```typescript
interface Reputation {
    characterId: string;

    factionId: string;

    value: number;
}
```

Reputation may unlock:

```text
Ranks
Quests
Items
Locations
Dialogue
Classes
Evolutions
```

---

# 114. Achievement System

Achievements should listen to events.

```text
EnemyDefeated
    ↓
Achievement System
    ↓
Check Conditions
    ↓
Unlock Achievement
```

This avoids hard-coding achievement logic into combat.

---

# 115. Titles

Titles can be derived from achievements.

```text
"The Wolf Slayer"
"Arcane Adept"
"Dragon Friend"
"World Walker"
```

Titles may provide:

```text
Cosmetic Display
Stat Bonuses
Dialogue
NPC Reactions
Requirements
```

---

# 116. Progression Architecture

Character progression should be event-driven.

```text
Action
 ↓
Experience
 ↓
Skill
 ↓
Level
 ↓
Stat Change
 ↓
Ability Unlock
 ↓
Evolution Requirement
```

---

# 117. Character Evolution Pipeline

```text
Character meets requirements
            ↓
Evolution Candidate generated
            ↓
Player chooses
            ↓
Server validates
            ↓
Evolution transaction
            ↓
Character state updated
            ↓
Abilities updated
            ↓
Stats recalculated
            ↓
Event emitted
```

---

# 118. Recalculation

Whenever major character state changes:

```text
Race
Class
Equipment
Buff
Evolution
Skill
```

the backend should recalculate derived statistics.

Avoid permanently duplicating derived values unless required for performance.

---

# 119. Offline Progression

If World Seed eventually supports offline systems, those should be explicitly simulated.

Examples:

```text
NPC production
Resource generation
Research
Crafting
Training
World events
```

The server can calculate elapsed time rather than simulating every second.

---

# 120. Backend Observability

Production systems should track:

```text
Request Latency
Database Latency
WebSocket Connections
Combat Sessions
Active Players
Error Rates
Memory Usage
CPU Usage
Event Processing
```

---

# 121. Metrics

Useful metrics include:

```text
Average Combat Duration
Average Quest Completion Time
Average API Latency
Items Created
Items Destroyed
Currency Created
Currency Destroyed
Character Evolutions
Ability Usage
Server Tick Time
```

---

# 122. Logging Philosophy

Logs should answer:

```text
What happened?
When did it happen?
To whom?
Why?
What state changed?
```

This is especially important for debugging player reports.

---

# 123. Backend Development Phases

## Phase 1 — Foundation

Build:

```text
Node.js
TypeScript
PostgreSQL
Prisma
API
Authentication
User
Player
Character
```

---

## Phase 2 — Character

Implement:

```text
Attributes
Resources
Race
Class
Level
XP
Skills
Abilities
```

---

## Phase 3 — Items

Implement:

```text
Item Definitions
Item Instances
Inventory
Equipment
Consumables
```

---

## Phase 4 — World

Implement:

```text
World
Regions
Locations
Coordinates
NPCs
Creatures
World Time
```

---

## Phase 5 — Quests

Implement:

```text
Quest Definitions
Objectives
Quest State
Dialogue
Rewards
```

---

## Phase 6 — Combat

Implement:

```text
Combat Sessions
Targeting
Abilities
Damage
Resources
Status Effects
Cooldowns
Victory
Defeat
```

---

## Phase 7 — Progression

Implement:

```text
Skill XP
Class Progression
Race Evolution
Achievements
Titles
Power Systems
```

---

## Phase 8 — Multiplayer

Implement:

```text
WebSockets
Sessions
Presence
Party
Synchronization
Trading
```

---

## Phase 9 — Persistent World

Implement:

```text
NPC Schedules
World Events
Economy
Factions
Reputation
Dynamic World State
```

---

# 124. Minimum Viable Backend

The first playable backend should **not** attempt to implement the entire MMORPG.

The first vertical slice should be:

```text
User
 ↓
Player
 ↓
Character
 ↓
Enter World
 ↓
Find Enemy
 ↓
Combat
 ↓
Defeat Enemy
 ↓
Gain XP
 ↓
Receive Loot
 ↓
Update Inventory
 ↓
Save Character
```

This provides the foundation for nearly everything else.

---

# 125. First Vertical Slice

The recommended first playable scenario:

```text
CREATE CHARACTER
       ↓
CHOOSE RACE
       ↓
CHOOSE CLASS
       ↓
ENTER STARTING AREA
       ↓
MEET NPC
       ↓
ACCEPT QUEST
       ↓
FIGHT ENEMY
       ↓
USE ABILITY
       ↓
TAKE DAMAGE
       ↓
DEFEAT ENEMY
       ↓
GAIN XP
       ↓
LOOT ITEM
       ↓
EQUIP ITEM
       ↓
COMPLETE QUEST
       ↓
RECEIVE REWARD
       ↓
LEVEL UP
```

If this works, World Seed has the beginning of an actual RPG rather than merely a collection of screens.

---

# 126. Architectural North Star

The backend should ultimately resemble:

```text
                         WORLD SEED
                             │
                 ┌───────────┴───────────┐
                 │      GAME ENGINE      │
                 └───────────┬───────────┘
                             │
       ┌─────────────┬───────┼───────┬─────────────┐
       ▼             ▼       ▼       ▼             ▼
   CHARACTER      WORLD    COMBAT  PROGRESSION   SOCIAL
       │             │       │       │             │
       ▼             ▼       ▼       ▼             ▼
    Skills         NPCs    Damage   Classes      Party
    Classes        AI      Abilities Evolution   Guilds
    Races          Time    Status   Skills       Trade
    Equipment      Events  Effects  Knowledge    Chat
       │             │       │       │             │
       └─────────────┴───────┼───────┴─────────────┘
                             ▼
                       DOMAIN EVENTS
                             │
                             ▼
                       PERSISTENCE
                             │
                  ┌──────────┴──────────┐
                  ▼                     ▼
              PostgreSQL              Cache
                  │
                  ▼
              WORLD STATE
```

---

# 127. Final Backend Principle

World Seed should be built so that adding a new gameplay system does **not** require rewriting the entire backend.

The ideal architecture allows:

```text
New Race
       ↓
Data

New Class
       ↓
Data

New Ability
       ↓
Data

New Skill
       ↓
Data

New Quest
       ↓
Data

New NPC
       ↓
Data

New Power System
       ↓
Configuration + Rules
```

rather than:

```text
New Feature
    ↓
Rewrite Combat
    ↓
Rewrite Character
    ↓
Rewrite Database
    ↓
Rewrite Frontend
```

The backend should therefore be **modular, data-driven, event-oriented, server-authoritative, and simulation-first**.

The frontend should be able to change dramatically without changing the underlying game rules.

That separation is what will allow World Seed to begin as a relatively small RPG prototype and eventually grow toward the larger persistent-world MMORPG architecture envisioned for the project.
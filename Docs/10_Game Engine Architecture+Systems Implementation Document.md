# WORLD SEED

## Game Engine Architecture & Systems Implementation Document

**Project:** World Seed  
**Document:** Game Engine Architecture & Systems Implementation  
**Version:** 1.0  
**Status:** Core Architecture Blueprint  
**Primary Language:** TypeScript  
**Runtime:** Node.js  
**Database:** Prisma  
**Content:** JSON + Zod  
**Frontend:** React + TypeScript  
**Architecture:** Server-Authoritative, Data-Driven, Modular

---

# 1. Purpose

The World Seed Game Engine is the collection of runtime systems responsible for transforming:

```text
CONTENT
+
PLAYER STATE
+
WORLD STATE
+
PLAYER ACTIONS
```

into:

```text
GAME RESULTS
```

The engine is responsible for:

- Character creation
    
- Attributes and statistics
    
- Character progression
    
- Classes
    
- Races
    
- Evolution
    
- Skills
    
- Abilities
    
- Status effects
    
- Inventory
    
- Equipment
    
- Items
    
- Combat
    
- Quests
    
- Objectives
    
- Dialogue
    
- NPC behavior
    
- World simulation
    
- Events
    
- Loot
    
- Rewards
    
- Economy
    
- Permissions
    
- Persistence
    

The engine should **not** contain the actual definitions for most game content.

Instead:

```text
Content → describes what exists

Engine → describes how it behaves
```

---

# 2. Core Philosophy

World Seed should be built as a **data-driven simulation engine**.

The desired relationship is:

```text
┌─────────────────────┐
│       CONTENT       │
│                     │
│ Races               │
│ Classes             │
│ Abilities           │
│ Items               │
│ Quests              │
│ NPCs                │
│ Locations           │
└──────────┬──────────┘
           │
           ▼
┌─────────────────────┐
│     GAME ENGINE     │
│                     │
│ Rules + Systems     │
└──────────┬──────────┘
           │
           ▼
┌─────────────────────┐
│     GAME STATE      │
│                     │
│ Characters          │
│ Combat              │
│ Quests              │
│ Inventory           │
│ World               │
└──────────┬──────────┘
           │
           ▼
┌─────────────────────┐
│      DATABASE       │
└─────────────────────┘
```

---

# 3. Engine Design Principles

## Principle 1 — Server Authority

The server determines whether an action is valid.

The client requests:

```text
"Use Fireball."
```

The server decides:

```text
Can the character use Fireball?
Is the target valid?
Does the character have enough Mana?
Is the ability on cooldown?
What damage occurs?
What effects occur?
```

The client never determines authoritative results.

---

# 4. Principle 2 — Systems Over Scripts

Avoid creating individual code paths such as:

```text
fireball.ts
heal.ts
sword.ts
goblin.ts
```

when generic systems can handle them.

Instead:

```text
Ability Engine
Effect Engine
Item Engine
AI Engine
```

interpret definitions.

---

# 5. Principle 3 — Deterministic Results

Given identical:

```text
Game State
+
Action
+
Random Seed
```

the engine should produce the same result.

This is important for:

- debugging
    
- combat logs
    
- testing
    
- replays
    
- simulations
    
- anti-cheat
    
- multiplayer consistency
    

---

# 6. Principle 4 — Explicit State Changes

Systems should produce explicit state changes.

Example:

```text
Fireball
 ↓
DamageEffect
 ↓
HP - 137
```

Rather than silently changing a character object from anywhere in the code.

---

# 7. Principle 5 — Event Driven

Important game actions should produce events.

Example:

```text
AbilityUsed
DamageDealt
EnemyDefeated
ItemObtained
QuestCompleted
CharacterLeveledUp
RaceEvolved
```

Other systems can react to these events.

---

# 8. Principle 6 — Transactional Actions

Important operations should be atomic.

Example:

```text
Buy Sword
```

must not result in:

```text
Gold removed
Sword not created
```

or:

```text
Sword created
Gold not removed
```

The operation should succeed completely or fail completely.

---

# 9. High-Level Architecture

```text
                       CLIENT
                         │
                         ▼
                  API / WebSocket
                         │
                         ▼
                ┌─────────────────┐
                │  Command Layer  │
                └────────┬────────┘
                         │
                         ▼
                ┌─────────────────┐
                │  Game Services  │
                └────────┬────────┘
                         │
          ┌──────────────┼───────────────┐
          │              │               │
          ▼              ▼               ▼
     Character       Combat          World
      Engine         Engine          Engine
          │              │               │
          ├──────────────┼───────────────┤
          │              │               │
          ▼              ▼               ▼
       Quest          Ability         Inventory
       Engine          Engine           Engine
          │              │               │
          └──────────────┼───────────────┘
                         ▼
                  Event / Effect Bus
                         │
                         ▼
                    Persistence
                         │
                         ▼
                       Prisma
```

---

# 10. Engine Package Structure

Recommended:

```text
packages/game-engine/
│
├── src/
│   ├── core/
│   ├── events/
│   ├── commands/
│   ├── state/
│   │
│   ├── character/
│   ├── progression/
│   ├── attributes/
│   ├── skills/
│   ├── abilities/
│   ├── effects/
│   ├── combat/
│   ├── inventory/
│   ├── equipment/
│   ├── items/
│   ├── quests/
│   ├── dialogue/
│   ├── npc/
│   ├── ai/
│   ├── world/
│   ├── economy/
│   ├── loot/
│   └── simulation/
│
├── tests/
└── index.ts
```

---

# 11. Core Engine

The core engine provides infrastructure used by every system.

```text
Core
├── GameContext
├── Clock
├── Random
├── EventBus
├── CommandBus
├── StateManager
├── ContentRegistry
├── Logger
└── TransactionManager
```

---

# 12. Game Context

Every engine operation should have access to a controlled context.

```ts
interface GameContext {
  actorId?: string;

  worldId: string;

  timestamp: number;

  content: ContentRegistry;

  events: EventBus;

  random: RandomService;

  logger: GameLogger;
}
```

---

# 13. Game Commands

Commands represent player or system requests.

Examples:

```text
CreateCharacter
MoveCharacter
UseAbility
EquipItem
UnequipItem
UseItem
AcceptQuest
CompleteQuest
TalkToNPC
AttackTarget
PurchaseItem
SellItem
CraftItem
Rest
```

---

# 14. Command Structure

```ts
interface GameCommand<TPayload = unknown> {
  type: string;

  actorId: string;

  payload: TPayload;

  requestId: string;
}
```

Example:

```ts
{
  type: "USE_ABILITY",

  actorId: "character_123",

  payload: {
    abilityId: "fireball",
    targetId: "slime_42"
  },

  requestId: "req_abc"
}
```

---

# 15. Command Processing

```text
Client
 ↓
Command
 ↓
Authentication
 ↓
Validation
 ↓
Permission Check
 ↓
Game Rule Check
 ↓
Execute
 ↓
Generate Events
 ↓
Persist
 ↓
Response
```

---

# 16. Commands vs Events

Commands:

> "I want to do this."

Events:

> "This happened."

Example:

```text
COMMAND
UseAbility

        ↓

EVENTS
AbilityUsed
ManaConsumed
DamageDealt
StatusApplied
```

---

# 17. Event Bus

The Event Bus allows systems to communicate without becoming tightly coupled.

Example:

```text
EnemyDefeated
      │
      ├── Quest Engine
      │
      ├── Achievement Engine
      │
      ├── Experience Engine
      │
      ├── Loot Engine
      │
      └── Statistics Engine
```

---

# 18. Event Structure

```ts
interface GameEvent<T = unknown> {
  id: string;

  type: string;

  timestamp: number;

  worldId: string;

  actorId?: string;

  payload: T;
}
```

---

# 19. Core Event Types

```text
CharacterCreated
CharacterDeleted
CharacterMoved

ExperienceGained
LevelUp
SkillLearned
AbilityUnlocked
EvolutionTriggered

AbilityUsed
DamageDealt
HealingApplied
StatusApplied
StatusRemoved

ItemObtained
ItemConsumed
ItemEquipped
ItemUnequipped

QuestAccepted
ObjectiveProgressed
QuestCompleted
QuestFailed

DialogueStarted
DialogueChoiceMade
DialogueCompleted

NPCSpawned
NPCDefeated

WorldEventStarted
WorldEventCompleted
```

---

# 20. Character Engine

The Character Engine manages the actual player character state.

Responsibilities:

```text
Identity
Race
Class
Level
Experience
Attributes
Stats
Skills
Abilities
Titles
Traits
Evolution
Status
Resources
```

---

# 21. Character State

Conceptually:

```ts
interface CharacterState {
  id: string;

  name: string;

  raceId: string;

  classId?: string;

  level: number;

  experience: number;

  attributes: AttributeState;

  stats: StatState;

  skills: SkillState[];

  abilities: AbilityState[];

  statuses: StatusInstance[];

  titles: string[];

  resources: ResourceState;
}
```

---

# 22. Attribute Engine

Attributes represent fundamental character capabilities.

Potential attributes:

```text
Strength
Dexterity
Constitution
Intelligence
Wisdom
Charisma
Willpower
Perception
Luck
```

World Seed should allow the actual attribute list to be content-driven.

---

# 23. Attribute Calculation

Attributes may originate from:

```text
Base Character
+
Race
+
Class
+
Equipment
+
Traits
+
Titles
+
Buffs
+
Temporary Effects
```

Example:

```text
Strength
=
Base
+
Race Modifier
+
Class Modifier
+
Equipment
+
Buff
```

---

# 24. Stat Engine

Stats represent derived or resource-based values.

Examples:

```text
HP
Mana
Stamina
Attack
Defense
Magic Power
Magic Resistance
Speed
Critical Chance
Critical Damage
Accuracy
Evasion
```

---

# 25. Stat Pipeline

```text
Base Value
 ↓
Attribute Scaling
 ↓
Race Modifiers
 ↓
Class Modifiers
 ↓
Equipment
 ↓
Skills
 ↓
Traits
 ↓
Buffs/Debuffs
 ↓
Final Stat
```

---

# 26. Derived Stat Example

```text
Max HP =
Base HP
+
Constitution × HP Scaling
+
Race Modifier
+
Equipment
+
Effects
```

The exact formulas should be configurable rather than scattered throughout UI code.

---

# 27. Resource Engine

Resources include:

```text
HP
Mana
Stamina
Energy
Qi
Chakra
Rage
Soul Power
```

World Seed should support multiple power systems.

A character might have:

```text
Mana
+
Qi
```

simultaneously.

---

# 28. Power System Engine

The Power System Engine defines how supernatural resources work.

Potential systems:

```text
Magic
Mana
Qi
Chakra
Cursed Energy
Hamon
Chi
Spiritual Energy
Divine Power
```

Each system can define:

```text
Resource
Generation
Consumption
Scaling
Regeneration
Abilities
Restrictions
```

---

# 29. Class Engine

Classes provide progression frameworks.

Examples:

```text
Warrior
Mage
Ranger
Monk
Sorcerer
Rogue
```

Classes should be content definitions.

The engine determines:

```text
Class Requirements
Class Levels
Class Skills
Class Abilities
Class Evolution
```

---

# 30. Multi-Classing

The engine should support:

```text
Primary Class
Secondary Class
Class Levels
Class Mastery
Class Evolution
```

Example:

```text
Mage 20
+
Warrior 10
```

could result in:

```text
Spellblade
```

if the content defines that evolution.

---

# 31. Race Engine

Race determines:

```text
Base traits
Physical characteristics
Innate abilities
Evolution paths
Environmental adaptation
Lifespan
Potential
```

Race should not determine every aspect of a character.

---

# 32. Race Evolution

Evolution is requirement-driven.

Example:

```text
Human
 ↓
Requirements
 ↓
Enlightened Human
 ↓
Requirements
 ↓
Saint
 ↓
Requirements
 ↓
Divine Human
```

The engine evaluates requirements.

Content defines what those requirements are.

---

# 33. Evolution Engine

General architecture:

```ts
interface EvolutionEngine {
  getAvailableEvolutions(
    characterId: string
  ): EvolutionDefinition[];

  canEvolve(
    characterId: string,
    evolutionId: string
  ): RequirementResult;

  evolve(
    characterId: string,
    evolutionId: string
  ): EvolutionResult;
}
```

---

# 34. Requirement Engine

Requirements should be generic.

Examples:

```text
Level >= 20
Strength >= 50
Quest Completed
Ability Learned
Achievement Earned
Item Possessed
Location Visited
Faction Reputation >= 50
Enemy Defeated
Skill Mastery >= 100
```

---

# 35. Requirement Interface

```ts
interface Requirement {
  type: string;

  evaluate(
    context: RequirementContext
  ): RequirementResult;
}
```

---

# 36. Effect Engine

Effects are reusable operations.

Examples:

```text
Damage
Heal
ModifyStat
ApplyStatus
RemoveStatus
Teleport
GiveItem
RemoveItem
GiveExperience
UnlockAbility
AdvanceQuest
ChangeFactionReputation
```

---

# 37. Effect Pipeline

An ability may be:

```text
Fireball
 ↓
Consume Mana
 ↓
Calculate Damage
 ↓
Deal Damage
 ↓
Apply Burning
 ↓
Generate Combat Event
```

---

# 38. Effect Interface

```ts
interface GameEffect {
  type: string;

  execute(
    context: EffectContext
  ): EffectResult;
}
```

---

# 39. Ability Engine

The Ability Engine handles:

```text
Ability Availability
Requirements
Costs
Cooldowns
Targeting
Range
Execution
Effects
Interruptions
Scaling
```

---

# 40. Ability Definition

Conceptually:

```text
Ability
├── Identity
├── Requirements
├── Costs
├── Cooldown
├── Targeting
├── Effects
├── Scaling
└── Metadata
```

---

# 41. Ability Execution

```text
Use Ability
 ↓
Find Definition
 ↓
Check Character
 ↓
Check Requirements
 ↓
Check Cooldown
 ↓
Check Resources
 ↓
Resolve Targets
 ↓
Calculate Effects
 ↓
Apply Effects
 ↓
Generate Events
```

---

# 42. Status Effect Engine

Status effects include:

```text
Burning
Poisoned
Frozen
Stunned
Silenced
Bleeding
Regeneration
Strengthened
Weakened
Invisible
```

Each effect should support:

```text
Duration
Stacks
Intensity
Source
Target
Tick Behavior
Expiration
```

---

# 43. Status Stacking

Definitions determine whether statuses:

```text
Stack
Refresh
Replace
Ignore
```

Example:

```text
Poison × 3
```

could become:

```text
3 stacks
```

rather than three separate status instances.

---

# 44. Combat Engine

Combat is a major subsystem.

Responsibilities:

```text
Combat State
Turn/Action Flow
Target Validation
Attack Resolution
Damage
Defense
Critical Hits
Status Effects
Death
Victory
Rewards
```

---

# 45. Combat Model

The initial architecture should support:

```text
Turn-Based
```

while keeping enough abstraction to potentially support:

```text
Real-Time
Hybrid
```

later.

---

# 46. Combat State

```ts
interface CombatState {
  id: string;

  participants: CombatParticipant[];

  turnNumber: number;

  activeParticipantId: string;

  phase: CombatPhase;

  log: CombatEvent[];

  result?: CombatResult;
}
```

---

# 47. Combat Phases

```text
INITIALIZATION
 ↓
TURN_START
 ↓
ACTION_SELECTION
 ↓
ACTION_RESOLUTION
 ↓
EFFECT_RESOLUTION
 ↓
TURN_END
 ↓
CHECK_END
 ↓
NEXT_TURN
```

---

# 48. Combat Actions

Examples:

```text
Attack
Ability
Item
Defend
Flee
Pass
Interact
```

---

# 49. Damage Calculation

Damage should be modular.

```text
Base Damage
 ↓
Power Scaling
 ↓
Attack Stat
 ↓
Defense
 ↓
Resistance
 ↓
Critical
 ↓
Modifiers
 ↓
Final Damage
```

---

# 50. Damage Types

Content should define damage types.

Examples:

```text
Physical
Slash
Pierce
Blunt

Fire
Water
Earth
Wind
Lightning
Ice

Light
Dark
Holy
Void
Soul
Psychic
```

The engine should not assume only one damage model.

---

# 51. Resistance System

A target may have:

```text
Fire Resistance +50%
Ice Resistance -25%
Physical Resistance +10%
```

The engine resolves these generically.

---

# 52. Critical Hit System

Critical calculation should consider:

```text
Attacker Critical Chance
Target Defense
Ability Modifiers
Equipment
Traits
Status Effects
Random Seed
```

---

# 53. Death

Death should produce:

```text
CharacterDefeated
```

or:

```text
NPCDefeated
```

The Death Handler then determines:

```text
Respawn
Loot
Experience
Quest Progress
Penalties
World Consequences
```

---

# 54. Inventory Engine

Inventory manages item ownership.

Responsibilities:

```text
Add Item
Remove Item
Consume Item
Move Item
Stack Items
Split Stack
Sort
Capacity
Weight
```

---

# 55. Inventory Model

```text
Inventory
├── Item Instance
├── Quantity
├── Slot
├── Durability
├── Custom Data
└── Ownership
```

---

# 56. Item Definition vs Item Instance

Critical distinction:

```text
ITEM DEFINITION
Iron Sword

ITEM INSTANCE
Urth's Iron Sword
Durability: 71%
Enhancement: +3
Soulbound: true
```

The definition describes what an item is.

The instance describes the player's particular copy.

---

# 57. Equipment Engine

Equipment manages:

```text
Weapon
Armor
Accessories
Offhand
Special Slots
```

Equipment should modify character state through the Stat Engine.

---

# 58. Equipment Flow

```text
Equip Sword
 ↓
Validate Slot
 ↓
Validate Requirements
 ↓
Remove from Inventory
 ↓
Add to Equipment
 ↓
Recalculate Stats
 ↓
Generate Event
```

---

# 59. Item Effects

Items can use the Effect Engine.

Example:

```text
Healing Potion
 ↓
Consume
 ↓
Heal 100 HP
 ↓
Item Quantity -1
```

---

# 60. Quest Engine

The Quest Engine manages:

```text
Quest Availability
Requirements
Acceptance
Objectives
Progress
Completion
Failure
Rewards
```

---

# 61. Quest Lifecycle

```text
LOCKED
 ↓
AVAILABLE
 ↓
ACCEPTED
 ↓
IN_PROGRESS
 ↓
COMPLETED
```

Alternative:

```text
IN_PROGRESS
 ↓
FAILED
```

---

# 62. Objective Engine

Objective types should be modular.

Examples:

```text
Kill
Collect
Talk
Travel
Deliver
Craft
Discover
Survive
Reach Level
Learn Ability
Equip Item
Complete Quest
```

---

# 63. Objective Progress

Example:

```text
Kill 10 Slimes

Progress:
7 / 10
```

The Event Bus can update this:

```text
SlimeDefeated
 ↓
Quest Engine
 ↓
Objective Progress +1
```

---

# 64. Quest Rewards

Rewards should use a generic reward system.

Possible rewards:

```text
Experience
Gold
Items
Abilities
Skills
Titles
Reputation
Attributes
Unlocks
```

---

# 65. Dialogue Engine

Dialogue manages:

```text
Dialogue Trees
Conditions
Choices
Consequences
NPC State
Quest Integration
```

---

# 66. Dialogue Model

```text
Dialogue
 ↓
Node
 ↓
Text
 ↓
Choices
 ↓
Conditions
 ↓
Next Node
```

---

# 67. Dialogue Conditions

Can reference the Requirement Engine.

Examples:

```text
Quest Completed
Level >= 10
Faction Reputation >= 50
Has Item
Race == Fairy
Class == Mage
Ability Learned
```

---

# 68. Dialogue Consequences

Dialogue choices may trigger:

```text
Give Item
Remove Item
Start Quest
Complete Objective
Change Reputation
Unlock Location
Start Combat
Change NPC State
```

These should use the existing Effect Engine.

---

# 69. NPC Engine

NPCs consist of:

```text
Definition
+
Runtime State
+
AI
+
Dialogue
+
Faction
+
Location
```

---

# 70. NPC Runtime State

```ts
interface NPCState {
  id: string;

  definitionId: string;

  locationId: string;

  health: number;

  disposition: number;

  factionId?: string;

  currentActivity?: string;

  flags: Record<string, boolean>;
}
```

---

# 71. AI Engine

The AI engine determines NPC behavior.

Architecture:

```text
Perception
 ↓
Decision
 ↓
Action
 ↓
Effect
```

---

# 72. AI Perception

NPCs may perceive:

```text
Characters
Enemies
Allies
Items
Locations
Sounds
Events
Threats
```

---

# 73. AI Decision

Potential behavior priorities:

```text
Flee
Attack
Defend
Patrol
Talk
Trade
Work
Follow
Investigate
Sleep
```

---

# 74. AI Actions

Actions should use the same command/effect infrastructure.

Example:

```text
NPC AI
 ↓
Attack Player
 ↓
Combat Command
 ↓
Combat Engine
```

NPCs should not have an entirely separate combat system.

---

# 75. Faction Engine

Factions track relationships.

Examples:

```text
Kingdom
Guild
Church
Mage Association
Monster Tribe
Adventurer Guild
```

Relations:

```text
Friendly
Neutral
Hostile
Allied
At War
```

---

# 76. Reputation

Reputation may be:

```text
-100 → +100
```

or another content-defined range.

Events can modify reputation.

Example:

```text
Complete Guild Quest
 ↓
Guild Reputation +10
```

---

# 77. World Engine

The World Engine manages the persistent game world.

Responsibilities:

```text
World Time
Locations
Regions
NPCs
Weather
World Events
Factions
Spawn State
Environmental State
```

---

# 78. World State

```ts
interface WorldState {
  worldId: string;

  currentTime: number;

  regions: RegionState[];

  activeEvents: WorldEventState[];

  weather: WeatherState;

  globalFlags: Record<string, unknown>;
}
```

---

# 79. World Time

World time should be simulated independently of real-world time.

Example:

```text
World Day
World Hour
World Minute
Season
Year
```

This enables:

```text
Day/Night
NPC Schedules
Farming
Events
Respawns
Weather
```

---

# 80. Time Service

```ts
interface GameClock {
  now(): number;

  getDate(): GameDate;

  advance(
    amount: number
  ): void;
}
```

---

# 81. Location Engine

Locations can represent:

```text
World
Continent
Region
Country
City
Town
Village
Dungeon
Building
Room
```

---

# 82. Location Hierarchy

```text
World
 └── Continent
      └── Region
           └── Kingdom
                └── City
                     └── District
                          └── Building
                               └── Room
```

---

# 83. Movement Engine

Movement:

```text
Current Location
 ↓
Destination
 ↓
Check Connectivity
 ↓
Check Requirements
 ↓
Calculate Travel Time
 ↓
Move Character
 ↓
Trigger Events
```

---

# 84. Travel

Travel may depend on:

```text
Distance
Movement Speed
Terrain
Mount
Vehicle
Weather
Encumbrance
Abilities
```

---

# 85. World Events

World Events are large-scale state changes.

Examples:

```text
Dragon Attack
War
Festival
Dungeon Opening
Meteor
Plague
Monster Migration
Divine Event
```

---

# 86. World Event Lifecycle

```text
SCHEDULED
 ↓
ACTIVE
 ↓
COMPLETED
```

or:

```text
ACTIVE
 ↓
FAILED
```

---

# 87. Loot Engine

Loot should be data-driven.

Example:

```text
Enemy
 ↓
Loot Table
 ↓
Roll
 ↓
Item Instance
 ↓
Inventory
```

---

# 88. Loot Tables

A loot table can contain:

```text
Item
Chance
Quantity
Conditions
Nested Tables
```

---

# 89. Economy Engine

The Economy Engine manages:

```text
Currencies
Prices
Trading
Vendors
Market State
Transactions
```

---

# 90. Currency

World Seed should support multiple currencies.

Example:

```text
Gold
Silver
Copper
Guild Tokens
Divine Coins
```

Currency definitions should be content-driven.

---

# 91. Vendor Engine

NPC vendors use:

```text
Vendor Definition
+
Inventory
+
Pricing Rules
```

Pricing can depend on:

```text
Base Price
Supply
Demand
Reputation
Faction
Charisma
Market State
```

---

# 92. Crafting Engine

The engine should eventually support:

```text
Recipes
Materials
Requirements
Crafting Time
Skill Requirements
Quality
Critical Crafting
```

---

# 93. Achievement Engine

Achievements listen to events.

Example:

```text
100 Monsters Defeated
```

The system observes:

```text
EnemyDefeated
```

and updates progress.

---

# 94. Title Engine

Titles can be earned through:

```text
Achievements
Quests
Evolution
Reputation
Exploration
Combat
World Events
```

Titles can modify:

```text
Stats
Reputation
Dialogue
Appearance
Permissions
```

---

# 95. Skill Engine

Skills represent learned capabilities.

Examples:

```text
Swordsmanship
Alchemy
Mining
Cooking
Archery
Fire Magic
```

Skill progression may use:

```text
Experience
Usage
Training
Teachers
Books
Achievements
```

---

# 96. Skill Mastery

Example:

```text
Swordsmanship
Level 1
 ↓
Level 2
 ↓
...
 ↓
Master
 ↓
Grandmaster
```

Mastery can unlock abilities.

---

# 97. Character Progression Engine

The progression engine combines:

```text
Experience
Levels
Skills
Classes
Abilities
Traits
Evolution
Titles
Achievements
```

It should coordinate these systems without owning every calculation.

---

# 98. Experience

Experience can originate from:

```text
Combat
Quests
Exploration
Crafting
Training
Achievements
Discovery
```

---

# 99. Leveling

```text
Experience
 ↓
Check Threshold
 ↓
Level Up
 ↓
Apply Growth
 ↓
Unlock Content
 ↓
Generate LevelUp Event
```

---

# 100. Event-Driven Progression

Example:

```text
EnemyDefeated
       │
       ├── Experience Engine
       │
       ├── Quest Engine
       │
       ├── Achievement Engine
       │
       └── Loot Engine
```

This prevents the Combat Engine from needing direct knowledge of every progression system.

---

# 101. Save / Persistence Engine

The Persistence Engine converts runtime state into database state.

```text
Runtime State
 ↓
State Diff
 ↓
Transaction
 ↓
Prisma
```

---

# 102. Persistence Strategy

Do not save every internal operation individually.

Instead:

```text
Command
 ↓
Resolve Action
 ↓
Generate Events
 ↓
Apply State Changes
 ↓
Persist Transaction
```

---

# 103. Database Transactions

Important state changes should use Prisma transactions.

Example:

```ts
await prisma.$transaction(async tx => {
  // update character

  // update inventory

  // update quest progress

  // create event
});
```

---

# 104. Optimistic vs Pessimistic State

For early World Seed:

**Prefer server-authoritative serialized operations for a character.**

This reduces race conditions such as:

```text
Two requests
 ↓
Both spend same Mana
```

---

# 105. Character Command Queue

Potential architecture:

```text
Character 123
 ↓
Command Queue
 ↓
Action 1
 ↓
Action 2
 ↓
Action 3
```

Commands execute in controlled order.

---

# 106. Concurrency

The engine must protect:

```text
Inventory
Currency
Combat
Quest Rewards
Trading
Character Evolution
```

against duplicate requests.

Use:

```text
Request IDs
Transactions
Locks/version checks
Idempotency
```

---

# 107. Idempotency

Every command should have a unique request ID.

If:

```text
request_123
```

is received twice:

```text
First → Execute
Second → Return previous result
```

rather than:

```text
Give Sword
Give Sword
```

---

# 108. Random Number Generation

Randomness must be controlled.

Use:

```ts
interface RandomService {
  next(): number;

  integer(
    min: number,
    max: number
  ): number;
}
```

---

# 109. Seeded Randomness

Combat simulations should support:

```ts
const random =
  new SeededRandom(seed);
```

This allows reproducibility.

---

# 110. Testing Strategy

Every engine system should have:

```text
Unit Tests
Integration Tests
Simulation Tests
```

where appropriate.

---

# 111. Unit Tests

Test individual systems.

Example:

```text
DamageCalculator
RequirementEvaluator
InventoryStacker
ExperienceCalculator
```

---

# 112. Integration Tests

Example:

```text
Use Fireball
 ↓
Mana decreases
 ↓
Damage occurs
 ↓
Burn applied
 ↓
Combat log generated
```

---

# 113. Simulation Tests

Run large numbers of scenarios.

Example:

```text
1000 combats

Mage vs Goblin

Average:
Damage
Turns
Mana usage
Win rate
```

---

# 114. Engine Error Types

Use structured errors.

```ts
class GameError extends Error {
  code: string;

  details?: unknown;
}
```

Examples:

```text
INSUFFICIENT_MANA
ABILITY_ON_COOLDOWN
INVALID_TARGET
ITEM_NOT_FOUND
QUEST_NOT_AVAILABLE
REQUIREMENT_NOT_MET
INVALID_LOCATION
```

---

# 115. Frontend Communication

The frontend should never directly manipulate engine state.

Instead:

```text
UI
 ↓
API Command
 ↓
Game Engine
 ↓
Result
 ↓
UI Update
```

---

# 116. Example Frontend Request

```json
{
  "type": "USE_ABILITY",

  "payload": {
    "abilityId": "fireball",
    "targetId": "slime_42"
  }
}
```

---

# 117. Example Engine Response

```json
{
  "success": true,

  "events": [
    {
      "type": "AbilityUsed",
      "abilityId": "fireball"
    },
    {
      "type": "DamageDealt",
      "amount": 137
    },
    {
      "type": "StatusApplied",
      "statusId": "burning"
    }
  ]
}
```

---

# 118. Frontend State

The frontend may maintain a projection:

```text
Server State
 ↓
API/WebSocket
 ↓
Client Store
 ↓
React UI
```

The frontend should treat server state as authoritative.

---

# 119. WebSocket Architecture

For real-time events:

```text
Game Engine
 ↓
Event Bus
 ↓
WebSocket Gateway
 ↓
Connected Clients
```

Examples:

```text
Combat update
NPC movement
World event
Dialogue
Quest progress
```

---

# 120. API Architecture

REST or HTTP commands can handle:

```text
Character creation
Inventory management
Quest retrieval
Content queries
Profile
Settings
```

WebSockets can handle:

```text
Combat
Live world state
Notifications
Real-time events
```

---

# 121. Engine Service Layer

Recommended server architecture:

```text
apps/server/
│
├── api/
├── websocket/
├── services/
├── middleware/
└── index.ts
```

The server translates external requests into engine commands.

---

# 122. No Direct Prisma Access from UI

The frontend should never:

```text
Client → Prisma
```

Correct:

```text
Client
 ↓
API
 ↓
Service
 ↓
Game Engine
 ↓
Persistence
 ↓
Prisma
```

---

# 123. System Dependency Rules

Systems should depend downward.

Example:

```text
Combat
 ↓
Ability
 ↓
Effect
 ↓
Stats
```

Avoid circular dependencies:

```text
Combat → Quest
Quest → Combat
```

Instead:

```text
Combat
 ↓
EventBus
 ↓
Quest
```

---

# 124. Dependency Graph

Recommended:

```text
                  CONTENT
                     │
                     ▼
                 CORE ENGINE
                     │
       ┌─────────────┼──────────────┐
       ▼             ▼              ▼
   ATTRIBUTES      EFFECTS      REQUIREMENTS
       │             │              │
       └──────┬──────┴──────┬───────┘
              ▼             ▼
         CHARACTER       ABILITIES
              │             │
              └──────┬──────┘
                     ▼
                  COMBAT
                     │
                     ▼
                  EVENTS
                     │
       ┌─────────────┼──────────────┐
       ▼             ▼              ▼
     QUEST         LOOT         ACHIEVEMENT
       │             │              │
       └─────────────┼──────────────┘
                     ▼
                 PERSISTENCE
                     │
                     ▼
                   PRISMA
```

---

# 125. Engine Boundaries

Each system should have a narrow responsibility.

For example:

### Combat Engine

Responsible for combat.

Not:

```text
Quest database
NPC dialogue
Frontend rendering
```

### Quest Engine

Responsible for quests.

Not:

```text
Combat calculations
Inventory storage
```

### Inventory Engine

Responsible for item ownership.

Not:

```text
Quest completion
```

---

# 126. Cross-System Communication

Use:

```text
Commands
Events
Effects
Requirements
Queries
```

instead of direct internal manipulation.

---

# 127. Query Layer

Not every frontend operation should be a command.

Queries retrieve state.

Examples:

```text
GetCharacter
GetInventory
GetQuestLog
GetAvailableAbilities
GetAvailableEvolutions
GetNearbyNPCs
GetLocation
GetCombatState
```

---

# 128. CQRS-Like Model

World Seed can use a lightweight CQRS approach:

```text
COMMAND
changes state

QUERY
reads state
```

This does not require a complicated enterprise CQRS implementation.

---

# 129. Engine Tick

The World Engine may eventually have a simulation tick.

Example:

```text
Tick
 ↓
World Time
 ↓
NPC AI
 ↓
Status Effects
 ↓
Scheduled Events
 ↓
Respawns
 ↓
Weather
```

---

# 130. Tick Frequency

The exact frequency depends on the game mode.

Early prototype:

```text
1–5 seconds
```

could be sufficient.

Combat may use event-driven resolution rather than constantly ticking.

---

# 131. Scheduled Events

The World Engine should support:

```text
Execute at time
Execute after duration
Execute repeatedly
Execute when condition met
```

Examples:

```text
Potion expires
Quest deadline
Festival begins
NPC goes to sleep
Monster respawns
```

---

# 132. State Machines

Several systems should use explicit state machines.

Examples:

```text
Combat
Quest
Dialogue
World Events
NPC Behavior
Crafting
```

This prevents invalid transitions.

---

# 133. Combat State Machine

```text
CREATED
 ↓
PREPARING
 ↓
ACTIVE
 ↓
ENDING
 ↓
COMPLETED
```

---

# 134. Quest State Machine

```text
LOCKED
 ↓
AVAILABLE
 ↓
ACCEPTED
 ↓
IN_PROGRESS
 ↓
COMPLETED
```

---

# 135. Dialogue State Machine

```text
START
 ↓
NODE
 ↓
CHOICE
 ↓
NEXT NODE
 ↓
END
```

---

# 136. World Event State Machine

```text
SCHEDULED
 ↓
ACTIVE
 ↓
RESOLVING
 ↓
COMPLETED
```

---

# 137. Engine Modules

The initial engine should implement:

```text
Core
Character
Attributes
Stats
Progression
Requirements
Effects
Abilities
Status Effects
Inventory
Equipment
Combat
Quests
Dialogue
NPC
World
Loot
Persistence
```

---

# 138. Secondary Modules

After the core:

```text
Skills
Classes
Race Evolution
Factions
Reputation
Economy
Crafting
Achievements
Titles
World Events
AI
```

---

# 139. Future Modules

Potential future systems:

```text
Housing
Farming
Mounts
Pets
Guilds
Player Trading
Market
Territory
Politics
Religion
Research
Technology
Magic Research
World Generation
```

The architecture should allow these without rewriting the core engine.

---

# 140. Plugin-Like Systems

Systems should expose interfaces where appropriate.

Example:

```ts
interface GameSystem {
  id: string;

  initialize(
    context: GameContext
  ): Promise<void>;

  shutdown(): Promise<void>;
}
```

---

# 141. Engine Initialization

Startup:

```text
Load Config
 ↓
Load Content
 ↓
Validate Content
 ↓
Initialize Event Bus
 ↓
Initialize Systems
 ↓
Connect Database
 ↓
Load World
 ↓
Start Simulation
 ↓
Accept Requests
```

---

# 142. Engine Shutdown

Shutdown should:

```text
Stop accepting commands
 ↓
Finish active transactions
 ↓
Persist state
 ↓
Stop simulation
 ↓
Disconnect database
 ↓
Close server
```

---

# 143. Configuration

Engine configuration should include:

```ts
interface EngineConfig {
  environment: "development" | "test" | "staging" | "production";

  enableHotReload: boolean;

  enableDebugContent: boolean;

  simulationEnabled: boolean;

  databaseUrl: string;
}
```

---

# 144. Observability

The engine should expose:

```text
Logs
Metrics
Errors
Events
Performance
```

Potential metrics:

```text
Commands/sec
Average command duration
Combat duration
Database latency
Event processing time
Active players
Active combats
```

---

# 145. Audit Log

Important actions should be auditable.

Examples:

```text
CharacterCreated
ItemTransferred
CurrencyChanged
CharacterEvolved
QuestCompleted
AdminAction
```

This becomes particularly important for an online RPG.

---

# 146. Anti-Cheat

The engine's server authority naturally provides the foundation.

Never trust client claims such as:

```text
"I have 9999 Gold."
"I killed the boss."
"My attack dealt 5000 damage."
"I own this item."
```

The client should only request:

```text
"Attack this target."
```

The engine determines the result.

---

# 147. Security Boundary

```text
UNTRUSTED
Client Input
      │
      ▼
Validation
      │
      ▼
Game Rules
      │
      ▼
TRUSTED
Game State
```

---

# 148. Engine Performance

Avoid recalculating expensive values unnecessarily.

Cache:

```text
Static Content
Derived Character Stats
Compiled Requirement Definitions
Compiled Effect Definitions
```

Invalidate caches when dependencies change.

---

# 149. Character Stat Cache

Potential architecture:

```text
Character
 ↓
Stat Dependencies
 ↓
Calculate
 ↓
Cache
```

When equipment changes:

```text
EquipmentChanged
 ↓
Invalidate Stats
 ↓
Recalculate
```

---

# 150. Content Cache

The Content Registry should normally live in memory.

```text
Server Startup
 ↓
Load Content
 ↓
Memory Registry
```

Do not query Prisma every time an ability is used to discover what Fireball is.

---

# 151. Database Usage

Prisma should primarily provide:

```text
Persistence
Player State
Relationships
Transactions
Queries
```

The Content Registry provides:

```text
Definitions
Rules
Static Data
```

---

# 152. Runtime Architecture

Final conceptual architecture:

```text
                  ┌────────────────────┐
                  │     CONTENT        │
                  │ JSON + Schemas     │
                  └─────────┬──────────┘
                            │
                            ▼
                  ┌────────────────────┐
                  │ CONTENT REGISTRY   │
                  └─────────┬──────────┘
                            │
                            ▼
┌─────────────────────────────────────────────────────┐
│                    GAME ENGINE                      │
│                                                     │
│ Character │ Progression │ Ability │ Effects         │
│ Stats     │ Inventory   │ Combat  │ Quests          │
│ Dialogue  │ NPC         │ World   │ Economy         │
│ AI        │ Loot        │ Skills  │ Evolution       │
│                                                     │
└──────────────────────────┬──────────────────────────┘
                           │
                           ▼
                     EVENT / STATE
                           │
                           ▼
                     PERSISTENCE
                           │
                           ▼
                        PRISMA
                           │
                           ▼
                       DATABASE
```

---

# 153. Example: Player Uses Fireball

Complete system flow:

```text
PLAYER CLICKS FIREBALL
        │
        ▼
CLIENT SENDS COMMAND
        │
        ▼
USE_ABILITY
        │
        ▼
SERVER VALIDATES REQUEST
        │
        ▼
ABILITY ENGINE
        │
        ├── Check Ability
        ├── Check Level
        ├── Check Mana
        ├── Check Cooldown
        └── Check Target
        │
        ▼
EFFECT ENGINE
        │
        ├── Consume Mana
        ├── Calculate Damage
        ├── Apply Damage
        └── Apply Burning
        │
        ▼
EVENT BUS
        │
        ├── AbilityUsed
        ├── ManaChanged
        ├── DamageDealt
        └── StatusApplied
        │
        ▼
QUEST ENGINE
        │
        ▼
ACHIEVEMENT ENGINE
        │
        ▼
PERSISTENCE
        │
        ▼
DATABASE
        │
        ▼
SERVER RESPONSE
        │
        ▼
CLIENT UI
```

---

# 154. Example: Character Evolution

```text
PLAYER OPENS EVOLUTION MENU
        ↓
QUERY AVAILABLE EVOLUTIONS
        ↓
REQUIREMENT ENGINE
        ↓
"Saint" Available
        ↓
PLAYER SELECTS EVOLUTION
        ↓
EVOLUTION COMMAND
        ↓
VALIDATE REQUIREMENTS AGAIN
        ↓
APPLY EVOLUTION
        ↓
CHANGE RACE / CLASS / TRAITS
        ↓
UNLOCK ABILITIES
        ↓
RECALCULATE STATS
        ↓
GENERATE EvolutionTriggered
        ↓
PERSIST
        ↓
UPDATE CLIENT
```

---

# 155. Example: Quest Completion

```text
PLAYER KILLS FINAL SLIME
        ↓
Combat Engine
        ↓
EnemyDefeated
        ↓
Quest Engine
        ↓
Objective Progress
        ↓
Objective Complete
        ↓
Quest Complete
        ↓
Reward Engine
        ├── Experience
        ├── Gold
        └── Item
        ↓
Achievement Engine
        ↓
Persistence
        ↓
Frontend Notification
```

---

# 156. Example: NPC Dialogue

```text
PLAYER TALKS TO NPC
        ↓
Dialogue Command
        ↓
Dialogue Engine
        ↓
Evaluate Conditions
        ↓
Select Dialogue Node
        ↓
Return Node
        ↓
Player Chooses Response
        ↓
Evaluate Choice
        ↓
Execute Effects
        ↓
Quest / Reputation / Inventory Changes
        ↓
Generate Events
```

---

# 157. Example: World Event

```text
World Clock
     ↓
Scheduled Event
     ↓
Dragon Attack Starts
     ↓
WorldEventStarted
     ↓
NPC AI reacts
     ↓
Players notified
     ↓
Combat encounters
     ↓
Quest progress
     ↓
World state changes
     ↓
Dragon defeated
     ↓
WorldEventCompleted
```

---

# 158. Development Priority

The recommended implementation order is:

## Phase 1

```text
Core
Content Registry
Commands
Events
Character State
Persistence
```

## Phase 2

```text
Attributes
Stats
Resources
Requirements
Effects
```

## Phase 3

```text
Abilities
Skills
Progression
Classes
Race Evolution
```

## Phase 4

```text
Inventory
Equipment
Items
Loot
```

## Phase 5

```text
Combat
Status Effects
Death
Rewards
```

## Phase 6

```text
Quests
Objectives
Dialogue
NPCs
```

## Phase 7

```text
World
Movement
Time
Factions
Reputation
Economy
```

## Phase 8

```text
AI
World Events
Crafting
Achievements
Titles
Simulation
```

---

# 159. Minimum Viable Engine

The first playable World Seed prototype does **not** need every system.

The minimum viable engine should support:

```text
Character
 ↓
Attributes
 ↓
Stats
 ↓
Inventory
 ↓
Equipment
 ↓
Abilities
 ↓
Combat
 ↓
Experience
 ↓
Level
 ↓
Quest
 ↓
Persistence
```

This creates a complete gameplay loop.

---

# 160. Minimum Gameplay Loop

```text
CREATE CHARACTER
       ↓
EXPLORE
       ↓
ENCOUNTER ENEMY
       ↓
COMBAT
       ↓
DEFEAT ENEMY
       ↓
GAIN EXPERIENCE
       ↓
GAIN LOOT
       ↓
EQUIP ITEM
       ↓
BECOME STRONGER
       ↓
COMPLETE QUEST
       ↓
UNLOCK NEW CONTENT
       ↓
EXPLORE FURTHER
```

---

# 161. Definition of Done

The initial Game Engine Architecture is considered implemented when:

```text
[ ] Core engine exists
[ ] Content registry exists
[ ] Command system exists
[ ] Event system exists
[ ] Character system exists
[ ] Attribute system exists
[ ] Stat system exists
[ ] Requirement system exists
[ ] Effect system exists
[ ] Ability system exists
[ ] Inventory system exists
[ ] Equipment system exists
[ ] Combat system exists
[ ] Experience/level system exists
[ ] Quest system exists
[ ] Persistence system exists
[ ] Server authority is enforced
[ ] Commands are idempotent
[ ] Engine actions generate events
[ ] Critical operations use transactions
[ ] Unit tests exist
[ ] Integration tests exist
```

---

# 162. Long-Term Vision

World Seed should ultimately function less like a collection of hardcoded game mechanics and more like a **general-purpose fantasy RPG simulation engine**.

The ideal architecture is:

```text
                  WORLD SEED ENGINE
                         │
       ┌─────────────────┼──────────────────┐
       │                 │                  │
       ▼                 ▼                  ▼
   CHARACTERS          WORLD             CONTENT
       │                 │                  │
       ▼                 ▼                  ▼
  Progression         Simulation        Definitions
       │                 │                  │
       └─────────────────┼──────────────────┘
                         │
                         ▼
                    GAME STATE
                         │
                         ▼
                    EVENT SYSTEM
                         │
                         ▼
                    PERSISTENCE
```

The engine should make it possible to create radically different characters and worlds without rewriting the underlying systems.

A player might eventually become:

```text
Human
→ Mage
→ Archmage
→ Enlightened Human
→ Saint
→ Divine Human
```

while another becomes:

```text
Human
→ Warrior
→ Sword Saint
→ Enlightened Human
→ Divine Human
```

and another:

```text
Fairy
→ High Fairy
→ Elemental Fairy
→ Spirit Sovereign
```

while another combines multiple systems:

```text
Human
+
Monk
+
Qi
+
Hamon
+
Swordsmanship
```

The engine should not care whether these concepts originated from the base game, an expansion, or entirely new content.

It should simply evaluate:

```text
CONTENT
+
REQUIREMENTS
+
EFFECTS
+
GAME STATE
```

and produce the correct result.

---

# 163. Final Architectural Rule

The most important rule for World Seed is:

> **The engine should define what the game can do; content should define what exists within the game.**

Therefore:

```text
NEW SYSTEM
     ↓
ENGINE CODE

NEW RACE
     ↓
CONTENT

NEW CLASS
     ↓
CONTENT

NEW ABILITY
     ↓
CONTENT

NEW QUEST
     ↓
CONTENT

NEW NPC
     ↓
CONTENT

NEW ITEM
     ↓
CONTENT
```

Only introduce new engine code when the **underlying behavior itself is new**.

This separation is what allows World Seed to grow from a prototype into a large, extensible RPG platform without turning the codebase into a collection of one-off mechanics.
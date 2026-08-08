# WORLD SEED

## Database Design Document

**Project:** World Seed  
**Document:** Database Architecture & Schema Specification  
**Version:** 1.0  
**Status:** Foundational Design  
**Primary Database:** PostgreSQL  
**ORM:** Prisma  
**Backend:** TypeScript / Node.js  
**Primary Goal:** Persistent RPG / MMORPG Data Architecture

---

# 1. Purpose

The World Seed database is the persistent foundation of the game.

It stores the information required to reconstruct the game state when a player connects.

The database must support:

- Accounts
    
- Players
    
- Characters
    
- Races
    
- Classes
    
- Skills
    
- Abilities
    
- Power Systems
    
- Attributes
    
- Resources
    
- Inventory
    
- Equipment
    
- Items
    
- Quests
    
- Objectives
    
- NPCs
    
- Dialogue
    
- Relationships
    
- Factions
    
- Reputation
    
- World locations
    
- World state
    
- Combat persistence
    
- Achievements
    
- Titles
    
- Events
    
- Progression
    
- Economy
    
- Crafting
    

The database should be designed around one central principle:

> **Persistent game state belongs in the database; temporary simulation state belongs in memory/cache unless it must be recovered.**

---

# 2. Database Philosophy

World Seed should use a combination of:

```text
Relational Data
+
JSON Data
+
Event Data
+
Reference Data
```

PostgreSQL is particularly well suited because the game has many strongly related entities while still requiring flexible data structures for things like:

```text
Abilities
Effects
Requirements
Dialogue Conditions
Evolution Requirements
Item Properties
Power Systems
NPC Behavior
```

---

# 3. High-Level Database Structure

```text
                         USERS
                           │
                           ▼
                         PLAYERS
                           │
                           ▼
                       CHARACTERS
                           │
          ┌────────────────┼────────────────┐
          ▼                ▼                ▼
        RACE             CLASS          PROGRESSION
          │                │                │
          └────────┬───────┘                │
                   ▼                        ▼
                ATTRIBUTES               SKILLS
                   │                        │
                   ▼                        ▼
               RESOURCES                ABILITIES
                   │                        │
                   └──────────┬─────────────┘
                              ▼
                         CHARACTER STATE
                              │
       ┌──────────────┬───────┼───────┬──────────────┐
       ▼              ▼       ▼       ▼              ▼
   INVENTORY      EQUIPMENT  QUESTS  NPCs         WORLD
       │              │       │       │              │
       ▼              ▼       ▼       ▼              ▼
     ITEMS          ITEMS   OBJECTIVES RELATIONS   LOCATIONS
```

---

# 4. Database Domains

The database should be logically divided into domains.

## Account Domain

```text
User
Player
Session
```

## Character Domain

```text
Character
CharacterAttribute
CharacterResource
CharacterRace
CharacterClass
```

## Progression Domain

```text
SkillDefinition
CharacterSkill
AbilityDefinition
CharacterAbility
EvolutionDefinition
EvolutionRequirement
```

## Item Domain

```text
ItemDefinition
ItemInstance
Inventory
InventorySlot
Equipment
EquipmentSlot
```

## Quest Domain

```text
QuestDefinition
QuestObjective
CharacterQuest
CharacterQuestObjective
QuestReward
```

## NPC / Social Domain

```text
NPC
Dialogue
DialogueNode
DialogueChoice
Relationship
Faction
Reputation
```

## World Domain

```text
World
Region
Zone
Location
WorldState
WorldEvent
```

## Combat Domain

```text
CombatSession
CombatParticipant
CombatEvent
StatusEffect
Cooldown
```

## Economy Domain

```text
Currency
CurrencyAccount
EconomyTransaction
Trade
TradeItem
```

## Achievement Domain

```text
AchievementDefinition
CharacterAchievement
TitleDefinition
CharacterTitle
```

---

# 5. ID Strategy

All major entities should use UUIDs.

Example:

```prisma
id String @id @default(uuid())
```

UUIDs should be used for:

```text
Users
Players
Characters
Items
Inventory
Quests
NPCs
Locations
Combat Sessions
Events
Transactions
```

---

# 6. Definition IDs vs Runtime IDs

World Seed must distinguish between **definitions** and **instances**.

For example:

```text
Item Definition
    "iron_sword"
```

describes what an Iron Sword is.

An actual sword owned by a player is:

```text
Item Instance
    UUID: 2b4c...
    Definition: iron_sword
    Owner: Character A
```

This separation is fundamental.

---

# 7. Static vs Dynamic Data

## Static / Content Data

```text
Races
Classes
Skills
Abilities
Items
Quests
NPC Definitions
Enemies
Evolution Definitions
Dialogue
```

## Dynamic / Player Data

```text
Characters
Inventory
Equipment
Quest Progress
Skill Levels
Ability Unlocks
Relationships
Reputation
Achievements
```

---

# 8. User Model

A User represents an account.

```prisma
model User {
  id           String   @id @default(uuid())
  email        String?  @unique
  username     String   @unique
  passwordHash String?

  createdAt    DateTime @default(now())
  updatedAt    DateTime @updatedAt

  players      Player[]
}
```

---

# 9. Player Model

A Player represents a game profile associated with an account.

```prisma
model Player {
  id           String   @id @default(uuid())
  userId       String

  displayName  String

  createdAt    DateTime @default(now())
  updatedAt    DateTime @updatedAt
  lastActiveAt DateTime?

  user         User      @relation(fields: [userId], references: [id])
  characters   Character[]

  @@index([userId])
}
```

A Player can eventually own multiple characters.

---

# 10. Character Model

The Character is the central player-facing entity.

```prisma
model Character {
  id          String   @id @default(uuid())
  playerId    String?

  name        String

  level       Int      @default(1)
  experience  BigInt   @default(0)

  raceId      String?
  locationId  String?

  alive       Boolean  @default(true)

  createdAt   DateTime @default(now())
  updatedAt   DateTime @updatedAt

  player      Player?      @relation(fields: [playerId], references: [id])
  race        Race?        @relation(fields: [raceId], references: [id])
  location    Location?    @relation(fields: [locationId], references: [id])

  attributes  CharacterAttribute[]
  resources   CharacterResource[]

  skills      CharacterSkill[]
  abilities   CharacterAbility[]

  inventories Inventory[]
  equipment   Equipment[]

  quests      CharacterQuest[]

  relationships Relationship[]

  achievements CharacterAchievement[]
  titles       CharacterTitle[]

  reputations  Reputation[]

  @@index([playerId])
  @@index([locationId])
}
```

---

# 11. Race

Race definitions describe species.

```prisma
model Race {
  id          String   @id
  name        String
  description String?

  playable    Boolean  @default(true)

  data        Json?

  createdAt   DateTime @default(now())
  updatedAt   DateTime @updatedAt

  characters  Character[]
  evolutions  EvolutionDefinition[]
}
```

Example IDs:

```text
human
elf
dwarf
fairy
beastfolk
dragon
demon
undead
```

---

# 12. Race Evolution

Race evolution should not require modifying the Character table every time a new evolution is added.

Instead:

```text
Character
   ↓
Current Race
   ↓
Evolution Definition
```

The evolution definition determines what happens.

---

# 13. Class

Classes should be separate from races.

```prisma
model ClassDefinition {
  id          String   @id
  name        String
  description String?

  data        Json?

  createdAt   DateTime @default(now())
  updatedAt   DateTime @updatedAt

  characters  CharacterClass[]
}
```

---

# 14. Character Classes

A character may potentially possess multiple classes.

```prisma
model CharacterClass {
  id          String @id @default(uuid())

  characterId String
  classId     String

  level       Int @default(1)
  experience  BigInt @default(0)

  active      Boolean @default(true)

  character   Character       @relation(fields: [characterId], references: [id])
  class       ClassDefinition @relation(fields: [classId], references: [id])

  @@unique([characterId, classId])
  @@index([characterId])
}
```

This supports:

```text
Warrior
Mage
Monk
Ranger
Sorcerer
```

while also allowing multiclassing if the game eventually permits it.

---

# 15. Attributes

Attributes should be flexible enough to support World Seed's different power systems.

Rather than hardcoding every possible attribute into Character:

```prisma
model AttributeDefinition {
  id          String @id
  name        String
  description String?

  category    String?
  data        Json?

  values      CharacterAttribute[]
}
```

---

# 16. Character Attributes

```prisma
model CharacterAttribute {
  id          String @id @default(uuid())

  characterId String
  attributeId String

  baseValue   Decimal @default(0)

  character   Character          @relation(fields: [characterId], references: [id])
  attribute   AttributeDefinition @relation(fields: [attributeId], references: [id])

  @@unique([characterId, attributeId])
  @@index([characterId])
}
```

---

# 17. Derived Statistics

Derived statistics should generally **not** be stored permanently.

For example:

```text
Maximum HP
Attack Power
Magic Power
Defense
Critical Chance
```

should normally be calculated from:

```text
Base Attributes
+
Race
+
Class
+
Equipment
+
Skills
+
Buffs
+
Debuffs
```

The backend can cache expensive calculations if necessary.

---

# 18. Resources

Resources represent things such as:

```text
HP
Mana
Stamina
Qi
Chakra
Cursed Energy
Spirit
Soul
```

Definition:

```prisma
model ResourceDefinition {
  id          String @id
  name        String
  description String?

  data        Json?

  values      CharacterResource[]
}
```

---

# 19. Character Resources

```prisma
model CharacterResource {
  id          String @id @default(uuid())

  characterId String
  resourceId  String

  current     Decimal
  maximum     Decimal
  regeneration Decimal @default(0)

  character   Character         @relation(fields: [characterId], references: [id])
  resource    ResourceDefinition @relation(fields: [resourceId], references: [id])

  @@unique([characterId, resourceId])
}
```

---

# 20. Skill Definitions

Skills are persistent progression paths.

```prisma
model SkillDefinition {
  id          String @id
  name        String
  description String?

  maxLevel    Int?

  data        Json?

  characterSkills CharacterSkill[]
}
```

---

# 21. Character Skills

```prisma
model CharacterSkill {
  id          String @id @default(uuid())

  characterId String
  skillId     String

  level       Int    @default(1)
  experience  BigInt @default(0)

  character   Character      @relation(fields: [characterId], references: [id])
  skill       SkillDefinition @relation(fields: [skillId], references: [id])

  @@unique([characterId, skillId])
  @@index([characterId])
}
```

---

# 22. Ability Definitions

Abilities describe actions.

```prisma
model AbilityDefinition {
  id          String @id
  name        String
  description String?

  category    String?

  data        Json?

  characterAbilities CharacterAbility[]
}
```

The `data` field may contain:

```json
{
  "costs": {
    "mana": 20
  },
  "cooldown": 5,
  "targeting": {
    "type": "single"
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

---

# 23. Character Abilities

```prisma
model CharacterAbility {
  id          String @id @default(uuid())

  characterId String
  abilityId   String

  unlockedAt  DateTime @default(now())

  level       Int @default(1)

  character   Character        @relation(fields: [characterId], references: [id])
  ability    AbilityDefinition @relation(fields: [abilityId], references: [id])

  @@unique([characterId, abilityId])
  @@index([characterId])
}
```

---

# 24. Power Systems

World Seed needs a flexible system for different sources of power.

```prisma
model PowerSystem {
  id          String @id
  name        String
  description String?

  data        Json?

  characters  CharacterPowerSystem[]
}
```

---

# 25. Character Power Systems

```prisma
model CharacterPowerSystem {
  id            String @id @default(uuid())

  characterId   String
  powerSystemId String

  level         Int @default(1)

  data          Json?

  character     Character   @relation(fields: [characterId], references: [id])
  powerSystem   PowerSystem @relation(fields: [powerSystemId], references: [id])

  @@unique([characterId, powerSystemId])
}
```

This permits characters to eventually learn multiple systems.

---

# 26. Evolution Definitions

```prisma
model EvolutionDefinition {
  id          String @id
  name        String
  description String?

  sourceRaceId String?
  targetRaceId String?

  data        Json?

  requirements EvolutionRequirement[]
}
```

---

# 27. Evolution Requirements

Requirements should be generic.

```prisma
model EvolutionRequirement {
  id           String @id @default(uuid())

  evolutionId  String

  type         String
  data         Json

  evolution    EvolutionDefinition @relation(fields: [evolutionId], references: [id])

  @@index([evolutionId])
}
```

Possible values:

```text
level
attribute
skill
quest
achievement
item
location
class
power_system
relationship
```

---

# 28. Item Definitions

```prisma
model ItemDefinition {
  id          String @id
  name        String
  description String?

  category    String
  rarity      String?

  stackable   Boolean @default(false)
  maxStack    Int?

  data        Json?

  instances   ItemInstance[]
}
```

---

# 29. Item Instances

An item instance represents an actual owned object.

```prisma
model ItemInstance {
  id            String @id @default(uuid())

  definitionId  String

  quantity      Int @default(1)

  durability    Decimal?
  maxDurability Decimal?

  data          Json?

  definition    ItemDefinition @relation(fields: [definitionId], references: [id])

  inventorySlot InventorySlot?

  @@index([definitionId])
}
```

---

# 30. Inventory

```prisma
model Inventory {
  id          String @id @default(uuid())

  characterId String

  name        String
  capacity    Int @default(30)

  character   Character @relation(fields: [characterId], references: [id])

  slots       InventorySlot[]

  @@index([characterId])
}
```

A character may have multiple inventories:

```text
Main Inventory
Quest Inventory
Storage
Bank
Guild Storage
```

---

# 31. Inventory Slots

```prisma
model InventorySlot {
  id          String @id @default(uuid())

  inventoryId String
  itemId      String

  slotIndex   Int

  inventory   Inventory    @relation(fields: [inventoryId], references: [id])
  item        ItemInstance @relation(fields: [itemId], references: [id])

  @@unique([inventoryId, slotIndex])
  @@unique([itemId])
}
```

---

# 32. Equipment

Equipment is a specialized character inventory.

```prisma
model Equipment {
  id          String @id @default(uuid())

  characterId String

  character   Character       @relation(fields: [characterId], references: [id])
  slots       EquipmentSlot[]

  @@unique([characterId])
}
```

---

# 33. Equipment Slots

```prisma
model EquipmentSlot {
  id          String @id @default(uuid())

  equipmentId String

  slot        String
  itemId      String?

  equipment   Equipment     @relation(fields: [equipmentId], references: [id])
  item        ItemInstance? @relation(fields: [itemId], references: [id])

  @@unique([equipmentId, slot])
}
```

Possible slots:

```text
head
chest
hands
legs
feet
main_hand
off_hand
neck
ring_1
ring_2
accessory
```

---

# 34. Quests

Quest definitions are static content.

```prisma
model QuestDefinition {
  id          String @id
  name        String
  description String?

  level       Int?

  repeatable  Boolean @default(false)

  data        Json?

  objectives  QuestObjective[]
  rewards     QuestReward[]

  progress    CharacterQuest[]
}
```

---

# 35. Quest Objectives

```prisma
model QuestObjective {
  id          String @id
  questId     String

  type        String

  data        Json

  quest       QuestDefinition @relation(fields: [questId], references: [id])

  progress    CharacterQuestObjective[]

  @@index([questId])
}
```

---

# 36. Character Quest State

```prisma
model CharacterQuest {
  id          String @id @default(uuid())

  characterId String
  questId     String

  state       String @default("AVAILABLE")

  acceptedAt  DateTime?
  completedAt DateTime?

  character   Character       @relation(fields: [characterId], references: [id])
  quest       QuestDefinition @relation(fields: [questId], references: [id])

  objectives  CharacterQuestObjective[]

  @@unique([characterId, questId])
  @@index([characterId])
}
```

---

# 37. Character Quest Objectives

```prisma
model CharacterQuestObjective {
  id          String @id @default(uuid())

  characterQuestId String
  objectiveId      String

  currentAmount Int @default(0)
  completed     Boolean @default(false)

  characterQuest CharacterQuest @relation(fields: [characterQuestId], references: [id])
  objective      QuestObjective @relation(fields: [objectiveId], references: [id])

  @@unique([characterQuestId, objectiveId])
}
```

---

# 38. Quest Rewards

```prisma
model QuestReward {
  id       String @id @default(uuid())

  questId  String

  type     String
  data     Json

  quest    QuestDefinition @relation(fields: [questId], references: [id])

  @@index([questId])
}
```

Possible rewards:

```text
XP
Currency
Item
Skill
Ability
Title
Reputation
Evolution
```

---

# 39. NPCs

NPCs should be persistent world entities.

```prisma
model NPC {
  id          String @id
  name        String

  locationId  String?

  factionId   String?

  data        Json?

  location    Location?
  faction     Faction?

  relationships Relationship[]
}
```

---

# 40. Factions

```prisma
model Faction {
  id          String @id
  name        String
  description String?

  data        Json?

  npcs        NPC[]
  reputations Reputation[]
}
```

---

# 41. Reputation

```prisma
model Reputation {
  id          String @id @default(uuid())

  characterId String
  factionId   String

  value       Int @default(0)

  character   Character @relation(fields: [characterId], references: [id])
  faction     Faction   @relation(fields: [factionId], references: [id])

  @@unique([characterId, factionId])
}
```

---

# 42. Relationships

Relationships connect characters and NPCs.

```prisma
model Relationship {
  id          String @id @default(uuid())

  sourceId    String
  targetId    String

  value       Int @default(0)
  state       String?

  data        Json?

  @@unique([sourceId, targetId])
}
```

The exact implementation may later be expanded into a polymorphic entity relationship system.

---

# 43. Dialogue

Dialogue should be content-driven.

```prisma
model DialogueDefinition {
  id          String @id
  name        String?

  data        Json?

  nodes       DialogueNode[]
}
```

---

# 44. Dialogue Nodes

```prisma
model DialogueNode {
  id          String @id
  dialogueId  String

  speakerId   String?
  text        String

  data        Json?

  dialogue    DialogueDefinition @relation(fields: [dialogueId], references: [id])
  choices     DialogueChoice[]

  @@index([dialogueId])
}
```

---

# 45. Dialogue Choices

```prisma
model DialogueChoice {
  id          String @id

  nodeId      String
  nextNodeId  String?

  text        String

  conditions  Json?
  effects     Json?

  node        DialogueNode @relation(fields: [nodeId], references: [id])
}
```

This allows:

```text
IF relationship >= 50
THEN show choice
```

without creating a new database table for every possible condition.

---

# 46. World

```prisma
model World {
  id          String @id
  name        String
  description String?

  data        Json?

  regions     Region[]
}
```

---

# 47. Regions

```prisma
model Region {
  id          String @id

  worldId     String
  name        String

  data        Json?

  world       World @relation(fields: [worldId], references: [id])

  zones       Zone[]

  @@index([worldId])
}
```

---

# 48. Zones

```prisma
model Zone {
  id          String @id

  regionId    String
  name        String

  data        Json?

  region      Region @relation(fields: [regionId], references: [id])

  locations   Location[]

  @@index([regionId])
}
```

---

# 49. Locations

```prisma
model Location {
  id          String @id

  zoneId      String
  name        String

  x           Decimal?
  y           Decimal?
  z           Decimal?

  type        String

  data        Json?

  zone        Zone @relation(fields: [zoneId], references: [id])

  characters  Character[]
  npcs        NPC[]

  @@index([zoneId])
}
```

---

# 50. World State

Dynamic world information should be separated from world definitions.

```prisma
model WorldState {
  id        String @id

  worldId   String

  gameTime  BigInt

  weather   String?

  season    String?

  data      Json?

  updatedAt DateTime @updatedAt
}
```

---

# 51. World Events

```prisma
model WorldEvent {
  id          String @id @default(uuid())

  worldId     String

  type        String

  startedAt   DateTime
  endedAt     DateTime?

  data        Json

  world       World @relation(fields: [worldId], references: [id])

  @@index([worldId])
  @@index([type])
}
```

---

# 52. Combat Sessions

Combat is usually temporary, but important sessions may need persistence.

```prisma
model CombatSession {
  id          String @id @default(uuid())

  state       String

  startedAt   DateTime @default(now())
  endedAt     DateTime?

  data        Json?

  participants CombatParticipant[]
  events       CombatEvent[]

  @@index([state])
}
```

---

# 53. Combat Participants

```prisma
model CombatParticipant {
  id          String @id @default(uuid())

  combatId    String
  characterId String?

  entityType  String
  entityId    String

  initiative  Decimal?

  combat      CombatSession @relation(fields: [combatId], references: [id])

  @@index([combatId])
  @@index([entityId])
}
```

This allows combat against:

```text
Players
NPCs
Monsters
Bosses
Summons
```

---

# 54. Combat Events

Combat events should provide an audit/history trail.

```prisma
model CombatEvent {
  id          String @id @default(uuid())

  combatId    String

  type        String

  actorId     String?
  targetId    String?

  data        Json

  createdAt   DateTime @default(now())

  combat      CombatSession @relation(fields: [combatId], references: [id])

  @@index([combatId])
}
```

---

# 55. Status Effects

```prisma
model CharacterStatusEffect {
  id          String @id @default(uuid())

  characterId String
  effectId    String

  stacks      Int @default(1)

  startedAt   DateTime @default(now())
  expiresAt   DateTime?

  data        Json?

  character   Character @relation(fields: [characterId], references: [id])

  @@index([characterId])
  @@index([expiresAt])
}
```

---

# 56. Cooldowns

Cooldowns are primarily runtime state.

```prisma
model CharacterCooldown {
  id          String @id @default(uuid())

  characterId String
  abilityId   String

  expiresAt   DateTime

  character   Character        @relation(fields: [characterId], references: [id])
  ability     AbilityDefinition @relation(fields: [abilityId], references: [id])

  @@unique([characterId, abilityId])
  @@index([expiresAt])
}
```

For purely temporary combat cooldowns, Redis may eventually be preferable.

---

# 57. Currency

Currencies should be definitions.

```prisma
model CurrencyDefinition {
  id          String @id
  name        String
  description String?

  data        Json?

  accounts    CurrencyAccount[]
}
```

Examples:

```text
gold
silver
copper
guild_tokens
arena_points
```

---

# 58. Currency Accounts

```prisma
model CurrencyAccount {
  id          String @id @default(uuid())

  characterId String
  currencyId  String

  balance     BigInt @default(0)

  character   Character         @relation(fields: [characterId], references: [id])
  currency    CurrencyDefinition @relation(fields: [currencyId], references: [id])

  @@unique([characterId, currencyId])
}
```

---

# 59. Economy Transactions

```prisma
model EconomyTransaction {
  id          String @id @default(uuid())

  characterId String

  currencyId  String
  amount      BigInt

  type        String

  source      String?
  referenceId String?

  createdAt   DateTime @default(now())

  @@index([characterId])
  @@index([currencyId])
  @@index([createdAt])
}
```

This creates an auditable economy ledger.

---

# 60. Achievements

```prisma
model AchievementDefinition {
  id          String @id

  name        String
  description String?

  data        Json?

  characters  CharacterAchievement[]
}
```

---

# 61. Character Achievements

```prisma
model CharacterAchievement {
  id            String @id @default(uuid())

  characterId   String
  achievementId String

  unlockedAt    DateTime @default(now())

  character     Character             @relation(fields: [characterId], references: [id])
  achievement   AchievementDefinition @relation(fields: [achievementId], references: [id])

  @@unique([characterId, achievementId])
}
```

---

# 62. Titles

```prisma
model TitleDefinition {
  id          String @id

  name        String
  description String?

  data        Json?

  characters  CharacterTitle[]
}
```

---

# 63. Character Titles

```prisma
model CharacterTitle {
  id          String @id @default(uuid())

  characterId String
  titleId     String

  unlockedAt  DateTime @default(now())

  equipped    Boolean @default(false)

  character   Character      @relation(fields: [characterId], references: [id])
  title       TitleDefinition @relation(fields: [titleId], references: [id])

  @@unique([characterId, titleId])
}
```

---

# 64. Event Log

World Seed should maintain an internal event log for important domain events.

```prisma
model GameEvent {
  id          String @id @default(uuid())

  type        String

  actorId     String?
  targetId    String?

  data        Json

  createdAt   DateTime @default(now())

  @@index([type])
  @@index([actorId])
  @@index([createdAt])
}
```

Examples:

```text
character.created
character.levelUp
character.evolved
ability.used
enemy.defeated
item.created
item.destroyed
quest.completed
achievement.unlocked
currency.changed
```

---

# 65. Why Event Logging Matters

Suppose a player reports:

> "I had 10,000 gold and now I only have 500."

The database should allow administrators to reconstruct:

```text
Gold +500
Gold +1,000
Gold -200
Gold -10,300
```

rather than simply showing the current balance.

---

# 66. Indexing Strategy

Indexes should be created around common access patterns.

Important indexes:

```text
Character.playerId
Character.locationId

Inventory.characterId

CharacterSkill.characterId
CharacterAbility.characterId

CharacterQuest.characterId

NPC.locationId
NPC.factionId

Location.zoneId

CombatParticipant.combatId

GameEvent.type
GameEvent.createdAt
```

Avoid creating indexes everywhere.

Every index adds write overhead.

---

# 67. Unique Constraints

Important uniqueness rules should be enforced by the database.

Examples:

```text
Username
Character Name where appropriate
Character + Skill
Character + Ability
Character + Quest
Character + Faction
Character + Currency
Inventory + Slot
Equipment + Slot
```

Database constraints should back up application validation.

---

# 68. Foreign Keys

Foreign keys should be used wherever relationships are persistent and meaningful.

For example:

```text
Character → Player
Character → Race
Character → Location
Inventory → Character
ItemInstance → ItemDefinition
Quest → Objective
```

This protects against orphaned data.

---

# 69. Deletion Strategy

Be careful with cascading deletes.

For example:

Deleting a Character should probably not automatically destroy historical:

```text
Combat Events
Economy Transactions
Audit Logs
```

Historical data should often remain.

Use soft deletion where appropriate.

---

# 70. Soft Deletion

Potential models:

```prisma
deletedAt DateTime?
```

Useful for:

```text
Users
Players
Characters
NPCs
Items
```

especially once real player data exists.

---

# 71. JSONB Strategy

PostgreSQL JSON should be used for data that is:

```text
Flexible
Content-defined
Rarely queried directly
Likely to evolve
```

Examples:

```text
Ability Effects
Dialogue Conditions
Evolution Requirements
NPC AI Configuration
Item Properties
Power System Configuration
```

Do not put everything into JSON.

---

# 72. Relational vs JSON

Use relational columns for:

```text
IDs
Ownership
Relationships
State
Frequently queried values
```

Use JSON for:

```text
Flexible configuration
Content metadata
Complex effect definitions
Rarely queried properties
```

---

# 73. Example Ability Storage

Relational:

```text
AbilityDefinition.id
AbilityDefinition.name
AbilityDefinition.description
```

JSON:

```json
{
  "costs": {
    "mana": 25
  },
  "effects": [
    {
      "type": "damage",
      "element": "fire",
      "power": 75
    }
  ]
}
```

---

# 74. Example Evolution Storage

```json
{
  "requirements": [
    {
      "type": "level",
      "value": 25
    },
    {
      "type": "skill",
      "skillId": "mana_control",
      "level": 20
    },
    {
      "type": "quest",
      "questId": "awakening"
    }
  ]
}
```

---

# 75. Referential Integrity

The database should prevent situations such as:

```text
Character references nonexistent Race
Inventory references nonexistent Character
Item references nonexistent Definition
Quest Progress references nonexistent Quest
```

This is why foreign keys are important.

---

# 76. Transactions

Transactions should be mandatory for multi-step state changes.

Example:

```text
Quest Completion
    ↓
Update Quest
    ↓
Grant XP
    ↓
Grant Gold
    ↓
Grant Item
    ↓
Create Event
```

These should succeed or fail together.

---

# 77. Character Evolution Transaction

```text
BEGIN

Validate requirements

Update character race/class

Apply evolution effects

Unlock abilities

Update attributes

Create evolution event

COMMIT
```

---

# 78. Inventory Transaction

Example:

```text
BEGIN

Validate item ownership

Remove item

Create/equip new item

Update inventory

Create event

COMMIT
```

---

# 79. Economy Transaction

```text
BEGIN

Validate balance

Subtract currency

Add purchased item

Create ledger record

Create game event

COMMIT
```

---

# 80. Database Caching

Not every query should hit PostgreSQL.

Eventually Redis can cache:

```text
Character session
World state
Active combat
Cooldowns
NPC proximity
Frequently accessed definitions
```

The database remains authoritative for persistent data.

---

# 81. Session State

Temporary session information:

```text
Connected
Current server
Current zone
Combat session
Party
Last heartbeat
```

should eventually be stored in a fast cache rather than constantly updated in PostgreSQL.

---

# 82. Database and WebSocket Separation

The WebSocket server should not directly manipulate database tables.

Instead:

```text
WebSocket
    ↓
Game Command
    ↓
Game Service
    ↓
Database
```

This preserves backend architecture.

---

# 83. Content Loading

Static game definitions can be loaded into memory.

Example:

```text
Startup
   ↓
Load Race Definitions
Load Class Definitions
Load Ability Definitions
Load Item Definitions
Load Quest Definitions
   ↓
Cache
```

This reduces database traffic.

---

# 84. Content Versioning

Definitions should eventually include versions.

Example:

```text
fireball
version 1
version 2
version 3
```

This becomes important if the game changes after launch.

---

# 85. Schema Migration Strategy

All structural changes should use Prisma migrations.

Example:

```text
schema.prisma
     ↓
prisma migrate dev
     ↓
Migration
     ↓
Test
     ↓
Deploy
```

Never manually edit production schema without a migration.

---

# 86. Seed Data

World Seed should maintain database seed scripts.

Example:

```text
prisma/seed/
│
├── races.ts
├── classes.ts
├── abilities.ts
├── skills.ts
├── items.ts
├── quests.ts
├── npcs.ts
├── locations.ts
└── world.ts
```

---

# 87. Initial Seed Data

The development database should automatically contain:

```text
1 World
Several Regions
Several Locations
Basic Races
Basic Classes
Starter Skills
Starter Abilities
Starter Items
Starter NPCs
Starter Quests
Basic Enemies
```

This makes development dramatically easier.

---

# 88. Database Environment

Development:

```text
world_seed_dev
```

Testing:

```text
world_seed_test
```

Staging:

```text
world_seed_staging
```

Production:

```text
world_seed_prod
```

These databases must remain isolated.

---

# 89. Backup Requirements

Production should eventually support:

```text
Automated Daily Backups
Point-in-Time Recovery
Migration Backups
Disaster Recovery
```

Player data should never depend on a single database instance.

---

# 90. Data Integrity Rules

The backend must maintain these invariants:

```text
A character cannot own an item that does not exist.

A character cannot use an ability they do not possess.

A character cannot spend nonexistent currency.

A quest cannot be completed twice unless repeatable.

An item cannot occupy two inventory slots simultaneously.

A character cannot equip the same unique item in multiple places.

A deleted character cannot accidentally become an active player.

A combat event must reference a valid combat session.

A transaction must not partially complete.
```

---

# 91. Database Security

The database should never be directly exposed to the frontend.

Architecture:

```text
Frontend
    ↓
Backend API
    ↓
Database
```

Never:

```text
Frontend
    ↓
PostgreSQL
```

---

# 92. Sensitive Data

Passwords must never be stored directly.

Store:

```text
passwordHash
```

not:

```text
password
```

Other sensitive account information should be minimized.

---

# 93. Administrative Access

Administrative database access should be tightly restricted.

Normal game operations should use the application backend.

Admins should use controlled tools rather than manually editing production rows.

---

# 94. Auditability

Major mutations should have a record of:

```text
Who
What
When
Why
Before
After
```

For example:

```text
Character evolved

Actor:
player-123

Character:
character-456

From:
Human

To:
Enlightened Human

Timestamp:
...

Reason:
Evolution requirement satisfied
```

---

# 95. Scalability Strategy

The initial PostgreSQL database should remain relatively conventional.

Do not prematurely introduce:

```text
Database sharding
Microservices
Distributed transactions
Multiple databases
```

until actual performance requirements justify them.

Start with:

```text
One PostgreSQL database
One backend
One cache
```

and design the schema so it can evolve.

---

# 96. Future Partitioning

Large tables that may eventually become enormous include:

```text
GameEvent
CombatEvent
EconomyTransaction
WorldEvent
```

These may eventually require:

```text
Partitioning
Archival
Cold Storage
Event Retention Policies
```

---

# 97. Data Lifecycle

Not every piece of data needs to live forever.

Example:

```text
Active Character State
    ↓
Permanent

Economy Transactions
    ↓
Long-term

Combat Events
    ↓
Medium-term

Temporary Combat State
    ↓
Short-term
```

---

# 98. Recommended Database Lifecycle

```text
                PostgreSQL
                    │
        ┌───────────┼───────────┐
        ▼           ▼           ▼
     Current      History     Archive
      State       Events      Storage
```

---

# 99. Core Relationship Map

The most important relationships are:

```text
User
 │
 └── Player
      │
      └── Character
           │
           ├── Race
           ├── Classes
           ├── Attributes
           ├── Resources
           ├── Skills
           ├── Abilities
           ├── Power Systems
           ├── Inventory
           │    └── Items
           ├── Equipment
           │    └── Items
           ├── Quests
           ├── Relationships
           ├── Reputation
           ├── Achievements
           └── Titles
```

---

# 100. World Relationship Map

```text
World
 │
 ├── Regions
 │    └── Zones
 │         └── Locations
 │
 ├── NPCs
 │    ├── Factions
 │    ├── Dialogue
 │    ├── Quests
 │    └── Relationships
 │
 └── World Events
```

---

# 101. Combat Relationship Map

```text
Character
   │
   └── Combat Session
         │
         ├── Participants
         │
         └── Events
              │
              ├── Damage
              ├── Healing
              ├── Status
              ├── Ability
              └── Death
```

---

# 102. Progression Relationship Map

```text
Character
   │
   ├── XP
   ├── Level
   ├── Skills
   ├── Abilities
   ├── Classes
   ├── Race
   ├── Power Systems
   ├── Achievements
   └── Evolutions
```

---

# 103. First Database Milestone

The first working database should only implement:

```text
User
Player
Character

Race
ClassDefinition

AttributeDefinition
CharacterAttribute

ResourceDefinition
CharacterResource

SkillDefinition
CharacterSkill

AbilityDefinition
CharacterAbility
```

This provides the foundation for the character system.

---

# 104. Second Database Milestone

Add:

```text
ItemDefinition
ItemInstance

Inventory
InventorySlot

Equipment
EquipmentSlot
```

This enables:

```text
Loot
Inventory
Equipment
Character Stat Changes
```

---

# 105. Third Database Milestone

Add:

```text
World
Region
Zone
Location

NPC
Faction
Reputation

Dialogue
```

This creates the initial persistent world.

---

# 106. Fourth Database Milestone

Add:

```text
QuestDefinition
QuestObjective
CharacterQuest
CharacterQuestObjective
QuestReward
```

This connects gameplay progression to the world.

---

# 107. Fifth Database Milestone

Add:

```text
CombatSession
CombatParticipant
CombatEvent

CharacterStatusEffect
CharacterCooldown
```

This enables the combat engine.

---

# 108. Sixth Database Milestone

Add:

```text
EvolutionDefinition
EvolutionRequirement
PowerSystem
CharacterPowerSystem

AchievementDefinition
CharacterAchievement

TitleDefinition
CharacterTitle
```

This enables World Seed's deeper progression systems.

---

# 109. Seventh Database Milestone

Add:

```text
CurrencyDefinition
CurrencyAccount
EconomyTransaction

GameEvent
WorldEvent
```

This establishes the persistent economy and event architecture.

---

# 110. Final Target Architecture

The completed database should conceptually become:

```text
                         WORLD SEED DATABASE
                                  │
       ┌──────────────────────────┼──────────────────────────┐
       │                          │                          │
       ▼                          ▼                          ▼
   ACCOUNT                    CHARACTER                    WORLD
       │                          │                          │
 User → Player             Race / Class                 World
                              │                        Region
                         Attributes                    Zone
                         Resources                     Location
                         Skills                       NPC
                         Abilities                    Faction
                         Evolution                    Events
                              │
              ┌───────────────┼───────────────┐
              ▼               ▼               ▼
          INVENTORY        QUESTS          COMBAT
              │               │               │
            Items          Objectives      Sessions
          Equipment        Rewards         Participants
                              │               │
                              └───────┬───────┘
                                      ▼
                                GAME EVENTS
                                      │
                    ┌─────────────────┼─────────────────┐
                    ▼                 ▼                 ▼
                 Economy          Achievements      Progression
```

---

# 111. Database Design Rules

The following rules should be treated as architectural requirements.

### Rule 1 — Database owns persistent state.

### Rule 2 — Backend owns game rules.

### Rule 3 — Frontend never directly accesses PostgreSQL.

### Rule 4 — Definitions and instances remain separate.

### Rule 5 — Important mutations use transactions.

### Rule 6 — Important economic actions are logged.

### Rule 7 — Foreign keys protect persistent relationships.

### Rule 8 — JSON is used for flexible configuration, not as a substitute for relational modeling.

### Rule 9 — Temporary high-frequency state may live outside PostgreSQL.

### Rule 10 — The schema should support adding new game content without restructuring core tables.

---

# 112. Database North Star

The World Seed database should answer five questions at any time:

### Who is this?

```text
User
Player
Character
```

### What are they?

```text
Race
Class
Attributes
Skills
Abilities
Power Systems
```

### What do they have?

```text
Inventory
Equipment
Items
Currency
Titles
```

### What have they done?

```text
Quests
Achievements
Discoveries
Relationships
Events
```

### Where are they?

```text
World
Region
Zone
Location
Combat
```

If the database can reliably answer those questions, the backend can reconstruct the player's game state.

---

# 113. Final Architecture Principle

The World Seed database should **store the state of the world, not the logic of the world**.

The database should tell us:

```text
Character has 420 Mana.
Character owns this sword.
Character completed this quest.
Character knows this NPC.
Character is in this location.
Character has unlocked this ability.
```

The backend should determine:

```text
How much damage Fireball deals.
Whether the character can evolve.
Whether the sword can be equipped.
Whether the quest can be completed.
Whether the ability can be used.
What happens when an enemy dies.
```

This separation keeps the database stable while allowing the World Seed game engine to become increasingly sophisticated.

---

# 114. Immediate Implementation Target

The first actual implementation should be:

```text
Prisma Schema
       ↓
PostgreSQL
       ↓
Seed Data
       ↓
Character API
       ↓
Frontend Character UI
```

The first playable database-backed flow should be:

```text
Create User
    ↓
Create Player
    ↓
Create Character
    ↓
Choose Race
    ↓
Choose Class
    ↓
Generate Attributes
    ↓
Generate Resources
    ↓
Grant Starter Skills
    ↓
Grant Starter Abilities
    ↓
Create Inventory
    ↓
Create Equipment
    ↓
Place Character in Starting Location
    ↓
Persist Character
```

That becomes the first true **World Seed database vertical slice**.
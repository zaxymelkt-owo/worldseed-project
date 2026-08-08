# WORLD SEED

## Prisma Schema Implementation Document

**Project:** World Seed  
**Document:** Prisma Schema Implementation Specification  
**Version:** 1.0  
**Status:** Implementation Blueprint  
**Database:** PostgreSQL  
**ORM:** Prisma  
**Backend:** TypeScript / Node.js

---

# 1. Purpose

This document defines how the World Seed database architecture will be implemented using Prisma.

The purpose is to provide a single source of truth for:

- Prisma models
    
- Enums
    
- Relationships
    
- Foreign keys
    
- Indexes
    
- Unique constraints
    
- Cascading behavior
    
- JSON fields
    
- Timestamps
    
- Database migrations
    
- Seed data
    
- Development workflow
    

The schema should support the initial RPG systems while remaining flexible enough for World Seed to eventually become a persistent multiplayer RPG/MMORPG.

---

# 2. Implementation Philosophy

World Seed will use:

```text
TypeScript
      ↓
Prisma ORM
      ↓
PostgreSQL
```

The architecture is:

```text
Frontend
   ↓
API / WebSocket
   ↓
Game Services
   ↓
Prisma
   ↓
PostgreSQL
```

The frontend must never communicate directly with PostgreSQL.

---

# 3. Project Structure

Recommended backend structure:

```text
world-seed/
│
├── apps/
│   ├── client/
│   └── server/
│
├── packages/
│   ├── shared/
│   └── database/
│
├── prisma/
│   ├── schema.prisma
│   │
│   ├── seed.ts
│   │
│   ├── seeds/
│   │   ├── races.ts
│   │   ├── classes.ts
│   │   ├── attributes.ts
│   │   ├── resources.ts
│   │   ├── skills.ts
│   │   ├── abilities.ts
│   │   ├── items.ts
│   │   ├── quests.ts
│   │   ├── world.ts
│   │   ├── npcs.ts
│   │   └── dialogue.ts
│   │
│   └── migrations/
│
├── src/
│   ├── config/
│   ├── controllers/
│   ├── services/
│   ├── repositories/
│   ├── middleware/
│   ├── websocket/
│   └── server.ts
│
├── .env
├── .env.example
├── package.json
└── tsconfig.json
```

---

# 4. Prisma Configuration

The database should initially use:

```prisma
generator client {
  provider = "prisma-client-js"
}

datasource db {
  provider = "postgresql"
  url      = env("DATABASE_URL")
}
```

---

# 5. Environment Configuration

`.env`:

```env
DATABASE_URL="postgresql://USER:PASSWORD@HOST:5432/world_seed"
```

`.env.example`:

```env
DATABASE_URL="postgresql://USER:PASSWORD@HOST:5432/world_seed"
```

Never commit the actual `.env` file.

---

# 6. Naming Conventions

Use:

```text
PascalCase
```

for Prisma models.

Example:

```text
Character
ItemDefinition
QuestObjective
```

Use:

```text
camelCase
```

for fields.

Example:

```text
characterId
createdAt
maxDurability
```

Use explicit IDs where content definitions need stable references:

```text
human
fireball
iron_sword
starting_village
```

Runtime entities use generated UUIDs.

---

# 7. UUID Strategy

Runtime models:

```prisma
id String @id @default(uuid())
```

Content definitions:

```prisma
id String @id
```

Example:

```text
Character
    UUID

ItemInstance
    UUID

ItemDefinition
    "iron_sword"

AbilityDefinition
    "fireball"
```

This distinction is intentional.

---

# 8. Core Enums

World Seed should use Prisma enums for states that have a controlled set of values.

```prisma
enum QuestState {
  AVAILABLE
  ACTIVE
  COMPLETED
  FAILED
  ABANDONED
}

enum ItemCategory {
  WEAPON
  ARMOR
  ACCESSORY
  CONSUMABLE
  MATERIAL
  QUEST
  KEY
  TOOL
  MISC
}

enum EquipmentSlotType {
  HEAD
  CHEST
  HANDS
  LEGS
  FEET
  MAIN_HAND
  OFF_HAND
  NECK
  RING_1
  RING_2
  ACCESSORY
}

enum CharacterStatus {
  ACTIVE
  DEAD
  INACTIVE
  DELETED
}

enum CombatState {
  WAITING
  ACTIVE
  VICTORY
  DEFEAT
  ESCAPED
  CANCELLED
}
```

---

# 9. Why Enums Instead of Strings?

Use enums when the possible values are controlled.

Good:

```prisma
state QuestState
```

instead of:

```prisma
state String
```

Enums prevent invalid values such as:

```text
"COMPLETEDDDD"
"complet"
"quest_done"
```

However, flexible content types such as ability effects should remain strings or JSON.

---

# 10. User Model

```prisma
model User {
  id           String   @id @default(uuid())

  email        String?  @unique
  username     String   @unique
  passwordHash String?

  createdAt    DateTime @default(now())
  updatedAt    DateTime @updatedAt

  players      Player[]

  @@index([email])
}
```

---

# 11. Player Model

```prisma
model Player {
  id           String   @id @default(uuid())

  userId       String
  displayName  String

  createdAt    DateTime @default(now())
  updatedAt    DateTime @updatedAt
  lastActiveAt DateTime?

  user         User      @relation(
    fields: [userId],
    references: [id],
    onDelete: Cascade
  )

  characters   Character[]

  @@index([userId])
}
```

Deleting a User removes their Player profile.

---

# 12. Character Model

```prisma
model Character {
  id          String @id @default(uuid())

  playerId    String?

  name        String

  level       Int    @default(1)
  experience  BigInt @default(0)

  raceId      String?
  locationId  String?

  status      CharacterStatus @default(ACTIVE)

  createdAt   DateTime @default(now())
  updatedAt   DateTime @updatedAt

  player      Player?   @relation(
    fields: [playerId],
    references: [id],
    onDelete: SetNull
  )

  race        Race?     @relation(
    fields: [raceId],
    references: [id],
    onDelete: SetNull
  )

  location    Location? @relation(
    fields: [locationId],
    references: [id],
    onDelete: SetNull
  )

  classes     CharacterClass[]
  attributes  CharacterAttribute[]
  resources   CharacterResource[]

  skills      CharacterSkill[]
  abilities   CharacterAbility[]

  powerSystems CharacterPowerSystem[]

  inventories Inventory[]
  equipment   Equipment?

  quests      CharacterQuest[]

  relationships Relationship[]

  reputations Reputation[]

  achievements CharacterAchievement[]
  titles       CharacterTitle[]

  currencies  CurrencyAccount[]

  statusEffects CharacterStatusEffect[]
  cooldowns     CharacterCooldown[]

  @@index([playerId])
  @@index([raceId])
  @@index([locationId])
  @@index([status])
}
```

---

# 13. Race

```prisma
model Race {
  id          String @id

  name        String
  description String?

  playable    Boolean @default(true)

  data        Json?

  createdAt   DateTime @default(now())
  updatedAt   DateTime @updatedAt

  characters  Character[]

  evolutionsFrom EvolutionDefinition[] @relation("EvolutionSourceRace")
  evolutionsTo   EvolutionDefinition[] @relation("EvolutionTargetRace")
}
```

---

# 14. Class Definition

```prisma
model ClassDefinition {
  id          String @id

  name        String
  description String?

  data        Json?

  createdAt   DateTime @default(now())
  updatedAt   DateTime @updatedAt

  characters CharacterClass[]
}
```

---

# 15. Character Class

```prisma
model CharacterClass {
  id          String @id @default(uuid())

  characterId String
  classId     String

  level       Int    @default(1)
  experience BigInt @default(0)

  active      Boolean @default(true)

  character   Character       @relation(
    fields: [characterId],
    references: [id],
    onDelete: Cascade
  )

  class       ClassDefinition @relation(
    fields: [classId],
    references: [id]
  )

  @@unique([characterId, classId])
  @@index([characterId])
  @@index([classId])
}
```

---

# 16. Attribute Definition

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

# 17. Character Attribute

```prisma
model CharacterAttribute {
  id          String @id @default(uuid())

  characterId String
  attributeId String

  baseValue   Decimal @default(0)

  character   Character @relation(
    fields: [characterId],
    references: [id],
    onDelete: Cascade
  )

  attribute   AttributeDefinition @relation(
    fields: [attributeId],
    references: [id]
  )

  @@unique([characterId, attributeId])
  @@index([characterId])
}
```

---

# 18. Resource Definition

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

# 19. Character Resource

```prisma
model CharacterResource {
  id          String @id @default(uuid())

  characterId String
  resourceId  String

  current     Decimal
  maximum     Decimal

  regeneration Decimal @default(0)

  character   Character @relation(
    fields: [characterId],
    references: [id],
    onDelete: Cascade
  )

  resource    ResourceDefinition @relation(
    fields: [resourceId],
    references: [id]
  )

  @@unique([characterId, resourceId])
  @@index([characterId])
}
```

---

# 20. Skill Definition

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

# 21. Character Skill

```prisma
model CharacterSkill {
  id          String @id @default(uuid())

  characterId String
  skillId     String

  level       Int    @default(1)
  experience  BigInt @default(0)

  character   Character @relation(
    fields: [characterId],
    references: [id],
    onDelete: Cascade
  )

  skill       SkillDefinition @relation(
    fields: [skillId],
    references: [id]
  )

  @@unique([characterId, skillId])
  @@index([characterId])
}
```

---

# 22. Ability Definition

```prisma
model AbilityDefinition {
  id          String @id

  name        String
  description String?

  category    String?

  data        Json?

  characterAbilities CharacterAbility[]
  cooldowns CharacterCooldown[]
}
```

---

# 23. Character Ability

```prisma
model CharacterAbility {
  id          String @id @default(uuid())

  characterId String
  abilityId   String

  unlockedAt  DateTime @default(now())

  level       Int @default(1)

  character   Character @relation(
    fields: [characterId],
    references: [id],
    onDelete: Cascade
  )

  ability     AbilityDefinition @relation(
    fields: [abilityId],
    references: [id]
  )

  @@unique([characterId, abilityId])
  @@index([characterId])
}
```

---

# 24. Power System

```prisma
model PowerSystem {
  id          String @id

  name        String
  description String?

  data        Json?

  characters CharacterPowerSystem[]
}
```

---

# 25. Character Power System

```prisma
model CharacterPowerSystem {
  id            String @id @default(uuid())

  characterId   String
  powerSystemId String

  level         Int @default(1)

  data          Json?

  character     Character @relation(
    fields: [characterId],
    references: [id],
    onDelete: Cascade
  )

  powerSystem   PowerSystem @relation(
    fields: [powerSystemId],
    references: [id]
  )

  @@unique([characterId, powerSystemId])
  @@index([characterId])
}
```

---

# 26. Evolution Definition

```prisma
model EvolutionDefinition {
  id          String @id

  name        String
  description String?

  sourceRaceId String?
  targetRaceId String?

  data        Json?

  sourceRace Race? @relation(
    "EvolutionSourceRace",
    fields: [sourceRaceId],
    references: [id]
  )

  targetRace Race? @relation(
    "EvolutionTargetRace",
    fields: [targetRaceId],
    references: [id]
  )

  requirements EvolutionRequirement[]

  @@index([sourceRaceId])
  @@index([targetRaceId])
}
```

---

# 27. Evolution Requirement

```prisma
model EvolutionRequirement {
  id          String @id @default(uuid())

  evolutionId String

  type        String
  data        Json

  evolution   EvolutionDefinition @relation(
    fields: [evolutionId],
    references: [id],
    onDelete: Cascade
  )

  @@index([evolutionId])
}
```

---

# 28. Item Definition

```prisma
model ItemDefinition {
  id          String @id

  name        String
  description String?

  category    ItemCategory
  rarity      String?

  stackable   Boolean @default(false)
  maxStack    Int?

  data        Json?

  createdAt   DateTime @default(now())
  updatedAt   DateTime @updatedAt

  instances   ItemInstance[]
}
```

---

# 29. Item Instance

```prisma
model ItemInstance {
  id            String @id @default(uuid())

  definitionId  String

  quantity      Int @default(1)

  durability    Decimal?
  maxDurability Decimal?

  data          Json?

  definition    ItemDefinition @relation(
    fields: [definitionId],
    references: [id]
  )

  inventorySlot InventorySlot?
  equipmentSlot EquipmentSlot?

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

  character   Character @relation(
    fields: [characterId],
    references: [id],
    onDelete: Cascade
  )

  slots       InventorySlot[]

  @@index([characterId])
}
```

---

# 31. Inventory Slot

```prisma
model InventorySlot {
  id          String @id @default(uuid())

  inventoryId String
  itemId      String

  slotIndex   Int

  inventory   Inventory @relation(
    fields: [inventoryId],
    references: [id],
    onDelete: Cascade
  )

  item        ItemInstance @relation(
    fields: [itemId],
    references: [id],
    onDelete: Cascade
  )

  @@unique([inventoryId, slotIndex])
  @@unique([itemId])
  @@index([inventoryId])
}
```

---

# 32. Equipment

```prisma
model Equipment {
  id          String @id @default(uuid())

  characterId String @unique

  character   Character @relation(
    fields: [characterId],
    references: [id],
    onDelete: Cascade
  )

  slots       EquipmentSlot[]
}
```

---

# 33. Equipment Slot

```prisma
model EquipmentSlot {
  id          String @id @default(uuid())

  equipmentId String
  slot        EquipmentSlotType

  itemId      String? @unique

  equipment   Equipment @relation(
    fields: [equipmentId],
    references: [id],
    onDelete: Cascade
  )

  item        ItemInstance? @relation(
    fields: [itemId],
    references: [id],
    onDelete: SetNull
  )

  @@unique([equipmentId, slot])
}
```

---

# 34. Quest Definition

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

# 35. Quest Objective

```prisma
model QuestObjective {
  id          String @id

  questId     String

  type        String
  data        Json

  quest       QuestDefinition @relation(
    fields: [questId],
    references: [id],
    onDelete: Cascade
  )

  progress    CharacterQuestObjective[]

  @@index([questId])
}
```

---

# 36. Character Quest

```prisma
model CharacterQuest {
  id          String @id @default(uuid())

  characterId String
  questId     String

  state       QuestState @default(AVAILABLE)

  acceptedAt  DateTime?
  completedAt DateTime?

  character   Character @relation(
    fields: [characterId],
    references: [id],
    onDelete: Cascade
  )

  quest       QuestDefinition @relation(
    fields: [questId],
    references: [id]
  )

  objectives  CharacterQuestObjective[]

  @@unique([characterId, questId])
  @@index([characterId])
  @@index([state])
}
```

---

# 37. Character Quest Objective

```prisma
model CharacterQuestObjective {
  id               String @id @default(uuid())

  characterQuestId String
  objectiveId      String

  currentAmount    Int @default(0)
  completed        Boolean @default(false)

  characterQuest CharacterQuest @relation(
    fields: [characterQuestId],
    references: [id],
    onDelete: Cascade
  )

  objective QuestObjective @relation(
    fields: [objectiveId],
    references: [id]
  )

  @@unique([characterQuestId, objectiveId])
}
```

---

# 38. Quest Reward

```prisma
model QuestReward {
  id       String @id @default(uuid())

  questId  String

  type     String
  data     Json

  quest    QuestDefinition @relation(
    fields: [questId],
    references: [id],
    onDelete: Cascade
  )

  @@index([questId])
}
```

---

# 39. World Model

```prisma
model World {
  id          String @id

  name        String
  description String?

  data        Json?

  regions     Region[]
  events      WorldEvent[]
  states      WorldState[]
}
```

---

# 40. Region

```prisma
model Region {
  id       String @id

  worldId  String
  name     String

  data     Json?

  world    World @relation(
    fields: [worldId],
    references: [id],
    onDelete: Cascade
  )

  zones    Zone[]

  @@index([worldId])
}
```

---

# 41. Zone

```prisma
model Zone {
  id        String @id

  regionId  String
  name      String

  data      Json?

  region    Region @relation(
    fields: [regionId],
    references: [id],
    onDelete: Cascade
  )

  locations Location[]

  @@index([regionId])
}
```

---

# 42. Location

```prisma
model Location {
  id       String @id

  zoneId   String
  name     String

  x        Decimal?
  y        Decimal?
  z        Decimal?

  type     String

  data     Json?

  zone     Zone @relation(
    fields: [zoneId],
    references: [id],
    onDelete: Cascade
  )

  characters Character[]
  npcs       NPC[]

  @@index([zoneId])
}
```

---

# 43. NPC

```prisma
model NPC {
  id          String @id

  name        String

  locationId  String?
  factionId   String?

  data        Json?

  location    Location? @relation(
    fields: [locationId],
    references: [id],
    onDelete: SetNull
  )

  faction     Faction? @relation(
    fields: [factionId],
    references: [id],
    onDelete: SetNull
  )

  relationships Relationship[]

  @@index([locationId])
  @@index([factionId])
}
```

---

# 44. Faction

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

# 45. Reputation

```prisma
model Reputation {
  id          String @id @default(uuid())

  characterId String
  factionId   String

  value       Int @default(0)

  character   Character @relation(
    fields: [characterId],
    references: [id],
    onDelete: Cascade
  )

  faction     Faction @relation(
    fields: [factionId],
    references: [id]
  )

  @@unique([characterId, factionId])
  @@index([characterId])
  @@index([factionId])
}
```

---

# 46. Dialogue Definition

```prisma
model DialogueDefinition {
  id      String @id

  name    String?

  data    Json?

  nodes   DialogueNode[]
}
```

---

# 47. Dialogue Node

```prisma
model DialogueNode {
  id          String @id

  dialogueId  String

  speakerId   String?

  text        String

  data        Json?

  dialogue    DialogueDefinition @relation(
    fields: [dialogueId],
    references: [id],
    onDelete: Cascade
  )

  choices     DialogueChoice[]

  @@index([dialogueId])
}
```

---

# 48. Dialogue Choice

```prisma
model DialogueChoice {
  id          String @id

  nodeId      String
  nextNodeId  String?

  text        String

  conditions  Json?
  effects     Json?

  node        DialogueNode @relation(
    fields: [nodeId],
    references: [id],
    onDelete: Cascade
  )

  @@index([nodeId])
}
```

---

# 49. World State

```prisma
model WorldState {
  id        String @id

  worldId   String

  gameTime  BigInt

  weather   String?
  season    String?

  data      Json?

  updatedAt DateTime @updatedAt

  world     World @relation(
    fields: [worldId],
    references: [id],
    onDelete: Cascade
  )

  @@index([worldId])
}
```

---

# 50. World Event

```prisma
model WorldEvent {
  id          String @id @default(uuid())

  worldId     String

  type        String

  startedAt   DateTime
  endedAt     DateTime?

  data        Json

  world       World @relation(
    fields: [worldId],
    references: [id],
    onDelete: Cascade
  )

  @@index([worldId])
  @@index([type])
  @@index([startedAt])
}
```

---

# 51. Combat Session

```prisma
model CombatSession {
  id          String @id @default(uuid())

  state       CombatState @default(WAITING)

  startedAt   DateTime @default(now())
  endedAt     DateTime?

  data        Json?

  participants CombatParticipant[]
  events       CombatEvent[]

  @@index([state])
}
```

---

# 52. Combat Participant

```prisma
model CombatParticipant {
  id          String @id @default(uuid())

  combatId    String

  entityType  String
  entityId    String

  initiative  Decimal?

  combat      CombatSession @relation(
    fields: [combatId],
    references: [id],
    onDelete: Cascade
  )

  @@index([combatId])
  @@index([entityId])
}
```

---

# 53. Combat Event

```prisma
model CombatEvent {
  id          String @id @default(uuid())

  combatId    String

  type        String

  actorId     String?
  targetId    String?

  data        Json

  createdAt   DateTime @default(now())

  combat      CombatSession @relation(
    fields: [combatId],
    references: [id],
    onDelete: Cascade
  )

  @@index([combatId])
  @@index([createdAt])
}
```

---

# 54. Status Effects

```prisma
model CharacterStatusEffect {
  id          String @id @default(uuid())

  characterId String
  effectId    String

  stacks      Int @default(1)

  startedAt   DateTime @default(now())
  expiresAt   DateTime?

  data        Json?

  character   Character @relation(
    fields: [characterId],
    references: [id],
    onDelete: Cascade
  )

  @@index([characterId])
  @@index([expiresAt])
}
```

---

# 55. Cooldowns

```prisma
model CharacterCooldown {
  id          String @id @default(uuid())

  characterId String
  abilityId   String

  expiresAt   DateTime

  character   Character @relation(
    fields: [characterId],
    references: [id],
    onDelete: Cascade
  )

  ability     AbilityDefinition @relation(
    fields: [abilityId],
    references: [id]
  )

  @@unique([characterId, abilityId])
  @@index([expiresAt])
}
```

---

# 56. Currency Definition

```prisma
model CurrencyDefinition {
  id          String @id

  name        String
  description String?

  data        Json?

  accounts    CurrencyAccount[]
}
```

---

# 57. Currency Account

```prisma
model CurrencyAccount {
  id          String @id @default(uuid())

  characterId String
  currencyId  String

  balance     BigInt @default(0)

  character   Character @relation(
    fields: [characterId],
    references: [id],
    onDelete: Cascade
  )

  currency    CurrencyDefinition @relation(
    fields: [currencyId],
    references: [id]
  )

  @@unique([characterId, currencyId])
}
```

---

# 58. Economy Transaction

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

---

# 59. Achievement Definition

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

# 60. Character Achievement

```prisma
model CharacterAchievement {
  id            String @id @default(uuid())

  characterId   String
  achievementId String

  unlockedAt    DateTime @default(now())

  character     Character @relation(
    fields: [characterId],
    references: [id],
    onDelete: Cascade
  )

  achievement   AchievementDefinition @relation(
    fields: [achievementId],
    references: [id]
  )

  @@unique([characterId, achievementId])
}
```

---

# 61. Title Definition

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

# 62. Character Title

```prisma
model CharacterTitle {
  id          String @id @default(uuid())

  characterId String
  titleId     String

  unlockedAt  DateTime @default(now())

  equipped    Boolean @default(false)

  character   Character @relation(
    fields: [characterId],
    references: [id],
    onDelete: Cascade
  )

  title       TitleDefinition @relation(
    fields: [titleId],
    references: [id]
  )

  @@unique([characterId, titleId])
  @@index([characterId])
}
```

---

# 63. Game Event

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
  @@index([targetId])
  @@index([createdAt])
}
```

---

# 64. Relationship Model

The first implementation should keep relationships simple.

```prisma
model Relationship {
  id          String @id @default(uuid())

  sourceId    String
  targetId    String

  value       Int @default(0)

  state       String?

  data        Json?

  @@unique([sourceId, targetId])
  @@index([sourceId])
  @@index([targetId])
}
```

This model can later be replaced with a more sophisticated entity-reference system if NPC/NPC, NPC/Character, Character/Character, and faction relationships become important.

---

# 65. Important Prisma Design Decision

Do **not** attempt to make every possible game object a Prisma model immediately.

For example, the following should initially remain JSON/configuration:

```text
Ability Effects
NPC AI configuration
Dialogue conditions
Evolution requirements
Item modifiers
Skill formulas
Power-system-specific mechanics
```

This prevents the schema from becoming unnecessarily rigid.

---

# 66. Complete Initial `schema.prisma`

The models above should eventually be consolidated into:

```text
prisma/schema.prisma
```

The implementation should be organized in this order:

```text
1. Generator
2. Datasource
3. Enums
4. Account
5. Character
6. Progression
7. Items
8. Quests
9. World
10. NPC / Dialogue
11. Combat
12. Economy
13. Achievements
14. Events
```

---

# 67. Migration Strategy

Do not create one giant migration containing the entire final game.

Use incremental migrations.

Recommended:

```text
001_initial_account
002_character_core
003_progression
004_items_inventory
005_world
006_npcs_dialogue
007_quests
008_combat
009_economy
010_achievements
011_events
```

---

# 68. Migration 001 — Account

Create:

```text
User
Player
```

Test:

```text
User → Player
```

---

# 69. Migration 002 — Character Core

Create:

```text
Character
Race
ClassDefinition
CharacterClass

AttributeDefinition
CharacterAttribute

ResourceDefinition
CharacterResource
```

Test:

```text
Player
 ↓
Character
 ↓
Race
 ↓
Class
 ↓
Attributes
 ↓
Resources
```

---

# 70. Migration 003 — Progression

Create:

```text
SkillDefinition
CharacterSkill

AbilityDefinition
CharacterAbility

PowerSystem
CharacterPowerSystem

EvolutionDefinition
EvolutionRequirement
```

---

# 71. Migration 004 — Items

Create:

```text
ItemDefinition
ItemInstance

Inventory
InventorySlot

Equipment
EquipmentSlot
```

---

# 72. Migration 005 — World

Create:

```text
World
Region
Zone
Location
WorldState
WorldEvent
```

---

# 73. Migration 006 — NPC Systems

Create:

```text
NPC
Faction
Reputation
Relationship

DialogueDefinition
DialogueNode
DialogueChoice
```

---

# 74. Migration 007 — Quests

Create:

```text
QuestDefinition
QuestObjective
CharacterQuest
CharacterQuestObjective
QuestReward
```

---

# 75. Migration 008 — Combat

Create:

```text
CombatSession
CombatParticipant
CombatEvent

CharacterStatusEffect
CharacterCooldown
```

---

# 76. Migration 009 — Economy

Create:

```text
CurrencyDefinition
CurrencyAccount
EconomyTransaction
```

---

# 77. Migration 010 — Achievements

Create:

```text
AchievementDefinition
CharacterAchievement

TitleDefinition
CharacterTitle
```

---

# 78. Migration 011 — Events

Create:

```text
GameEvent
```

This should be the first foundation for global auditability.

---

# 79. Prisma Commands

Development:

```bash
npx prisma generate
```

Create migration:

```bash
npx prisma migrate dev --name initial
```

Open database UI:

```bash
npx prisma studio
```

Deploy migrations:

```bash
npx prisma migrate deploy
```

Seed:

```bash
npx prisma db seed
```

Reset development database:

```bash
npx prisma migrate reset
```

The reset command should **never** be used against production.

---

# 80. Seed Architecture

The seed system should be modular.

```text
prisma/
├── seed.ts
└── seeds/
    ├── races.ts
    ├── classes.ts
    ├── attributes.ts
    ├── resources.ts
    ├── skills.ts
    ├── abilities.ts
    ├── items.ts
    ├── world.ts
    ├── factions.ts
    ├── npcs.ts
    ├── quests.ts
    ├── achievements.ts
    └── titles.ts
```

---

# 81. Seed Execution

`seed.ts` should execute in dependency order:

```text
World
 ↓
Regions
 ↓
Zones
 ↓
Locations

Races
Classes
Attributes
Resources
Skills
Abilities
Power Systems
 ↓
Items
 ↓
Factions
NPCs
 ↓
Quests
 ↓
Achievements
Titles
```

---

# 82. Example Race Seed

```ts
await prisma.race.upsert({
  where: {
    id: "human",
  },
  update: {},
  create: {
    id: "human",
    name: "Human",
    description: "A versatile mortal species.",
    playable: true,
  },
});
```

Using `upsert` makes seeds repeatable.

---

# 83. Example Ability Seed

```ts
await prisma.abilityDefinition.upsert({
  where: {
    id: "fireball",
  },
  update: {},
  create: {
    id: "fireball",
    name: "Fireball",
    description: "Launches a projectile of magical flame.",
    category: "SPELL",
    data: {
      costs: {
        mana: 20,
      },
      cooldown: 5,
      targeting: {
        type: "single",
      },
      effects: [
        {
          type: "damage",
          element: "fire",
          power: 50,
        },
      ],
    },
  },
});
```

---

# 84. Example Item Seed

```ts
await prisma.itemDefinition.upsert({
  where: {
    id: "iron_sword",
  },
  update: {},
  create: {
    id: "iron_sword",
    name: "Iron Sword",
    description: "A simple iron sword.",
    category: "WEAPON",
    rarity: "COMMON",
    stackable: false,
    data: {
      weaponType: "sword",
      damage: 10,
    },
  },
});
```

---

# 85. Database Service

Create one shared Prisma client.

```ts
import { PrismaClient } from "@prisma/client";

export const prisma = new PrismaClient();
```

Do not create a new Prisma client for every request.

---

# 86. Repository Layer

Services should ideally avoid embedding raw Prisma queries everywhere.

Example:

```text
CharacterService
      ↓
CharacterRepository
      ↓
Prisma
```

This makes the backend easier to test and refactor.

---

# 87. Character Repository

Potential methods:

```ts
getCharacterById()

getCharacterWithState()

createCharacter()

updateCharacter()

deleteCharacter()

getCharacterAttributes()

getCharacterInventory()

getCharacterEquipment()
```

---

# 88. Character Service

The service contains game logic.

Example:

```text
CharacterService.create()
CharacterService.levelUp()
CharacterService.evolve()
CharacterService.learnSkill()
CharacterService.unlockAbility()
CharacterService.changeLocation()
```

The repository should not decide whether an evolution is valid.

The service should.

---

# 89. Transaction Example

A character evolution should use:

```ts
await prisma.$transaction(async (tx) => {
  // Validate requirements

  // Update character

  // Apply new race

  // Grant abilities

  // Update attributes

  // Create event
});
```

This ensures the evolution is atomic.

---

# 90. Character Creation Transaction

Character creation should create:

```text
Character
 ↓
Attributes
 ↓
Resources
 ↓
Starter Skills
 ↓
Starter Abilities
 ↓
Inventory
 ↓
Equipment
 ↓
Starter Items
```

All inside one transaction.

---

# 91. Example Character Creation Flow

```text
POST /characters
       ↓
Validate request
       ↓
Validate Race
       ↓
Validate Class
       ↓
Begin Transaction
       ↓
Create Character
       ↓
Create Attributes
       ↓
Create Resources
       ↓
Create Class
       ↓
Create Inventory
       ↓
Create Equipment
       ↓
Grant Starter Items
       ↓
Create Game Event
       ↓
Commit
```

---

# 92. Database Validation

Prisma constraints are not enough.

The service layer should also validate:

```text
Race is playable
Class is available
Character name is valid
Starting location exists
Required data exists
```

Database constraints provide integrity.

Business logic provides game rules.

---

# 93. Cascading Rules

Use:

```text
Cascade
```

for child data that has no meaning without its parent.

Examples:

```text
Character
 → CharacterSkill
 → CharacterAbility
 → CharacterAttribute
 → Inventory
```

Use:

```text
SetNull
```

when historical data should survive.

Examples:

```text
Character → Location
Character → Race
Character → Player
NPC → Location
NPC → Faction
```

---

# 94. Content Definition Deletion

Game definitions should generally **not be casually deleted**.

Instead of deleting:

```text
fireball
```

consider:

```text
enabled: false
```

or:

```text
deprecated: true
```

This prevents existing characters from referencing nonexistent content.

---

# 95. Recommended Definition Fields

As the content pipeline grows, definitions should eventually gain:

```prisma
enabled   Boolean @default(true)
version   Int     @default(1)
```

Potentially:

```text
createdAt
updatedAt
```

This is especially useful for live game balancing.

---

# 96. Content IDs

Content IDs should be stable.

Good:

```text
human
high_elf
fireball
iron_sword
starter_village
guild_adventurers
```

Avoid:

```text
race1
item37
ability999
```

Stable IDs make game data easier to maintain.

---

# 97. JSON Data Validation

Prisma's `Json` type does not validate its internal structure.

Therefore, the backend should use schemas.

Recommended:

```text
Zod
```

Example conceptual structure:

```ts
const AbilityDataSchema = z.object({
  costs: z.record(z.number()),
  cooldown: z.number(),
  targeting: z.object({
    type: z.string(),
  }),
  effects: z.array(z.object({
    type: z.string(),
  })),
});
```

---

# 98. Why Zod?

The combination becomes:

```text
PostgreSQL
    ↓
Prisma
    ↓
TypeScript
    ↓
Zod
```

Prisma validates database structure.

Zod validates flexible game content.

The service layer validates game rules.

---

# 99. Three Levels of Validation

World Seed should use:

```text
LEVEL 1
Database Integrity
```

Foreign keys, unique constraints, enums.

```text
LEVEL 2
Data Validation
```

Prisma + Zod.

```text
LEVEL 3
Game Rules
```

Services.

Example:

```text
Database:
Ability exists.

Zod:
Ability JSON is valid.

Game Service:
Character is actually allowed to use it.
```

---

# 100. Testing Strategy

The database implementation should have:

```text
Unit Tests
Integration Tests
Database Tests
Transaction Tests
Seed Tests
```

---

# 101. Required Database Tests

At minimum:

```text
Create user
Create player
Create character

Assign race
Assign class

Create inventory
Create item

Equip item
Unequip item

Unlock ability
Gain skill XP

Accept quest
Complete objective
Complete quest

Gain currency
Spend currency

Create relationship

Create combat
Complete combat

Unlock achievement
```

---

# 102. Migration Testing

Every migration should be tested against a clean database.

```text
Empty Database
      ↓
Migration 001
      ↓
Migration 002
      ↓
...
      ↓
Current Schema
```

The entire migration chain should work from scratch.

---

# 103. Seed Testing

A seed operation should be idempotent.

Running:

```bash
npx prisma db seed
```

once:

```text
100 definitions
```

Running it again:

```text
Still 100 definitions
```

not:

```text
200 definitions
```

---

# 104. Development Database

Recommended development environment:

```text
PostgreSQL
      +
Prisma Studio
      +
Seed Data
```

The developer should be able to completely recreate the database with:

```bash
npx prisma migrate reset
```

followed by the seed.

---

# 105. Production Rules

Production should:

```text
Never use migrate reset
Never use db push for schema management
Never expose DATABASE_URL
Never directly modify tables casually
Never delete content definitions without migration planning
```

Production schema changes should use:

```bash
npx prisma migrate deploy
```

---

# 106. `db push` Policy

`prisma db push` is acceptable for rapid prototyping.

It should not be the long-term production workflow.

Preferred:

```text
Development
    ↓
Migration
    ↓
Review
    ↓
Test
    ↓
Production
```

---

# 107. Prisma Client Generation

Whenever the schema changes:

```bash
npx prisma generate
```

This regenerates the TypeScript Prisma client.

In CI/CD, this should happen automatically during the build process.

---

# 108. Database Documentation

The schema itself should be treated as executable documentation.

Every model should have enough surrounding documentation to explain:

```text
What it represents
Why it exists
What owns it
What references it
Whether it is persistent
```

---

# 109. Database Versioning

The Git repository should track:

```text
schema.prisma
migrations/
seed scripts
Zod schemas
database tests
```

Never track:

```text
.env
production credentials
database passwords
```

---

# 110. First Implementation Scope

Do **not** implement every model at once.

The first playable vertical slice should contain only:

```text
User
Player
Character

Race
ClassDefinition
CharacterClass

AttributeDefinition
CharacterAttribute

ResourceDefinition
CharacterResource

SkillDefinition
CharacterSkill

AbilityDefinition
CharacterAbility

Inventory
InventorySlot

ItemDefinition
ItemInstance

World
Region
Zone
Location
```

This is enough to create a functional character entering the world.

---

# 111. First Vertical Slice

The first successful database operation should look like:

```text
Create Account
       ↓
Create Player
       ↓
Create Character
       ↓
Choose Human
       ↓
Choose Warrior
       ↓
Generate Attributes
       ↓
Generate HP / Stamina
       ↓
Grant Starter Skills
       ↓
Grant Starter Ability
       ↓
Create Inventory
       ↓
Create Equipment
       ↓
Grant Starter Sword
       ↓
Place Character in Starting Village
```

If this works end-to-end, the database foundation is working.

---

# 112. Second Vertical Slice

Add:

```text
NPC
 ↓
Dialogue
 ↓
Quest
 ↓
Objective
 ↓
Reward
 ↓
XP
 ↓
Level Up
```

---

# 113. Third Vertical Slice

Add:

```text
Enemy
 ↓
Combat
 ↓
Ability
 ↓
Damage
 ↓
Victory
 ↓
Loot
 ↓
XP
 ↓
Quest Progress
```

---

# 114. Fourth Vertical Slice

Add:

```text
Evolution
 ↓
Requirement Validation
 ↓
Race Change
 ↓
Ability Unlock
 ↓
Attribute Change
 ↓
Game Event
```

This becomes the first demonstration of World Seed's unique progression system.

---

# 115. Long-Term Schema Direction

The schema should eventually support:

```text
Characters
Classes
Races
Race Evolution
Class Evolution
Skills
Abilities
Power Systems
Magic Systems
Inventory
Equipment
Crafting
Gathering
Quests
Dialogue
NPC AI
Relationships
Factions
Reputation
World Events
Dynamic World State
Combat
Parties
Guilds
Trading
Economy
Achievements
Titles
Housing
Mounts
Pets
Summons
Social Systems
```

The initial schema should not attempt to fully implement all of these.

---

# 116. Final Prisma Architecture

The intended dependency graph is:

```text
                    PostgreSQL
                         │
                       Prisma
                         │
                  Database Layer
                         │
              ┌──────────┴──────────┐
              │                     │
        Repositories             Content
              │                     │
              ▼                     ▼
          Services             Seed Data
              │
       ┌──────┼──────┐
       ▼      ▼      ▼
   Character  World  Combat
     Service  Service Service
       │      │      │
       └──────┼──────┘
              ▼
           Backend API
              │
       ┌──────┴──────┐
       ▼             ▼
    Frontend      WebSocket
```

---

# 117. Implementation Rules

The following rules are mandatory for the World Seed database implementation:

1. **Prisma is the ORM and schema authority.**
    
2. **PostgreSQL is the persistent source of truth.**
    
3. **Runtime game logic belongs in services, not Prisma models.**
    
4. **Static definitions use stable string IDs.**
    
5. **Runtime entities use UUIDs.**
    
6. **Foreign keys enforce persistent relationships.**
    
7. **Unique constraints enforce identity rules.**
    
8. **JSON is used for flexible content, not everything.**
    
9. **Zod validates JSON-based content.**
    
10. **Transactions protect multi-table operations.**
    
11. **Seeds are idempotent.**
    
12. **Migrations are committed to Git.**
    
13. **Production uses migrations, never reset/push workflows.**
    
14. **Historical economic/game events should be preserved.**
    
15. **Content definitions should be deprecated rather than casually deleted.**
    

---

# 118. Definition of Done

The initial Prisma implementation is considered complete when:

```text
[ ] PostgreSQL database exists
[ ] Prisma is configured
[ ] schema.prisma compiles
[ ] Prisma Client generates successfully
[ ] Initial migration succeeds
[ ] Database can be reset
[ ] Seed script succeeds
[ ] Seed script is idempotent
[ ] User can be created
[ ] Player can be created
[ ] Character can be created
[ ] Race can be assigned
[ ] Class can be assigned
[ ] Attributes can be created
[ ] Resources can be created
[ ] Skills can be granted
[ ] Abilities can be granted
[ ] Inventory can be created
[ ] Items can be created
[ ] Equipment can be created
[ ] World location can be assigned
[ ] Prisma Studio can inspect the database
[ ] Database tests pass
```

---

# 119. Immediate Next Implementation

The next coding task should **not** be the entire database.

Implement this first:

```text
Phase 1
────────

PostgreSQL
    ↓
Prisma
    ↓
User
Player
Character
Race
Class
Attribute
Resource
Skill
Ability
    ↓
Seed Data
    ↓
Character Creation Service
```

Then connect it to:

```text
World Seed Frontend
        ↓
Character Creation UI
        ↓
Backend API
        ↓
Prisma
        ↓
PostgreSQL
```

Once that vertical slice works, Inventory/Equipment and World systems can be added without destabilizing the foundation.

---

# 120. World Seed Database Principle

The final implementation should follow one guiding principle:

> **The Prisma schema defines what World Seed remembers. The backend defines what World Seed does.**

The database remembers the character, world, inventory, progression, relationships, and history.

The backend determines how those things interact.

That separation gives World Seed a stable foundation on which increasingly complex RPG mechanics can be built.
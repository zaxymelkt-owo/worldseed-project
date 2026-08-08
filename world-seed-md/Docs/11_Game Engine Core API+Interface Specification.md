# WORLD SEED

## Game Engine Core API & Interface Specification

**Project:** World Seed  
**Document:** Game Engine Core API & Interface Specification  
**Version:** 1.0  
**Status:** Implementation Specification  
**Language:** TypeScript  
**Runtime:** Node.js  
**Database:** Prisma  
**Content:** JSON + Zod  
**Architecture:** Server-Authoritative, Data-Driven, Event-Driven

---

# 1. Purpose

This document defines the **public programming interfaces of the World Seed Game Engine**.

The previous:

> Game Engine Architecture & Systems Implementation Document

defined what the engine should contain.

This document defines **how those systems communicate in code**.

The primary goal is to establish stable contracts between:

```text
API
 ↓
Commands
 ↓
Game Engine
 ↓
Systems
 ↓
Events / Effects
 ↓
Persistence
```

The interfaces in this document should become the foundation for implementation.

---

# 2. Core Architectural Rule

World Seed follows:

```text
Content defines WHAT exists.

Engine defines HOW it behaves.

Database defines WHAT STATE currently exists.

Frontend displays STATE and submits COMMANDS.
```

Therefore:

```text
Frontend
   │
   │ Command
   ▼
Game Engine
   │
   ├── Content Registry
   ├── Game Systems
   ├── Rules
   └── Effects
   │
   ▼
Events
   │
   ▼
Persistence
   │
   ▼
Prisma
```

---

# 3. Recommended Package Structure

```text
packages/
│
├── content/
│   ├── schemas/
│   ├── definitions/
│   └── registry/
│
├── game-engine/
│   └── src/
│       │
│       ├── core/
│       │   ├── engine.ts
│       │   ├── context.ts
│       │   ├── system.ts
│       │   ├── errors.ts
│       │   └── result.ts
│       │
│       ├── commands/
│       │   ├── command.ts
│       │   ├── command-bus.ts
│       │   └── handlers/
│       │
│       ├── events/
│       │   ├── event.ts
│       │   ├── event-bus.ts
│       │   └── handlers/
│       │
│       ├── effects/
│       ├── requirements/
│       ├── queries/
│       ├── state/
│       ├── character/
│       ├── progression/
│       ├── abilities/
│       ├── combat/
│       ├── inventory/
│       ├── equipment/
│       ├── quests/
│       ├── dialogue/
│       ├── npc/
│       ├── world/
│       └── persistence/
│
└── server/
    ├── api/
    └── websocket/
```

---

# 4. Core Type Definitions

World Seed should use explicit branded identifiers rather than arbitrary strings where practical.

```ts
export type CharacterId = string & {
  readonly __brand: "CharacterId";
};

export type PlayerId = string & {
  readonly __brand: "PlayerId";
};

export type WorldId = string & {
  readonly __brand: "WorldId";
};

export type ItemId = string & {
  readonly __brand: "ItemId";
};

export type AbilityId = string & {
  readonly __brand: "AbilityId";
};

export type QuestId = string & {
  readonly __brand: "QuestId";
};

export type NPCId = string & {
  readonly __brand: "NPCId";
};
```

These prevent accidental mixing of identifiers.

---

# 5. Generic Identifier

For systems that operate on arbitrary content:

```ts
export type ContentId = string & {
  readonly __brand: "ContentId";
};
```

---

# 6. Game Result

Game operations should return structured results rather than throwing errors for normal gameplay failures.

```ts
export type Result<T, E = GameError> =
  | {
      success: true;
      value: T;
    }
  | {
      success: false;
      error: E;
    };
```

Example:

```ts
const result = await engine.execute(command);

if (!result.success) {
  console.log(result.error.code);
}
```

---

# 7. Game Error

```ts
export interface GameError {
  code: GameErrorCode;

  message: string;

  details?: Record<string, unknown>;
}
```

---

# 8. Error Codes

```ts
export enum GameErrorCode {
  UNKNOWN_ERROR = "UNKNOWN_ERROR",

  INVALID_COMMAND = "INVALID_COMMAND",

  CHARACTER_NOT_FOUND = "CHARACTER_NOT_FOUND",

  PLAYER_NOT_FOUND = "PLAYER_NOT_FOUND",

  INVALID_TARGET = "INVALID_TARGET",

  INVALID_LOCATION = "INVALID_LOCATION",

  REQUIREMENT_NOT_MET = "REQUIREMENT_NOT_MET",

  INSUFFICIENT_RESOURCE = "INSUFFICIENT_RESOURCE",

  INSUFFICIENT_MANA = "INSUFFICIENT_MANA",

  INSUFFICIENT_STAMINA = "INSUFFICIENT_STAMINA",

  ABILITY_ON_COOLDOWN = "ABILITY_ON_COOLDOWN",

  ABILITY_NOT_FOUND = "ABILITY_NOT_FOUND",

  ITEM_NOT_FOUND = "ITEM_NOT_FOUND",

  INVENTORY_FULL = "INVENTORY_FULL",

  INVALID_EQUIPMENT_SLOT = "INVALID_EQUIPMENT_SLOT",

  ITEM_NOT_EQUIPPABLE = "ITEM_NOT_EQUIPPABLE",

  QUEST_NOT_FOUND = "QUEST_NOT_FOUND",

  QUEST_NOT_AVAILABLE = "QUEST_NOT_AVAILABLE",

  QUEST_ALREADY_COMPLETED = "QUEST_ALREADY_COMPLETED",

  DIALOGUE_NOT_FOUND = "DIALOGUE_NOT_FOUND",

  NPC_NOT_FOUND = "NPC_NOT_FOUND",

  COMBAT_NOT_FOUND = "COMBAT_NOT_FOUND",

  NOT_IN_COMBAT = "NOT_IN_COMBAT",

  ALREADY_IN_COMBAT = "ALREADY_IN_COMBAT",

  INVALID_COMBAT_ACTION = "INVALID_COMBAT_ACTION",

  CHARACTER_DEFEATED = "CHARACTER_DEFEATED",

  EVOLUTION_NOT_AVAILABLE = "EVOLUTION_NOT_AVAILABLE",

  EVOLUTION_REQUIREMENT_NOT_MET =
    "EVOLUTION_REQUIREMENT_NOT_MET",

  INVALID_STATE = "INVALID_STATE",

  PERMISSION_DENIED = "PERMISSION_DENIED",

  DUPLICATE_REQUEST = "DUPLICATE_REQUEST",

  TRANSACTION_FAILED = "TRANSACTION_FAILED";
}
```

---

# 9. Game Context

Every system execution receives a controlled context.

```ts
export interface GameContext {
  readonly requestId: string;

  readonly worldId: WorldId;

  readonly actorId?: PlayerId;

  readonly timestamp: number;

  readonly content: ContentRegistry;

  readonly events: EventBus;

  readonly random: RandomService;

  readonly clock: GameClock;

  readonly logger: GameLogger;
}
```

---

# 10. Game System

Every major engine subsystem should implement a common interface.

```ts
export interface GameSystem {
  readonly id: string;

  initialize(
    context: SystemContext
  ): Promise<void>;

  shutdown(
    context: SystemContext
  ): Promise<void>;
}
```

---

# 11. System Context

```ts
export interface SystemContext {
  readonly config: EngineConfig;

  readonly logger: GameLogger;

  readonly content: ContentRegistry;
}
```

---

# 12. Engine Configuration

```ts
export interface EngineConfig {
  environment:
    | "development"
    | "test"
    | "staging"
    | "production";

  debug: boolean;

  simulationEnabled: boolean;

  enableContentHotReload: boolean;

  maxCommandExecutionTimeMs: number;
}
```

---

# 13. Game Engine

The central engine coordinates commands and systems.

```ts
export interface GameEngine {
  initialize(): Promise<void>;

  shutdown(): Promise<void>;

  execute<TPayload, TResult>(
    command: GameCommand<TPayload>
  ): Promise<Result<TResult>>;

  query<TQuery, TResult>(
    query: GameQuery<TQuery>
  ): Promise<Result<TResult>>;
}
```

---

# 14. Command

Commands represent requests to change game state.

```ts
export interface GameCommand<TPayload = unknown> {
  readonly type: string;

  readonly requestId: string;

  readonly actorId: PlayerId;

  readonly worldId: WorldId;

  readonly payload: TPayload;

  readonly timestamp: number;
}
```

---

# 15. Command Handler

```ts
export interface CommandHandler<
  TPayload,
  TResult
> {
  readonly commandType: string;

  execute(
    command: GameCommand<TPayload>,
    context: GameContext
  ): Promise<Result<TResult>>;
}
```

---

# 16. Command Bus

```ts
export interface CommandBus {
  register<TPayload, TResult>(
    handler: CommandHandler<TPayload, TResult>
  ): void;

  execute<TPayload, TResult>(
    command: GameCommand<TPayload>,
    context: GameContext
  ): Promise<Result<TResult>>;
}
```

---

# 17. Example Command

```ts
export interface UseAbilityPayload {
  abilityId: AbilityId;

  targetIds: string[];
}
```

Command:

```ts
const command: GameCommand<UseAbilityPayload> = {
  type: "USE_ABILITY",

  requestId: crypto.randomUUID(),

  actorId,

  worldId,

  timestamp: Date.now(),

  payload: {
    abilityId: "fireball" as AbilityId,

    targetIds: [
      "slime-42"
    ]
  }
};
```

---

# 18. Command Handler Example

```ts
export class UseAbilityHandler
  implements CommandHandler<
    UseAbilityPayload,
    AbilityExecutionResult
  >
{
  readonly commandType = "USE_ABILITY";

  async execute(
    command: GameCommand<UseAbilityPayload>,
    context: GameContext
  ): Promise<Result<AbilityExecutionResult>> {

    // Resolve character
    // Resolve ability
    // Validate requirements
    // Resolve targets
    // Execute effects
    // Emit events

    return {
      success: true,
      value: {
        abilityId: command.payload.abilityId,
        success: true
      }
    };
  }
}
```

---

# 19. Event

Events describe something that has already happened.

```ts
export interface GameEvent<TPayload = unknown> {
  readonly id: string;

  readonly type: string;

  readonly worldId: WorldId;

  readonly actorId?: PlayerId;

  readonly timestamp: number;

  readonly payload: TPayload;
}
```

---

# 20. Event Handler

```ts
export interface EventHandler<TPayload> {
  readonly eventType: string;

  handle(
    event: GameEvent<TPayload>,
    context: GameContext
  ): Promise<void>;
}
```

---

# 21. Event Bus

```ts
export interface EventBus {
  register<TPayload>(
    handler: EventHandler<TPayload>
  ): void;

  publish<TPayload>(
    event: GameEvent<TPayload>,
    context: GameContext
  ): Promise<void>;
}
```

---

# 22. Event Examples

```ts
export interface CharacterCreatedPayload {
  characterId: CharacterId;
}

export interface LevelUpPayload {
  characterId: CharacterId;

  previousLevel: number;

  newLevel: number;
}

export interface DamageDealtPayload {
  sourceId: string;

  targetId: string;

  amount: number;

  damageType: string;

  critical: boolean;
}
```

---

# 23. Effect

Effects represent state-changing operations.

```ts
export interface GameEffect<TConfig = unknown> {
  readonly type: string;

  execute(
    config: TConfig,
    context: EffectContext
  ): Promise<Result<EffectResult>>;
}
```

---

# 24. Effect Context

```ts
export interface EffectContext
  extends GameContext {

  readonly sourceId?: string;

  readonly targetIds: string[];
}
```

---

# 25. Effect Result

```ts
export interface EffectResult {
  readonly events: GameEvent[];

  readonly changes: StateChange[];
}
```

---

# 26. State Change

```ts
export interface StateChange {
  readonly type: string;

  readonly entityId: string;

  readonly before?: unknown;

  readonly after?: unknown;
}
```

---

# 27. Example Damage Effect

```ts
export interface DamageEffectConfig {
  amount: number;

  damageType: string;

  critical?: boolean;
}
```

The effect receives:

```text
Source
Target
Damage Configuration
```

and produces:

```text
DamageDealt
```

---

# 28. Requirement

Requirements determine whether an action is allowed.

```ts
export interface Requirement<TConfig = unknown> {
  readonly type: string;

  evaluate(
    config: TConfig,
    context: RequirementContext
  ): Promise<RequirementResult>;
}
```

---

# 29. Requirement Context

```ts
export interface RequirementContext
  extends GameContext {

  readonly characterId: CharacterId;
}
```

---

# 30. Requirement Result

```ts
export interface RequirementResult {
  readonly satisfied: boolean;

  readonly code?: string;

  readonly message?: string;

  readonly details?: Record<string, unknown>;
}
```

---

# 31. Requirement Examples

World Seed should support generic requirement types:

```text
LevelRequirement
AttributeRequirement
SkillRequirement
QuestRequirement
ItemRequirement
AbilityRequirement
LocationRequirement
FactionRequirement
ReputationRequirement
AchievementRequirement
RaceRequirement
ClassRequirement
```

---

# 32. Content Registry

The Content Registry is the engine's interface to static game definitions.

```ts
export interface ContentRegistry {

  getRace(
    id: string
  ): RaceDefinition | undefined;

  getClass(
    id: string
  ): ClassDefinition | undefined;

  getAbility(
    id: AbilityId
  ): AbilityDefinition | undefined;

  getItem(
    id: ItemId
  ): ItemDefinition | undefined;

  getQuest(
    id: QuestId
  ): QuestDefinition | undefined;

  getNPC(
    id: NPCId
  ): NPCDefinition | undefined;

  getDialogue(
    id: string
  ): DialogueDefinition | undefined;

  getLocation(
    id: string
  ): LocationDefinition | undefined;
}
```

---

# 33. Content Registry Lists

The registry should also support discovery.

```ts
export interface ContentRegistry {
  // ...

  getAbilities(): AbilityDefinition[];

  getItems(): ItemDefinition[];

  getQuests(): QuestDefinition[];

  getRaces(): RaceDefinition[];

  getClasses(): ClassDefinition[];

  getNPCs(): NPCDefinition[];
}
```

---

# 34. Character Repository

Runtime character state must be accessed through a repository.

```ts
export interface CharacterRepository {

  getById(
    id: CharacterId
  ): Promise<CharacterState | null>;

  save(
    character: CharacterState
  ): Promise<void>;

  delete(
    id: CharacterId
  ): Promise<void>;
}
```

---

# 35. Character State

```ts
export interface CharacterState {
  id: CharacterId;

  playerId: PlayerId;

  worldId: WorldId;

  name: string;

  raceId: string;

  classIds: string[];

  level: number;

  experience: number;

  attributes: AttributeState;

  resources: ResourceState;

  stats: StatState;

  skills: SkillState[];

  abilities: AbilityState[];

  statuses: StatusInstance[];

  titles: string[];

  locationId: string;

  defeated: boolean;
}
```

---

# 36. Attributes

```ts
export interface AttributeState {
  values: Record<string, number>;
}
```

This intentionally avoids hardcoding:

```text
Strength
Dexterity
Intelligence
```

into the engine.

---

# 37. Resources

```ts
export interface ResourceState {
  values: Record<
    string,
    ResourceValue
  >;
}
```

```ts
export interface ResourceValue {
  current: number;

  maximum: number;
}
```

---

# 38. Stats

```ts
export interface StatState {
  values: Record<string, number>;
}
```

---

# 39. Skills

```ts
export interface SkillState {
  skillId: string;

  level: number;

  experience: number;

  mastery: number;
}
```

---

# 40. Abilities

```ts
export interface AbilityState {
  abilityId: AbilityId;

  level: number;

  cooldownUntil?: number;

  uses?: number;
}
```

---

# 41. Status

```ts
export interface StatusInstance {
  id: string;

  statusId: string;

  sourceId?: string;

  stacks: number;

  intensity: number;

  appliedAt: number;

  expiresAt?: number;
}
```

---

# 42. Inventory Interface

```ts
export interface InventoryService {

  getInventory(
    characterId: CharacterId
  ): Promise<InventoryState>;

  addItem(
    characterId: CharacterId,
    item: ItemInstance
  ): Promise<Result<void>>;

  removeItem(
    characterId: CharacterId,
    itemInstanceId: string
  ): Promise<Result<void>>;

  consumeItem(
    characterId: CharacterId,
    itemInstanceId: string
  ): Promise<Result<void>>;
}
```

---

# 43. Inventory State

```ts
export interface InventoryState {
  characterId: CharacterId;

  slots: InventorySlot[];

  capacity: number;

  weight: number;

  maximumWeight: number;
}
```

---

# 44. Inventory Slot

```ts
export interface InventorySlot {
  slot: number;

  item?: ItemInstance;
}
```

---

# 45. Item Instance

```ts
export interface ItemInstance {
  id: string;

  definitionId: ItemId;

  quantity: number;

  durability?: number;

  enhancementLevel?: number;

  customData?: Record<string, unknown>;
}
```

---

# 46. Item Definition

The content system owns:

```ts
export interface ItemDefinition {
  id: ItemId;

  name: string;

  type: string;

  stackable: boolean;

  maxStack: number;

  weight: number;

  effects?: EffectDefinition[];

  equipment?: EquipmentDefinition;
}
```

---

# 47. Equipment Service

```ts
export interface EquipmentService {

  getEquipment(
    characterId: CharacterId
  ): Promise<EquipmentState>;

  equip(
    characterId: CharacterId,
    itemInstanceId: string
  ): Promise<Result<EquipmentResult>>;

  unequip(
    characterId: CharacterId,
    slot: EquipmentSlot
  ): Promise<Result<EquipmentResult>>;
}
```

---

# 48. Equipment Slot

The engine should allow content-defined slots while providing common defaults.

```ts
export type EquipmentSlot =
  | "HEAD"
  | "CHEST"
  | "LEGS"
  | "FEET"
  | "HANDS"
  | "MAIN_HAND"
  | "OFF_HAND"
  | "ACCESSORY_1"
  | "ACCESSORY_2"
  | "ACCESSORY_3";
```

---

# 49. Equipment State

```ts
export interface EquipmentState {
  characterId: CharacterId;

  slots: Record<
    EquipmentSlot,
    ItemInstance | undefined
  >;
}
```

---

# 50. Ability Service

```ts
export interface AbilityService {

  getAvailableAbilities(
    characterId: CharacterId
  ): Promise<AbilityState[]>;

  canUse(
    characterId: CharacterId,
    abilityId: AbilityId,
    targetIds: string[]
  ): Promise<RequirementResult>;

  use(
    characterId: CharacterId,
    abilityId: AbilityId,
    targetIds: string[],
    context: GameContext
  ): Promise<Result<AbilityExecutionResult>>;
}
```

---

# 51. Ability Execution Result

```ts
export interface AbilityExecutionResult {
  abilityId: AbilityId;

  success: boolean;

  effects: EffectResult[];

  events: GameEvent[];
}
```

---

# 52. Progression Service

```ts
export interface ProgressionService {

  grantExperience(
    characterId: CharacterId,
    amount: number
  ): Promise<Result<ProgressionResult>>;

  getProgression(
    characterId: CharacterId
  ): Promise<CharacterProgression>;

  levelUp(
    characterId: CharacterId
  ): Promise<Result<LevelUpResult>>;
}
```

---

# 53. Character Progression

```ts
export interface CharacterProgression {
  level: number;

  experience: number;

  experienceToNextLevel: number;

  availableSkillPoints: number;

  availableAttributePoints: number;
}
```

---

# 54. Evolution Service

```ts
export interface EvolutionService {

  getAvailableEvolutions(
    characterId: CharacterId
  ): Promise<EvolutionOption[]>;

  canEvolve(
    characterId: CharacterId,
    evolutionId: string
  ): Promise<RequirementResult>;

  evolve(
    characterId: CharacterId,
    evolutionId: string
  ): Promise<Result<EvolutionResult>>;
}
```

---

# 55. Evolution Result

```ts
export interface EvolutionResult {
  previousRaceId?: string;

  newRaceId?: string;

  previousClassIds: string[];

  newClassIds: string[];

  unlockedAbilities: AbilityId[];

  events: GameEvent[];
}
```

---

# 56. Quest Service

```ts
export interface QuestService {

  getQuestLog(
    characterId: CharacterId
  ): Promise<QuestLog>;

  getAvailableQuests(
    characterId: CharacterId
  ): Promise<QuestDefinition[]>;

  acceptQuest(
    characterId: CharacterId,
    questId: QuestId
  ): Promise<Result<QuestState>>;

  abandonQuest(
    characterId: CharacterId,
    questId: QuestId
  ): Promise<Result<void>>;
}
```

---

# 57. Quest State

```ts
export interface QuestState {
  questId: QuestId;

  status:
    | "ACCEPTED"
    | "IN_PROGRESS"
    | "COMPLETED"
    | "FAILED";

  objectives: ObjectiveState[];

  acceptedAt: number;

  completedAt?: number;
}
```

---

# 58. Objective State

```ts
export interface ObjectiveState {
  objectiveId: string;

  current: number;

  required: number;

  completed: boolean;
}
```

---

# 59. Dialogue Service

```ts
export interface DialogueService {

  start(
    characterId: CharacterId,
    npcId: NPCId
  ): Promise<Result<DialogueSession>>;

  choose(
    sessionId: string,
    choiceId: string
  ): Promise<Result<DialogueNode>>;

  end(
    sessionId: string
  ): Promise<Result<void>>;
}
```

---

# 60. Dialogue Session

```ts
export interface DialogueSession {
  id: string;

  characterId: CharacterId;

  npcId: NPCId;

  dialogueId: string;

  currentNodeId: string;

  startedAt: number;
}
```

---

# 61. Combat Service

```ts
export interface CombatService {

  createCombat(
    request: CreateCombatRequest
  ): Promise<Result<CombatState>>;

  getCombat(
    combatId: string
  ): Promise<CombatState | null>;

  submitAction(
    combatId: string,
    action: CombatAction
  ): Promise<Result<CombatActionResult>>;

  endCombat(
    combatId: string
  ): Promise<Result<CombatResult>>;
}
```

---

# 62. Combat Action

```ts
export interface CombatAction {
  type:
    | "ATTACK"
    | "ABILITY"
    | "ITEM"
    | "DEFEND"
    | "FLEE"
    | "PASS";

  actorId: string;

  targetIds: string[];

  abilityId?: AbilityId;

  itemInstanceId?: string;
}
```

---

# 63. Combat State

```ts
export interface CombatState {
  id: string;

  worldId: WorldId;

  participants: CombatParticipant[];

  turnNumber: number;

  activeParticipantId: string;

  phase:
    | "INITIALIZING"
    | "ACTIVE"
    | "RESOLVING"
    | "ENDING"
    | "COMPLETED";

  log: CombatLogEntry[];

  result?: CombatResult;
}
```

---

# 64. Combat Participant

```ts
export interface CombatParticipant {
  id: string;

  type:
    | "CHARACTER"
    | "NPC"
    | "MONSTER";

  currentHp: number;

  maximumHp: number;

  alive: boolean;
}
```

---

# 65. Combat Result

```ts
export interface CombatResult {
  winnerIds: string[];

  defeatedIds: string[];

  experienceGained: number;

  rewards: RewardResult[];

  events: GameEvent[];
}
```

---

# 66. Combat Log

```ts
export interface CombatLogEntry {
  timestamp: number;

  actorId: string;

  action: string;

  targetIds: string[];

  result?: unknown;
}
```

---

# 67. World Service

```ts
export interface WorldService {

  getWorld(
    worldId: WorldId
  ): Promise<WorldState>;

  getLocation(
    locationId: string
  ): Promise<LocationState>;

  moveCharacter(
    characterId: CharacterId,
    destinationId: string
  ): Promise<Result<MovementResult>>;

  advanceTime(
    worldId: WorldId,
    amount: number
  ): Promise<Result<void>>;
}
```

---

# 68. World State

```ts
export interface WorldState {
  worldId: WorldId;

  currentTime: number;

  season: string;

  weather: string;

  activeEvents: string[];

  globalFlags: Record<string, unknown>;
}
```

---

# 69. Location State

```ts
export interface LocationState {
  id: string;

  definitionId: string;

  parentLocationId?: string;

  characterIds: CharacterId[];

  npcIds: NPCId[];
}
```

---

# 70. Movement Result

```ts
export interface MovementResult {
  previousLocationId: string;

  newLocationId: string;

  travelTime: number;
}
```

---

# 71. NPC Service

```ts
export interface NPCService {

  getNPC(
    npcId: NPCId
  ): Promise<NPCState | null>;

  getNearbyNPCs(
    locationId: string
  ): Promise<NPCState[]>;

  updateNPC(
    npcId: NPCId,
    changes: Partial<NPCState>
  ): Promise<Result<void>>;
}
```

---

# 72. NPC State

```ts
export interface NPCState {
  id: NPCId;

  definitionId: string;

  locationId: string;

  currentHp: number;

  disposition: number;

  factionId?: string;

  currentActivity?: string;

  flags: Record<string, boolean>;
}
```

---

# 73. Random Service

All gameplay randomness should pass through a common interface.

```ts
export interface RandomService {

  next(): number;

  integer(
    min: number,
    max: number
  ): number;

  chance(
    probability: number
  ): boolean;

  pick<T>(
    values: T[]
  ): T;
}
```

---

# 74. Seeded Random Service

Testing should support deterministic randomness.

```ts
export interface SeededRandomService
  extends RandomService {

  readonly seed: number;
}
```

---

# 75. Game Clock

```ts
export interface GameClock {

  now(): number;

  getGameDate(): GameDate;

  advance(
    amount: number
  ): void;
}
```

---

# 76. Game Date

```ts
export interface GameDate {
  year: number;

  month: number;

  day: number;

  hour: number;

  minute: number;

  season: string;
}
```

---

# 77. Logger

```ts
export interface GameLogger {

  debug(
    message: string,
    metadata?: Record<string, unknown>
  ): void;

  info(
    message: string,
    metadata?: Record<string, unknown>
  ): void;

  warn(
    message: string,
    metadata?: Record<string, unknown>
  ): void;

  error(
    message: string,
    metadata?: Record<string, unknown>
  ): void;
}
```

---

# 78. Persistence Interface

The engine should not directly depend on Prisma.

Instead:

```ts
export interface PersistenceService {

  transaction<T>(
    operation: (
      tx: TransactionContext
    ) => Promise<T>
  ): Promise<T>;
}
```

---

# 79. Transaction Context

```ts
export interface TransactionContext {

  characters: CharacterRepository;

  inventories: InventoryRepository;

  equipment: EquipmentRepository;

  quests: QuestRepository;

  combats: CombatRepository;

  events: EventRepository;
}
```

Prisma becomes one implementation of these interfaces.

---

# 80. Event Repository

```ts
export interface EventRepository {

  append(
    event: GameEvent
  ): Promise<void>;

  getById(
    eventId: string
  ): Promise<GameEvent | null>;

  getForCharacter(
    characterId: CharacterId
  ): Promise<GameEvent[]>;
}
```

---

# 81. Idempotency Service

```ts
export interface IdempotencyService {

  hasProcessed(
    requestId: string
  ): Promise<boolean>;

  getResult(
    requestId: string
  ): Promise<unknown | null>;

  storeResult(
    requestId: string,
    result: unknown
  ): Promise<void>;
}
```

---

# 82. Command Execution Pipeline

Every command should follow:

```text
REQUEST
 ↓
Authentication
 ↓
Command Validation
 ↓
Idempotency Check
 ↓
Create GameContext
 ↓
Execute Handler
 ↓
Generate Events
 ↓
Apply State Changes
 ↓
Persist Transaction
 ↓
Store Idempotency Result
 ↓
Return Result
```

---

# 83. Command Middleware

The Command Bus should support middleware.

```ts
export interface CommandMiddleware {

  execute<T>(
    command: GameCommand,
    context: GameContext,
    next: () => Promise<Result<T>>
  ): Promise<Result<T>>;
}
```

---

# 84. Middleware Examples

```text
AuthenticationMiddleware
LoggingMiddleware
IdempotencyMiddleware
ValidationMiddleware
TransactionMiddleware
PerformanceMiddleware
```

---

# 85. Engine Middleware Pipeline

```text
Command
 ↓
Authentication
 ↓
Validation
 ↓
Idempotency
 ↓
Logging
 ↓
Transaction
 ↓
Handler
 ↓
Events
```

---

# 86. Query Interface

Queries read state without modifying it.

```ts
export interface GameQuery<TPayload = unknown> {
  readonly type: string;

  readonly actorId: PlayerId;

  readonly worldId: WorldId;

  readonly payload: TPayload;
}
```

---

# 87. Query Handler

```ts
export interface QueryHandler<
  TPayload,
  TResult
> {
  readonly queryType: string;

  execute(
    query: GameQuery<TPayload>,
    context: GameContext
  ): Promise<Result<TResult>>;
}
```

---

# 88. Query Bus

```ts
export interface QueryBus {

  register<TPayload, TResult>(
    handler: QueryHandler<TPayload, TResult>
  ): void;

  execute<TPayload, TResult>(
    query: GameQuery<TPayload>,
    context: GameContext
  ): Promise<Result<TResult>>;
}
```

---

# 89. Common Queries

```text
GET_CHARACTER
GET_CHARACTER_STATS
GET_INVENTORY
GET_EQUIPMENT
GET_ABILITIES
GET_SKILLS
GET_QUEST_LOG
GET_AVAILABLE_QUESTS
GET_AVAILABLE_EVOLUTIONS
GET_LOCATION
GET_NEARBY_NPCS
GET_COMBAT
GET_DIALOGUE
```

---

# 90. Content Definition Contract

Content definitions should be separate from runtime state.

Example:

```ts
export interface AbilityDefinition {
  id: AbilityId;

  name: string;

  description: string;

  targeting: TargetingDefinition;

  costs: ResourceCost[];

  cooldown?: number;

  requirements: RequirementDefinition[];

  effects: EffectDefinition[];
}
```

---

# 91. Resource Cost

```ts
export interface ResourceCost {
  resourceId: string;

  amount: number;
}
```

---

# 92. Effect Definition

```ts
export interface EffectDefinition {
  type: string;

  config: Record<string, unknown>;
}
```

---

# 93. Requirement Definition

```ts
export interface RequirementDefinition {
  type: string;

  config: Record<string, unknown>;
}
```

---

# 94. Targeting Definition

```ts
export interface TargetingDefinition {
  mode:
    | "SELF"
    | "SINGLE"
    | "MULTIPLE"
    | "AREA"
    | "ALL_ALLIES"
    | "ALL_ENEMIES";

  range?: number;

  maxTargets?: number;
}
```

---

# 95. Effect Registry

Effects should be registered at startup.

```ts
export interface EffectRegistry {

  register<TConfig>(
    effect: GameEffect<TConfig>
  ): void;

  get<TConfig>(
    type: string
  ): GameEffect<TConfig> | undefined;
}
```

---

# 96. Requirement Registry

```ts
export interface RequirementRegistry {

  register<TConfig>(
    requirement: Requirement<TConfig>
  ): void;

  get<TConfig>(
    type: string
  ): Requirement<TConfig> | undefined;
}
```

---

# 97. Example Effect Registration

```ts
effectRegistry.register(
  new DamageEffect()
);

effectRegistry.register(
  new HealEffect()
);

effectRegistry.register(
  new ApplyStatusEffect()
);

effectRegistry.register(
  new ModifyStatEffect()
);
```

---

# 98. Example Requirement Registration

```ts
requirementRegistry.register(
  new LevelRequirement()
);

requirementRegistry.register(
  new AttributeRequirement()
);

requirementRegistry.register(
  new QuestRequirement()
);

requirementRegistry.register(
  new ItemRequirement()
);
```

---

# 99. Generic Effect Execution

An ability can then be interpreted generically:

```ts
for (const definition of ability.effects) {

  const effect =
    effects.get(definition.type);

  if (!effect) {
    throw new Error(
      `Unknown effect: ${definition.type}`
    );
  }

  await effect.execute(
    definition.config,
    context
  );
}
```

This is one of the most important architectural mechanisms in World Seed.

---

# 100. Generic Requirement Evaluation

```ts
for (
  const definition
  of ability.requirements
) {

  const requirement =
    requirements.get(definition.type);

  if (!requirement) {
    return {
      success: false,
      error: {
        code: GameErrorCode.INVALID_STATE,
        message:
          `Unknown requirement: ${definition.type}`
      }
    };
  }

  const result =
    await requirement.evaluate(
      definition.config,
      context
    );

  if (!result.satisfied) {
    return {
      success: false,
      error: {
        code:
          GameErrorCode.REQUIREMENT_NOT_MET,

        message:
          result.message ??
          "Requirement not met"
      }
    };
  }
}
```

---

# 101. System Registration

The engine should use dependency injection.

```ts
export interface EngineContainer {

  commandBus: CommandBus;

  queryBus: QueryBus;

  eventBus: EventBus;

  content: ContentRegistry;

  effects: EffectRegistry;

  requirements: RequirementRegistry;

  persistence: PersistenceService;

  characters: CharacterRepository;

  inventories: InventoryRepository;

  equipment: EquipmentRepository;
}
```

---

# 102. Engine Bootstrap

Conceptually:

```ts
const container =
  createEngineContainer(config);

registerCoreSystems(container);

registerCharacterSystems(container);

registerCombatSystems(container);

registerQuestSystems(container);

registerWorldSystems(container);

await engine.initialize();
```

---

# 103. Repository Dependency Rule

Systems depend on interfaces.

Correct:

```text
CharacterService
      ↓
CharacterRepository
      ↓
Interface
      ↓
Prisma Implementation
```

Incorrect:

```text
CharacterService
      ↓
PrismaClient
```

This makes the engine testable.

---

# 104. Prisma Adapter

The database layer can implement:

```ts
export class PrismaCharacterRepository
  implements CharacterRepository {

  constructor(
    private readonly prisma: PrismaClient
  ) {}

  async getById(
    id: CharacterId
  ): Promise<CharacterState | null> {

    // Prisma query
    // Map database entity
    // Return engine state

  }

  async save(
    character: CharacterState
  ): Promise<void> {

    // Prisma transaction

  }
}
```

---

# 105. Database Mapping

Do not expose Prisma models directly to the engine.

Use:

```text
Prisma Model
 ↓
Mapper
 ↓
Game State
```

Example:

```ts
function mapCharacter(
  model: PrismaCharacter
): CharacterState {
  // ...
}
```

---

# 106. Why Mapping Matters

This prevents database schema decisions from leaking into gameplay code.

The database may store:

```text
JSON
relations
normalized tables
```

while the engine sees:

```text
CharacterState
```

---

# 107. State Mutation Rule

Systems should never mutate arbitrary state objects from outside their ownership.

Bad:

```ts
character.hp -= 50;
```

Better:

```ts
resourceService.consume(
  characterId,
  "HP",
  50
);
```

or:

```ts
effectEngine.execute(
  damageEffect
);
```

This keeps state transitions controlled.

---

# 108. State Ownership

Suggested ownership:

```text
Character System
 → identity
 → progression

Stats System
 → derived stats

Resource System
 → HP / Mana / etc.

Inventory System
 → item ownership

Equipment System
 → equipped items

Quest System
 → quest progress

Combat System
 → combat state

World System
 → world state
```

---

# 109. No Hidden Side Effects

A method such as:

```ts
characterService.levelUp()
```

should not secretly:

```text
change inventory
change quests
unlock unrelated content
modify reputation
```

unless those changes are explicit effects/events.

---

# 110. Event Ordering

Events generated by a command should have deterministic ordering.

Example:

```text
AbilityUsed
 ↓
ResourceConsumed
 ↓
DamageDealt
 ↓
StatusApplied
```

This ordering should be preserved when necessary.

---

# 111. Event Metadata

Events may include correlation information.

```ts
export interface GameEventMetadata {
  requestId: string;

  commandType?: string;

  parentEventId?: string;

  sourceSystem?: string;
}
```

Then:

```ts
export interface GameEvent<TPayload = unknown> {
  id: string;

  type: string;

  worldId: WorldId;

  actorId?: PlayerId;

  timestamp: number;

  metadata: GameEventMetadata;

  payload: TPayload;
}
```

---

# 112. Correlation

Example:

```text
USE_ABILITY request_123
       │
       ├── AbilityUsed
       │
       ├── ManaConsumed
       │
       ├── DamageDealt
       │
       └── StatusApplied
```

All events contain:

```text
requestId = request_123
```

This makes debugging much easier.

---

# 113. Transaction Boundary

The command handler should define the logical transaction.

Example:

```text
USE_ABILITY
 ├── Validate
 ├── Consume Mana
 ├── Deal Damage
 ├── Apply Status
 ├── Generate Events
 └── Persist
```

Either the complete operation succeeds or the state rolls back.

---

# 114. Read Models

For complicated UI screens, use dedicated read models.

Example:

```ts
export interface CharacterOverview {
  identity: CharacterIdentity;

  progression: CharacterProgression;

  stats: StatState;

  equipment: EquipmentState;

  resources: ResourceState;

  statuses: StatusInstance[];
}
```

The frontend can retrieve this with:

```text
GET_CHARACTER_OVERVIEW
```

instead of making many requests.

---

# 115. API DTO Boundary

The HTTP/WebSocket layer should use DTOs.

```text
Frontend DTO
 ↓
API Validation
 ↓
Game Command
```

Never pass arbitrary HTTP bodies directly into the engine.

---

# 116. Validation

Use Zod for external input validation.

Example:

```ts
const UseAbilitySchema = z.object({
  abilityId: z.string(),

  targetIds: z.array(
    z.string()
  )
});
```

Then convert:

```text
DTO
 ↓
Validated DTO
 ↓
GameCommand
```

---

# 117. Content Validation

Content should also be validated before entering the engine.

```text
JSON
 ↓
Zod
 ↓
Schema Validation
 ↓
Semantic Validation
 ↓
Content Registry
```

---

# 118. Semantic Validation

Schema validation checks:

```text
"cooldown" is a number
```

Semantic validation checks:

```text
Ability does not reference nonexistent effect.
```

Both are required.

---

# 119. Engine Startup Validation

Startup should fail if invalid content exists.

Example:

```text
Ability "fireball"
references
"ApplyBurning"

but ApplyBurning does not exist.
```

The engine should reject the content rather than discover the problem during gameplay.

---

# 120. System Lifecycle

Every system follows:

```text
REGISTER
 ↓
VALIDATE
 ↓
INITIALIZE
 ↓
RUN
 ↓
SHUTDOWN
```

---

# 121. System Dependencies

Systems may declare dependencies.

```ts
export interface SystemDefinition
  extends GameSystem {

  readonly dependencies: string[];
}
```

Example:

```text
Combat
depends on:
- Character
- Ability
- Effects
- Stats
```

---

# 122. Dependency Resolution

The engine initializes systems in dependency order.

```text
Core
 ↓
Content
 ↓
Character
 ↓
Stats
 ↓
Effects
 ↓
Abilities
 ↓
Combat
```

---

# 123. Circular Dependency Prevention

The engine should reject:

```text
A → B
B → A
```

during startup.

---

# 124. System Events

Systems may subscribe to events.

Example:

```ts
eventBus.register(
  new QuestProgressEventHandler()
);
```

The Quest Engine can react to:

```text
EnemyDefeated
ItemObtained
LocationEntered
DialogueCompleted
```

without Combat or Inventory knowing about quests.

---

# 125. Example: Enemy Defeat

Combat emits:

```ts
{
  type: "ENEMY_DEFEATED",

  payload: {
    enemyId,
    characterId,
    experience
  }
}
```

Listeners:

```text
Progression
Quest
Achievement
Loot
Statistics
```

react independently.

---

# 126. Game Action Result

All commands should return a common shape.

```ts
export interface GameActionResult {
  success: boolean;

  events: GameEvent[];

  stateChanges?: StateChange[];

  notifications?: GameNotification[];
}
```

---

# 127. Notifications

Notifications are presentation-oriented events.

```ts
export interface GameNotification {
  type: string;

  message: string;

  severity:
    | "INFO"
    | "SUCCESS"
    | "WARNING"
    | "ERROR";

  data?: Record<string, unknown>;
}
```

The engine may produce:

```text
"Level Up!"
"Quest Complete!"
"Not enough Mana."
```

but should not control UI rendering.

---

# 128. Server Response

The API can transform an engine result:

```ts
export interface CommandResponse<T> {
  success: boolean;

  data?: T;

  events?: GameEvent[];

  notifications?: GameNotification[];

  error?: GameError;
}
```

---

# 129. Engine vs API Responsibility

### Engine

```text
Game rules
State changes
Validation
Events
Persistence
```

### API

```text
HTTP
WebSocket
Authentication
Serialization
Rate limiting
DTO validation
```

### Frontend

```text
Rendering
Input
Animations
UI state
Presentation
```

---

# 130. Example Full Request

```text
React
 │
 │ POST /game/commands
 ▼
API
 │
 │ Validate DTO
 ▼
GameCommand
 │
 ▼
CommandBus
 │
 ▼
UseAbilityHandler
 │
 ├── CharacterRepository
 ├── ContentRegistry
 ├── RequirementRegistry
 ├── AbilityService
 └── EffectRegistry
 │
 ▼
Events
 │
 ▼
Persistence
 │
 ▼
CommandResponse
 │
 ▼
React
```

---

# 131. Testing Interfaces

Every core interface should be mockable.

Example:

```ts
const characterRepository =
  new InMemoryCharacterRepository();

const content =
  new TestContentRegistry();

const random =
  new SeededRandom(12345);
```

This allows tests without Prisma.

---

# 132. In-Memory Repositories

Development should provide:

```text
InMemoryCharacterRepository
InMemoryInventoryRepository
InMemoryQuestRepository
InMemoryCombatRepository
InMemoryEventRepository
```

These are extremely useful for unit and simulation testing.

---

# 133. Test Example

```ts
it(
  "prevents Fireball without enough Mana",
  async () => {

    const result =
      await abilityService.use(
        characterId,
        fireballId,
        [targetId],
        context
      );

    expect(result.success)
      .toBe(false);
  }
);
```

---

# 134. Deterministic Combat Test

```ts
const random =
  new SeededRandomService(12345);

const combat =
  createCombat({
    random
  });

const result =
  await combat.submitAction({
    type: "ABILITY",
    actorId,
    targetIds: [enemyId],
    abilityId: fireballId
  });
```

The same seed should produce the same result.

---

# 135. API Versioning

The engine API should have internal versioning where necessary.

External API:

```text
/api/v1/
```

Engine interfaces should change deliberately rather than casually.

Breaking interface changes require:

```text
Architecture update
Migration
Tests
Documentation update
```

---

# 136. Naming Convention

Use:

```text
PascalCase
```

for:

```text
Interfaces
Classes
Types
Enums
```

Use:

```text
camelCase
```

for:

```text
Variables
Functions
Properties
```

Use:

```text
UPPER_SNAKE_CASE
```

for:

```text
Command types
Event types
Error codes
```

---

# 137. Command Naming

Commands use verbs:

```text
CREATE_CHARACTER
USE_ABILITY
EQUIP_ITEM
ACCEPT_QUEST
MOVE_CHARACTER
START_DIALOGUE
ATTACK_TARGET
```

---

# 138. Event Naming

Events use past tense:

```text
CHARACTER_CREATED
ABILITY_USED
ITEM_EQUIPPED
QUEST_ACCEPTED
CHARACTER_MOVED
DAMAGE_DEALT
NPC_DEFEATED
```

This distinction should always be maintained.

---

# 139. Query Naming

Queries use:

```text
GET_
```

Examples:

```text
GET_CHARACTER
GET_INVENTORY
GET_EQUIPMENT
GET_QUEST_LOG
GET_AVAILABLE_ABILITIES
```

---

# 140. Interface Stability

The following interfaces should be considered **core contracts**:

```text
GameEngine
GameSystem
GameCommand
CommandHandler
CommandBus
GameEvent
EventHandler
EventBus
GameEffect
Requirement
ContentRegistry
GameContext
PersistenceService
```

Changes to these should be treated as architectural changes.

---

# 141. Initial Core Implementation

The first implementation should create:

```text
src/core/
├── engine.ts
├── context.ts
├── system.ts
├── result.ts
├── errors.ts
├── config.ts
├── logger.ts
└── random.ts
```

Then:

```text
src/commands/
├── command.ts
├── command-bus.ts
└── middleware.ts
```

Then:

```text
src/events/
├── event.ts
└── event-bus.ts
```

Then:

```text
src/effects/
├── effect.ts
└── effect-registry.ts
```

Then:

```text
src/requirements/
├── requirement.ts
└── requirement-registry.ts
```

---

# 142. First Working Vertical Slice

Before implementing every system, World Seed should prove the architecture with one complete gameplay path:

```text
Character
 ↓
Fireball Ability
 ↓
Mana Cost
 ↓
Damage
 ↓
Enemy Defeated
 ↓
Experience
 ↓
Level Up
 ↓
Loot
 ↓
Inventory
 ↓
Persistence
```

If this works using the generic interfaces, the architecture is validated.

---

# 143. Vertical Slice Components

The first slice needs only:

```text
CharacterRepository
ContentRegistry
CommandBus
EventBus
EffectRegistry
RequirementRegistry

Character System
Resource System
Ability System
Combat System
Progression System
Inventory System
Persistence
```

---

# 144. First Commands

Implement:

```text
CREATE_CHARACTER
USE_ABILITY
ATTACK_TARGET
EQUIP_ITEM
```

---

# 145. First Events

Implement:

```text
CHARACTER_CREATED
ABILITY_USED
RESOURCE_CHANGED
DAMAGE_DEALT
ENEMY_DEFEATED
EXPERIENCE_GAINED
LEVEL_UP
ITEM_OBTAINED
ITEM_EQUIPPED
```

---

# 146. First Effects

Implement:

```text
DAMAGE
HEAL
MODIFY_RESOURCE
GIVE_EXPERIENCE
GIVE_ITEM
EQUIP_ITEM
```

---

# 147. First Requirements

Implement:

```text
LEVEL
RESOURCE
ATTRIBUTE
ITEM
ABILITY
```

---

# 148. First Content

The first content pack should contain:

```text
1 Race
1 Class
1 Enemy
1 Ability
2 Items
1 Quest
1 Location
```

This is enough to validate the entire engine loop.

---

# 149. Architectural Acceptance Test

World Seed passes the core architecture test when the following can happen without hardcoding Fireball into the Combat Engine:

```text
Player selects Fireball
        ↓
Ability Definition loaded
        ↓
Requirements evaluated
        ↓
Mana consumed
        ↓
Damage Effect executed
        ↓
Enemy defeated
        ↓
Experience granted
        ↓
Loot generated
        ↓
Quest updated
        ↓
Events persisted
```

The Combat Engine should not contain:

```ts
if (abilityId === "fireball") {
  ...
}
```

That would violate the architecture.

---

# 150. Core Design Rule

The final rule for the Core API is:

> **Systems provide capabilities. Content provides definitions. Commands request changes. Effects perform changes. Events report changes. Queries retrieve state. Repositories persist state.**

The complete model is:

```text
                 ┌──────────────┐
                 │   FRONTEND   │
                 └──────┬───────┘
                        │
                 COMMAND / QUERY
                        │
                        ▼
               ┌─────────────────┐
               │    API LAYER    │
               └────────┬────────┘
                        │
                        ▼
               ┌─────────────────┐
               │   GAME ENGINE   │
               └────────┬────────┘
                        │
        ┌───────────────┼────────────────┐
        │               │                │
        ▼               ▼                ▼
   COMMAND BUS      QUERY BUS       CONTENT REGISTRY
        │               │
        ▼               ▼
    GAME SYSTEMS      READ MODELS
        │
        ├── Character
        ├── Stats
        ├── Progression
        ├── Abilities
        ├── Combat
        ├── Inventory
        ├── Quests
        ├── Dialogue
        ├── NPC
        └── World
        │
        ▼
   EFFECTS + EVENTS
        │
        ▼
   PERSISTENCE LAYER
        │
        ▼
      PRISMA
        │
        ▼
     DATABASE
```

---

# 151. Implementation Priority

The actual implementation order should now be:

```text
1. Core Types
2. Result / Error System
3. Game Context
4. Game System Interface
5. Command Interface
6. Command Bus
7. Event Interface
8. Event Bus
9. Query Interface
10. Query Bus
11. Effect Interface
12. Effect Registry
13. Requirement Interface
14. Requirement Registry
15. Content Registry
16. Repository Interfaces
17. Persistence Interface
18. In-Memory Repositories
19. Prisma Repository Adapters
20. Character System
21. Resource System
22. Stat System
23. Ability System
24. Combat System
25. Progression System
26. Inventory System
27. Equipment System
28. Quest System
29. World System
30. Dialogue/NPC Systems
```

---

# 152. Completion Criteria

The Core API is complete when:

```text
[ ] GameEngine exists
[ ] GameSystem exists
[ ] GameContext exists
[ ] GameCommand exists
[ ] CommandHandler exists
[ ] CommandBus exists
[ ] GameQuery exists
[ ] QueryHandler exists
[ ] QueryBus exists
[ ] GameEvent exists
[ ] EventHandler exists
[ ] EventBus exists
[ ] GameEffect exists
[ ] EffectRegistry exists
[ ] Requirement exists
[ ] RequirementRegistry exists
[ ] ContentRegistry exists
[ ] Repository interfaces exist
[ ] Persistence interface exists
[ ] Transaction interface exists
[ ] Idempotency exists
[ ] Middleware exists
[ ] Error system exists
[ ] Result system exists
[ ] Logging exists
[ ] Random service exists
[ ] Game clock exists
[ ] In-memory testing implementations exist
[ ] Prisma adapters can implement repositories
[ ] First vertical gameplay slice works
```

---

# 153. Final Contract

The World Seed engine should ultimately allow code like:

```ts
const result =
  await gameEngine.execute({
    type: "USE_ABILITY",

    requestId: crypto.randomUUID(),

    actorId: playerId,

    worldId,

    timestamp: Date.now(),

    payload: {
      abilityId: "fireball" as AbilityId,

      targetIds: [
        enemyId
      ]
    }
  });
```

without the caller needing to know:

```text
how damage works
how Mana works
how cooldowns work
how quests work
how loot works
how experience works
how persistence works
how events work
```

The caller simply says:

```text
"Use this ability."
```

The World Seed Engine determines everything that follows.

That is the fundamental purpose of this API architecture.
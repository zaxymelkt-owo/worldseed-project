# WORLD SEED

## Content Pipeline & Tooling Implementation Document

**Project:** World Seed  
**Document:** Content Pipeline & Tooling Implementation  
**Version:** 1.0  
**Status:** Implementation Blueprint  
**Primary Language:** TypeScript  
**Runtime:** Node.js  
**Validation:** Zod  
**Database:** Prisma  
**Content Format:** JSON  
**Source Control:** Git  
**Target Development Environment:** macOS  
**Architecture:** Data-Driven

---

# 1. Purpose

The Content Pipeline is responsible for transforming authored World Seed content into validated, usable game data.

The pipeline must answer:

- Where is content stored?
    
- How is content created?
    
- How is it validated?
    
- How are references checked?
    
- How is content loaded?
    
- How is content tested?
    
- How is content synchronized with Prisma?
    
- How does development differ from production?
    
- How are content changes versioned?
    
- How can content eventually be edited through a dedicated tool?
    

The intended pipeline is:

```text
AUTHOR
  ↓
CONTENT FILES
  ↓
SCHEMA VALIDATION
  ↓
REFERENCE VALIDATION
  ↓
CONTENT BUILD
  ↓
CONTENT REGISTRY
  ↓
GAME SYSTEMS
  ↓
RUNTIME
  ↓
DATABASE
```

---

# 2. Core Philosophy

World Seed should be a **data-driven game**.

The engine should provide reusable systems.

Content should provide the actual world.

For example:

```text
ENGINE
 ├── Combat
 ├── Inventory
 ├── Character Progression
 ├── Quest System
 ├── Dialogue
 ├── AI
 └── World Simulation

CONTENT
 ├── Fireball
 ├── Swordsmanship
 ├── Humans
 ├── Fairies
 ├── Slimes
 ├── Villages
 ├── Quests
 └── NPCs
```

The engine should not need custom code every time a new sword, ability, race, or quest is created.

---

# 3. Pipeline Overview

The complete development pipeline:

```text
                    ┌───────────────┐
                    │ Content Author│
                    └───────┬───────┘
                            │
                            ▼
                    ┌───────────────┐
                    │ JSON / Assets │
                    └───────┬───────┘
                            │
                            ▼
                    ┌───────────────┐
                    │ Schema Check  │
                    └───────┬───────┘
                            │
                            ▼
                    ┌───────────────┐
                    │ Ref Validator │
                    └───────┬───────┘
                            │
                            ▼
                    ┌───────────────┐
                    │ Content Tests │
                    └───────┬───────┘
                            │
                            ▼
                    ┌───────────────┐
                    │ Content Build │
                    └───────┬───────┘
                            │
                            ▼
                    ┌───────────────┐
                    │ Content Index │
                    └───────┬───────┘
                            │
                            ▼
                    ┌───────────────┐
                    │ Game Runtime  │
                    └───────────────┘
```

---

# 4. Source of Truth

World Seed should establish a clear hierarchy of authority.

## Static Game Content

Primary source:

```text
/content
```

Examples:

```text
content/races/human.json
content/abilities/fireball.json
content/items/iron_sword.json
```

## Player State

Primary source:

```text
Prisma Database
```

Examples:

```text
Character
CharacterAbility
InventoryItem
CharacterQuest
```

## Runtime State

Primary source:

```text
Game Server Memory
```

Examples:

```text
Active combat
Current cooldown
Temporary effects
Current dialogue session
```

---

# 5. Source-of-Truth Rule

Never allow multiple independent sources to define the same static value.

Bad:

```text
fireball.json
        +
Prisma Fireball
        +
frontend fireball.ts
```

All three could eventually disagree.

Instead:

```text
fireball.json
      ↓
validated definition
      ↓
Prisma seed / runtime registry / API
```

---

# 6. Repository Structure

Recommended complete project structure:

```text
world-seed/
│
├── apps/
│   ├── server/
│   ├── client/
│   └── content-studio/
│
├── packages/
│   ├── content/
│   ├── schemas/
│   ├── game-engine/
│   ├── shared/
│   └── config/
│
├── content/
│   ├── core/
│   ├── races/
│   ├── classes/
│   ├── power-systems/
│   ├── attributes/
│   ├── stats/
│   ├── skills/
│   ├── abilities/
│   ├── status-effects/
│   ├── items/
│   ├── equipment/
│   ├── enemies/
│   ├── loot/
│   ├── quests/
│   ├── npcs/
│   ├── dialogue/
│   ├── factions/
│   ├── locations/
│   ├── regions/
│   ├── world-events/
│   ├── achievements/
│   └── titles/
│
├── assets/
│   ├── images/
│   ├── sprites/
│   ├── icons/
│   ├── audio/
│   ├── music/
│   └── maps/
│
├── scripts/
│   ├── content/
│   ├── database/
│   └── development/
│
├── prisma/
│   ├── schema.prisma
│   └── seed.ts
│
├── tests/
│   ├── content/
│   ├── integration/
│   └── fixtures/
│
├── package.json
├── tsconfig.json
└── README.md
```

---

# 7. Content Package

The content system should ideally be isolated into:

```text
packages/content/
```

Example:

```text
packages/content/
├── src/
│   ├── definitions/
│   ├── schemas/
│   ├── registry/
│   ├── loader/
│   ├── validator/
│   ├── resolver/
│   └── index.ts
│
└── package.json
```

This allows both server and tooling to use the same content infrastructure.

---

# 8. Content Directory

Actual definitions remain outside the TypeScript source:

```text
content/
```

Example:

```text
content/
├── races/
│   ├── human.json
│   ├── elf.json
│   └── fairy.json
│
├── abilities/
│   ├── basic-attack.json
│   ├── fireball.json
│   └── power-strike.json
│
└── items/
    ├── iron-sword.json
    └── healing-potion.json
```

---

# 9. File Naming

Use:

```text
lowercase-kebab-case.json
```

Examples:

```text
high-elf.json
fireball.json
iron-sword.json
starter-village.json
```

The filename does not define the ID.

The JSON does.

Example:

```json
{
  "id": "iron_sword"
}
```

---

# 10. Content ID Rules

Content IDs must:

- Be globally unique within their content type.
    
- Never contain spaces.
    
- Be lowercase.
    
- Use underscores.
    
- Remain stable after release.
    

Valid:

```text
iron_sword
high_elf
fireball
starter_village
```

Invalid:

```text
Iron Sword
Fireball!
fire-ball
FireBall
```

---

# 11. Why IDs Matter

IDs are referenced throughout the game.

Example:

```text
Character
 └── Race: fairy

Character
 └── Class: mage

Ability
 └── powerSystem: magic

Quest
 └── reward: iron_sword
```

Changing an ID can break multiple systems.

Therefore:

> **Names are editable. IDs are contracts.**

---

# 12. Content Categories

The pipeline should recognize known categories.

```ts
export type ContentCategory =
  | "attributes"
  | "stats"
  | "races"
  | "classes"
  | "power-systems"
  | "skills"
  | "abilities"
  | "status-effects"
  | "items"
  | "equipment"
  | "enemies"
  | "loot"
  | "quests"
  | "npcs"
  | "dialogue"
  | "factions"
  | "locations"
  | "regions"
  | "world-events"
  | "achievements"
  | "titles";
```

---

# 13. Content Manifest

The project should contain a manifest describing the content build.

Example:

```json
{
  "id": "world_seed_base",
  "name": "World Seed Base Game",
  "version": "0.1.0",
  "contentVersion": 1,

  "categories": [
    "races",
    "classes",
    "abilities",
    "items",
    "quests"
  ]
}
```

File:

```text
content/manifest.json
```

---

# 14. Content Version

There are three different concepts.

## Application Version

```text
0.1.0
```

The software version.

## Content Version

```text
1
```

The schema/content compatibility version.

## Definition Version

```json
"version": 2
```

The individual definition version.

These should not be confused.

---

# 15. Content Loader

The loader is responsible for:

1. Finding content files.
    
2. Reading files.
    
3. Parsing JSON.
    
4. Determining content type.
    
5. Validating schemas.
    
6. Registering definitions.
    

Conceptually:

```ts
async function loadContent(): Promise<ContentRegistry> {
  const files = await discoverContentFiles();

  const definitions = [];

  for (const file of files) {
    const data = await readJson(file);

    const definition =
      validateDefinition(data, file);

    definitions.push(definition);
  }

  return buildRegistry(definitions);
}
```

---

# 16. File Discovery

The pipeline should recursively scan:

```text
content/
```

Example:

```text
content/
├── races/
│   ├── human.json
│   └── fairy.json
│
└── abilities/
    └── fireball.json
```

The loader discovers all `.json` files.

---

# 17. Discovery Metadata

Each loaded file should retain source information.

```ts
interface LoadedContent {
  filePath: string;
  category: ContentCategory;
  data: unknown;
}
```

This allows validation errors to identify the original file.

---

# 18. Category Detection

The directory determines the expected category.

Example:

```text
content/races/fairy.json
```

means:

```text
category = races
```

The loader then applies:

```ts
RaceDefinitionSchema
```

---

# 19. Schema Registry

Create a central mapping:

```ts
const schemaRegistry = {
  races: RaceDefinitionSchema,
  classes: ClassDefinitionSchema,
  abilities: AbilityDefinitionSchema,
  items: ItemDefinitionSchema,
  quests: QuestDefinitionSchema,
};
```

This prevents category-specific logic from being scattered throughout the loader.

---

# 20. Content Validator

Validation occurs in multiple stages.

```text
Stage 1
JSON Parsing

Stage 2
Schema Validation

Stage 3
ID Validation

Stage 4
Duplicate Detection

Stage 5
Reference Validation

Stage 6
Dependency Validation

Stage 7
Semantic Validation

Stage 8
Content Tests
```

---

# 21. Stage 1 — JSON Validation

Malformed JSON should fail immediately.

Example:

```text
Unexpected token at line 17.
```

The pipeline should report:

```text
File:
content/abilities/fireball.json

Line:
17

Problem:
Invalid JSON.
```

---

# 22. Stage 2 — Schema Validation

The object must conform to its Zod schema.

Example:

```ts
const result =
  AbilityDefinitionSchema.safeParse(data);

if (!result.success) {
  throw new ContentValidationError(
    file,
    result.error
  );
}
```

---

# 23. Stage 3 — ID Validation

Validate:

```text
id format
ID uniqueness
ID/category consistency
```

Example:

```text
abilities/fireball.json
id: fireball
```

is valid.

---

# 24. Stage 4 — Duplicate Detection

The registry must reject:

```text
abilities/fireball.json
abilities/fireball-2.json
```

if both contain:

```json
"id": "fireball"
```

Error:

```text
Duplicate Content ID:
fireball

Files:
abilities/fireball.json
abilities/fireball-2.json
```

---

# 25. Stage 5 — Reference Validation

Every reference must point to an existing definition.

Example:

```json
{
  "powerSystem": "magic"
}
```

The validator checks:

```text
power-systems/magic.json
```

exists.

---

# 26. Stage 6 — Dependency Validation

Some definitions depend on others.

Example:

```text
Fireball
 └── requires Magic
       └── requires Mana
             └── requires Mana Stat
```

The pipeline should ensure all dependencies are available.

---

# 27. Stage 7 — Semantic Validation

Schema validation answers:

> Is the data shaped correctly?

Semantic validation answers:

> Does the data make sense?

Example:

```json
{
  "min": 50,
  "max": 10
}
```

The JSON is valid.

The game definition is not.

---

# 28. Semantic Validation Examples

Invalid:

```text
Item weight < 0
Cooldown < 0
Level maximum < minimum
Damage multiplier < 0
Quest objective amount = 0
Probability > 1
```

These should be caught before runtime.

---

# 29. Content Validation Context

Validators should receive the complete registry when necessary.

```ts
interface ValidationContext {
  registry: ContentRegistry;
  filePath: string;
}
```

This enables semantic checks such as:

```text
Does this race exist?
Does this ability exist?
Does this stat exist?
Does this item exist?
```

---

# 30. Validation Severity

Not every issue must be fatal.

Use:

```ts
type ValidationSeverity =
  | "ERROR"
  | "WARNING"
  | "INFO";
```

Example:

```text
ERROR:
Missing ability reference.

WARNING:
Ability has no description.

INFO:
Unused tag detected.
```

---

# 31. Validation Result

```ts
interface ValidationIssue {
  severity: ValidationSeverity;

  code: string;

  message: string;

  filePath?: string;

  contentId?: string;

  path?: string;
}
```

---

# 32. Validation Report

```ts
interface ValidationReport {
  success: boolean;

  errors: ValidationIssue[];

  warnings: ValidationIssue[];

  info: ValidationIssue[];

  definitionsLoaded: number;
}
```

---

# 33. CLI

The project should expose:

```bash
npm run content:validate
```

Example:

```text
World Seed Content Validator
────────────────────────────

Loading content...

✓ JSON parsing
✓ Schema validation
✓ ID validation
✓ Duplicate detection
✓ Reference validation
✓ Semantic validation

Definitions:
  Races:       12
  Classes:     24
  Abilities:   183
  Items:       427
  Quests:       86
  NPCs:        141

Warnings: 3
Errors:   0

✓ Content validation successful.
```

---

# 34. CLI Exit Codes

The validator must support CI/CD.

```text
0 = success
1 = validation failure
2 = tool/runtime failure
```

This allows GitHub Actions to reject invalid content.

---

# 35. Content Build

Validation and building should be separate concepts.

Validation:

```bash
npm run content:validate
```

Build:

```bash
npm run content:build
```

Build performs:

```text
Load
 ↓
Validate
 ↓
Normalize
 ↓
Resolve
 ↓
Index
 ↓
Generate build output
```

---

# 36. Build Output

Generated files should not be edited manually.

Example:

```text
build/content/
├── manifest.json
├── registry.json
├── indexes/
├── abilities/
├── items/
└── quests/
```

Add:

```text
build/
```

to `.gitignore` unless there is a specific reason to commit artifacts.

---

# 37. Content Registry Build

The build system may generate a compact registry.

Example:

```json
{
  "abilities": {
    "fireball": {
      "name": "Fireball",
      "type": "ACTIVE"
    }
  }
}
```

The runtime can then load the registry efficiently.

---

# 38. Development Mode

Development should load directly from source:

```text
content/
```

Advantages:

- Easy editing.
    
- Immediate validation.
    
- Easier debugging.
    
- No build step required for every change.
    

---

# 39. Production Mode

Production should use validated content:

```text
content
 ↓
build
 ↓
validated artifact
 ↓
server
```

The server should not accept malformed content at startup.

---

# 40. Startup Validation

Production startup:

```text
Start Server
    ↓
Load Content
    ↓
Verify Manifest
    ↓
Verify Content Version
    ↓
Validate Registry
    ↓
Start Services
```

If content fails:

```text
SERVER DOES NOT START
```

This is preferable to running with partially invalid game data.

---

# 41. Development Hot Reload

Development mode may watch:

```text
content/
```

When:

```text
fireball.json
```

changes:

```text
File Changed
 ↓
Reload
 ↓
Validate
 ↓
Reference Check
 ↓
Replace Registry Entry
```

If validation fails:

```text
Keep previous valid version.
```

This prevents a typo from destroying the running development world.

---

# 42. Safe Hot Reload

Never replace a valid definition with invalid data.

Correct:

```text
Valid Fireball v1
      ↓
Edit
      ↓
Invalid Fireball
      ↓
Validation fails
      ↓
Keep Fireball v1
```

---

# 43. Content Locking

Production should use immutable content.

Development:

```text
HOT RELOAD = ON
```

Production:

```text
HOT RELOAD = OFF
```

---

# 44. Prisma Synchronization

Static content may optionally be synchronized into Prisma.

Pipeline:

```text
JSON
 ↓
Validation
 ↓
Content Registry
 ↓
Prisma Seeder
 ↓
Database
```

---

# 45. Seeder Rules

The seeder must be deterministic.

Running:

```bash
npm run content:seed
```

twice should not create duplicates.

Use stable content IDs.

---

# 46. Upsert Strategy

Example:

```ts
await prisma.ability.upsert({
  where: {
    contentId: definition.id
  },

  update: {
    name: definition.name
  },

  create: {
    contentId: definition.id,
    name: definition.name
  }
});
```

---

# 47. Static vs Runtime Database Data

Not every JSON definition needs a Prisma table.

For example:

```text
Ability Definition
```

may remain filesystem/build data.

While:

```text
CharacterAbility
```

belongs in Prisma.

Use the database when data needs:

- persistence
    
- querying
    
- player ownership
    
- transactions
    
- relational integrity
    
- runtime state
    

---

# 48. Content Database Strategy

The preferred architecture:

```text
STATIC DEFINITION
       │
       ▼
Content Registry
       │
       ├── Game Engine
       │
       └── Optional Prisma Record

PLAYER STATE
       │
       ▼
Prisma
```

---

# 49. Content Seed Tracking

Create a table such as:

```prisma
model ContentSync {
  id            String   @id @default(uuid())

  contentId     String
  category      String

  contentVersion Int

  syncedAt      DateTime @updatedAt

  @@unique([category, contentId])
}
```

This allows the system to track synchronization.

---

# 50. Content Hashing

Each definition may receive a hash.

Example:

```text
fireball
version: 2
hash: a93f...
```

This allows the pipeline to detect whether the actual content changed.

Useful for:

- caching
    
- synchronization
    
- deployment
    
- debugging
    
- version tracking
    

---

# 51. Content Build Manifest

Generated manifest:

```json
{
  "applicationVersion": "0.1.0",
  "contentVersion": 1,

  "generatedAt":
    "2026-08-07T00:00:00Z",

  "definitions": 1247,

  "hash":
    "..."
}
```

---

# 52. Git Integration

All source content should be version controlled.

Commit:

```text
content/
schemas/
scripts/
tests/
```

Do not commit:

```text
build/
runtime cache
logs
local database files
```

unless specifically required.

---

# 53. Content Changes Through Git

A content change should look like:

```text
Edit fireball.json
        ↓
Run validator
        ↓
Run tests
        ↓
Git diff
        ↓
Commit
        ↓
CI validation
        ↓
Merge
```

This provides a full history of game balance changes.

---

# 54. Content Review

Content should be reviewable independently from engine code.

Example pull request:

```text
feat(content): add fairy race

Changes:
+ fairy.json
+ high-fairy.json
+ fairy-flight.json

No engine changes.
```

This makes balancing and worldbuilding easier to review.

---

# 55. GitHub Actions

CI should run:

```text
npm install
        ↓
npm run content:validate
        ↓
npm run content:test
        ↓
npm run build
```

If content fails:

```text
Pull Request = FAILED
```

---

# 56. CI Content Check

Recommended workflow:

```yaml
name: Content Validation

on:
  pull_request:
  push:

jobs:
  validate-content:

    runs-on: ubuntu-latest

    steps:
      - uses: actions/checkout@v4

      - uses: actions/setup-node@v4
        with:
          node-version: 22

      - run: npm ci

      - run: npm run content:validate

      - run: npm run content:test
```

---

# 57. Pre-Commit Validation

Developers may optionally run:

```bash
npm run content:validate
```

before committing.

Later, use:

```text
Husky
lint-staged
```

to automatically validate changed content.

---

# 58. Content Diff Tool

A dedicated diff tool should eventually exist.

Command:

```bash
npm run content:diff
```

Example:

```text
Fireball

Damage:
50 → 55

Mana Cost:
25 → 30

Cooldown:
5 → 4

Status:
unchanged
```

This is much easier to review than raw JSON.

---

# 59. Balance Change Tracking

The system should eventually classify changes:

```text
BUFF
NERF
REWORK
BUGFIX
CONTENT
LOCALIZATION
```

Example:

```json
{
  "changeType": "BUFF",
  "reason": "Fireball underperforming at level 10"
}
```

This metadata is optional and mainly useful for development tooling.

---

# 60. Content Migration

When schemas change:

```text
Old Content
     ↓
Migration Script
     ↓
New Content
```

Example:

```bash
npm run content:migrate
```

---

# 61. Migration Philosophy

Prefer automated migrations.

Bad:

```text
"Please manually update 400 files."
```

Good:

```text
npm run content:migrate
```

Example:

```text
Migrating content v1 → v2

✓ 427 item definitions
✓ 183 abilities
✓ 86 quests

Migration complete.
```

---

# 62. Content Snapshots

Before major migrations:

```text
content/snapshots/
```

could store:

```text
v1/
v2/
```

However, Git should remain the primary historical system.

Snapshots should only be used when they provide practical value.

---

# 63. Content Packs

The architecture should support modular content.

Example:

```text
packs/
├── base
├── magic
├── fairy
├── undead
├── cultivation
└── testing
```

A pack contains:

```text
manifest
content
assets
optional migrations
```

---

# 64. Content Pack Manifest

```json
{
  "id": "fairy_expansion",
  "name": "Fairy Expansion",
  "version": "1.0.0",

  "dependencies": [
    "world_seed_base"
  ],

  "contentVersion": 1
}
```

---

# 65. Pack Dependency Resolution

Example:

```text
Fairy Expansion
       │
       └── Base Game
              │
              └── Core Definitions
```

The loader must load dependencies first.

---

# 66. Content Overrides

An expansion may extend existing definitions.

Example:

```json
{
  "id": "fairy",
  "extends": "base_humanoid"
}
```

However, overrides must be explicit.

Never silently overwrite a definition.

---

# 67. Asset Pipeline

Content definitions may reference assets.

Example:

```json
{
  "icon": "items/iron-sword"
}
```

The content system should not hardcode absolute paths.

Use logical asset IDs.

---

# 68. Asset Registry

Example:

```json
{
  "id": "iron_sword",
  "type": "icon",
  "path": "assets/icons/items/iron-sword.png"
}
```

The frontend can resolve:

```text
iron_sword
```

into the appropriate asset.

---

# 69. Asset Validation

The pipeline should eventually verify:

```text
Referenced asset exists
Correct file type
Valid dimensions
Valid naming
No missing assets
```

Example error:

```text
Ability:
fireball

Icon:
icons/fireball.png

Problem:
Referenced asset does not exist.
```

---

# 70. Localization

Do not permanently embed all player-facing text into definitions.

Early prototype:

```json
{
  "name": "Fireball"
}
```

Later:

```json
{
  "nameKey": "ability.fireball.name",
  "descriptionKey": "ability.fireball.description"
}
```

Localization files:

```text
locales/
├── en-US/
├── ja-JP/
└── ...
```

---

# 71. Localization Validation

The pipeline should eventually verify:

```text
Every nameKey exists.
Every descriptionKey exists.
No missing translations where required.
No unused translation keys.
```

---

# 72. Content Studio

Long-term, World Seed should have a dedicated:

# World Seed Content Studio

This is an editor for creating game content.

Potential interface:

```text
┌──────────────────────────────────────────┐
│ WORLD SEED CONTENT STUDIO                │
├───────────────┬──────────────────────────┤
│ Content       │ Editor                   │
│               │                          │
│ Races         │ Name: Fairy              │
│ Classes       │ ID: fairy                │
│ Abilities     │                          │
│ Items         │ Description:             │
│ Quests        │ [....................]   │
│ NPCs          │                          │
│ Dialogue      │ Traits:                  │
│ Locations     │ [Flight] [Mana Affinity] │
│               │                          │
├───────────────┴──────────────────────────┤
│ VALID ✓     SAVE       PREVIEW            │
└──────────────────────────────────────────┘
```

---

# 73. Content Studio Principle

The Content Studio should **edit the same JSON definitions** used by the pipeline.

It should not create a second content format.

```text
Content Studio
      ↓
JSON
      ↓
Validation
      ↓
Git
```

---

# 74. Content Studio Architecture

Recommended:

```text
apps/content-studio/
```

Potential stack:

```text
React
TypeScript
Vite
Tailwind
Zod
```

The Studio can import the same schemas from:

```text
packages/schemas
```

---

# 75. Form Generation

Eventually schemas can drive UI generation.

Example:

```ts
AbilityDefinitionSchema
```

can produce fields:

```text
Name
Description
Type
Power System
Cost
Cooldown
Targeting
Requirements
Effects
```

This reduces duplicated frontend form definitions.

---

# 76. Visual Editors

Certain content deserves specialized editors.

## Dialogue

```text
NPC
 ↓
Dialogue Node
 ↓
Choice
 ↙   ↘
Node A Node B
```

## Quest

```text
Quest
 ↓
Objectives
 ↓
Requirements
 ↓
Rewards
```

## Ability

```text
Cost
 ↓
Target
 ↓
Conditions
 ↓
Effects
```

---

# 77. Content Preview

The Studio should eventually support:

```text
Preview Ability
Preview Item
Preview Character
Preview NPC
Preview Dialogue
Preview Quest
```

The preview should use actual game-engine calculation logic where possible.

---

# 78. Test Sandbox

A future Content Studio feature:

```text
Ability Sandbox
```

Example:

```text
Caster:
Level 20 Mage

Ability:
Fireball

Target:
Level 20 Slime

[CAST]

Result:
Damage: 137
Burn: Applied
Mana: -25
Cooldown: 5s
```

This makes balance testing dramatically easier.

---

# 79. Content Simulation

Long-term, automated simulations can test balance.

Example:

```text
1000 simulated fights

Mage vs Slime

Win Rate:
82%

Average Damage:
137

Average Time to Kill:
4.2 sec
```

This is not required for the initial implementation but should influence the architecture.

---

# 80. Content Linting

The validator should eventually support lint rules.

Examples:

```text
Ability descriptions should not be empty.

All released items should have an icon.

All quests should have rewards.

All NPCs should have dialogue.

All equipment should specify a slot.
```

---

# 81. Content Quality Levels

Definitions can have:

```text
DRAFT
TESTING
RELEASED
DEPRECATED
DISABLED
```

Only:

```text
RELEASED
```

content should be available to normal players.

---

# 82. Draft Content

Draft content may be loaded by:

```text
Developer
Content Studio
Test Server
```

but not production.

---

# 83. Testing Content

Testing content may be intentionally unbalanced.

Example:

```text
debug_infinite_sword
one_hit_kill
test_teleport
```

These should exist in:

```text
content/testing/
```

and never be included in production builds.

---

# 84. Production Content Filtering

Build configuration:

```ts
interface ContentBuildOptions {
  includeDraft: boolean;
  includeTesting: boolean;
  includeDeprecated: boolean;
}
```

Production:

```ts
{
  includeDraft: false,
  includeTesting: false,
  includeDeprecated: false
}
```

---

# 85. Environment Separation

Recommended:

```text
development
testing
staging
production
```

Each environment can have different content policies.

---

# 86. Development Environment

```text
All content
Hot reload
Debug content
Detailed validation
```

---

# 87. Testing Environment

```text
Release candidate content
Automated tests
Simulation
Database integration
```

---

# 88. Staging Environment

Should closely mirror production.

```text
Production content
Production-like configuration
No development-only content
```

---

# 89. Production Environment

```text
Signed/validated content
No hot reload
No debug definitions
Immutable content
```

---

# 90. Content Integrity

Eventually production content can be hashed.

Example:

```text
Content Manifest
       ↓
SHA-256
       ↓
Deployment Verification
```

The server can verify that content has not unexpectedly changed.

---

# 91. Logging

The pipeline should produce structured logs.

Example:

```text
CONTENT_LOAD
CONTENT_VALIDATE
CONTENT_REGISTER
CONTENT_RELOAD
CONTENT_SEED
CONTENT_MIGRATE
```

Each should include:

```text
timestamp
category
contentId
version
result
```

---

# 92. Error Handling

Content errors should never produce vague runtime exceptions.

Bad:

```text
Cannot read property 'effects'
```

Good:

```text
ContentError

Ability:
fireball

File:
content/abilities/fireball.json

Problem:
Effect type "explode" is not registered.

Available:
damage
heal
apply_status
give_item
start_quest
```

---

# 93. Developer Experience

The content pipeline should make this workflow easy:

```bash
npm run content:new ability fireball
```

Generate:

```text
content/abilities/fireball.json
```

with a valid template.

---

# 94. Content Generator

Command:

```bash
npm run content:new race fairy
```

Creates:

```text
content/races/fairy.json
```

with:

```json
{
  "id": "fairy",
  "version": 1,
  "name": "Fairy",
  "description": "",
  "tags": [],
  "status": "DRAFT",
  "enabled": true
}
```

---

# 95. Generator Safety

The generator should refuse to overwrite existing definitions.

```text
ERROR:
Content ID "fairy" already exists.

Use --force only if you intentionally want to replace it.
```

---

# 96. Content Documentation Generator

The pipeline can eventually generate documentation automatically.

Command:

```bash
npm run content:docs
```

Output:

```text
docs/generated/content/
```

Example:

```text
Abilities
├── Fireball
├── Power Strike
└── Healing Light
```

This keeps documentation synchronized with actual game data.

---

# 97. Content Graph

A very useful future tool is a dependency graph.

Example:

```text
Fairy
 │
 ├── Fairy Magic
 │     ├── Mana
 │     └── Magic Skill
 │
 └── High Fairy
       └── Divine Fairy
```

Another:

```text
Quest
 │
 ├── NPC
 ├── Location
 ├── Enemy
 ├── Item
 └── Reward
```

This can help detect broken dependencies.

---

# 98. Content Search

The pipeline should eventually provide:

```bash
npm run content:search fairy
```

Output:

```text
Found 17 references:

races/fairy
evolutions/high_fairy
abilities/fairy_magic
quests/fairy_trial
...
```

---

# 99. Content Dependency Command

Example:

```bash
npm run content:dependencies fireball
```

Output:

```text
fireball
├── magic
├── mana
├── magical_power
└── burning
```

Reverse dependencies:

```bash
npm run content:dependents fireball
```

---

# 100. Content Cleanup

Eventually:

```bash
npm run content:unused
```

can detect:

```text
Definitions with no references
Unused assets
Unused localization keys
Unused tags
```

This should produce warnings rather than automatically deleting content.

---

# 101. Content Security

The pipeline should prevent arbitrary code execution through content.

JSON should remain declarative.

Avoid definitions like:

```json
{
  "script": "eval(...)"
}
```

Content should describe behavior through known systems:

```json
{
  "type": "damage",
  "base": 50
}
```

---

# 102. Scripted Content

If scripting becomes necessary later, use a sandboxed system.

Potential approaches:

```text
Lua
WASM
Restricted DSL
```

Do not allow arbitrary JavaScript from content files.

---

# 103. Data-Driven AI

The same architecture should eventually apply to NPC AI.

Example:

```json
{
  "behavior": "aggressive",

  "priorities": [
    "attack_nearest",
    "protect_allies",
    "flee_low_health"
  ]
}
```

The AI engine interprets this.

---

# 104. Data-Driven Dialogue

Dialogue conditions should use the requirement system.

Example:

```json
{
  "text": "You have returned.",

  "conditions": [
    {
      "type": "quest_completed",
      "quest": "first_adventure"
    }
  ]
}
```

No custom dialogue code required.

---

# 105. Data-Driven Quests

Quest objectives should use objective handlers.

Example:

```text
KILL
COLLECT
TALK
TRAVEL
DELIVER
SURVIVE
CRAFT
DISCOVER
REACH_LEVEL
LEARN_ABILITY
```

New objective types require engine support.

New quests do not.

---

# 106. Data-Driven Items

Items should use:

```text
item definition
+
effects
+
requirements
+
equipment slots
+
modifiers
```

This allows thousands of items without custom classes.

---

# 107. Data-Driven Character Evolution

Evolution definitions should use:

```text
requirements
+
effects
+
new abilities
+
new traits
+
stat modifications
```

This supports systems such as:

```text
Human
 ↓
Enlightened Human
 ↓
Saint
 ↓
Divine Human
```

without hardcoding each path.

---

# 108. Content Pipeline and Character Progression

The pipeline must support multiple progression systems simultaneously.

For example:

```text
Race Evolution
Class Evolution
Skill Progression
Ability Unlocks
Power-System Awakening
Titles
Achievements
```

All can reference the same:

```text
Requirement Engine
Effect Engine
Content Registry
```

---

# 109. Content Pipeline and World Simulation

World data should also use definitions.

Example:

```text
Region
 ↓
Locations
 ↓
NPCs
 ↓
Factions
 ↓
Quests
 ↓
World Events
```

This creates a coherent world graph.

---

# 110. Runtime Separation

The final architecture:

```text
┌──────────────────────────────┐
│          CONTENT             │
│                              │
│ JSON + Schemas + Registry    │
└──────────────┬───────────────┘
               │
               ▼
┌──────────────────────────────┐
│         GAME ENGINE          │
│                              │
│ Combat                       │
│ Character                    │
│ Inventory                    │
│ Quest                        │
│ Dialogue                     │
│ World                        │
└──────────────┬───────────────┘
               │
               ▼
┌──────────────────────────────┐
│        RUNTIME STATE         │
│                              │
│ Characters                   │
│ Battles                      │
│ Quests                       │
│ Inventory                    │
│ World State                  │
└──────────────┬───────────────┘
               │
               ▼
┌──────────────────────────────┐
│           PRISMA             │
│                              │
│ Persistent Player State      │
└──────────────────────────────┘
```

---

# 111. Recommended Implementation Phases

## Phase 1 — Foundation

Implement:

```text
[ ] Content directory
[ ] Base definitions
[ ] Zod schemas
[ ] Content IDs
[ ] Content registry
[ ] File loader
```

---

## Phase 2 — Validation

Implement:

```text
[ ] Schema validation
[ ] Duplicate detection
[ ] Reference validation
[ ] Semantic validation
[ ] Validation reports
[ ] CLI
```

---

## Phase 3 — Build

Implement:

```text
[ ] Content manifest
[ ] Content build
[ ] Registry generation
[ ] Content hashing
[ ] Production loading
```

---

## Phase 4 — Database

Implement:

```text
[ ] Prisma content sync
[ ] Deterministic seeding
[ ] Upserts
[ ] ContentSync tracking
```

---

## Phase 5 — Development Tooling

Implement:

```text
[ ] Content generator
[ ] Content search
[ ] Content dependency viewer
[ ] Content diff
[ ] Content documentation generator
```

---

## Phase 6 — CI/CD

Implement:

```text
[ ] GitHub Actions
[ ] Content validation
[ ] Content tests
[ ] Build verification
[ ] Production artifact validation
```

---

## Phase 7 — Content Studio

Implement:

```text
[ ] Content browser
[ ] Definition editor
[ ] Schema-driven forms
[ ] Dialogue editor
[ ] Quest editor
[ ] Ability editor
[ ] Item editor
[ ] Preview
```

---

## Phase 8 — Advanced Tooling

Implement:

```text
[ ] Content graph
[ ] Balance simulator
[ ] Localization tools
[ ] Asset validation
[ ] Pack management
[ ] Migration tooling
```

---

# 112. Initial CLI Specification

The eventual CLI should support:

```bash
worldseed content validate
worldseed content build
worldseed content seed
worldseed content new
worldseed content search
worldseed content diff
worldseed content dependencies
worldseed content dependents
worldseed content docs
worldseed content migrate
worldseed content unused
```

For npm scripts:

```bash
npm run content:validate
npm run content:build
npm run content:seed
npm run content:new
npm run content:search
npm run content:diff
```

---

# 113. Example Developer Workflow

Creating a new ability:

```bash
npm run content:new ability lightning_bolt
```

Edit:

```text
content/abilities/lightning-bolt.json
```

Validate:

```bash
npm run content:validate
```

Test:

```bash
npm run content:test
```

Build:

```bash
npm run content:build
```

Run game:

```bash
npm run dev
```

---

# 114. Example Content Workflow

Creating a new race:

```text
Create race
     ↓
Define attributes
     ↓
Define traits
     ↓
Define evolution paths
     ↓
Validate references
     ↓
Test creation
     ↓
Test progression
     ↓
Test evolution
     ↓
Release
```

---

# 115. Content Release Workflow

Recommended:

```text
DRAFT
  ↓
TESTING
  ↓
STAGING
  ↓
RELEASED
```

If a problem is found:

```text
RELEASED
  ↓
DEPRECATED
```

or:

```text
RELEASED
  ↓
PATCHED
  ↓
RELEASED
```

---

# 116. Content Release Checklist

Before release:

```text
[ ] JSON valid
[ ] Schemas valid
[ ] IDs unique
[ ] References valid
[ ] Assets exist
[ ] Localization exists
[ ] Requirements valid
[ ] Effects valid
[ ] No development-only content
[ ] Tests pass
[ ] Build succeeds
[ ] Prisma sync succeeds
```

---

# 117. Definition of Done

The initial Content Pipeline is complete when:

```text
[ ] Content is stored separately from engine code
[ ] JSON definitions are supported
[ ] Zod validates every definition
[ ] IDs are validated
[ ] Duplicate IDs are rejected
[ ] References are validated
[ ] Semantic rules are enforced
[ ] Content can be loaded into a registry
[ ] Invalid content prevents production startup
[ ] Development supports hot reload
[ ] Content can be built for production
[ ] Content can be synchronized with Prisma
[ ] Content validation runs through CLI
[ ] CI validates content automatically
[ ] Content changes are Git-reviewable
[ ] Content generator exists
[ ] Content documentation can be generated
```

---

# 118. Long-Term Architecture

The mature World Seed ecosystem should eventually look like:

```text
                         WORLD SEED
                             │
          ┌──────────────────┼──────────────────┐
          │                  │                  │
          ▼                  ▼                  ▼
     CONTENT STUDIO      GAME SERVER       CLIENT
          │                  │                  │
          ▼                  │                  │
       JSON CONTENT          │                  │
          │                  │                  │
          ▼                  │                  │
      VALIDATOR              │                  │
          │                  │                  │
          ▼                  │                  │
     CONTENT BUILD           │                  │
          │                  │                  │
          └──────────┬───────┘                  │
                     ▼                          │
              CONTENT REGISTRY                 │
                     │                          │
                     ▼                          │
                GAME ENGINE ◄──────────────────┘
                     │
        ┌────────────┼─────────────┐
        │            │             │
        ▼            ▼             ▼
     Combat       Quests        World
        │            │             │
        └────────────┼─────────────┘
                     ▼
                RUNTIME STATE
                     │
                     ▼
                   PRISMA
                     │
                     ▼
                  DATABASE
```

---

# 119. Fundamental Rules

The World Seed Content Pipeline should enforce these rules:

### Rule 1

**Content describes the game.**

### Rule 2

**Systems interpret content.**

### Rule 3

**Runtime state is separate from definitions.**

### Rule 4

**Content IDs are permanent contracts.**

### Rule 5

**Invalid content never reaches production.**

### Rule 6

**The same schemas validate both manual and tool-generated content.**

### Rule 7

**Content Studio must write the same format used by the normal pipeline.**

### Rule 8

**Static content should not be unnecessarily duplicated in player state.**

### Rule 9

**Game logic should not be duplicated inside JSON.**

### Rule 10

**Every new content type should have a schema, validator, registry entry, tests, and tooling support.**

---

# 120. Final Target

The ultimate goal is that creating a new piece of World Seed content becomes:

```text
CREATE
   ↓
DEFINE
   ↓
VALIDATE
   ↓
TEST
   ↓
PREVIEW
   ↓
COMMIT
   ↓
BUILD
   ↓
DEPLOY
```

rather than:

```text
Write custom code
 ↓
Modify multiple systems
 ↓
Modify database
 ↓
Modify frontend
 ↓
Hope nothing breaks
```

The Content Pipeline therefore becomes one of the foundational pieces of World Seed.

Once implemented, adding a new race, class, ability, item, quest, NPC, region, or progression path should primarily be a **content-authoring task**, not an engine-programming task.
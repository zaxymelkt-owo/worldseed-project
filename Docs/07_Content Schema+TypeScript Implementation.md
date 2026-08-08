# WORLD SEED

## Content Schema & TypeScript Implementation Document

**Project:** World Seed  
**Document:** Content Schema & TypeScript Implementation  
**Version:** 1.0  
**Status:** Implementation Blueprint  
**Primary Language:** TypeScript  
**Validation:** Zod  
**Runtime:** Node.js  
**Database:** Prisma  
**Content Format:** JSON  
**Architecture:** Data-Driven

---

# 1. Purpose

This document defines how World Seed's game content will be represented in TypeScript, validated with schemas, loaded by the backend, and exposed to game systems.

The previous document defined **what content exists**.

This document defines:

> **Exactly how that content is structured and implemented.**

The fundamental architecture is:

```text
JSON Content
     ↓
Zod Schema
     ↓
Validation
     ↓
Typed Definition
     ↓
Content Registry
     ↓
Game Services
     ↓
Game State
     ↓
Prisma Database
```

---

# 2. Core Design Principle

World Seed must remain **data-driven**.

Game systems should not contain definitions such as:

```ts
if (ability === "fireball") {
  damage = intelligence * 1.2;
}
```

Instead:

```text
fireball.json
      ↓
AbilityDefinition
      ↓
Combat System
```

The combat system understands:

```text
damage
scaling
resource costs
cooldowns
effects
```

but does not need to know that Fireball exists.

---

# 3. Technology Stack

The content system will use:

```text
TypeScript
Node.js
Zod
Prisma
JSON
Vitest/Jest
```

Recommended packages:

```bash
npm install zod
npm install -D vitest
```

If the project already uses a testing framework, use the existing framework instead.

---

# 4. Directory Structure

Recommended backend structure:

```text
src/
├── content/
│   ├── definitions/
│   │   ├── GameDefinition.ts
│   │   ├── RaceDefinition.ts
│   │   ├── ClassDefinition.ts
│   │   ├── PowerSystemDefinition.ts
│   │   ├── AttributeDefinition.ts
│   │   ├── StatDefinition.ts
│   │   ├── SkillDefinition.ts
│   │   ├── AbilityDefinition.ts
│   │   ├── StatusEffectDefinition.ts
│   │   ├── ItemDefinition.ts
│   │   ├── EnemyDefinition.ts
│   │   ├── QuestDefinition.ts
│   │   ├── NPCDefinition.ts
│   │   ├── DialogueDefinition.ts
│   │   ├── FactionDefinition.ts
│   │   ├── LocationDefinition.ts
│   │   ├── RegionDefinition.ts
│   │   ├── WorldEventDefinition.ts
│   │   ├── AchievementDefinition.ts
│   │   └── TitleDefinition.ts
│   │
│   ├── schemas/
│   │   ├── common.schema.ts
│   │   ├── race.schema.ts
│   │   ├── class.schema.ts
│   │   ├── ability.schema.ts
│   │   ├── item.schema.ts
│   │   ├── quest.schema.ts
│   │   └── ...
│   │
│   ├── registry/
│   │   ├── ContentRegistry.ts
│   │   └── ContentRegistryBuilder.ts
│   │
│   ├── loader/
│   │   ├── ContentLoader.ts
│   │   └── ContentValidator.ts
│   │
│   └── index.ts
│
├── game/
│   ├── combat/
│   ├── characters/
│   ├── quests/
│   ├── inventory/
│   ├── dialogue/
│   └── world/
│
└── database/
```

Game content itself:

```text
content/
├── attributes/
├── stats/
├── races/
├── classes/
├── power-systems/
├── skills/
├── abilities/
├── status-effects/
├── items/
├── enemies/
├── quests/
├── npcs/
├── dialogue/
├── factions/
├── locations/
├── regions/
├── world-events/
├── achievements/
└── titles/
```

---

# 5. Naming Conventions

## TypeScript

Use PascalCase:

```ts
RaceDefinition
AbilityDefinition
QuestDefinition
```

## Variables

Use camelCase:

```ts
raceDefinition
abilityDefinition
questDefinition
```

## Content IDs

Use snake_case:

```text
high_elf
fireball
iron_sword
starter_village
```

## Files

Use kebab-case:

```text
fireball.json
high-elf.json
starter-village.json
```

---

# 6. Base Definition

Every content object inherits the same conceptual metadata.

```ts
export interface GameDefinition {
  id: string;
  version: number;

  name: string;
  description?: string;

  tags: string[];

  enabled: boolean;
}
```

Zod:

```ts
import { z } from "zod";

export const GameDefinitionSchema = z.object({
  id: z.string().regex(/^[a-z0-9_]+$/),
  version: z.number().int().positive(),

  name: z.string().min(1),
  description: z.string().optional(),

  tags: z.array(z.string()).default([]),

  enabled: z.boolean().default(true),
});
```

---

# 7. Content Status

Definitions should support lifecycle status.

```ts
export const ContentStatusSchema = z.enum([
  "DRAFT",
  "TESTING",
  "RELEASED",
  "DEPRECATED",
  "DISABLED",
]);

export type ContentStatus =
  z.infer<typeof ContentStatusSchema>;
```

Update the base definition:

```ts
export const GameDefinitionSchema = z.object({
  id: z.string().regex(/^[a-z0-9_]+$/),
  version: z.number().int().positive(),

  name: z.string().min(1),
  description: z.string().optional(),

  tags: z.array(z.string()).default([]),

  status: ContentStatusSchema,

  enabled: z.boolean(),
});
```

---

# 8. Content Metadata

Optional development information:

```ts
export const ContentMetadataSchema = z.object({
  author: z.string().optional(),
  source: z.string().optional(),
  notes: z.string().optional(),

  createdAt: z.string().datetime().optional(),
  updatedAt: z.string().datetime().optional(),
});
```

---

# 9. Reference Type

References should always use content IDs.

```ts
export const ContentReferenceSchema = z.string()
  .regex(/^[a-z0-9_]+$/);

export type ContentReference =
  z.infer<typeof ContentReferenceSchema>;
```

Example:

```json
{
  "ability": "fireball"
}
```

not:

```json
{
  "ability": {
    "name": "Fireball",
    "damage": 50
  }
}
```

---

# 10. Attribute Schema

```ts
export const AttributeDefinitionSchema =
  GameDefinitionSchema.extend({
    category: z.enum([
      "physical",
      "mental",
      "social",
      "spiritual",
      "special",
    ]),
  });

export type AttributeDefinition =
  z.infer<typeof AttributeDefinitionSchema>;
```

Example:

```json
{
  "id": "strength",
  "version": 1,
  "name": "Strength",
  "description": "Physical power and force.",
  "tags": ["physical"],
  "status": "RELEASED",
  "enabled": true,
  "category": "physical"
}
```

---

# 11. Stat Schema

```ts
export const StatTypeSchema = z.enum([
  "BASE",
  "DERIVED",
  "RESOURCE",
  "RESISTANCE",
]);

export const StatDefinitionSchema =
  GameDefinitionSchema.extend({
    type: StatTypeSchema,

    formula: z.unknown().optional(),
  });

export type StatDefinition =
  z.infer<typeof StatDefinitionSchema>;
```

---

# 12. Race Schema

```ts
export const RaceDefinitionSchema =
  GameDefinitionSchema.extend({
    baseAttributes:
      z.record(z.string(), z.number()),

    traits:
      z.array(ContentReferenceSchema),

    resistances:
      z.record(z.string(), z.number())
        .optional(),

    evolutionPaths:
      z.array(ContentReferenceSchema)
        .default([]),
  });

export type RaceDefinition =
  z.infer<typeof RaceDefinitionSchema>;
```

---

# 13. Race Example

```json
{
  "id": "fairy",
  "version": 1,

  "name": "Fairy",

  "description":
    "A naturally magical humanoid species.",

  "tags": [
    "humanoid",
    "fey",
    "magical",
    "flight"
  ],

  "status": "RELEASED",
  "enabled": true,

  "baseAttributes": {
    "strength": 6,
    "constitution": 7,
    "dexterity": 14,
    "agility": 16,
    "intelligence": 13,
    "wisdom": 15,
    "charisma": 18,
    "luck": 12,
    "willpower": 12,
    "perception": 15
  },

  "traits": [
    "flight",
    "mana_affinity",
    "fairy_magic"
  ],

  "evolutionPaths": [
    "high_fairy"
  ]
}
```

---

# 14. Evolution Schema

Evolution requirements should use the universal requirement system.

```ts
export const EvolutionDefinitionSchema =
  GameDefinitionSchema.extend({
    baseRace:
      ContentReferenceSchema.optional(),

    baseClass:
      ContentReferenceSchema.optional(),

    requirements:
      RequirementSchema,

    effects:
      z.array(EffectSchema),
  });
```

An evolution may therefore belong to:

```text
Race
Class
Power System
```

without requiring three different engines.

---

# 15. Class Schema

```ts
export const ClassDefinitionSchema =
  GameDefinitionSchema.extend({
    primaryAttributes:
      z.array(ContentReferenceSchema),

    skills:
      z.array(ContentReferenceSchema),

    abilities:
      z.array(ContentReferenceSchema),

    evolutionPaths:
      z.array(ContentReferenceSchema)
        .default([]),

    requirements:
      RequirementSchema.optional(),
  });

export type ClassDefinition =
  z.infer<typeof ClassDefinitionSchema>;
```

---

# 16. Power System Schema

```ts
export const PowerSystemDefinitionSchema =
  GameDefinitionSchema.extend({
    resource:
      z.object({
        name: z.string(),
        maximumStat:
          ContentReferenceSchema,
        currentStat:
          ContentReferenceSchema,
      }).optional(),

    skills:
      z.array(ContentReferenceSchema),

    abilities:
      z.array(ContentReferenceSchema),
  });

export type PowerSystemDefinition =
  z.infer<typeof PowerSystemDefinitionSchema>;
```

---

# 17. Skill Schema

```ts
export const SkillDefinitionSchema =
  GameDefinitionSchema.extend({
    category:
      z.enum([
        "combat",
        "magic",
        "crafting",
        "social",
        "survival",
        "movement",
        "knowledge",
        "special",
      ]),

    maxLevel:
      z.number().int().positive(),

    xpCurve:
      z.string(),

    unlocks:
      z.array(ContentReferenceSchema)
        .default([]),
  });

export type SkillDefinition =
  z.infer<typeof SkillDefinitionSchema>;
```

---

# 18. Requirement System

Requirements are one of the most important shared systems.

Base:

```ts
export const ComparisonOperatorSchema =
  z.enum([
    "==",
    "!=",
    ">",
    ">=",
    "<",
    "<=",
  ]);
```

Basic requirement:

```ts
export const BasicRequirementSchema =
  z.object({
    type: z.string(),
    operator:
      ComparisonOperatorSchema.optional(),
    value:
      z.unknown().optional(),
  });
```

Composite requirement:

```ts
export const RequirementSchema =
  z.union([
    BasicRequirementSchema,

    z.object({
      type: z.literal("AND"),
      conditions:
        z.array(z.lazy(() => RequirementSchema)),
    }),

    z.object({
      type: z.literal("OR"),
      conditions:
        z.array(z.lazy(() => RequirementSchema)),
    }),

    z.object({
      type: z.literal("NOT"),
      condition:
        z.lazy(() => RequirementSchema),
    }),
  ]);
```

---

# 19. Requirement Examples

Level:

```json
{
  "type": "level",
  "operator": ">=",
  "value": 20
}
```

Skill:

```json
{
  "type": "skill_level",
  "skill": "swordsmanship",
  "operator": ">=",
  "value": 50
}
```

Quest:

```json
{
  "type": "quest_completed",
  "quest": "first_adventure"
}
```

---

# 20. Effect System

Effects represent changes caused by game content.

Base effect:

```ts
export const EffectSchema = z.object({
  type: z.string(),
  value: z.unknown().optional(),
});
```

However, production implementation should use discriminated unions.

---

# 21. Damage Effect

```ts
export const DamageEffectSchema =
  z.object({
    type: z.literal("damage"),

    damageType: z.string(),

    base: z.number(),

    scaling:
      z.object({
        source: ContentReferenceSchema,
        multiplier: z.number(),
      }).optional(),
  });
```

---

# 22. Healing Effect

```ts
export const HealEffectSchema =
  z.object({
    type: z.literal("heal"),

    base: z.number(),

    scaling:
      z.object({
        source: ContentReferenceSchema,
        multiplier: z.number(),
      }).optional(),
  });
```

---

# 23. Status Effect Application

```ts
export const ApplyStatusEffectSchema =
  z.object({
    type: z.literal("apply_status"),

    status:
      ContentReferenceSchema,

    duration:
      z.number().positive().optional(),

    chance:
      z.number().min(0).max(1)
        .default(1),
  });
```

---

# 24. Item Effect

```ts
export const GiveItemEffectSchema =
  z.object({
    type: z.literal("give_item"),

    item:
      ContentReferenceSchema,

    quantity:
      z.number().int().positive()
        .default(1),
  });
```

---

# 25. Quest Effect

```ts
export const StartQuestEffectSchema =
  z.object({
    type: z.literal("start_quest"),

    quest:
      ContentReferenceSchema,
  });
```

---

# 26. Effect Union

Combine effect types:

```ts
export const EffectSchema =
  z.discriminatedUnion("type", [
    DamageEffectSchema,
    HealEffectSchema,
    ApplyStatusEffectSchema,
    GiveItemEffectSchema,
    StartQuestEffectSchema,
  ]);
```

Additional effect types should be added as the engine grows.

---

# 27. Ability Schema

```ts
export const AbilityDefinitionSchema =
  GameDefinitionSchema.extend({
    type:
      z.enum([
        "ACTIVE",
        "PASSIVE",
        "TOGGLE",
        "REACTION",
        "ULTIMATE",
      ]),

    powerSystem:
      ContentReferenceSchema.optional(),

    cost:
      z.object({
        resource:
          ContentReferenceSchema,

        amount:
          z.number().nonnegative(),
      }).optional(),

    cooldown:
      z.number().nonnegative()
        .default(0),

    targeting:
      z.object({
        type: z.string(),
        range: z.number()
          .nonnegative()
          .optional(),
      }).optional(),

    requirements:
      RequirementSchema.optional(),

    conditions:
      z.array(RequirementSchema)
        .default([]),

    effects:
      z.array(EffectSchema),
  });

export type AbilityDefinition =
  z.infer<typeof AbilityDefinitionSchema>;
```

---

# 28. Complete Ability Example

```json
{
  "id": "fireball",
  "version": 1,

  "name": "Fireball",

  "description":
    "Launches a condensed sphere of magical flame.",

  "tags": [
    "magic",
    "fire",
    "projectile",
    "offensive"
  ],

  "status": "RELEASED",
  "enabled": true,

  "type": "ACTIVE",

  "powerSystem": "magic",

  "cost": {
    "resource": "mana",
    "amount": 25
  },

  "cooldown": 5,

  "targeting": {
    "type": "single_enemy",
    "range": 30
  },

  "effects": [
    {
      "type": "damage",
      "damageType": "fire",
      "base": 50,
      "scaling": {
        "source": "magical_power",
        "multiplier": 1.2
      }
    },

    {
      "type": "apply_status",
      "status": "burning",
      "duration": 6,
      "chance": 0.5
    }
  ]
}
```

---

# 29. Status Effect Schema

```ts
export const StatusEffectDefinitionSchema =
  GameDefinitionSchema.extend({
    duration:
      z.number().positive(),

    stacking:
      z.enum([
        "NONE",
        "REFRESH",
        "STACK",
      ]),

    maxStacks:
      z.number().int().positive()
        .optional(),

    tickInterval:
      z.number().positive()
        .optional(),

    effects:
      z.array(EffectSchema),
  });

export type StatusEffectDefinition =
  z.infer<typeof StatusEffectDefinitionSchema>;
```

---

# 30. Item Schema

```ts
export const ItemCategorySchema =
  z.enum([
    "weapon",
    "armor",
    "accessory",
    "consumable",
    "material",
    "quest_item",
    "tool",
    "currency",
    "book",
    "key",
    "container",
    "miscellaneous",
  ]);
```

Item:

```ts
export const ItemDefinitionSchema =
  GameDefinitionSchema.extend({
    category:
      ItemCategorySchema,

    rarity:
      z.string(),

    weight:
      z.number().nonnegative(),

    equipment:
      z.object({
        slot: z.string(),

        requirements:
          RequirementSchema.optional(),
      }).optional(),

    modifiers:
      z.array(
        z.object({
          stat: ContentReferenceSchema,
          value: z.number(),
        })
      ).default([]),
  });

export type ItemDefinition =
  z.infer<typeof ItemDefinitionSchema>;
```

---

# 31. Enemy Schema

```ts
export const EnemyDefinitionSchema =
  GameDefinitionSchema.extend({
    levelRange:
      z.object({
        min: z.number().int().positive(),
        max: z.number().int().positive(),
      }),

    attributes:
      z.record(z.string(), z.number()),

    abilities:
      z.array(ContentReferenceSchema),

    lootTable:
      ContentReferenceSchema.optional(),

    ai:
      z.object({
        behavior: z.string(),

        priorities:
          z.array(z.string())
            .default([]),

        fleeAtHpPercent:
          z.number()
            .min(0)
            .max(100)
            .optional(),
      }).optional(),
  });

export type EnemyDefinition =
  z.infer<typeof EnemyDefinitionSchema>;
```

---

# 32. Quest Schema

Objective:

```ts
export const QuestObjectiveSchema =
  z.object({
    id:
      z.string(),

    type:
      z.string(),

    target:
      ContentReferenceSchema.optional(),

    amount:
      z.number().int().positive()
        .optional(),

    requirements:
      RequirementSchema.optional(),
  });
```

Quest:

```ts
export const QuestDefinitionSchema =
  GameDefinitionSchema.extend({
    giver:
      ContentReferenceSchema.optional(),

    requirements:
      RequirementSchema.optional(),

    objectives:
      z.array(QuestObjectiveSchema),

    rewards:
      z.object({
        experience:
          z.number().nonnegative()
            .optional(),

        currency:
          z.number().nonnegative()
            .optional(),

        items:
          z.array(ContentReferenceSchema)
            .default([]),
      }),
  });

export type QuestDefinition =
  z.infer<typeof QuestDefinitionSchema>;
```

---

# 33. NPC Schema

```ts
export const NPCDefinitionSchema =
  GameDefinitionSchema.extend({
    race:
      ContentReferenceSchema,

    faction:
      ContentReferenceSchema.optional(),

    location:
      ContentReferenceSchema,

    dialogue:
      z.array(ContentReferenceSchema),

    services:
      z.array(z.string())
        .default([]),
  });

export type NPCDefinition =
  z.infer<typeof NPCDefinitionSchema>;
```

---

# 34. Dialogue Schema

Dialogue nodes:

```ts
export const DialogueChoiceSchema =
  z.object({
    id: z.string(),

    text: z.string(),

    conditions:
      z.array(RequirementSchema)
        .default([]),

    next:
      z.string().optional(),

    effects:
      z.array(EffectSchema)
        .default([]),
  });
```

Node:

```ts
export const DialogueNodeSchema =
  z.object({
    speaker:
      ContentReferenceSchema,

    text:
      z.string(),

    choices:
      z.array(DialogueChoiceSchema)
        .default([]),
  });
```

Dialogue:

```ts
export const DialogueDefinitionSchema =
  GameDefinitionSchema.extend({
    startNode:
      z.string(),

    nodes:
      z.record(
        z.string(),
        DialogueNodeSchema
      ),
  });

export type DialogueDefinition =
  z.infer<typeof DialogueDefinitionSchema>;
```

---

# 35. Location Schema

```ts
export const LocationDefinitionSchema =
  GameDefinitionSchema.extend({
    region:
      ContentReferenceSchema,

    connections:
      z.array(ContentReferenceSchema),

    npcs:
      z.array(ContentReferenceSchema)
        .default([]),

    services:
      z.array(z.string())
        .default([]),

    encounters:
      z.array(ContentReferenceSchema)
        .default([]),
  });

export type LocationDefinition =
  z.infer<typeof LocationDefinitionSchema>;
```

---

# 36. Region Schema

```ts
export const RegionDefinitionSchema =
  GameDefinitionSchema.extend({
    locations:
      z.array(ContentReferenceSchema),

    environment:
      z.object({
        biome:
          z.string(),

        climate:
          z.string().optional(),
      }),
  });

export type RegionDefinition =
  z.infer<typeof RegionDefinitionSchema>;
```

---

# 37. Faction Schema

```ts
export const FactionDefinitionSchema =
  GameDefinitionSchema.extend({
    reputationRanks:
      z.array(
        z.object({
          id: z.string(),

          minimum:
            z.number(),
        })
      ),
  });

export type FactionDefinition =
  z.infer<typeof FactionDefinitionSchema>;
```

---

# 38. Achievement Schema

```ts
export const AchievementDefinitionSchema =
  GameDefinitionSchema.extend({
    requirements:
      RequirementSchema,

    rewards:
      z.object({
        title:
          ContentReferenceSchema.optional(),

        items:
          z.array(ContentReferenceSchema)
            .default([]),

        currency:
          z.number().nonnegative()
            .optional(),
      }),
  });

export type AchievementDefinition =
  z.infer<typeof AchievementDefinitionSchema>;
```

---

# 39. Title Schema

```ts
export const TitleDefinitionSchema =
  GameDefinitionSchema.extend({
    requirements:
      RequirementSchema.optional(),

    modifiers:
      z.array(
        z.object({
          stat:
            ContentReferenceSchema,

          value:
            z.number(),
        })
      ).default([]),
  });

export type TitleDefinition =
  z.infer<typeof TitleDefinitionSchema>;
```

---

# 40. World Event Schema

```ts
export const WorldEventDefinitionSchema =
  GameDefinitionSchema.extend({
    type:
      z.string(),

    trigger:
      z.object({
        type: z.string(),
        value: z.unknown().optional(),
      }),

    effects:
      z.array(EffectSchema),
  });

export type WorldEventDefinition =
  z.infer<typeof WorldEventDefinitionSchema>;
```

---

# 41. Content Registry

The registry provides runtime access to definitions.

```ts
export interface ContentRegistry {
  races:
    Map<string, RaceDefinition>;

  classes:
    Map<string, ClassDefinition>;

  powerSystems:
    Map<string, PowerSystemDefinition>;

  attributes:
    Map<string, AttributeDefinition>;

  stats:
    Map<string, StatDefinition>;

  skills:
    Map<string, SkillDefinition>;

  abilities:
    Map<string, AbilityDefinition>;

  statusEffects:
    Map<string, StatusEffectDefinition>;

  items:
    Map<string, ItemDefinition>;

  enemies:
    Map<string, EnemyDefinition>;

  quests:
    Map<string, QuestDefinition>;

  npcs:
    Map<string, NPCDefinition>;

  dialogue:
    Map<string, DialogueDefinition>;

  factions:
    Map<string, FactionDefinition>;

  locations:
    Map<string, LocationDefinition>;

  regions:
    Map<string, RegionDefinition>;

  worldEvents:
    Map<string, WorldEventDefinition>;

  achievements:
    Map<string, AchievementDefinition>;

  titles:
    Map<string, TitleDefinition>;
}
```

---

# 42. Registry API

The registry should provide safe access.

```ts
export interface ContentRegistry {
  getRace(id: string):
    RaceDefinition;

  getClass(id: string):
    ClassDefinition;

  getAbility(id: string):
    AbilityDefinition;

  getItem(id: string):
    ItemDefinition;

  getQuest(id: string):
    QuestDefinition;

  getNPC(id: string):
    NPCDefinition;

  getLocation(id: string):
    LocationDefinition;
}
```

Unknown IDs should produce clear errors.

Example:

```text
ContentNotFoundError:
Ability "fireball" does not exist.
```

---

# 43. Generic Registry Implementation

```ts
export class DefinitionRegistry<T extends GameDefinition> {
  private definitions =
    new Map<string, T>();

  register(definition: T): void {
    if (this.definitions.has(definition.id)) {
      throw new Error(
        `Duplicate content ID: ${definition.id}`
      );
    }

    this.definitions.set(
      definition.id,
      definition
    );
  }

  get(id: string): T {
    const definition =
      this.definitions.get(id);

    if (!definition) {
      throw new Error(
        `Content not found: ${id}`
      );
    }

    return definition;
  }

  has(id: string): boolean {
    return this.definitions.has(id);
  }

  all(): T[] {
    return [...this.definitions.values()];
  }
}
```

---

# 44. Content Loader

The loader reads JSON files.

```ts
export interface ContentLoader {
  loadAll(): Promise<ContentRegistry>;
}
```

Implementation concept:

```ts
export class FileContentLoader
  implements ContentLoader {

  async loadAll(): Promise<ContentRegistry> {
    // Discover files
    // Parse JSON
    // Validate schemas
    // Register definitions
    // Validate references
    // Return registry
  }
}
```

---

# 45. JSON Loading

Node.js:

```ts
import fs from "node:fs/promises";
import path from "node:path";

export async function loadJson(
  filePath: string
): Promise<unknown> {

  const raw =
    await fs.readFile(filePath, "utf8");

  return JSON.parse(raw);
}
```

---

# 46. Schema Validation

Example:

```ts
const result =
  AbilityDefinitionSchema.safeParse(data);

if (!result.success) {
  console.error(
    result.error.format()
  );

  throw new Error(
    `Invalid ability: ${filePath}`
  );
}
```

This ensures malformed content never reaches the game engine.

---

# 47. Reference Validation

Schema validation alone is insufficient.

This is technically valid:

```json
{
  "ability": "does_not_exist"
}
```

Therefore a second validation phase must check references.

Concept:

```ts
function validateReference(
  registry: ContentRegistry,
  type: string,
  id: string
) {
  // Verify referenced definition exists
}
```

---

# 48. Reference Validation Pipeline

```text
JSON
 ↓
Schema Validation
 ↓
Definition Valid?
 ↓
Reference Validation
 ↓
All References Valid?
 ↓
Registry
```

---

# 49. Circular Dependency Detection

Some references may accidentally become circular.

Example:

```text
Quest A
 ↓
Quest B
 ↓
Quest A
```

The validator should detect cycles where they are illegal.

Not every cycle is invalid.

For example:

```text
Race
 ↓
Evolution
 ↓
Race
```

may be intentional.

The validator should therefore define which relationships allow cycles.

---

# 50. Content Validation Errors

Errors should be developer-friendly.

Bad:

```text
Invalid object.
```

Good:

```text
Content Validation Error

File:
content/abilities/fireball.json

Path:
effects[0].scaling.multiplier

Problem:
Expected number.

Received:
"high"

Definition:
fireball
```

---

# 51. Content Registry Build

Recommended startup sequence:

```ts
const loader =
  new FileContentLoader();

const registry =
  await loader.loadAll();
```

Then:

```ts
game.content = registry;
```

---

# 52. Dependency Injection

Game services should receive the registry.

Example:

```ts
class CombatService {
  constructor(
    private readonly content:
      ContentRegistry
  ) {}

  getAbility(id: string) {
    return this.content.getAbility(id);
  }
}
```

This avoids global state.

---

# 53. Combat Example

Instead of:

```ts
switch (abilityId) {
  case "fireball":
    // custom logic
}
```

Combat becomes:

```ts
const ability =
  content.getAbility(abilityId);

for (const effect of ability.effects) {
  effectEngine.execute(
    effect,
    context
  );
}
```

This is the core of the data-driven architecture.

---

# 54. Effect Engine

The Effect Engine interprets effects.

```ts
export interface EffectContext {
  sourceCharacterId: string;
  targetCharacterIds: string[];
  combatId?: string;
}
```

Handler:

```ts
export interface EffectHandler<T> {
  execute(
    effect: T,
    context: EffectContext
  ): Promise<void>;
}
```

---

# 55. Damage Handler

```ts
class DamageEffectHandler
  implements EffectHandler<DamageEffect> {

  async execute(
    effect: DamageEffect,
    context: EffectContext
  ) {
    // Calculate scaling
    // Calculate resistances
    // Apply damage
  }
}
```

The handler does not know about Fireball.

---

# 56. Requirement Engine

Requirements should be evaluated independently.

```ts
export interface RequirementContext {
  characterId: string;
  targetId?: string;
  worldState?: unknown;
}
```

Evaluator:

```ts
export interface RequirementEvaluator {
  supports(type: string): boolean;

  evaluate(
    requirement: Requirement,
    context: RequirementContext
  ): boolean;
}
```

---

# 57. Requirement Evaluation

Example:

```ts
if (
  requirementEngine.evaluate(
    ability.requirements,
    context
  )
) {
  // Ability available
}
```

This same engine can evaluate:

```text
Class requirements
Race evolution
Quest requirements
Dialogue choices
Equipment
Achievements
```

---

# 58. Content Dependency Injection

Recommended architecture:

```text
ContentRegistry
      │
      ├── CombatService
      ├── QuestService
      ├── CharacterService
      ├── InventoryService
      ├── DialogueService
      ├── WorldService
      └── AIService
```

All systems use the same definitions.

---

# 59. Prisma Relationship

Static definitions and runtime state should remain conceptually separate.

Example:

```text
Content Definition
fireball
     │
     ▼
AbilityDefinition
     │
     ▼
CharacterAbility
     │
     ▼
Character
```

The database can store:

```text
characterId
abilityId
level
experience
unlockedAt
```

while the content system stores:

```text
damage
cost
cooldown
effects
requirements
```

---

# 60. Recommended Database Pattern

For static definitions:

```text
AbilityDefinition
ItemDefinition
RaceDefinition
QuestDefinition
```

For player state:

```text
CharacterAbility
InventoryItem
CharacterRace
CharacterQuest
```

Do not duplicate every piece of static content inside every player record.

---

# 61. Content IDs in Prisma

Example:

```prisma
model CharacterAbility {
  id          String   @id @default(uuid())
  characterId String
  abilityId   String

  level       Int      @default(1)
  experience  Int      @default(0)

  unlockedAt  DateTime @default(now())

  character Character @relation(
    fields: [characterId],
    references: [id]
  )

  @@unique([characterId, abilityId])
}
```

The `abilityId` corresponds to:

```text
content/abilities/fireball.json
```

---

# 62. Content Seeding

The content system should optionally seed definitions into Prisma.

Example:

```text
content/
    ↓
validator
    ↓
seed script
    ↓
Prisma
    ↓
database
```

Command:

```bash
npm run content:validate
```

and:

```bash
npm run content:seed
```

---

# 63. Recommended NPM Scripts

```json
{
  "scripts": {
    "content:validate":
      "tsx scripts/validate-content.ts",

    "content:build":
      "tsx scripts/build-content.ts",

    "content:seed":
      "tsx scripts/seed-content.ts",

    "content:test":
      "vitest run content"
  }
}
```

---

# 64. Content Validation CLI

Expected output:

```text
World Seed Content Validator

Loading content...

✓ 24 races
✓ 18 classes
✓ 12 power systems
✓ 143 skills
✓ 312 abilities
✓ 487 items
✓ 96 enemies
✓ 84 quests
✓ 132 NPCs
✓ 41 locations

Checking references...

✓ No missing references
✓ No duplicate IDs
✓ No invalid requirements
✓ No invalid effects

Content validation successful.
```

---

# 65. Failure Output

Example:

```text
✗ Content validation failed.

3 errors found.

[ERROR] abilities/fireball.json
Unknown status effect:
burninggg

[ERROR] quests/slime_problem.json
Unknown item:
slime_coree

[ERROR] races/fairy.json
Unknown evolution:
high_fariy
```

---

# 66. Content Unit Tests

Each schema should have tests.

Example:

```ts
describe("AbilityDefinitionSchema", () => {

  it("accepts a valid ability", () => {
    expect(
      AbilityDefinitionSchema.safeParse(
        fireball
      ).success
    ).toBe(true);
  });

});
```

---

# 67. Invalid Content Test

```ts
it("rejects invalid IDs", () => {

  const result =
    AbilityDefinitionSchema.safeParse({
      ...fireball,
      id: "Fireball!"
    });

  expect(result.success)
    .toBe(false);
});
```

---

# 68. Reference Tests

```ts
it(
  "rejects missing ability references",
  () => {

    expect(() =>
      registry.getAbility(
        "does_not_exist"
      )
    ).toThrow();
  }
);
```

---

# 69. Content Snapshot Testing

Important definitions can be snapshot tested.

Example:

```text
fireball.json
 ↓
normalized definition
 ↓
snapshot
```

This helps detect accidental changes.

---

# 70. Content Versioning

Definitions must have explicit versions.

Example:

```json
{
  "id": "fireball",
  "version": 2
}
```

When changing behavior:

```text
Version 1
   ↓
Version 2
```

Do not silently change the meaning of historical data.

---

# 71. Migration Strategy

If a content definition changes incompatibly:

```text
fireball v1
     ↓
migration
     ↓
fireball v2
```

Migration code should only be required when necessary.

---

# 72. Development vs Production

Development:

```text
Load JSON
Validate
Hot reload
Detailed errors
```

Production:

```text
Pre-validated content
Compiled registry
Cached definitions
Minimal filesystem operations
```

---

# 73. Content Caching

Definitions are mostly immutable during runtime.

Therefore:

```ts
Map<string, Definition>
```

is sufficient for the initial implementation.

Do not introduce Redis or another external cache solely for static definitions until performance requires it.

---

# 74. Hot Reloading

Development mode may support:

```text
Modify JSON
      ↓
File watcher
      ↓
Revalidate
      ↓
Replace definition
      ↓
Development server updates
```

Production should not hot reload arbitrary content.

---

# 75. Content Pack Architecture

Eventually content can be grouped into packs.

```text
packs/
├── base/
├── expansion_01/
├── seasonal_event/
└── test_content/
```

Each pack can have:

```json
{
  "id": "base_game",
  "version": "1.0.0",

  "dependencies": []
}
```

---

# 76. Content Pack Manifest

```ts
export const ContentPackManifestSchema =
  z.object({
    id:
      z.string(),

    version:
      z.string(),

    name:
      z.string(),

    dependencies:
      z.array(z.string())
        .default([]),

    contentVersion:
      z.number().int().positive(),
  });
```

---

# 77. Content Pack Loading

```text
Base Game
   ↓
Expansion
   ↓
Seasonal Content
   ↓
Server Overrides
```

Dependencies should be resolved before loading.

---

# 78. Override Rules

Later packs may override content only when explicitly allowed.

Example:

```text
base/fireball
event/fireball
```

should not silently replace each other.

Use:

```json
{
  "extends": "fireball"
}
```

or explicit override metadata.

---

# 79. Inheritance

Definitions may eventually support inheritance.

Example:

```text
Basic Sword
     ↓
Iron Sword
     ↓
Flaming Iron Sword
```

However, inheritance should be introduced carefully.

Prefer composition when possible.

---

# 80. Composition Over Inheritance

Instead of:

```text
Fireball
 ↓
Greater Fireball
 ↓
Ultimate Fireball
```

prefer:

```text
Base Damage
+
Fire Effect
+
Burning Effect
+
Area Effect
```

This keeps definitions flexible.

---

# 81. Schema Organization

Do not create one enormous schema file.

Prefer:

```text
schemas/
├── common.schema.ts
├── requirement.schema.ts
├── effect.schema.ts
├── race.schema.ts
├── class.schema.ts
├── skill.schema.ts
├── ability.schema.ts
├── item.schema.ts
├── enemy.schema.ts
├── quest.schema.ts
├── npc.schema.ts
└── world.schema.ts
```

---

# 82. Export Barrel

Create:

```ts
src/content/index.ts
```

Example:

```ts
export * from "./definitions";
export * from "./schemas";
export * from "./registry";
export * from "./loader";
```

This simplifies imports.

---

# 83. Schema-to-Type Strategy

Use Zod as the source of truth whenever practical.

Instead of maintaining:

```ts
interface AbilityDefinition {}
```

and separately:

```ts
AbilityDefinitionSchema
```

define the schema:

```ts
export const AbilityDefinitionSchema = ...
```

then:

```ts
export type AbilityDefinition =
  z.infer<
    typeof AbilityDefinitionSchema
  >;
```

This prevents types and validation rules from drifting apart.

---

# 84. Strict Schemas

Production schemas should generally reject unknown fields.

Example:

```ts
z.object({
  id: z.string(),
  name: z.string(),
}).strict();
```

This catches typos such as:

```json
{
  "cooldwon": 5
}
```

instead of silently ignoring them.

---

# 85. Default Values

Use defaults for optional collections.

Example:

```ts
tags:
  z.array(z.string()).default([])

abilities:
  z.array(z.string()).default([])
```

This ensures game systems can safely assume arrays exist.

---

# 86. Immutable Definitions

Once loaded, definitions should ideally be treated as immutable.

Conceptually:

```ts
Object.freeze(definition);
```

or use readonly TypeScript types.

Game systems should not mutate:

```text
AbilityDefinition
RaceDefinition
ItemDefinition
QuestDefinition
```

Runtime state belongs elsewhere.

---

# 87. Definition vs Runtime State

This distinction is critical.

Definition:

```text
Fireball
Base Damage: 50
Mana Cost: 25
Cooldown: 5
```

Runtime:

```text
Character A
Fireball Level: 7
XP: 1432
Cooldown Remaining: 2.3
```

Never store runtime cooldown directly in the definition.

---

# 88. Runtime Modifier System

Character-specific changes should be represented separately.

Example:

```ts
interface AbilityRuntimeState {
  abilityId: string;

  level: number;

  experience: number;

  modifiers: Modifier[];
}
```

The engine combines:

```text
Definition
+
Runtime State
+
Character Stats
+
Temporary Effects
=
Final Ability
```

---

# 89. Final Calculation Pipeline

Example:

```text
Fireball Definition
       ↓
Ability Level
       ↓
Character Magic Power
       ↓
Equipment Bonuses
       ↓
Status Effects
       ↓
Target Resistances
       ↓
Final Damage
```

The content system provides the inputs.

The combat system performs the calculation.

---

# 90. Frontend Compatibility

The same definitions can eventually be exposed to the frontend.

Example:

```http
GET /api/content/abilities/fireball
```

Response:

```json
{
  "id": "fireball",
  "name": "Fireball",
  "description":
    "Launches a condensed sphere of magical flame.",
  "type": "ACTIVE"
}
```

The frontend should not need to hardcode every ability name.

---

# 91. API DTO Separation

Do not necessarily expose raw backend definitions.

Use DTOs.

Example:

```ts
interface AbilityDTO {
  id: string;
  name: string;
  description?: string;

  type: string;

  cost?: {
    resource: string;
    amount: number;
  };
}
```

This prevents internal implementation details from leaking to clients.

---

# 92. Content Security Boundary

Client-provided content must never be trusted.

The frontend may request:

```text
abilityId = fireball
```

The backend retrieves:

```ts
content.getAbility("fireball")
```

The client does not get to define:

```json
{
  "damage": 999999999
}
```

---

# 93. Anti-Cheat Principle

The server owns:

```text
Damage
Cooldown
Resource Costs
Requirements
Rewards
XP
Loot
Quest Completion
Evolution
```

The frontend only requests actions.

Example:

```text
CLIENT
"Use Fireball"

       ↓

SERVER

Can character use Fireball?
        ↓
Calculate cost
        ↓
Calculate damage
        ↓
Apply effects
        ↓
Return result
```

---

# 94. Content IDs as API Contracts

Content IDs become part of the game's internal contract.

Therefore:

```text
fireball
```

should never later become:

```text
fire_spell
```

without migration.

Display names can change freely.

IDs should not.

---

# 95. Content Test Fixtures

Create:

```text
tests/fixtures/content/
```

with:

```text
valid/
invalid/
edge-cases/
```

Example:

```text
tests/fixtures/content/
├── valid-fireball.json
├── invalid-fireball.json
├── valid-fairy.json
└── invalid-quest.json
```

---

# 96. Minimal Viable Content

The initial implementation does not need hundreds of definitions.

Start with:

```text
Attributes
   ↓
Human
   ↓
Warrior
   ↓
Swordsmanship
   ↓
Basic Attack
   ↓
Iron Sword
   ↓
Slime
   ↓
Starter Village
   ↓
First Quest
```

This creates a complete vertical slice.

---

# 97. Recommended First Content Pack

```text
attributes/
├── strength.json
├── constitution.json
├── dexterity.json
├── agility.json
├── intelligence.json
├── wisdom.json
├── charisma.json
├── luck.json
├── willpower.json
└── perception.json

races/
└── human.json

classes/
└── warrior.json

skills/
└── swordsmanship.json

abilities/
├── basic_attack.json
└── power_strike.json

items/
└── iron_sword.json

enemies/
└── slime.json

locations/
└── starter_village.json

quests/
└── first_adventure.json
```

---

# 98. Vertical Slice

The first implementation should prove:

```text
Create Character
      ↓
Choose Human
      ↓
Choose Warrior
      ↓
Receive Sword
      ↓
Enter Starter Village
      ↓
Accept Quest
      ↓
Fight Slime
      ↓
Use Ability
      ↓
Gain XP
      ↓
Receive Loot
      ↓
Complete Quest
```

If this works entirely through content definitions, the architecture is functioning correctly.

---

# 99. Implementation Order

Implement in this order:

```text
Phase 1
Common schemas
Content IDs
Definition base
Registry

Phase 2
Attributes
Stats
Races
Classes

Phase 3
Skills
Abilities
Effects
Requirements

Phase 4
Items
Equipment
Enemies
Loot

Phase 5
Quests
NPCs
Dialogue

Phase 6
Locations
Regions
World Events

Phase 7
Achievements
Titles
Factions

Phase 8
Content validation CLI

Phase 9
Prisma synchronization

Phase 10
Content Studio
```

---

# 100. Definition of Done

The Content Schema & TypeScript system is complete when:

```text
[ ] Common GameDefinition exists
[ ] Content IDs are validated
[ ] Content lifecycle is supported
[ ] Metadata is supported
[ ] References are standardized
[ ] Attributes have schemas
[ ] Stats have schemas
[ ] Races have schemas
[ ] Evolutions have schemas
[ ] Classes have schemas
[ ] Power systems have schemas
[ ] Skills have schemas
[ ] Abilities have schemas
[ ] Effects use discriminated unions
[ ] Requirements use recursive schemas
[ ] Status effects have schemas
[ ] Items have schemas
[ ] Equipment has schemas
[ ] Enemies have schemas
[ ] Quests have schemas
[ ] NPCs have schemas
[ ] Dialogue has schemas
[ ] Factions have schemas
[ ] Locations have schemas
[ ] Regions have schemas
[ ] World events have schemas
[ ] Achievements have schemas
[ ] Titles have schemas
[ ] Content Registry exists
[ ] Content Loader exists
[ ] Reference validation exists
[ ] Content CLI exists
[ ] Content tests exist
[ ] Content can be seeded into Prisma
[ ] Runtime state is separated from definitions
[ ] Frontend DTOs are separated from internal definitions
```

---

# 101. Final Architecture

The finished system should resemble:

```text
                         WORLD SEED
                             │
                             ▼
                    ┌─────────────────┐
                    │  JSON CONTENT   │
                    └────────┬────────┘
                             │
                             ▼
                    ┌─────────────────┐
                    │  ZOD SCHEMAS    │
                    └────────┬────────┘
                             │
                             ▼
                    ┌─────────────────┐
                    │    VALIDATOR    │
                    └────────┬────────┘
                             │
                    ┌────────▼────────┐
                    │ CONTENT REGISTRY│
                    └────────┬────────┘
                             │
             ┌───────────────┼───────────────┐
             │               │               │
             ▼               ▼               ▼
        Combat Service   Quest Service   Character Service
             │               │               │
             └───────────────┼───────────────┘
                             │
                             ▼
                       GAME STATE
                             │
                             ▼
                          PRISMA
                             │
                             ▼
                         DATABASE
```

The essential rule remains:

> **Definitions describe the world. Systems interpret the definitions. Runtime state records what actually happened.**

That separation should be preserved throughout World Seed's implementation.
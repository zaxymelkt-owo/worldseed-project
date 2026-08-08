# WORLD SEED

## Game Data & Content Definition Document

**Project:** World Seed  
**Document:** Game Data & Content Definition  
**Version:** 1.0  
**Status:** Implementation Blueprint  
**Purpose:** Define the structure, conventions, schemas, and authoring rules for World Seed's game content.

---

# 1. Purpose

The Game Data & Content layer defines **what exists inside the World Seed universe**.

The previous Game Systems document defines how mechanics work.

This document defines the data those mechanics operate on.

For example:

```text
Game System
    ↓
"Characters can evolve."

Game Data
    ↓
"Human can evolve into Enlightened Human when..."
```

Likewise:

```text
Game System
    ↓
"Abilities can deal damage."

Game Data
    ↓
"Fireball deals Fire damage using Intelligence and Magic Power."
```

The goal is to make World Seed highly **data-driven**.

---

# 2. Core Principle

Game logic should answer:

> "How does this mechanic work?"

Game data should answer:

> "What does this particular piece of content do?"

Therefore:

```text
CODE
 ├── Combat calculations
 ├── Stat calculations
 ├── Quest evaluation
 ├── Evolution evaluation
 └── Requirement evaluation

DATA
 ├── Races
 ├── Classes
 ├── Skills
 ├── Abilities
 ├── Items
 ├── Enemies
 ├── NPCs
 ├── Quests
 ├── Dialogue
 ├── Locations
 └── World Events
```

---

# 3. Content Architecture

World Seed content should be organized into definitions.

```text
Content
│
├── Races
├── Classes
├── Power Systems
├── Attributes
├── Stats
├── Skills
├── Abilities
├── Items
├── Equipment
├── Consumables
├── Enemies
├── NPCs
├── Factions
├── Quests
├── Dialogue
├── Locations
├── Regions
├── World Events
├── Achievements
├── Titles
├── Status Effects
└── Loot Tables
```

---

# 4. Content IDs

Every definition must have a unique stable ID.

Example:

```text
human
high_elf
warrior
mage
fireball
iron_sword
slime
starter_village
adventurers_guild
```

IDs should:

- Be lowercase
    
- Use `snake_case`
    
- Never change after release
    
- Be unique within their content category
    

Do not use display names as IDs.

Bad:

```text
"High Elf"
```

Good:

```text
"high_elf"
```

---

# 5. Names and Localization

Definitions should separate IDs from displayed text.

Example:

```json
{
  "id": "high_elf",
  "name": "High Elf",
  "description": "An evolved Elven race..."
}
```

Eventually this can become:

```json
{
  "id": "high_elf",
  "nameKey": "race.high_elf.name",
  "descriptionKey": "race.high_elf.description"
}
```

This allows localization later.

---

# 6. Content Categories

World Seed should distinguish between:

### Definitions

Static templates.

Examples:

```text
RaceDefinition
ItemDefinition
AbilityDefinition
QuestDefinition
NPCDefinition
```

### Instances

Actual objects belonging to players/world entities.

Examples:

```text
Character
InventoryItem
ActiveQuest
NPCInstance
CombatInstance
```

For example:

```text
ItemDefinition
      │
      ├── Iron Sword
      │
      ▼
InventoryItem
      │
      └── Player's actual Iron Sword
```

---

# 7. Base Definition

Most content can share common metadata.

```ts
interface GameDefinition {
  id: string;
  version: number;

  name: string;
  description?: string;

  tags?: string[];

  enabled: boolean;
}
```

Optional metadata:

```ts
interface ContentMetadata {
  author?: string;
  source?: string;
  createdAt?: string;
  updatedAt?: string;
  notes?: string;
}
```

---

# 8. Content Versioning

Definitions should have versions.

Example:

```json
{
  "id": "fireball",
  "version": 2
}
```

This becomes important when game balance changes.

The database may store:

```text
Definition ID
Definition Version
```

for historical records.

---

# 9. Attribute Definitions

Attributes should be data-driven.

Example:

```json
{
  "id": "strength",
  "name": "Strength",
  "description": "Physical power and force.",
  "category": "physical"
}
```

Initial attributes:

```text
strength
constitution
dexterity
agility
intelligence
wisdom
charisma
luck
willpower
perception
```

New attributes should not require database redesign.

---

# 10. Stat Definitions

Stats represent derived or calculated values.

Example:

```json
{
  "id": "physical_power",
  "name": "Physical Power",
  "type": "DERIVED"
}
```

Examples:

```text
max_hp
max_mana
max_stamina
physical_power
magical_power
defense
magic_defense
accuracy
evasion
critical_chance
critical_damage
movement_speed
```

---

# 11. Stat Formula Definition

Formulas should be configurable.

Example:

```json
{
  "id": "max_hp",
  "formula": {
    "base": 100,
    "scaling": [
      {
        "stat": "constitution",
        "multiplier": 10
      }
    ]
  }
}
```

Conceptually:

```text
Max HP =
100 + (Constitution × 10)
```

---

# 12. Race Definition

A race definition contains:

```text
Identity
Base stats
Traits
Resistances
Abilities
Evolution paths
Restrictions
Tags
```

Example:

```json
{
  "id": "human",
  "name": "Human",
  "description": "A highly adaptable mortal species.",

  "baseAttributes": {
    "strength": 10,
    "constitution": 10,
    "dexterity": 10,
    "agility": 10,
    "intelligence": 10,
    "wisdom": 10,
    "charisma": 10,
    "luck": 10,
    "willpower": 10,
    "perception": 10
  },

  "traits": [
    "adaptable"
  ],

  "evolutionPaths": [
    "enlightened_human"
  ]
}
```

---

# 13. Race Traits

Traits are reusable mechanics.

Example:

```json
{
  "id": "adaptable",
  "name": "Adaptable",
  "effects": [
    {
      "type": "skill_xp_bonus",
      "value": 0.10
    }
  ]
}
```

This prevents every race from requiring custom code.

---

# 14. Race Evolution Definition

Example:

```json
{
  "id": "enlightened_human",
  "name": "Enlightened Human",

  "baseRace": "human",

  "requirements": [
    {
      "type": "level",
      "operator": ">=",
      "value": 20
    },
    {
      "type": "attribute",
      "stat": "willpower",
      "operator": ">=",
      "value": 30
    }
  ],

  "effects": [
    {
      "type": "unlock_trait",
      "trait": "enlightened_mind"
    }
  ]
}
```

---

# 15. Class Definition

A class represents a progression specialization.

Example:

```json
{
  "id": "warrior",
  "name": "Warrior",
  "description": "A martial combat specialist.",

  "primaryAttributes": [
    "strength",
    "constitution"
  ],

  "skills": [
    "swordsmanship",
    "martial_training"
  ],

  "abilities": [
    "power_strike"
  ]
}
```

---

# 16. Class Evolution

Classes may evolve independently from races.

Example:

```text
Warrior
  ↓
Advanced Warrior
  ↓
Sword Master
  ↓
Sword Saint
```

Definition:

```json
{
  "id": "sword_master",
  "baseClass": "warrior",

  "requirements": [
    {
      "type": "skill",
      "skill": "swordsmanship",
      "operator": ">=",
      "value": 50
    }
  ]
}
```

---

# 17. Power System Definition

World Seed should treat supernatural systems as content.

Example:

```json
{
  "id": "magic",
  "name": "Magic",

  "resource": "mana",

  "skills": [
    "mana_control",
    "spellcasting"
  ],

  "tags": [
    "supernatural",
    "energy_based"
  ]
}
```

Possible systems:

```text
magic
qi
ki
chakra
cursed_energy
hamon
spiritual_energy
divine_power
psychic_power
```

---

# 18. Power System Resources

A power system may define its own resource.

```json
{
  "id": "cursed_energy",
  "resource": {
    "name": "Cursed Energy",
    "maximumStat": "max_cursed_energy",
    "currentStat": "current_cursed_energy"
  }
}
```

This allows radically different character builds.

---

# 19. Skill Definition

Skills represent learned capabilities.

Example:

```json
{
  "id": "swordsmanship",
  "name": "Swordsmanship",

  "category": "combat",

  "maxLevel": 100,

  "xpCurve": "standard_skill",

  "unlocks": [
    "power_slash",
    "sword_mastery"
  ]
}
```

---

# 20. Skill XP Sources

Skills define how they gain experience.

Example:

```json
{
  "xpSources": [
    {
      "event": "sword_attack",
      "amount": 5
    },
    {
      "event": "sword_parry",
      "amount": 8
    }
  ]
}
```

---

# 21. Ability Definition

Abilities are one of the most important content types.

Example:

```json
{
  "id": "fireball",
  "name": "Fireball",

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
        "stat": "magical_power",
        "multiplier": 1.2
      }
    }
  ]
}
```

---

# 22. Ability Effect Types

The content system should support generic effects.

Initial types:

```text
damage
heal
restore_resource
apply_status
remove_status
modify_stat
teleport
summon
move
stun
silence
shield
taunt
drain
steal
transform
trigger_ability
```

---

# 23. Ability Conditions

Abilities may have conditions.

Example:

```json
{
  "conditions": [
    {
      "type": "target_status",
      "status": "burning",
      "required": true
    }
  ]
}
```

This enables combo mechanics.

---

# 24. Ability Scaling

Abilities should support multiple scaling sources.

Example:

```json
{
  "scaling": [
    {
      "source": "intelligence",
      "multiplier": 1.0
    },
    {
      "source": "magical_power",
      "multiplier": 0.5
    }
  ]
}
```

---

# 25. Status Effect Definition

Example:

```json
{
  "id": "burning",
  "name": "Burning",

  "duration": 10,

  "stacking": "STACK",

  "maxStacks": 5,

  "tickInterval": 2,

  "effects": [
    {
      "type": "damage",
      "damageType": "fire",
      "value": 5
    }
  ]
}
```

---

# 26. Item Definition

Items should be highly flexible.

```json
{
  "id": "iron_sword",
  "name": "Iron Sword",

  "category": "weapon",

  "rarity": "common",

  "weight": 2.5,

  "equipment": {
    "slot": "main_hand"
  },

  "modifiers": [
    {
      "stat": "physical_power",
      "value": 10
    }
  ]
}
```

---

# 27. Item Categories

Initial categories:

```text
weapon
armor
accessory
consumable
material
quest_item
tool
currency
book
key
container
miscellaneous
```

---

# 28. Equipment Definition

Equipment can specify:

```text
Slot
Requirements
Stat modifiers
Abilities
Resistances
Set bonuses
Durability
Weight
```

Example:

```json
{
  "id": "apprentice_robe",

  "equipment": {
    "slot": "body"
  },

  "requirements": [
    {
      "type": "power_system",
      "value": "magic"
    }
  ],

  "modifiers": [
    {
      "stat": "magic_defense",
      "value": 15
    }
  ]
}
```

---

# 29. Equipment Sets

Example:

```json
{
  "id": "apprentice_mage_set",

  "pieces": [
    "apprentice_hat",
    "apprentice_robe",
    "apprentice_boots"
  ],

  "bonuses": [
    {
      "pieces": 2,
      "effect": {
        "type": "stat_modifier",
        "stat": "max_mana",
        "value": 50
      }
    }
  ]
}
```

---

# 30. Consumable Definition

Example:

```json
{
  "id": "minor_health_potion",
  "category": "consumable",

  "use": {
    "effects": [
      {
        "type": "heal",
        "value": 50
      }
    ]
  }
}
```

---

# 31. Enemy Definition

Enemies use many of the same systems as characters.

Example:

```json
{
  "id": "slime",
  "name": "Slime",

  "levelRange": {
    "min": 1,
    "max": 3
  },

  "attributes": {
    "constitution": 12,
    "strength": 5
  },

  "abilities": [
    "slime_attack"
  ],

  "lootTable": "slime_basic"
}
```

---

# 32. Enemy AI Definition

AI should be data-driven.

Example:

```json
{
  "ai": {
    "behavior": "aggressive",

    "priorities": [
      "nearest_enemy",
      "lowest_hp"
    ],

    "fleeAtHpPercent": 10
  }
}
```

---

# 33. Boss Definition

Bosses can extend normal enemy definitions.

```json
{
  "id": "ancient_dragon",

  "tags": [
    "boss",
    "dragon",
    "legendary"
  ],

  "phases": [
    "phase_one",
    "phase_two",
    "phase_three"
  ]
}
```

---

# 34. Boss Phases

Example:

```json
{
  "id": "phase_two",

  "trigger": {
    "type": "hp_percent",
    "value": 60
  },

  "addAbilities": [
    "dragon_breath"
  ],

  "removeAbilities": [
    "tail_swipe"
  ]
}
```

---

# 35. Loot Table Definition

Loot tables define possible rewards.

```json
{
  "id": "slime_basic",

  "entries": [
    {
      "item": "slime_core",
      "chance": 0.50,
      "quantity": {
        "min": 1,
        "max": 2
      }
    },
    {
      "item": "slime_gel",
      "chance": 0.80,
      "quantity": {
        "min": 1,
        "max": 5
      }
    }
  ]
}
```

---

# 36. Quest Definition

Example:

```json
{
  "id": "slime_problem",

  "name": "A Slime Problem",

  "giver": "guild_master",

  "objectives": [
    {
      "type": "kill",
      "target": "slime",
      "amount": 5
    }
  ],

  "rewards": {
    "experience": 250,
    "currency": 50,
    "items": [
      "minor_health_potion"
    ]
  }
}
```

---

# 37. Quest Prerequisites

Quests may require:

```text
Level
Race
Class
Quest completion
Item
Skill
Reputation
Relationship
Location
Achievement
World state
```

Example:

```json
{
  "requirements": [
    {
      "type": "quest_completed",
      "quest": "first_adventure"
    }
  ]
}
```

---

# 38. Quest Objective Types

Supported definitions:

```text
kill
collect
deliver
talk
visit
craft
equip
use
survive
escort
discover
reach_level
learn_skill
defeat_boss
trigger_event
```

---

# 39. NPC Definition

Example:

```json
{
  "id": "guild_master",

  "name": "Guild Master Aria",

  "race": "human",

  "faction": "adventurers_guild",

  "location": "adventurers_guild",

  "dialogue": [
    "guild_master_intro"
  ],

  "services": [
    "quest_board"
  ]
}
```

---

# 40. NPC Schedules

NPC schedules should eventually be content definitions.

Example:

```json
{
  "schedule": [
    {
      "time": "06:00",
      "location": "guild_hall"
    },
    {
      "time": "12:00",
      "location": "guild_square"
    },
    {
      "time": "20:00",
      "location": "guild_quarters"
    }
  ]
}
```

---

# 41. Dialogue Definition

Dialogue is represented as nodes.

```json
{
  "id": "guild_master_intro",

  "startNode": "greeting",

  "nodes": {
    "greeting": {
      "speaker": "guild_master",
      "text": "Welcome, adventurer.",

      "choices": [
        {
          "id": "ask_quests",
          "text": "Do you have any work?"
        }
      ]
    }
  }
}
```

---

# 42. Dialogue Choice

Choices may contain conditions.

```json
{
  "id": "ask_about_magic",

  "text": "Tell me about magic.",

  "conditions": [
    {
      "type": "skill_level",
      "skill": "mana_control",
      "operator": ">=",
      "value": 5
    }
  ],

  "next": "magic_explanation"
}
```

---

# 43. Dialogue Effects

Example:

```json
{
  "effects": [
    {
      "type": "start_quest",
      "quest": "slime_problem"
    }
  ]
}
```

Dialogue can therefore become an important gameplay system rather than merely displaying text.

---

# 44. Faction Definition

Example:

```json
{
  "id": "adventurers_guild",

  "name": "Adventurers Guild",

  "reputationRanks": [
    {
      "id": "hostile",
      "minimum": -1000
    },
    {
      "id": "neutral",
      "minimum": 0
    },
    {
      "id": "friendly",
      "minimum": 250
    },
    {
      "id": "honored",
      "minimum": 500
    }
  ]
}
```

---

# 45. Relationship Definition

NPC relationships can define thresholds.

Example:

```json
{
  "id": "friend",

  "requirements": [
    {
      "type": "trust",
      "operator": ">=",
      "value": 50
    }
  ]
}
```

---

# 46. Location Definition

Locations should contain:

```text
Identity
Region
Connections
NPCs
Encounters
Services
Quests
Environment
Travel rules
```

Example:

```json
{
  "id": "starter_village",

  "name": "Starter Village",

  "region": "green_fields",

  "connections": [
    "forest_entrance",
    "capital_road"
  ],

  "services": [
    "inn",
    "shop",
    "adventurers_guild"
  ]
}
```

---

# 47. Region Definition

Regions group locations.

```json
{
  "id": "green_fields",

  "name": "Green Fields",

  "locations": [
    "starter_village",
    "forest_entrance",
    "old_ruins"
  ],

  "environment": {
    "biome": "grassland"
  }
}
```

---

# 48. World Event Definition

Example:

```json
{
  "id": "dragon_attack",

  "name": "Dragon Attack",

  "type": "WORLD_EVENT",

  "trigger": {
    "type": "scheduled"
  },

  "effects": [
    {
      "type": "spawn_enemy",
      "enemy": "ancient_dragon"
    }
  ]
}
```

---

# 49. Event Chains

World events can trigger additional events.

```text
Dragon Attack
      ↓
Village Destroyed
      ↓
Refugees Spawn
      ↓
Faction Response
      ↓
New Quests
      ↓
Regional Economy Changes
```

This should be represented as linked content rather than hardcoded behavior.

---

# 50. Achievement Definition

Example:

```json
{
  "id": "slime_hunter",

  "name": "Slime Hunter",

  "description": "Defeat 100 slimes.",

  "requirements": [
    {
      "type": "kill_count",
      "target": "slime",
      "amount": 100
    }
  ],

  "rewards": {
    "title": "Slime Hunter"
  }
}
```

---

# 51. Title Definition

Titles may provide:

```text
Display text
Stat modifiers
Social effects
Requirements
Unlock conditions
```

Example:

```json
{
  "id": "slime_hunter",

  "name": "Slime Hunter",

  "modifiers": [
    {
      "stat": "slime_damage",
      "value": 0.05
    }
  ]
}
```

---

# 52. Requirement System

Requirements should be universal.

Rather than creating separate logic for:

```text
Quest requirements
Evolution requirements
Class requirements
Item requirements
Dialogue requirements
Achievement requirements
```

use one requirement framework.

Example:

```ts
interface Requirement {
  type: RequirementType;
  operator?: ComparisonOperator;
  value?: unknown;
}
```

---

# 53. Requirement Types

Initial types:

```text
level
attribute
stat
skill_level
class
race
power_system
ability
item
item_count
quest_completed
quest_active
achievement
title
reputation
relationship
location
world_state
event_completed
time
season
```

---

# 54. Requirement Groups

Requirements can be:

```text
AND
OR
NOT
```

Example:

```json
{
  "type": "AND",
  "conditions": [
    {
      "type": "level",
      "operator": ">=",
      "value": 20
    },
    {
      "type": "OR",
      "conditions": [
        {
          "type": "skill_level",
          "skill": "swordsmanship",
          "operator": ">=",
          "value": 50
        },
        {
          "type": "skill_level",
          "skill": "axe_mastery",
          "operator": ">=",
          "value": 50
        }
      ]
    }
  ]
}
```

---

# 55. Effect System

Requirements answer:

> Can this happen?

Effects answer:

> What happens?

Universal effects should include:

```text
give_item
remove_item
give_currency
remove_currency
give_xp
give_skill_xp
modify_attribute
modify_stat
apply_status
remove_status
unlock_ability
unlock_skill
change_race
change_class
change_reputation
change_relationship
start_quest
complete_quest
trigger_event
teleport
spawn_entity
```

---

# 56. Content Composition

Definitions should be composable.

Example:

```text
Fireball
 ├── Ability
 ├── Magic
 ├── Fire
 ├── Damage Effect
 └── Burning Status
```

Instead of creating one giant hardcoded Fireball implementation.

---

# 57. Tags

Tags allow systems to query content.

Example:

```json
{
  "tags": [
    "magic",
    "fire",
    "projectile",
    "offensive"
  ]
}
```

Tags can be used by:

```text
Quests
Achievements
AI
Loot
Requirements
Abilities
Equipment
World events
```

---

# 58. Content References

Definitions should reference other definitions by ID.

Good:

```json
{
  "ability": "fireball"
}
```

Avoid duplicating the entire Fireball definition inside another object.

This prevents data divergence.

---

# 59. Content Validation

All content should be validated before entering the game.

Validation should detect:

```text
Missing IDs
Duplicate IDs
Invalid references
Circular references
Invalid requirements
Invalid effect types
Missing localization
Invalid formulas
Invalid equipment slots
Invalid quest objectives
```

---

# 60. Content Loading

Recommended loading pipeline:

```text
Content Files
      ↓
Schema Validation
      ↓
Reference Validation
      ↓
Game Rule Validation
      ↓
Build / Import
      ↓
Content Registry
      ↓
Game Services
```

---

# 61. Content Registry

The backend should maintain a registry.

Conceptually:

```ts
interface ContentRegistry {
  races: Map<string, RaceDefinition>;
  classes: Map<string, ClassDefinition>;
  skills: Map<string, SkillDefinition>;
  abilities: Map<string, AbilityDefinition>;
  items: Map<string, ItemDefinition>;
  quests: Map<string, QuestDefinition>;
  npcs: Map<string, NPCDefinition>;
  locations: Map<string, LocationDefinition>;
}
```

---

# 62. Content File Organization

Recommended structure:

```text
content/
│
├── attributes/
│
├── races/
│   ├── humans/
│   ├── elves/
│   ├── dwarves/
│   └── fairies/
│
├── classes/
│
├── power-systems/
│
├── skills/
│
├── abilities/
│
├── items/
│   ├── weapons/
│   ├── armor/
│   ├── consumables/
│   └── materials/
│
├── enemies/
│
├── npcs/
│
├── factions/
│
├── quests/
│
├── dialogue/
│
├── locations/
│
├── regions/
│
├── world-events/
│
├── achievements/
│
├── titles/
│
├── status-effects/
│
└── loot-tables/
```

---

# 63. Example Content Package

A race package might look like:

```text
content/races/fairies/

fairy.json
lesser_fairy.json
high_fairy.json
fairy_traits.json
fairy_evolutions.json
```

An item package:

```text
content/items/weapons/

iron_sword.json
steel_sword.json
flame_sword.json
```

---

# 64. TypeScript Type Definitions

The backend should define shared TypeScript interfaces.

Example:

```ts
export interface RaceDefinition extends GameDefinition {
  baseAttributes: Record<string, number>;
  traits: string[];
  resistances?: Record<string, number>;
  evolutionPaths?: string[];
}
```

---

# 65. JSON vs TypeScript

Use JSON or YAML for **content**.

Use TypeScript for **game logic**.

Recommended:

```text
JSON/YAML
    ↓
Content Definitions
    ↓
TypeScript Validation
    ↓
Game Systems
```

This makes content easier to edit without modifying backend code.

---

# 66. Content Authoring Philosophy

A content creator should be able to create:

```text
New Race
New Class
New Ability
New Item
New Enemy
New Quest
New NPC
New Location
```

without modifying:

```text
CombatService.ts
CharacterService.ts
QuestService.ts
InventoryService.ts
```

If adding a normal Fire spell requires changing combat code, the content architecture is too rigid.

---

# 67. Example: Creating a New Spell

A content author should be able to create:

```json
{
  "id": "ice_lance",

  "name": "Ice Lance",

  "type": "ACTIVE",

  "powerSystem": "magic",

  "cost": {
    "resource": "mana",
    "amount": 20
  },

  "effects": [
    {
      "type": "damage",
      "damageType": "ice",
      "base": 45,
      "scaling": {
        "source": "magical_power",
        "multiplier": 1.1
      }
    },
    {
      "type": "apply_status",
      "status": "chilled",
      "chance": 0.35
    }
  ]
}
```

No new combat implementation should be necessary.

---

# 68. Example: Creating a New Race

A content author could define:

```json
{
  "id": "fairy",

  "name": "Fairy",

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

# 69. Example: Creating a New Quest

```json
{
  "id": "forest_gathering",

  "name": "Forest Gathering",

  "objectives": [
    {
      "type": "collect",
      "item": "healing_herb",
      "amount": 10
    }
  ],

  "rewards": {
    "experience": 100,
    "currency": 25
  }
}
```

No QuestService modification should be required.

---

# 70. Content Testing

Each content definition should have automated validation.

For example:

```text
fireball.json
    ↓
Valid AbilityDefinition?
    ↓
powerSystem exists?
    ↓
mana resource exists?
    ↓
damage effect valid?
    ↓
fire damage type exists?
    ↓
SUCCESS
```

---

# 71. Balance Testing

Content should eventually support automated simulations.

Example:

```text
Simulate:
1000 Fireball casts
against:
Standard Level 10 Enemy
```

Analyze:

```text
Average damage
Critical rate
Mana efficiency
Time-to-kill
```

This will make balancing significantly easier.

---

# 72. Content IDs and Database IDs

Content IDs and database UUIDs serve different purposes.

Content ID:

```text
fireball
```

Database record:

```text
uuid: 9f8c...
```

Content IDs should remain stable and human-readable.

---

# 73. Database Synchronization

Definitions can be imported into database tables.

Example:

```text
fireball.json
      ↓
Content Loader
      ↓
AbilityDefinition
      ↓
Prisma
      ↓
PostgreSQL
```

However, immutable/static definitions may also remain file-based if appropriate.

---

# 74. Runtime Overrides

World Seed may eventually support controlled overrides.

Example:

```json
{
  "id": "fireball",
  "overrides": {
    "damageMultiplier": 0.9
  }
}
```

Useful for:

```text
Balance patches
Events
Game modes
Difficulty
Temporary world effects
```

---

# 75. Modding Potential

This architecture intentionally leaves room for modding.

A future mod could provide:

```text
mod/
├── manifest.json
├── races/
├── classes/
├── abilities/
├── items/
├── quests/
└── locations/
```

The game could validate and load the mod as another content package.

---

# 76. Content Security

Never blindly execute arbitrary code from content.

Content should describe effects:

```json
{
  "type": "damage",
  "value": 100
}
```

rather than:

```text
execute this JavaScript
```

The backend interprets known effect types.

---

# 77. Content Dependency Graph

Content references create a dependency graph.

Example:

```text
Fireball
 ├── Magic
 ├── Mana
 ├── Fire Damage
 └── Burning

Quest
 ├── Slime
 ├── Slime Core
 └── Adventurer Guild
```

The content validator should be able to detect broken references before deployment.

---

# 78. Content Build Pipeline

Recommended:

```text
Edit Content
      ↓
Run Validator
      ↓
Run Reference Checker
      ↓
Run Unit Tests
      ↓
Build Content Registry
      ↓
Run Balance Tests
      ↓
Generate Database Seed
      ↓
Deploy
```

---

# 79. Development Workflow

A content creator should be able to:

```text
1. Create definition
2. Run validation
3. Start development server
4. Load content
5. Test in game
6. Adjust values
7. Run tests
8. Commit changes
```

---

# 80. Recommended Content Tooling

Eventually create a development tool:

```text
World Seed Content Studio
```

Possible sections:

```text
Races
Classes
Skills
Abilities
Items
Enemies
NPCs
Quests
Dialogue
Locations
World Events
```

It should provide:

```text
Form Editor
JSON Preview
Validation
Reference Explorer
Dependency Graph
Balance Preview
```

---

# 81. Content Studio Example

For an Ability:

```text
┌──────────────────────────────────┐
│ Ability Editor                   │
├──────────────────────────────────┤
│ ID: fireball                     │
│ Name: Fireball                   │
│ Type: Active                     │
│ Power System: Magic              │
│                                  │
│ Cost                             │
│ Mana: 25                         │
│                                  │
│ Cooldown: 5                      │
│                                  │
│ Effects                          │
│ ┌──────────────────────────────┐ │
│ │ Damage                       │ │
│ │ Type: Fire                   │ │
│ │ Base: 50                     │ │
│ │ Scaling: Magical Power ×1.2  │ │
│ └──────────────────────────────┘ │
│                                  │
│ [Validate] [Preview] [Save]      │
└──────────────────────────────────┘
```

---

# 82. Content Documentation

Every major definition should be self-documenting.

Example:

```json
{
  "id": "fireball",
  "name": "Fireball",

  "metadata": {
    "category": "offensive_spell",
    "difficulty": "beginner"
  }
}
```

This allows tools to automatically categorize content.

---

# 83. Content Quality Rules

All production content should:

```text
[ ] Have a stable ID
[ ] Have a display name
[ ] Have a description
[ ] Pass schema validation
[ ] Pass reference validation
[ ] Have valid tags
[ ] Have valid requirements
[ ] Have valid effects
[ ] Have no broken dependencies
[ ] Have appropriate balance values
```

---

# 84. Content Lifecycle

Definitions can have states:

```text
DRAFT
TESTING
RELEASED
DEPRECATED
REMOVED
```

Example:

```json
{
  "id": "fireball",
  "status": "RELEASED"
}
```

---

# 85. Deprecation

Never immediately delete content that existing characters may reference.

Instead:

```text
RELEASED
   ↓
DEPRECATED
   ↓
DISABLED
```

Existing instances should remain valid.

---

# 86. Content Ownership

Content should be organized by logical ownership.

Example:

```text
Core Game
Expansion
Event
Mod
Community
```

Metadata:

```json
{
  "source": "core",
  "pack": "base_game"
}
```

---

# 87. Example Complete Content Relationship

A single playable ability might connect:

```text
Character
   │
   ├── Class: Mage
   │
   ├── Skill: Fire Magic
   │
   ├── Power System: Magic
   │
   └── Ability: Fireball
              │
              ├── Mana
              ├── Fire Damage
              └── Burning
```

A quest might connect:

```text
NPC
 │
 └── Dialogue
       │
       └── Quest
             │
             ├── Enemy
             ├── Item
             ├── Location
             └── Reward
```

This interconnected structure is intentional.

---

# 88. World Seed Content Philosophy

The content system should make it possible to express:

> "What exists?"

without requiring developers to manually define:

> "How does the engine work?"

For example, adding a new species should primarily mean creating data.

Adding:

```text
Fairy
High Fairy
Pixie
Demon
Angel
Dragonkin
```

should not require rewriting the character engine.

Likewise, adding:

```text
Magic
Qi
Chakra
Cursed Energy
Hamon
```

should not require creating separate combat engines.

---

# 89. Ultimate Data Model

The long-term content architecture is:

```text
                    WORLD SEED
                        │
             ┌──────────┴──────────┐
             │                     │
         DEFINITIONS            INSTANCES
             │                     │
     ┌───────┼────────┐            │
     │       │        │            │
   Race    Class    Ability      Character
     │       │        │            │
     └───────┼────────┘            │
             │                     │
          RULES ENGINE             │
             │                     │
             └──────────┬──────────┘
                        │
                   GAME STATE
                        │
                   WORLD EVENTS
                        │
                 PLAYER EXPERIENCE
```

---

# 90. Definition of Done

The Game Data & Content system is structurally complete when:

```text
[ ] Content IDs are standardized
[ ] Base definition format exists
[ ] Race definitions exist
[ ] Race evolution definitions exist
[ ] Class definitions exist
[ ] Class evolution definitions exist
[ ] Power systems exist
[ ] Attribute definitions exist
[ ] Stat definitions exist
[ ] Skill definitions exist
[ ] Ability definitions exist
[ ] Status definitions exist
[ ] Item definitions exist
[ ] Equipment definitions exist
[ ] Consumable definitions exist
[ ] Enemy definitions exist
[ ] Boss definitions exist
[ ] Loot tables exist
[ ] Quest definitions exist
[ ] NPC definitions exist
[ ] Dialogue definitions exist
[ ] Faction definitions exist
[ ] Relationship definitions exist
[ ] Location definitions exist
[ ] Region definitions exist
[ ] World event definitions exist
[ ] Achievement definitions exist
[ ] Title definitions exist
[ ] Requirement system exists
[ ] Effect system exists
[ ] Content validation exists
[ ] Reference validation exists
[ ] Content loading exists
[ ] Content registry exists
[ ] Content versioning exists
[ ] Content testing exists
```

---

# 91. Final Principle

World Seed's content architecture should follow this rule:

> **Code creates the rules of the universe. Data populates the universe.**

The engine should know **how** a race evolves.

The content should define **which races can evolve, into what, and under which conditions**.

The engine should know **how damage works**.

The content should define **which abilities deal damage and how they scale**.

The engine should know **how quests track objectives**.

The content should define **what the objectives actually are**.

This separation is what allows World Seed to grow from a small RPG prototype into a large, interconnected world without turning the backend into a collection of hardcoded exceptions.
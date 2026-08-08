# World Seed

## Frontend Design Specification — Character Progression + Skills + Abilities

**Version:** 0.7.0  
**Status:** Design Draft  
**Scope:** Character Progression, Attributes, Skills, Abilities, Classes, Evolution, Titles, and Power Systems  
**Last Updated:** August 7, 2026

---

# 459. Character Progression Philosophy

World Seed should not treat character progression as simply:

```text
Level Up
    ↓
+ Stats
    ↓
New Skill
```

Instead, progression should represent the character **becoming something different**.

A character can grow through:

```text
Experience
Attributes
Skills
Abilities
Classes
Power Systems
Titles
Achievements
Racial Evolution
Class Evolution
Spiritual Development
Equipment
Relationships
World Discoveries
```

The system should allow two characters of the same race and level to be radically different.

---

# 460. Core Progression Model

```text
                         CHARACTER
                             │
             ┌───────────────┼────────────────┐
             │               │                │
             ▼               ▼                ▼
          LEVEL          ATTRIBUTES        SPECIES
             │               │                │
             ▼               ▼                ▼
          SKILLS          ABILITIES        EVOLUTION
             │               │                │
             └───────────────┼────────────────┘
                             ▼
                       POWER SYSTEMS
                             │
                             ▼
                         CLASSES
                             │
                             ▼
                           TITLES
                             │
                             ▼
                        ACHIEVEMENTS
```

These systems should interact without being completely dependent on one another.

---

# 461. Character Progression Screen

The primary screen should provide a high-level overview.

```text
┌──────────────────────────────────────────────────────────────┐
│ CHARACTER                                                    │
├──────────────────────────────────────────────────────────────┤
│                                                              │
│                 CHARACTER PORTRAIT                           │
│                                                              │
│                 Sébätin                                      │
│                 Human                                       │
│                 Level 24                                     │
│                                                              │
│                 Warrior / Qi User                            │
│                                                              │
│ XP     ███████████████░░░  18,420 / 25,000                  │
│                                                              │
├──────────────────────────────────────────────────────────────┤
│ ATTRIBUTES                                                   │
│                                                              │
│ STR  24     DEX  18     CON  22                             │
│ INT  14     WIS  17     CHA  11                             │
│                                                              │
├──────────────────────────────────────────────────────────────┤
│ PROGRESSION                                                  │
│                                                              │
│ Skills        Abilities       Classes       Evolution        │
│ Titles        Achievements    Power Systems                   │
│                                                              │
└──────────────────────────────────────────────────────────────┘
```

---

# 462. Character Progression Navigation

The Character interface should be divided into logical sections.

```text
CHARACTER
│
├── Overview
├── Attributes
├── Skills
├── Abilities
├── Classes
├── Power Systems
├── Evolution
├── Titles
├── Achievements
├── Statistics
└── History
```

This prevents the main Character screen from becoming overloaded.

---

# 463. SCR-017 — Character Overview

The Overview screen should summarize the character.

Display:

```text
Name
Race
Level
Experience
Current Class
Secondary Classes
Power Systems
Titles
Primary Attributes
Combat Rating
Current HP
Current MP / Energy
```

Optional:

```text
Alignment
Faction
Reputation
Status
Location
Party
```

---

# 464. Level System

Levels represent general character development.

```text
Level 1
   ↓
Level 2
   ↓
Level 3
   ↓
...
```

However, level should **not** determine every aspect of character power.

A high-level character may lack mastery in a specific skill.

A lower-level character may possess an extremely specialized ability.

---

# 465. Experience

The UI should display:

```text
LEVEL 24

18,420 / 25,000 XP

███████████████░░░░░
```

Experience may come from:

```text
Combat
Quests
Exploration
Crafting
Training
Discovery
Social Events
Achievements
Special Events
```

The source of XP should be controlled by the progression system.

---

# 466. Level-Up Presentation

When a character levels:

```text
┌────────────────────────────────────┐
│          LEVEL UP!                 │
│                                    │
│             24 → 25                │
│                                    │
│       New Skill Points: +3         │
│       Attribute Points: +5         │
│                                    │
│             [Continue]             │
└────────────────────────────────────┘
```

The player should not necessarily be forced to spend points immediately.

---

# 467. Attribute System

World Seed should support a flexible attribute system.

Base attributes might include:

```text
Strength
Dexterity
Constitution
Intelligence
Wisdom
Charisma
```

But the architecture should allow additional attributes.

Potential advanced attributes:

```text
Luck
Perception
Willpower
Spirit
Vitality
Soul
Mana
Qi
```

---

# 468. Attribute Categories

Attributes can be grouped.

```text
Physical
├── Strength
├── Dexterity
└── Constitution

Mental
├── Intelligence
├── Wisdom
└── Perception

Social
└── Charisma

Spiritual
├── Willpower
├── Spirit
└── Soul
```

The exact categories can evolve with the game.

---

# 469. Attribute UI

```text
ATTRIBUTES

Physical
────────────────────────

Strength       24
████████████░░

Dexterity      18
█████████░░░░░

Constitution   22
███████████░░

Mental
────────────────────────

Intelligence   14
███████░░░░░░░

Wisdom         17
████████░░░░░
```

---

# 470. Attribute Details

Selecting an attribute opens detailed information.

Example:

```text
STRENGTH

Current Value:
24

Base:
20

Equipment:
+2

Titles:
+1

Temporary:
+1

Effects:
• Physical Damage
• Carry Capacity
• Strength Checks
```

This makes stat calculations understandable.

---

# 471. Derived Statistics

Attributes should contribute to derived statistics.

Example:

```text
Strength
   ↓
Physical Damage
Carry Capacity
Grappling Power
```

```text
Dexterity
   ↓
Attack Speed
Accuracy
Evasion
```

The UI should show the relationship when useful.

---

# 472. Stat Breakdown

Example:

```text
ATTACK POWER

Base                  30
Strength               +12
Weapon                 +18
Skill                  +7
Title                   +2
────────────────────────
Total                  69
```

This is especially useful for debugging and advanced players.

---

# 473. Attribute Points

Players may receive points.

```text
Available Attribute Points: 5
```

Selecting:

```text
STR     [-] 24 [+]
DEX     [-] 18 [+]
CON     [-] 22 [+]
```

The UI should preview the result before confirmation.

---

# 474. Attribute Allocation Preview

```text
Strength

Current:
24

After Allocation:
27

Physical Damage:
+6

Carry Capacity:
+12

[Confirm]
```

---

# 475. Attribute Respec

The frontend should support respecialization if the game allows it.

```text
RESET ATTRIBUTES

This will refund:

5 Attribute Points

[Cancel]
[Confirm]
```

Respec rules belong to the game system.

---

# 476. Skills vs Abilities

World Seed should distinguish:

### Skills

Things a character has learned or developed proficiency in.

Examples:

```text
Swordsmanship
Alchemy
Cooking
Stealth
Mining
Tracking
Persuasion
Mana Control
Qi Control
```

### Abilities

Specific powers or actions.

Examples:

```text
Fireball
Dash
Iron Body
Appraisal
Teleportation
Regeneration
```

A skill can improve how effectively an ability is used.

---

# 477. Skill Categories

Potential categories:

```text
Combat
Magic
Crafting
Gathering
Survival
Social
Knowledge
Movement
Stealth
Profession
Power System
```

---

# 478. SCR-018 — Skills Screen

```text
┌──────────────────────────────────────────────────────────────┐
│ SKILLS                                                       │
├──────────────────────────────────────────────────────────────┤
│ Search [________________]                                    │
│                                                              │
│ [All] [Combat] [Magic] [Crafting] [Social] [Survival]       │
│                                                              │
│ Swordsmanship       Lv. 18   █████████████░░                 │
│ Qi Control          Lv. 12   █████████░░░░░                 │
│ Tracking            Lv.  8   ██████░░░░░░░                 │
│ Cooking             Lv.  5   ████░░░░░░░░░                 │
│                                                              │
└──────────────────────────────────────────────────────────────┘
```

---

# 479. Skill Proficiency

Skills should support levels.

Example:

```text
Swordsmanship
Level 18

██████████████░░░░

2,430 / 3,000 Proficiency
```

Skill level does not necessarily have to equal character level.

---

# 480. Skill Mastery

Skills can have mastery tiers.

```text
Novice
 ↓
Apprentice
 ↓
Adept
 ↓
Expert
 ↓
Master
 ↓
Grandmaster
 ↓
Transcendent
```

These are examples and should remain configurable.

---

# 481. Skill Mastery UI

```text
SWORDSMANSHIP

Level 18
Expert

Progress
██████████████░░░

Next Rank:
Master

Requirements:
✓ Skill Level 20
✓ 100 Swordsmanship actions
✗ Complete Sword Trial
```

---

# 482. Skill Discovery

Some skills should not begin visible.

Example:

```text
??? Skill
```

After performing a relevant action:

```text
NEW SKILL DISCOVERED

Swordsmanship

You have begun to understand
the fundamentals of sword combat.
```

This supports discovery-based progression.

---

# 483. Hidden Skills

Hidden skills may appear as:

```text
Locked
```

or:

```text
Unknown
```

depending on design.

Example:

```text
??? 
"Something about your breathing has changed."
```

---

# 484. Skill Development

Skills can improve through use.

Example:

```text
Player repeatedly uses sword attacks
        ↓
Swordsmanship proficiency increases
        ↓
Skill level increases
        ↓
New abilities become available
```

---

# 485. Skill-Based Unlocks

Example:

```text
Swordsmanship Lv. 10
        ↓
Unlock:
Heavy Slash

Swordsmanship Lv. 20
        ↓
Unlock:
Sword Aura
```

---

# 486. Ability System

Abilities represent concrete actions or powers.

Categories:

```text
Active
Passive
Reaction
Toggle
Ultimate
Transformation
Utility
Movement
Defensive
Offensive
Support
```

---

# 487. SCR-019 — Abilities Screen

```text
┌──────────────────────────────────────────────────────────────┐
│ ABILITIES                                                    │
├──────────────────────────────────────────────────────────────┤
│ [Active] [Passive] [Utility] [Ultimate] [All]              │
│                                                              │
│ ACTIVE                                                       │
│                                                              │
│ [Fireball]       [Dash]         [Iron Body]                 │
│    Lv. 4           Lv. 7           Lv. 2                    │
│                                                              │
│ PASSIVE                                                      │
│                                                              │
│ [Mana Sense]     [Pain Resist]   [Enhanced Vision]          │
│                                                              │
└──────────────────────────────────────────────────────────────┘
```

---

# 488. Ability Card

```text
┌───────────────────────────┐
│ 🔥                         │
│ FIREBALL                   │
│                           │
│ Active                    │
│ Level 4                   │
│                           │
│ Mana: 18                  │
│ Cooldown: 3s              │
│                           │
│ [View Details]            │
└───────────────────────────┘
```

---

# 489. Ability Details

Selecting an ability:

```text
FIREBALL

Type:
Active Spell

Level:
4

Cost:
18 Mana

Cooldown:
3 seconds

Range:
20m

Effect:
Launches a concentrated sphere
of magical fire.

Scaling:
Intelligence
Magic Power
Fire Affinity
```

---

# 490. Ability Scaling

Abilities should communicate what affects them.

Example:

```text
Damage

Base              40
Intelligence      +18
Fire Affinity     +12
Magic Skill       +10
──────────────────────
Total             80
```

---

# 491. Ability Requirements

```text
TELEPORTATION

Requirements:

✓ Mage Class
✓ Spatial Magic Lv. 12
✓ Intelligence 25

✗ Spatial Core
```

Locked abilities should clearly explain why they are locked.

---

# 492. Ability Acquisition

Abilities can be acquired through:

```text
Level
Skill Mastery
Class
Race
Evolution
Training
Items
Books
Teachers
Quests
Achievements
Exploration
World Events
Discovery
```

---

# 493. Ability Sources

The ability detail screen should optionally identify its origin.

```text
Source:

Class:
Mage

Skill:
Spatial Magic

Acquired:
Level 18
```

Or:

```text
Source:
Ancient Tome

Discovered:
Ruins of Aster
```

---

# 494. Active Ability Bar

The game should eventually have an action bar.

```text
┌────────────────────────────────────────────────────┐
│ [1] Fireball [2] Dash [3] Heal [4] Sword Aura     │
│ [5] Appraisal [6] Potion                          │
└────────────────────────────────────────────────────┘
```

Controller support should eventually be considered.

---

# 495. Ability Loadouts

Players should be able to create loadouts.

```text
LOADOUT

[Combat]
Fireball
Dash
Barrier
Heal

[Exploration]
Appraisal
Teleport
Mana Sense
Stealth
```

This allows different builds without replacing the entire ability collection.

---

# 496. Ability Slots

The player may have:

```text
Active Slots
Passive Slots
Ultimate Slot
Reaction Slots
```

The number of slots can depend on progression.

---

# 497. Passive Abilities

Passive abilities should be visually differentiated.

Example:

```text
PASSIVE

Iron Constitution

Effect:
Reduces physical damage taken by 5%.

Always Active
```

---

# 498. Toggle Abilities

Example:

```text
MANA SENSE

[ON]

Mana detection is currently active.

Mana Drain:
2 / minute
```

Toggle abilities should communicate their current state.

---

# 499. Reaction Abilities

Reaction abilities trigger automatically.

Example:

```text
AUTO-BARRIER

Triggers when:

HP < 20%

Cooldown:
60 seconds
```

---

# 500. Ultimate Abilities

Ultimate abilities can receive a larger presentation.

```text
╔══════════════════════════════╗
║        WORLD BREAKER         ║
║                              ║
║        ULTIMATE ABILITY      ║
║                              ║
║        Charge: 100%          ║
╚══════════════════════════════╝
```

---

# 501. Ability Evolution

Abilities can evolve.

Example:

```text
Fireball
   ↓
Greater Fireball
   ↓
Inferno
   ↓
Hellfire
   ↓
World Flame
```

The evolution path does not necessarily need to be linear.

---

# 502. Ability Evolution UI

```text
FIREBALL

             Fireball
                │
        ┌───────┴────────┐
        ▼                ▼
 Greater Fireball    Flame Lance
        │
        ▼
      Inferno
        │
        ▼
    World Flame
```

Locked branches should remain visible if desired.

---

# 503. Ability Fusion

World Seed can eventually support ability combinations.

Example:

```text
Fireball + Wind Magic
        ↓
Flame Tornado
```

Or:

```text
Swordsmanship
+
Qi Control
        ↓
Qi Blade
```

This is particularly useful for hybrid characters.

---

# 504. Ability Creation

Advanced characters may eventually create custom abilities.

Example:

```text
ABILITY CREATION

Name:
Qi-Blade: Crimson Edge

Base:
Sword Slash

Modifiers:
+ Qi
+ Fire
+ Bleeding

Cost:
35 Qi

[Create]
```

This should be a later advanced system rather than required for the initial implementation.

---

# 505. Power Systems

World Seed's defining feature should be the ability to support multiple power systems.

Examples:

```text
Mana
Magic
Qi
Chi
Chakra
Cursed Energy
Hamon
Breathing
Spiritual Energy
Divine Power
Psychic Energy
Soul Power
```

These should be treated as configurable systems rather than hard-coded character classes.

---

# 506. Power System Screen

```text
POWER SYSTEMS

Mana
████████████████░░

Qi
██████████░░░░░░░░

Spiritual Energy
████░░░░░░░░░░░░░░

Status:

Mana — Active
Qi — Developing
Spiritual Energy — Dormant
```

A character may possess multiple systems.

---

# 507. Power System Development

Example:

```text
Qi

Stage:
Awakened

Progress:
██████████░░░░

Next Stage:
Foundation

Requirements:
✓ Qi Control Lv. 10
✓ Body Conditioning Lv. 8
✗ Meridian Awakening
```

---

# 508. Power System Compatibility

Different power systems may interact.

Example:

```text
Mana + Qi
    ↓
Arcane Qi
```

Or:

```text
Cursed Energy + Divine Power
    ↓
Conflict
```

The frontend should communicate compatibility or conflicts where the game system exposes them.

---

# 509. Power System Mastery

```text
MANA
Mastery: 42

QI
Mastery: 18

CURSED ENERGY
Mastery: 3
```

These values should be separate from general character level.

---

# 510. Class System

Classes should represent a character's current specialization or developmental path.

Examples:

```text
Warrior
Mage
Sorcerer
Monk
Ranger
Merchant
Alchemist
Assassin
Cleric
```

But classes can also be unusual:

```text
Hamon User
Qi Cultivator
Stand User
Breath User
Chakra Practitioner
```

---

# 511. Class Structure

```text
Character
│
├── Primary Class
├── Secondary Class
├── Subclass
└── Hidden / Special Classes
```

Not every character needs every category.

---

# 512. Class Selection

Class selection should show:

```text
CLASS

Warrior

Description:
A martial combatant specializing
in physical combat.

Requirements:
✓ Strength 15
✓ Swordsmanship 5

Benefits:
+ Warrior Skills
+ Martial Abilities
```

---

# 513. Class Evolution

Classes should evolve.

Example:

```text
Warrior
   ↓
Advanced Warrior
   ├── Swordmaster
   ├── Berserker
   └── Guardian
```

---

# 514. Class Evolution UI

```text
CLASS EVOLUTION

Current:

Warrior

Available Evolutions:

┌───────────────┐
│ Swordmaster   │
│               │
│ Requires:     │
│ Sword Lv. 20  │
└───────────────┘

┌───────────────┐
│ Berserker     │
│               │
│ Requires:     │
│ Rage Mastery  │
└───────────────┘
```

---

# 515. Multi-Classing

World Seed should support hybrid builds.

Example:

```text
Warrior
   +
Mage
   ↓
Spellblade
```

Another:

```text
Monk
   +
Qi Cultivator
   ↓
Martial Saint
```

The class system should not assume a single rigid path.

---

# 516. Class Requirements

Requirements may include:

```text
Attributes
Skills
Abilities
Race
Level
Achievements
Titles
Quests
Faction
Power System
World Events
```

---

# 517. Hidden Classes

Some classes should be discoverable.

Example:

```text
???
```

After fulfilling secret requirements:

```text
HIDDEN CLASS DISCOVERED

World Walker

You have discovered a path
that should not exist.
```

---

# 518. Race and Evolution

Race progression should be separate from class progression.

Example:

```text
Human
 ↓
Enlightened Human
 ↓
Saint
 ↓
Divine Human
```

A character could simultaneously have:

```text
Race:
Enlightened Human

Class:
Mage

Power Systems:
Mana + Qi
```

---

# 519. Evolution Screen

```text
EVOLUTION

Current Race:

Enlightened Human

Potential Evolutions:

┌────────────────────┐
│ Saint              │
│                    │
│ Requirements       │
│ ✓ Level 50         │
│ ✓ Divine Favor     │
│ ✗ Saint Trial      │
└────────────────────┘
```

---

# 520. Evolution Is Not Leveling

The frontend should clearly distinguish:

```text
Level Up
```

from:

```text
Evolution
```

Leveling:

```text
24 → 25
```

Evolution:

```text
Human → Enlightened Human
```

Evolution should feel like a major transformation.

---

# 521. Evolution Confirmation

```text
┌──────────────────────────────────────┐
│         EVOLUTION AVAILABLE          │
│                                      │
│              HUMAN                   │
│                 ↓                    │
│        ENLIGHTENED HUMAN             │
│                                      │
│ Major changes will occur.            │
│                                      │
│ [View Changes]                       │
│ [Cancel]                             │
│ [Evolve]                             │
└──────────────────────────────────────┘
```

---

# 522. Evolution Preview

```text
ENLIGHTENED HUMAN

Changes:

+ Increased Mana Capacity
+ New Skill Slots
+ Enlightened Perception
+ New Evolution Paths

Potential Changes:

? Soul Structure
? Divine Compatibility
? Class Compatibility
```

---

# 523. Titles

Titles represent accomplishments, identities, or world recognition.

Examples:

```text
Slayer of the Forest Beast
First Explorer
Arcane Prodigy
Friend of Silverleaf
World Walker
Dragon Slayer
Saint
```

---

# 524. Title UI

```text
TITLES

Equipped:
[Dragon Slayer]

Available:

[First Explorer]
[Friend of Silverleaf]
[Forest Guardian]
[Arcane Prodigy]
```

---

# 525. Title Effects

Titles can provide:

```text
Stat Bonuses
Skill Bonuses
NPC Reactions
Dialogue
Reputation
Access
Visual Effects
```

Example:

```text
Dragon Slayer

Effect:
+5% damage against dragons

Social:
Dragon-related NPCs recognize you.
```

---

# 526. Title Display

Players may choose whether their title appears.

```text
Sébätin
Dragon Slayer
```

or:

```text
Sébätin
```

---

# 527. Achievements

Achievements track major accomplishments.

```text
ACHIEVEMENTS

Exploration
├── First Step
├── World Traveler
└── Beyond the Horizon

Combat
├── First Blood
├── Monster Hunter
└── Dragon Slayer

Progression
├── Awakening
├── Evolution
└── Transcendence
```

---

# 528. Achievement Rewards

Achievements may grant:

```text
Title
Ability
Skill
Item
Currency
Stat Bonus
Lore
Dialogue
Evolution Requirement
```

---

# 529. Character History

A Character History screen can document important progression.

```text
CHARACTER HISTORY

Level 1
Born

Level 4
First Skill Learned

Level 12
Awakened Mana

Level 18
Joined Silverleaf

Level 24
Defeated Forest Guardian
```

This is especially useful for World Seed's roleplaying focus.

---

# 530. Character Milestones

Important events should become milestones.

```text
MILESTONES

✓ First Ability
✓ First Class
✓ First Evolution
✓ First Legendary Item
✓ First Boss Defeated
✓ First Major Faction
□ Divine Ascension
□ Transcendence
```

---

# 531. Progression Notifications

The global notification system should support:

```text
LEVEL UP
SKILL INCREASED
NEW ABILITY
ABILITY EVOLVED
CLASS UNLOCKED
CLASS EVOLUTION AVAILABLE
NEW TITLE
NEW ACHIEVEMENT
EVOLUTION AVAILABLE
POWER SYSTEM AWAKENED
```

---

# 532. Example Notification

```text
┌──────────────────────────────────┐
│ NEW ABILITY                      │
│                                  │
│ Mana Sense                       │
│                                  │
│ You can now perceive ambient     │
│ magical energy.                  │
└──────────────────────────────────┘
```

---

# 533. Progression Event Flow

```text
ACTION
  ↓
GAME EVENT
  ↓
PROGRESSION SYSTEM
  ↓
Evaluate:
  ├── XP
  ├── Skill XP
  ├── Requirements
  ├── Unlocks
  └── Evolution
  ↓
STATE UPDATE
  ↓
FRONTEND NOTIFICATION
  ↓
PLAYER UI UPDATED
```

---

# 534. Progression State

```typescript
interface CharacterProgression {
    level: number;

    experience: number;

    experienceToNextLevel: number;

    attributePoints: number;

    skillPoints: number;

    skills: CharacterSkill[];

    abilities: CharacterAbility[];

    classes: CharacterClass[];

    powerSystems: CharacterPowerSystem[];

    titles: CharacterTitle[];

    achievements: CharacterAchievement[];

    evolutions: CharacterEvolution[];
}
```

---

# 535. Character Skill

```typescript
interface CharacterSkill {
    skillId: string;

    level: number;

    experience: number;

    mastery?: string;

    discovered: boolean;
}
```

---

# 536. Character Ability

```typescript
interface CharacterAbility {
    abilityId: string;

    level: number;

    unlocked: boolean;

    equipped: boolean;

    slot?: number;

    mastery?: number;
}
```

---

# 537. Character Class

```typescript
interface CharacterClass {
    classId: string;

    level?: number;

    active: boolean;

    primary: boolean;

    unlockedAt?: string;
}
```

---

# 538. Power System

```typescript
interface CharacterPowerSystem {
    systemId: string;

    mastery: number;

    stage: string;

    awakened: boolean;

    active: boolean;
}
```

---

# 539. Evolution State

```typescript
interface CharacterEvolution {
    evolutionId: string;

    available: boolean;

    discovered: boolean;

    completed: boolean;

    requirements: EvolutionRequirement[];
}
```

---

# 540. Progression UI Architecture

```text
<CharacterProgression>
│
├── <CharacterOverview>
│
├── <AttributePanel>
│
├── <SkillPanel>
│   ├── <SkillList>
│   ├── <SkillCard>
│   └── <SkillDetails>
│
├── <AbilityPanel>
│   ├── <AbilityList>
│   ├── <AbilityCard>
│   ├── <AbilityDetails>
│   └── <AbilityLoadout>
│
├── <ClassPanel>
│   ├── <ClassList>
│   ├── <ClassDetails>
│   └── <ClassEvolution>
│
├── <PowerSystemPanel>
│
├── <EvolutionPanel>
│
├── <TitlePanel>
│
├── <AchievementPanel>
│
└── <CharacterHistory>
```

---

# 541. Character Progression Data Flow

The frontend should not calculate progression independently.

```text
GAME STATE
    ↓
CHARACTER SERVICE
    ↓
PROGRESSION STATE
    ↓
UI
```

For example:

```text
Player uses Fireball
        ↓
Combat System
        ↓
Skill Progression Event
        ↓
Magic Skill +XP
        ↓
Character State Updated
        ↓
Skills UI Refreshes
```

---

# 542. Event-Driven Progression

A future implementation should use events such as:

```typescript
type ProgressionEvent =
    | "character.level_up"
    | "skill.experience_gained"
    | "skill.level_up"
    | "ability.unlocked"
    | "ability.evolved"
    | "class.unlocked"
    | "class.evolved"
    | "power_system.awakened"
    | "title.unlocked"
    | "achievement.completed"
    | "evolution.available"
    | "character.evolved";
```

This prevents every frontend component from needing direct knowledge of every progression system.

---

# 543. Character Build

The frontend should eventually provide a build summary.

```text
BUILD

Race:
Enlightened Human

Primary Class:
Spellblade

Secondary:
Qi Practitioner

Power Systems:
Mana
Qi

Combat Style:
Magic + Sword

Primary Attributes:
INT
DEX

Key Skills:
Swordsmanship
Arcane Magic
Qi Control
```

---

# 544. Build Comparison

Players should be able to compare potential choices.

Example:

```text
CURRENT CLASS
Spellblade

vs.

EVOLUTION
Arcane Knight

────────────────────────

Strength        +0
Dexterity       +4
Intelligence    +6
Mana            +20%
Sword Skills    +2
Magic Skills    +3
```

---

# 545. Build Synergy

The frontend can communicate synergies.

Example:

```text
SYNERGY

Qi Control + Swordsmanship

Potential Ability:
Qi Blade

Requirement:
Qi Control Lv. 10
Swordsmanship Lv. 10

Status:
✓ Available
```

This encourages experimentation.

---

# 546. Hybrid Character Support

A character could theoretically become:

```text
Race:
High Elf

Classes:
Mage
Ranger

Power Systems:
Mana
Chakra

Skills:
Archery
Elemental Magic
Chakra Control

Abilities:
Fire Arrow
Mana Sight
Shadow Step
```

The UI must therefore avoid assumptions like:

```text
One Class
One Resource
One Skill Tree
```

---

# 547. Character Complexity Management

Because World Seed can become extremely complex, the UI should reveal information progressively.

Beginner:

```text
Character
Level 10
Mage
```

Advanced:

```text
Character
Level 10
Mage
Mana Mastery 18
Arcane Affinity 12
Fire Affinity 7
Chakra Awakening 3
```

Expert:

```text
Full Build
Stat Breakdown
Skill Synergy
Ability Scaling
Power System Interactions
Evolution Requirements
```

The player should not be overwhelmed immediately.

---

# 548. Character UI Information Hierarchy

Priority:

```text
1. What am I?
2. How strong am I?
3. What can I do?
4. What am I learning?
5. What can I unlock?
6. What can I become?
7. Why can/can't I unlock it?
```

This should guide the visual hierarchy.

---

# 549. Progression Design Principle

The frontend should always answer:

> **"What did I become better at?"**

and:

> **"What can I become next?"**

These are more important than simply displaying numbers.

---

# 550. Complete Character Progression Loop

```text
                 ┌───────────────┐
                 │   CHARACTER   │
                 └───────┬───────┘
                         │
                         ▼
                    PERFORM ACTION
                         │
                         ▼
                     GAIN XP
                         │
          ┌──────────────┼──────────────┐
          ▼              ▼              ▼
       LEVEL          SKILL         MASTERY
          │              │              │
          ▼              ▼              ▼
      ATTRIBUTES      ABILITIES      UNLOCKS
          │              │              │
          └──────────────┼──────────────┘
                         ▼
                      CLASS
                         │
                         ▼
                    EVOLUTION
                         │
                         ▼
                  NEW CAPABILITIES
                         │
                         ▼
                  NEW WORLD OPTIONS
                         │
                         └───────────────►
                              LOOP
```

---

# 551. Final Frontend Requirements

The Character Progression system should ultimately support:

### Character

- Level
    
- Experience
    
- Attributes
    
- Derived statistics
    
- Progression history
    

### Skills

- Skill levels
    
- Skill proficiency
    
- Skill mastery
    
- Skill discovery
    
- Skill-based unlocks
    

### Abilities

- Active abilities
    
- Passive abilities
    
- Toggle abilities
    
- Reaction abilities
    
- Ultimate abilities
    
- Ability levels
    
- Ability evolution
    
- Ability fusion
    
- Ability loadouts
    

### Classes

- Primary classes
    
- Secondary classes
    
- Subclasses
    
- Multi-classing
    
- Class requirements
    
- Class evolution
    
- Hidden classes
    

### Power Systems

- Multiple simultaneous systems
    
- Awakening
    
- Mastery
    
- Stages
    
- Compatibility
    
- Synergy
    
- Conflicts
    

### Evolution

- Race evolution
    
- Class evolution
    
- Ability evolution
    
- Evolution requirements
    
- Evolution preview
    
- Evolution history
    

### Identity

- Titles
    
- Achievements
    
- Milestones
    
- Character history
    

---

# 552. Relationship to Existing World Seed Systems

The progression system now connects the previous frontend sections together.

```text
                         CHARACTER
                             │
                    ┌────────┴────────┐
                    │                 │
               PROGRESSION         EQUIPMENT
                    │                 │
                    └────────┬────────┘
                             │
                             ▼
                          ABILITIES
                             │
                             ▼
                          COMBAT
                             │
                             ▼
                           WORLD
                             │
                  ┌──────────┴──────────┐
                  ▼                     ▼
                NPCs                  QUESTS
                  │                     │
                  ▼                     ▼
              DIALOGUE              OBJECTIVES
                  │                     │
                  └──────────┬──────────┘
                             ▼
                         REWARDS
                             │
                             ▼
                       PROGRESSION
```

This creates the central **World Seed gameplay loop**:

> **Explore → Interact → Discover → Act → Progress → Evolve → Gain new capabilities → Explore further.**

The most important architectural decision is that **Race, Class, Skills, Abilities, and Power Systems should remain separate systems that can interact**, rather than collapsing everything into one traditional RPG "class" object.

That gives World Seed room for the unusual character combinations and evolutionary paths that are central to the project's design.
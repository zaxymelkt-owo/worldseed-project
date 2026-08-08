# Frontend Design Specification — Application Shell & Character UI

**Version:** 0.2.0  
**Status:** Design Draft  
**Scope:** Application Shell + Character Interface  
**Last Updated:** August 7, 2026

---

# 53. Application Shell

The Application Shell is the persistent interface surrounding the active World Seed experience.

It provides access to:

- Character
    
- World
    
- Map
    
- Inventory
    
- Skills
    
- Quests
    
- Social
    
- Notifications
    
- Settings
    
- Account
    

The shell should remain visually consistent while allowing the central experience to change depending on the player's current activity.

---

# 54. Shell Design Philosophy

The World Seed shell should combine three concepts:

### MMORPG Interface

The player should always have access to important character and gameplay information.

### Fantasy Interface

Panels, borders, typography, icons, and transitions should feel appropriate to a fantasy world.

### System Interface

The UI should occasionally feel like an underlying "system" is presenting information to the player.

The combination should produce an interface that feels like:

```text
Fantasy World
      +
Character System
      +
MMORPG Interface
      +
Living World
```

The interface should **not** resemble:

- A corporate dashboard
    
- A generic admin panel
    
- A conventional social-media application
    
- A mobile-first web application
    
- A collection of unrelated menus
    

---

# 55. Global Layout

The primary desktop layout is divided into five conceptual regions.

```text
┌─────────────────────────────────────────────────────────────────────────┐
│  WORLD SEED       WORLD / LOCATION              Player   🔔   ⚙         │
├────────────┬────────────────────────────────────────────────────────────┤
│            │                                                            │
│            │                                                            │
│  PRIMARY   │                                                            │
│ NAVIGATION │                       CONTENT                              │
│            │                                                            │
│            │                                                            │
│ Character  │                                                            │
│ World      │                                                            │
│ Map        │                                                            │
│ Inventory  │                                                            │
│ Skills     │                                                            │
│ Quests     │                                                            │
│ Social     │                                                            │
│            │                                                            │
├────────────┴────────────────────────────────────────────────────────────┤
│ HP ████████   MP ██████   STAMINA █████   LV 12   XP ███████   $ 1,240 │
└─────────────────────────────────────────────────────────────────────────┘
```

The five regions are:

1. **Top Bar**
    
2. **Navigation Rail**
    
3. **Main Content**
    
4. **Contextual Overlay Layer**
    
5. **Bottom Status Bar**
    

---

# 56. Top Bar

The Top Bar provides persistent world and account context.

## Layout

```text
┌─────────────────────────────────────────────────────────────────────────┐
│ WORLD SEED       World Name • Region • Location        Player 🔔 ⚙      │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 56.1 Left Section

Contains:

- World Seed logo
    
- Optional server/world identifier
    

Clicking the World Seed logo returns the player to the primary world interface.

---

## 56.2 Center Section

Displays contextual world information.

Potential information:

```text
World
Region
Location
```

Example:

```text
Elysia • Verdant Continent • Silverleaf Forest
```

This should update automatically as the player moves.

---

## 56.3 Right Section

Contains:

- Character mini-profile
    
- Notifications
    
- Messages
    
- Settings
    
- Account menu
    

The character mini-profile should display:

```text
[Portrait] Name
         Level 12
```

Clicking it opens the Character Overview.

---

# 57. Navigation Rail

The Navigation Rail is the primary method of accessing major systems.

Default layout:

```text
┌──────────────┐
│     ◆        │
│              │
│  Character   │
│  World       │
│  Map         │
│  Inventory   │
│  Skills      │
│  Quests      │
│  Social      │
│              │
│              │
│  ⚙ Settings  │
└──────────────┘
```

---

# 58. Navigation States

Each navigation item has four primary states.

### Default

Normal inactive state.

### Hover

Displays:

- Highlight
    
- Tooltip
    
- Subtle animation
    

### Active

Clearly identifies the current section.

### Locked

The system exists but is not currently available.

Locked navigation should communicate why it is unavailable when appropriate.

---

# 59. Navigation Categories

Navigation should be divided into conceptual groups.

## Character

- Overview
    
- Attributes
    
- Race
    
- Class
    
- Evolution
    
- Skills
    
- Abilities
    

## World

- World
    
- Map
    
- Locations
    

## Management

- Inventory
    
- Equipment
    
- Quests
    

## Social

- Players
    
- Friends
    
- Party
    
- Guild
    
- Messages
    

## System

- Notifications
    
- Settings
    
- Help
    

The exact organization may change after usability testing.

---

# 60. Navigation Collapse

The Navigation Rail should support at least two desktop states.

### Expanded

```text
┌────────────────────┐
│ Character          │
│ World              │
│ Map                │
│ Inventory          │
│ Skills             │
│ Quests             │
│ Social             │
└────────────────────┘
```

### Collapsed

```text
┌────┐
│ 👤 │
│ 🌎 │
│ 🗺 │
│ 🎒 │
│ ✦  │
│ 📜 │
│ 👥 │
└────┘
```

The collapsed state provides more room for the active interface.

The player should be able to toggle between states.

---

# 61. Main Content Area

The Main Content Area is the primary dynamic region.

It should support:

- Full-page interfaces
    
- Split-panel interfaces
    
- Overlay interfaces
    
- Interactive maps
    
- Character visualization
    
- Inventory grids
    
- Evolution trees
    
- Combat interfaces
    

The main content area should not require the shell to be destroyed or recreated when navigating between systems.

---

# 62. Contextual Overlay Layer

The overlay layer exists above the main content.

It is used for:

- Tooltips
    
- Menus
    
- Notifications
    
- Dialogues
    
- Item previews
    
- Character previews
    
- Confirmation dialogs
    
- System messages
    

Layer priority:

```text
Background
    ↓
Main Content
    ↓
HUD
    ↓
Panels
    ↓
Menus
    ↓
Modal
    ↓
Critical System Overlay
```

---

# 63. Bottom Status Bar

The Bottom Status Bar provides persistent character information.

Default:

```text
┌──────────────────────────────────────────────────────────────────────────┐
│ HP █████████  MP ███████  STA ███████  LV 12  XP ███████  Gold 1,240   │
└──────────────────────────────────────────────────────────────────────────┘
```

---

# 64. Status Bar Information

The status bar may display:

- HP
    
- MP
    
- Stamina
    
- Level
    
- Experience
    
- Currency
    
- Active status effects
    
- Connection status
    

Not every value must always be visible.

The player should be able to customize which information is displayed where practical.

---

# 65. Character Mini-Profile

The character mini-profile is a persistent compact representation of the current character.

Example:

```text
┌────────────────────────┐
│ [Portrait]             │
│                        │
│ Sébastian              │
│ Human • Mage           │
│ Lv. 12                 │
│                        │
│ HP ████████████        │
│ MP ██████████          │
└────────────────────────┘
```

The actual character name is determined by player data.

---

# 66. Character UI Architecture

The Character section is divided into:

```text
Character
│
├── Overview
│
├── Identity
│
├── Attributes
│
├── Race
│
├── Class
│
├── Evolution
│
├── Skills
│
├── Abilities
│
├── Equipment
│
└── Status
```

The Character interface should use a common visual framework while allowing each subsection to have its own layout.

---

# 67. Character Navigation

When entering Character, a secondary navigation system may appear.

```text
┌────────────────────────────────────────────────────────────┐
│ CHARACTER                                                  │
├────────────┬───────────────────────────────────────────────┤
│ Overview   │                                               │
│ Attributes │                                               │
│ Race       │                Character Content               │
│ Class      │                                               │
│ Evolution  │                                               │
│ Skills     │                                               │
│ Abilities  │                                               │
│ Equipment  │                                               │
│ Status     │                                               │
└────────────┴───────────────────────────────────────────────┘
```

This secondary navigation should only appear when useful.

The global Navigation Rail should remain available.

---

# 68. SCR-003 — Character Overview

The Character Overview is the central character-management interface.

It should answer:

> "Who is my character, what can they do, and what state are they currently in?"

---

# 69. Character Overview Layout

Primary concept:

```text
┌────────────────────────────────────────────────────────────────────────┐
│ CHARACTER                                                [Edit] [More] │
├───────────────────────────────┬────────────────────────────────────────┤
│                               │                                        │
│                               │  NAME                                  │
│                               │  Race                                   │
│       CHARACTER               │  Class                                  │
│       PORTRAIT /              │  Evolution                              │
│       2D MODEL                │                                        │
│                               │  Level 12                               │
│                               │  XP ███████████░░                       │
│                               │                                        │
│                               │  HP ████████████                       │
│                               │  MP █████████░░░                       │
│                               │  STA ███████████                       │
│                               │                                        │
├───────────────────────────────┴────────────────────────────────────────┤
│ ATTRIBUTES                                                             │
│                                                                        │
│ STR      DEX      CON      INT      WIS      CHA                      │
│  18      16       14       22       17       13                       │
│                                                                        │
├──────────────────────────────────────┬─────────────────────────────────┤
│ EQUIPMENT                            │ ACTIVE STATUS                    │
│                                      │                                 │
│ Weapon   Armor   Accessory           │ Buffs / Debuffs                 │
│                                      │                                 │
└──────────────────────────────────────┴─────────────────────────────────┘
```

---

# 70. Character Visualization

The left side of the Character Overview should prioritize the character's visual identity.

It should support:

### Portrait

Static character portrait.

### Full-body Illustration

Large character illustration.

### Sprite

Pixel/2D representation.

### Animated 2D Model

Future support for animated character models.

### 3D Model

Optional future support.

The UI should use a rendering abstraction so the Character Overview does not depend on one specific representation.

---

# 71. Character Visualization States

```text
CharacterRenderer
│
├── Portrait
├── Illustration
├── Sprite
├── Animated2D
└── 3D
```

The character renderer receives character data and determines how it should be displayed.

---

# 72. Identity Panel

The identity panel displays:

```text
Name
Race
Class
Evolution
Level
Title
Alignment / Reputation
```

Not all fields need to be visible simultaneously.

---

# 73. Character Titles

Characters may possess titles.

Examples:

```text
The Wanderer
Forest Friend
Goblin Slayer
Apprentice Mage
Child of the World
```

Titles should be represented as independent data.

A title may have:

- Name
    
- Description
    
- Source
    
- Effects
    
- Visibility
    
- Rarity
    

The player may be able to select an active display title.

---

# 74. Character Level

Level should be visually prominent but not dominate the interface.

Example:

```text
LV 12
████████████░░░░
1,280 / 2,000 XP
```

Clicking the level may open detailed progression information.

---

# 75. Resource Bars

Primary resources should be visually distinct.

Supported resources may include:

- HP
    
- MP
    
- Stamina
    
- Energy
    
- Rage
    
- Mana
    
- Spirit
    
- Divine Power
    
- Other custom resources
    

The system must not assume that every character has HP/MP/Stamina.

Resource bars should therefore be data-driven.

---

# 76. Dynamic Resource Interface

Example:

```typescript
interface CharacterResource {
    id: string;
    name: string;
    current: number;
    maximum: number;
    type: string;
    visible: boolean;
}
```

This allows one character to have:

```text
HP
MP
Stamina
```

while another might have:

```text
HP
Qi
Spiritual Energy
```

without requiring a different frontend component.

---

# 77. Attributes Panel

The overview should display the most important attributes.

Example:

```text
┌──────────────────────────────────────────────────────────┐
│ ATTRIBUTES                                               │
├─────────┬─────────┬─────────┬─────────┬─────────┬────────┤
│ STR     │ DEX     │ CON     │ INT     │ WIS     │ CHA    │
│ 18      │ 16      │ 14      │ 22      │ 17      │ 13     │
└─────────┴─────────┴─────────┴─────────┴─────────┴────────┘
```

Clicking an attribute opens the detailed Attribute interface.

---

# 78. Attribute Detail

Selecting an attribute should reveal:

```text
INTELLIGENCE
────────────────────────────
Base Value             18
Equipment Bonus        +4
Class Bonus            +2
Temporary Bonus        +3
────────────────────────────
Effective Value        27

Description:
Affects magical reasoning,
spell complexity, etc.
```

The exact mechanics are supplied by the game system.

---

# 79. Equipment Summary

The Character Overview should display a compact equipment summary.

Example:

```text
┌──────────────────────────────────────────┐
│ EQUIPMENT                                │
│                                          │
│ Main Hand     [Sword]                    │
│ Off Hand      [Shield]                   │
│ Head          [Helmet]                   │
│ Chest         [Armor]                    │
│ Accessory     [Ring]                     │
└──────────────────────────────────────────┘
```

Clicking the section opens Equipment.

---

# 80. Active Status

The character overview displays currently relevant status effects.

Example:

```text
ACTIVE EFFECTS

🔥 Burning
+10% Fire Damage
12s remaining

✨ Blessed
+5% Recovery
3m remaining

☠ Poisoned
-2 HP/sec
18s remaining
```

Hovering/clicking an effect displays detailed information.

---

# 81. Character Tabs

Where appropriate, Character pages should use a consistent tab system.

Example:

```text
[Overview] [Attributes] [Race] [Class] [Evolution]
[Skills] [Abilities] [Equipment] [Status]
```

Active tab:

```text
──────────────
  Overview
──────────────
```

Tabs should not be used when the amount of content is large enough to justify dedicated navigation.

---

# 82. SCR-005 — Race Interface

The Race interface is visually centered around the character's current species.

Conceptual layout:

```text
┌──────────────────────────────────────────────────────────────┐
│ RACE                                                         │
├─────────────────────────┬────────────────────────────────────┤
│                         │ Human                              │
│                         │ Tier I                             │
│      CHARACTER          │                                    │
│      VISUAL             │ Traits                             │
│                         │ ─────────────────────              │
│                         │ Adaptable                           │
│                         │ Potential                           │
│                         │                                    │
│                         │ Evolution Potential                │
│                         │                                    │
└─────────────────────────┴────────────────────────────────────┘
```

---

# 83. Race Progression

Race progression should be visualized as a tree, graph, or other appropriate structure.

The frontend must support branching paths.

Example:

```text
                         Human
                           │
          ┌────────────────┼────────────────┐
          │                │                │
     Enlightened       Specialized       Other
          │
        Saint
          │
      Divine Human
```

This is a visualization concept, not a final rule definition.

---

# 84. Race-Specific Interfaces

Different races may require different UI information.

The frontend should support extensions.

For example:

### Human

May emphasize:

- Class
    
- Skill development
    
- Personal evolution
    

### Elf

May emphasize:

- Environment
    
- Bloodline
    
- Nature affinity
    
- Age
    
- Magical development
    

### Fairy

May emphasize:

- Nature
    
- Craft
    
- Bond
    
- Growth
    
- Magical affinity
    

### Dwarf

May emphasize:

- Craftsmanship
    
- Heritage
    
- Smithing
    
- Technology
    
- Physical development
    

These are examples of UI capabilities, not final World Seed mechanics.

---

# 85. SCR-006 — Class Interface

The Class interface should visually emphasize progression.

```text
┌──────────────────────────────────────────────────────────────┐
│ CLASS                                                        │
├─────────────────────────┬────────────────────────────────────┤
│ CURRENT                 │ MAGE                               │
│                         │ Level 8                            │
│ MAGE                    │                                    │
│ Lv. 8                   │ Class Abilities                    │
│                         │                                    │
│                         │ ○ Mana Manipulation                │
│                         │ ○ Arcane Bolt                       │
│                         │ ○ Spellcraft                       │
├─────────────────────────┴────────────────────────────────────┤
│ POTENTIAL CLASS PATHS                                        │
│                                                              │
│ Mage ──────► Sorcerer ──────► ???                           │
│      └─────► Elementalist ──► ???                           │
└──────────────────────────────────────────────────────────────┘
```

---

# 86. Class Requirements

Class nodes should display requirements.

Example:

```text
SORCERER

Requirements

✓ Intelligence 20
✓ Mana Control
✓ Spellcraft III
✕ Arcane Insight

Status: LOCKED
```

Selecting the missing requirement should explain how it can be obtained when the game permits that information.

---

# 87. SCR-007 — Evolution Interface

Evolution is intended to be one of the most visually distinctive character interfaces.

The interface should feel more significant than a normal menu.

---

# 88. Evolution Presentation

Primary concept:

```text
                    CURRENT
                      HUMAN
                        │
            ┌───────────┼───────────┐
            │           │           │
        ENLIGHTENED   MAGE-BORN    ???
            │
          SAINT
            │
       DIVINE HUMAN
```

Evolution nodes should visually communicate state.

### Available

Bright/active node.

### Locked

Muted node with requirement indicator.

### Unknown

Obscured or abstract node.

### Completed

Distinct completed state.

### Current

Highlighted central state.

---

# 89. Evolution Node

Each evolution node contains:

```text
┌──────────────────────┐
│ ✦                    │
│ Enlightened Human    │
│                      │
│ AVAILABLE            │
└──────────────────────┘
```

Selecting it opens a detail panel.

---

# 90. Evolution Detail Panel

```text
┌──────────────────────────────────────┐
│ ENLIGHTENED HUMAN                    │
├──────────────────────────────────────┤
│                                      │
│ Description                          │
│                                      │
│ Requirements                         │
│ ✓ Requirement A                      │
│ ✓ Requirement B                      │
│ ✓ Requirement C                      │
│                                      │
│ Known Changes                        │
│ + New Ability                        │
│ + Increased Potential                │
│                                      │
│             [EVOLVE]                 │
└──────────────────────────────────────┘
```

If evolution is irreversible, the interface must explicitly communicate that before confirmation.

---

# 91. Character UI Interaction Rules

### Hover

Provides additional information.

### Click

Selects an object or opens its details.

### Double Click

Reserved for actions where appropriate.

### Right Click

Optional contextual menu.

### Drag

Used for:

- Equipment
    
- Inventory
    
- Ability arrangement
    
- UI customization
    

### Keyboard

Keyboard shortcuts may be added later.

---

# 92. Character UI Modals

Modals should be reserved for important focused actions.

Examples:

- Equip confirmation
    
- Consume item
    
- Drop item
    
- Evolution confirmation
    
- Character deletion
    
- Respec confirmation
    

Avoid using modals for ordinary navigation.

---

# 93. Character UI Animations

Animations should communicate state rather than exist purely for decoration.

Examples:

### Level Up

```text
Character
    ↓
Light / Energy effect
    ↓
"LEVEL UP"
    ↓
New Level
```

### Evolution

```text
Current Form
    ↓
Transformation
    ↓
New Form
    ↓
Evolution Results
```

### Item Acquisition

```text
Item appears
    ↓
Acquisition animation
    ↓
Inventory update
```

Animations should support reduced-motion settings.

---

# 94. Character UI Information Hierarchy

Every Character interface should follow this hierarchy:

```text
1. Who is the character?
2. What are they currently capable of?
3. What is their current condition?
4. How are they progressing?
5. What can they become?
6. What can the player do next?
```

The UI should prioritize those questions.

---

# 95. Character UI Component Tree

Conceptual React structure:

```text
<CharacterPage>
│
├── <CharacterHeader>
│   ├── <CharacterPortrait>
│   ├── <CharacterIdentity>
│   └── <CharacterActions>
│
├── <CharacterNavigation>
│
├── <CharacterContent>
│   │
│   └── <CharacterOverview>
│       ├── <CharacterRenderer>
│       ├── <ResourcePanel>
│       ├── <ExperienceBar>
│       ├── <AttributeSummary>
│       ├── <EquipmentSummary>
│       └── <StatusSummary>
│
└── <CharacterFooter>
```

---

# 96. Reusable Character Components

The following components should be reusable across the application:

```text
CharacterRenderer
CharacterPortrait
CharacterIdentity
CharacterLevel
CharacterResource
ResourceBar
ExperienceBar
AttributeCard
AttributeGrid
StatusEffect
StatusEffectList
EquipmentSlot
EquipmentSummary
RaceCard
ClassCard
EvolutionNode
EvolutionTree
EvolutionDetail
SkillCard
AbilityCard
CharacterHeader
CharacterNavigation
```

---

# 97. Character Data Model — Frontend View

The frontend should conceptually receive:

```typescript
interface Character {
    id: string;
    name: string;

    appearance: CharacterAppearance;

    race: RaceReference;

    class?: ClassReference;

    evolution?: EvolutionReference;

    level: number;

    experience: ExperienceState;

    resources: CharacterResource[];

    attributes: CharacterAttribute[];

    equipment: EquipmentState;

    statuses: StatusEffect[];

    titles: CharacterTitle[];
}
```

This is a frontend-facing model.

It is not necessarily the database schema.

---

# 98. Character Appearance

```typescript
interface CharacterAppearance {
    portrait?: string;
    illustration?: string;
    sprite?: string;
    animatedModel?: string;
    model3d?: string;
}
```

Only the appropriate representation needs to be supplied.

---

# 99. Responsive Character Layout

On smaller desktop screens, the Character Overview should reorganize.

### Large

```text
Character Visual | Identity
                 | Resources
------------------------------
Attributes
------------------------------
Equipment | Status
```

### Medium

```text
Character Visual
Identity
Resources
Attributes
Equipment
Status
```

The UI should prioritize:

1. Character identity
    
2. Resources
    
3. Progression
    
4. Attributes
    
5. Equipment
    
6. Secondary information
    

---

# 100. Character Customization

Future character customization should be accessible from the Character interface.

Potential categories:

- Appearance
    
- Name
    
- Title
    
- Display preferences
    
- Character presentation
    
- UI preferences
    

Gameplay-affecting changes should be governed by game rules.

---

# 101. Shell Customization

Players may eventually be allowed to customize:

- HUD visibility
    
- HUD position
    
- Navigation density
    
- Theme
    
- Resource display
    
- Notification behavior
    
- Character display
    
- UI scale
    

Customization should not break the underlying information hierarchy.

---

# 102. Application Shell Requirements

The shell implementation is considered complete when:

- Global navigation works.
    
- Character access works.
    
- World access works.
    
- Notifications can appear globally.
    
- Settings can be accessed globally.
    
- Character status can be displayed globally.
    
- Navigation can collapse.
    
- Main content can change without rebuilding the shell.
    
- Modals/overlays operate above content.
    
- Responsive layouts function correctly.
    
- Keyboard navigation is supported where practical.
    

---

# 103. Character UI Requirements

Character UI is considered complete when:

- Character identity is visible.
    
- Character visual representation works.
    
- Level and experience are visible.
    
- Dynamic resources are supported.
    
- Attributes can be inspected.
    
- Race can be inspected.
    
- Class can be inspected.
    
- Evolution can be inspected.
    
- Skills can be inspected.
    
- Abilities can be inspected.
    
- Equipment can be inspected.
    
- Status effects can be inspected.
    
- Locked/unknown states are represented correctly.
    
- Character data is supplied through defined interfaces.
    
- UI components do not contain authoritative game logic.
    

---

# 104. Next Design Target

The next frontend design phase should define:

## Inventory + Equipment

Including:

- Inventory grid
    
- Item cards
    
- Item rarity
    
- Item tooltips
    
- Equipment slots
    
- Equipment comparison
    
- Drag-and-drop
    
- Item filtering
    
- Item sorting
    
- Item detail panels
    

After Inventory, the next major design target should be:

## World + Map

This will establish how the player actually transitions from:

```text
Character Management
        ↓
World Exploration
        ↓
Location
        ↓
NPC
        ↓
Dialogue
        ↓
Quest
        ↓
Combat
```

This sequence will form the backbone of the World Seed player experience.

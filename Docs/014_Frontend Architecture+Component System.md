# WORLD SEED

## Frontend Architecture & Component System

**Project:** World Seed  
**Document:** Frontend Architecture & Component System  
**Version:** 1.0  
**Status:** Implementation Specification  
**Frontend:** React + TypeScript  
**Build System:** Vite  
**Styling:** CSS / Design Tokens  
**Backend:** TypeScript Game Engine + API  
**Database:** PostgreSQL + Prisma  
**Target:** Desktop-first Web Application / RPG Client

---

# 1. Purpose

This document defines the frontend architecture and reusable component system for **World Seed**.

The frontend is responsible for:

- Presenting game state.
    
- Receiving player input.
    
- Sending commands to the game engine.
    
- Displaying results.
    
- Managing UI state.
    
- Managing navigation.
    
- Providing feedback.
    
- Rendering characters, worlds, inventory, quests, dialogue, skills, and combat.
    

The frontend is **not responsible for authoritative game logic**.

The core rule is:

> **The frontend displays and requests. The game engine decides.**

---

# 2. Architectural Philosophy

World Seed's frontend should be:

```text
Modular
Data-driven
Component-based
Reusable
Accessible
Responsive
Testable
State-aware
Engine-independent
```

The frontend should avoid becoming tightly coupled to individual backend implementations.

---

# 3. High-Level Architecture

```text
                    WORLD SEED CLIENT
                          │
                ┌─────────▼─────────┐
                │ Application Shell │
                └─────────┬─────────┘
                          │
            ┌─────────────┼─────────────┐
            │             │             │
            ▼             ▼             ▼
         Screens       Overlays       Modals
            │             │             │
            └─────────────┼─────────────┘
                          │
                    UI Components
                          │
                    State Layer
                          │
                 ┌────────┴────────┐
                 │                 │
              API Client       Realtime
                 │                 │
                 └────────┬────────┘
                          │
                    Backend / Engine
```

---

# 4. Frontend Responsibilities

The frontend handles:

```text
Rendering
Navigation
Input
UI state
Presentation state
Animations
Tooltips
Menus
Forms
Client-side validation
Loading states
Error presentation
```

---

# 5. Frontend Non-Responsibilities

The frontend must not authoritatively determine:

```text
Damage
XP
Gold
Loot
Character progression
Quest completion
Ability legality
Combat outcomes
NPC behavior
World simulation
Inventory ownership
```

These are backend/game-engine responsibilities.

---

# 6. Client Authority Model

A player may click:

```text
Use Fireball
```

The frontend sends:

```text
UseAbilityCommand
```

The backend determines:

```text
Is the ability known?
Is the character alive?
Is the target valid?
Is enough Mana available?
Is the ability on cooldown?
What damage occurs?
What effects occur?
```

The frontend then displays the result.

---

# 7. Recommended Project Structure

```text
src/
│
├── app/
│   ├── App.tsx
│   ├── router.tsx
│   ├── providers/
│   └── layouts/
│
├── components/
│   ├── ui/
│   ├── game/
│   ├── character/
│   ├── inventory/
│   ├── world/
│   ├── quests/
│   ├── dialogue/
│   ├── skills/
│   └── combat/
│
├── screens/
│   ├── CharacterScreen/
│   ├── InventoryScreen/
│   ├── WorldScreen/
│   ├── QuestScreen/
│   ├── DialogueScreen/
│   ├── SkillsScreen/
│   └── CombatScreen/
│
├── state/
│   ├── session/
│   ├── character/
│   ├── world/
│   ├── inventory/
│   ├── quests/
│   ├── dialogue/
│   └── combat/
│
├── services/
│   ├── api/
│   ├── websocket/
│   ├── content/
│   └── persistence/
│
├── hooks/
│
├── types/
│
├── utils/
│
├── styles/
│
└── assets/
```

---

# 8. Application Layers

The frontend is divided into six primary layers:

```text
Layer 1 — Application
Layer 2 — Screens
Layer 3 — Components
Layer 4 — State
Layer 5 — Services
Layer 6 — Infrastructure
```

---

# 9. Application Layer

Responsible for:

```text
Application boot
Providers
Routing
Global error handling
Global UI state
Authentication/session
Theme
```

Example:

```tsx
<App>
  <Providers>
    <Router>
      <ApplicationShell />
    </Router>
  </Providers>
</App>
```

---

# 10. Application Shell

The shell is persistent across gameplay screens.

```text
┌─────────────────────────────────────────────┐
│                 Top Bar                     │
├─────────────┬───────────────────────────────┤
│             │                               │
│ Navigation  │          Main View             │
│             │                               │
│             │                               │
├─────────────┴───────────────────────────────┤
│             Status / Notifications          │
└─────────────────────────────────────────────┘
```

---

# 11. Shell Components

Recommended:

```text
ApplicationShell
TopBar
NavigationBar
MainContent
StatusBar
NotificationLayer
ModalLayer
TooltipLayer
```

---

# 12. Screen Architecture

Each major game feature receives a screen-level component.

```text
CharacterScreen
InventoryScreen
WorldScreen
QuestScreen
DialogueScreen
SkillsScreen
CombatScreen
```

A screen should compose components rather than contain every UI element itself.

---

# 13. Screen Responsibility

A screen determines:

```text
Layout
Component placement
Screen-specific state
Screen-specific actions
```

A screen should not contain:

```text
Damage calculations
Database queries
Game rules
Complex persistence logic
```

---

# 14. Component Architecture

Components are divided into:

```text
UI Components
Game Components
Feature Components
Screen Components
```

---

# 15. UI Components

Generic reusable components.

Examples:

```text
Button
IconButton
Panel
Card
Modal
Tabs
Dropdown
Tooltip
Badge
ProgressBar
Divider
Input
Select
Checkbox
Toggle
List
```

These components should have no knowledge of World Seed game rules.

---

# 16. Game Components

Game-specific reusable components.

Examples:

```text
CharacterPortrait
HealthBar
ManaBar
ExperienceBar
ItemSlot
EquipmentSlot
QuestObjective
AbilityButton
StatusEffectIcon
NPCPortrait
DialogueChoice
CombatLog
```

---

# 17. Feature Components

Feature-specific components combine game components.

Examples:

```text
CharacterStatsPanel
InventoryGrid
EquipmentPanel
QuestObjectiveList
DialogueChoiceList
AbilityBook
CombatActionBar
WorldMap
```

---

# 18. Component Dependency Rule

Dependencies should flow downward:

```text
Screen
  ↓
Feature Component
  ↓
Game Component
  ↓
UI Component
```

Avoid:

```text
UI Component
  ↓
Screen
```

or circular dependencies.

---

# 19. Component Example

```text
InventoryScreen
      │
      ├── InventoryPanel
      │       │
      │       ├── ItemGrid
      │       │      └── ItemSlot
      │       │
      │       └── InventorySummary
      │
      └── ItemDetailsPanel
              └── ItemActions
```

---

# 20. Component API Design

Components should use typed props.

Example:

```ts
interface ItemSlotProps {
  item: ItemViewModel;
  selected?: boolean;
  disabled?: boolean;
  onSelect?: (itemId: string) => void;
}
```

Avoid passing enormous objects when only a few fields are needed.

---

# 21. View Models

The frontend should use **View Models** for presentation.

Example backend data:

```ts
Character
```

may be transformed into:

```ts
CharacterViewModel
```

containing only what the UI needs.

---

# 22. Why View Models Matter

They prevent frontend components from depending directly on database models.

Instead of:

```text
Prisma Character
      ↓
React Component
```

use:

```text
Database
 ↓
Game Engine
 ↓
API DTO
 ↓
View Model
 ↓
React
```

---

# 23. DTOs

API responses should use explicit DTOs.

Example:

```ts
interface CharacterDTO {
  id: string;
  name: string;
  level: number;
  race: string;
  class?: string;
  hp: ResourceDTO;
  mana: ResourceDTO;
}
```

---

# 24. View Model Example

```ts
interface CharacterViewModel {
  displayName: string;
  levelLabel: string;
  healthPercent: number;
  manaPercent: number;
  classLabel: string;
}
```

The component consumes:

```ts
CharacterViewModel
```

rather than a Prisma model.

---

# 25. State Architecture

Frontend state is divided into:

```text
Server State
Game State
UI State
Session State
Cached State
```

---

# 26. Server State

Data received from the backend.

Examples:

```text
Character
Inventory
Quests
NPCs
World State
Combat State
```

This should not be duplicated unnecessarily.

---

# 27. UI State

Temporary presentation state.

Examples:

```text
Selected Item
Open Modal
Active Tab
Hovered Item
Expanded Quest
Selected Target
```

---

# 28. Session State

Examples:

```text
Authenticated User
Selected Character
Current Session
Connection Status
```

---

# 29. Local UI State

Use React state for short-lived component-specific state.

Example:

```ts
const [selectedItem, setSelectedItem] = useState<string | null>(null);
```

---

# 30. Global UI State

Global state should only contain genuinely global concerns.

Examples:

```text
Theme
Modal
Notifications
Sidebar state
Connection status
```

Do not place every game value into global React state.

---

# 31. Game State

Game state should originate from the authoritative engine.

Example:

```text
Server
  ↓
Game State
  ↓
Frontend Store
  ↓
Components
```

---

# 32. State Update Model

Prefer:

```text
Command
 ↓
Backend
 ↓
Game Engine
 ↓
State Change
 ↓
Event / Response
 ↓
Frontend State
 ↓
UI
```

Avoid directly mutating game state from the UI.

---

# 33. Command Pattern

Frontend actions should conceptually map to engine commands.

Examples:

```text
CreateCharacter
MoveCharacter
InteractWithNPC
AcceptQuest
UseItem
EquipItem
UnequipItem
UseAbility
EndTurn
FleeCombat
```

---

# 34. Example UI Action

```text
Player clicks:
"Equip"

      ↓

Frontend:
equipItem(itemId)

      ↓

API:
EquipItemCommand

      ↓

Engine:
Validate

      ↓

Engine:
Modify state

      ↓

Response/Event

      ↓

Frontend:
Update UI
```

---

# 35. Queries

The frontend should also have query-oriented data access.

Examples:

```text
getCharacter()
getInventory()
getEquipment()
getQuestLog()
getWorldState()
getCombatState()
getNPC()
```

---

# 36. API Service

Create a centralized API client.

```text
services/
└── api/
    ├── client.ts
    ├── character.ts
    ├── inventory.ts
    ├── world.ts
    ├── quests.ts
    ├── dialogue.ts
    └── combat.ts
```

---

# 37. API Client Responsibility

The API client handles:

```text
HTTP requests
Authentication
Serialization
Deserialization
Error handling
Retries where appropriate
Request cancellation
```

It should not calculate game rules.

---

# 38. Realtime Communication

If World Seed supports realtime events, use a dedicated layer.

```text
services/
└── websocket/
    ├── client.ts
    ├── events.ts
    └── handlers.ts
```

---

# 39. Realtime Event Flow

```text
Game Engine
     ↓
Event
     ↓
WebSocket
     ↓
Frontend Event Handler
     ↓
State Store
     ↓
React
```

---

# 40. Event Examples

```text
CHARACTER_UPDATED
INVENTORY_UPDATED
QUEST_UPDATED
COMBAT_STARTED
COMBAT_UPDATED
COMBAT_ENDED
NPC_UPDATED
WORLD_EVENT
NOTIFICATION_CREATED
```

---

# 41. Frontend Event Handling

Events should update the appropriate state domain.

Example:

```text
ITEM_EQUIPPED
      ↓
Inventory State
      ↓
Equipment State
      ↓
Character State
      ↓
UI
```

---

# 42. Optimistic Updates

Optimistic updates should only be used when safe.

Good candidates:

```text
UI-only preferences
Panel state
Some non-critical presentation changes
```

Be cautious with:

```text
Currency
Inventory
Combat
Quest completion
Character progression
```

These should generally wait for authoritative confirmation.

---

# 43. Loading States

Every asynchronous feature needs:

```text
Loading
Success
Empty
Error
```

Example:

```text
Inventory
├── Loading
├── Loaded
├── Empty
└── Error
```

---

# 44. Skeleton UI

Where appropriate, use skeleton components.

Examples:

```text
CharacterSkeleton
InventorySkeleton
QuestSkeleton
NPCSkeleton
WorldSkeleton
```

---

# 45. Error States

Errors should be meaningful.

Instead of:

```text
Error 500
```

show:

```text
Unable to load your character.

Please try again.
```

Development builds should expose detailed diagnostics.

---

# 46. Game Error Feedback

When the engine rejects an action:

```text
Player attempts:
Use Fireball

Engine:
Insufficient Mana
```

Frontend:

```text
Fireball
Not enough Mana.
```

Do not display raw backend exceptions to players.

---

# 47. Notification System

Use a centralized notification layer.

Examples:

```text
Quest Updated
Item Acquired
Level Up
Achievement
Error
System Message
Combat Event
```

---

# 48. Notification Architecture

```text
Engine Event
     ↓
Notification Mapper
     ↓
Notification State
     ↓
Notification Container
     ↓
Toast / Banner
```

---

# 49. Modal System

Use a global modal layer for:

```text
Item Details
Character Details
Confirmation
Quest Completion
Settings
Character Creation
```

---

# 50. Tooltip System

Tooltips should support:

```text
Items
Abilities
Stats
Status Effects
Quest Objectives
Equipment
World Locations
```

Tooltips should be reusable.

---

# 51. Character UI Architecture

```text
CharacterScreen
│
├── CharacterHeader
│
├── CharacterPortrait
│
├── ResourceBars
│
├── CharacterStatsPanel
│
├── EquipmentSummary
│
├── ActiveEffects
│
└── ProgressionSummary
```

---

# 52. Inventory UI Architecture

```text
InventoryScreen
│
├── InventoryHeader
├── InventoryFilters
├── InventoryGrid
│   └── ItemSlot
├── ItemDetailsPanel
└── InventorySummary
```

---

# 53. Equipment UI Architecture

```text
EquipmentPanel
│
├── HeadSlot
├── ChestSlot
├── HandsSlot
├── LegsSlot
├── FeetSlot
├── MainHandSlot
├── OffHandSlot
└── AccessorySlots
```

Equipment slots should be data-driven rather than hardcoded wherever possible.

---

# 54. World UI Architecture

```text
WorldScreen
│
├── WorldMap
├── LocationPanel
├── PlayerMarker
├── NPCMarkers
├── PointsOfInterest
├── WorldActions
└── WorldEventLayer
```

---

# 55. Quest UI Architecture

```text
QuestScreen
│
├── QuestCategories
├── QuestList
├── QuestDetails
│   ├── Description
│   ├── Objectives
│   ├── Rewards
│   └── Requirements
└── QuestActions
```

---

# 56. Dialogue UI Architecture

```text
DialogueScreen
│
├── NPCPortrait
├── NPCName
├── DialogueText
├── DialogueChoices
├── DialogueHistory
└── DialogueEffects
```

---

# 57. Skills UI Architecture

```text
SkillsScreen
│
├── SkillCategories
├── SkillTree
├── SkillDetails
├── AbilityList
└── AbilityDetails
```

---

# 58. Combat UI Architecture

```text
CombatScreen
│
├── CombatHeader
├── TurnOrder
├── Combatants
├── TargetSelector
├── CombatLog
├── StatusEffects
└── CombatActionBar
```

---

# 59. Component Data Flow

Example:

```text
CombatScreen
      ↓
CombatState
      ↓
Combatants
      ↓
CombatantCard
      ↓
HealthBar
```

---

# 60. Avoid Prop Drilling

If a value must travel through many unrelated components:

```text
Screen
 ↓
Panel
 ↓
Container
 ↓
Card
 ↓
Button
```

consider using:

```text
Context
Store
Dedicated hook
```

However, do not introduce global state merely to avoid a few props.

---

# 61. Custom Hooks

Create hooks around reusable frontend behavior.

Examples:

```text
useCharacter()
useInventory()
useEquipment()
useQuests()
useDialogue()
useCombat()
useWorld()
useNotifications()
useSession()
```

---

# 62. Hooks Should Be Domain-Oriented

Prefer:

```ts
const { inventory, equipItem } = useInventory();
```

over:

```ts
const { data, mutate, refetch, error } = useGenericThing();
```

The UI should understand the game domain.

---

# 63. Component Purity

Presentational components should ideally be pure.

Example:

```text
ItemSlot
```

receives:

```text
item
selected
disabled
onSelect
```

It should not directly query the database.

---

# 64. Smart vs Presentational Components

### Smart Component

Handles:

```text
State
Data
Actions
```

### Presentational Component

Handles:

```text
Rendering
Visual state
User interaction callbacks
```

Example:

```text
InventoryContainer
      ↓
InventoryGrid
      ↓
ItemSlot
```

---

# 65. Design Tokens

The entire UI should use centralized design tokens.

Example categories:

```text
Colors
Spacing
Typography
Borders
Radius
Shadows
Transitions
Z-index
```

---

# 66. Color Tokens

Game-specific semantic tokens should include:

```text
health
mana
stamina
experience
success
warning
danger
neutral
rarity-common
rarity-uncommon
rarity-rare
rarity-epic
rarity-legendary
```

Components should use semantic tokens rather than hardcoded colors.

---

# 67. Typography

Define:

```text
Display
Heading
Subheading
Body
Caption
Label
Numeric
Combat
```

---

# 68. Spacing

Use a consistent spacing scale.

Example:

```text
xs
sm
md
lg
xl
2xl
```

Avoid arbitrary spacing values throughout the application.

---

# 69. Responsive Design

The initial target is desktop.

However, components should avoid assumptions that make future layouts impossible.

Support:

```text
Desktop
Laptop
Tablet
```

Mobile support may be limited initially.

---

# 70. Accessibility

World Seed should support:

```text
Keyboard navigation
Focus management
ARIA labels
Readable contrast
Screen-reader semantics
Reduced motion
```

---

# 71. Keyboard Navigation

Important actions should have keyboard equivalents.

Examples:

```text
Inventory
I

Character
C

Quests
J

Map
M

Skills
K

Escape
Close modal
```

Exact bindings may be configurable later.

---

# 72. Focus Management

Opening a modal should:

```text
Move focus into modal
Trap focus
Restore focus when closed
```

---

# 73. Animation Architecture

Animations should be declarative.

Examples:

```text
DamageNumber
ItemPickup
LevelUp
QuestComplete
Notification
PanelTransition
```

Gameplay-critical state should never depend on animation completion.

---

# 74. Animation Principle

The engine determines:

```text
Damage = 100
```

The frontend decides:

```text
Show "-100"
Animate for 700ms
```

---

# 75. Frontend Performance

Avoid unnecessary rendering.

Important strategies:

```text
Memoization
Virtualized lists
Lazy loading
Code splitting
Asset optimization
Selective subscriptions
```

---

# 76. Large Lists

Potentially large collections:

```text
Inventory
Quest History
Dialogue History
Combat Log
NPC Lists
World Entities
```

should support virtualization where necessary.

---

# 77. Asset Architecture

Organize assets:

```text
assets/
├── icons/
├── ui/
├── characters/
├── items/
├── environments/
├── effects/
└── portraits/
```

---

# 78. Content-Driven UI

Where possible, UI should consume content definitions.

Example:

```text
Item Definition
      ↓
Item View
```

rather than:

```text
if item.id === "iron_sword"
```

Avoid hardcoding individual content IDs into generic components.

---

# 79. Rarity Presentation

Item rarity should be represented semantically.

```text
Item
 ├── rarity
 └── visual mapping
```

The component should not contain separate logic for every item.

---

# 80. Dynamic Ability UI

Ability buttons should derive from ability definitions.

```text
Ability Definition
      ↓
Ability View Model
      ↓
AbilityButton
```

The button can display:

```text
Icon
Name
Cost
Cooldown
Availability
Targeting
```

---

# 81. Dynamic Quest UI

Quest objectives should derive from objective definitions.

```text
Objective Definition
      ↓
Objective View Model
      ↓
QuestObjective
```

---

# 82. Dynamic Equipment UI

Equipment slots should derive from equipment slot definitions.

Example:

```ts
type EquipmentSlot =
  | "head"
  | "chest"
  | "hands"
  | "legs"
  | "feet"
  | "mainHand"
  | "offHand"
  | "accessory";
```

Future slot types should not require redesigning the entire UI.

---

# 83. Theming

The UI should support themes through design tokens.

Potential future themes:

```text
Default Fantasy
Dark Fantasy
Light Fantasy
Arcane
Nature
Demonic
Celestial
System / Developer
```

---

# 84. Dark Mode

Dark mode should be treated as a first-class theme rather than a collection of overrides.

---

# 85. Developer Mode

Development builds may expose:

```text
Current Character ID
World ID
Current Location
Game Tick
Server Connection
RNG Seed
State Version
Last Command
Last Event
```

This information should never appear in normal production UI.

---

# 86. Debug Overlay

Optional development overlay:

```text
┌────────────────────────────┐
│ WORLD SEED DEBUG            │
├────────────────────────────┤
│ Character: player-001      │
│ Location: starter_village  │
│ Tick: 10294                │
│ Connection: ONLINE         │
│ State: SYNCED              │
│ Last Command: USE_ABILITY  │
└────────────────────────────┘
```

---

# 87. Error Boundary Architecture

Major application sections should be protected by error boundaries.

Example:

```text
Application
│
├── World Error Boundary
├── Inventory Error Boundary
├── Quest Error Boundary
└── Combat Error Boundary
```

A broken panel should not necessarily crash the entire game interface.

---

# 88. Offline / Disconnected State

The UI should detect:

```text
Connected
Connecting
Disconnected
Reconnecting
```

Display appropriate feedback.

---

# 89. Connection Indicator

The shell may show:

```text
● Connected
◐ Reconnecting
○ Offline
```

Exact presentation belongs to the visual design document.

---

# 90. Frontend Testing Requirements

Each reusable component should have tests appropriate to its complexity.

Examples:

```text
ItemSlot
AbilityButton
QuestObjective
EquipmentSlot
HealthBar
Modal
```

should test:

```text
renders correctly
handles interaction
handles disabled state
handles missing/empty data
```

---

# 91. Screen Testing

Major screens should verify:

```text
correct data appears
loading works
empty state works
error state works
actions trigger commands
navigation works
```

---

# 92. Separation of Concerns

The final architecture should follow:

```text
┌─────────────────────────────┐
│           React             │
│       Presentation          │
└──────────────┬──────────────┘
               │
         View Models
               │
┌──────────────▼──────────────┐
│       Frontend State        │
└──────────────┬──────────────┘
               │
          API / Events
               │
┌──────────────▼──────────────┐
│        Game Engine          │
│      Authoritative Logic    │
└──────────────┬──────────────┘
               │
┌──────────────▼──────────────┐
│          Database           │
└─────────────────────────────┘
```

---

# 93. Golden Rule

The frontend may ask:

> "Can I use Fireball?"

The backend answers:

> "Yes."

or:

> "No, insufficient Mana."

The frontend should never decide the authoritative answer itself.

---

# 94. Component Naming Convention

Use PascalCase:

```text
CharacterPanel
InventoryGrid
QuestObjective
CombatActionBar
```

Hooks:

```text
useCharacter
useInventory
useCombat
```

Services:

```text
characterService
inventoryService
combatService
```

Types:

```text
CharacterDTO
InventoryViewModel
CombatState
```

---

# 95. File Naming Convention

Recommended:

```text
CharacterPanel.tsx
CharacterPanel.test.tsx
CharacterPanel.module.css
```

or, for feature folders:

```text
CharacterPanel/
├── CharacterPanel.tsx
├── CharacterPanel.test.tsx
└── index.ts
```

Feature folders are preferred for complex components.

---

# 96. Barrel Exports

Use controlled barrel exports:

```ts
export { CharacterPanel } from "./CharacterPanel";
export { CharacterStats } from "./CharacterStats";
```

Avoid massive global barrels that create dependency problems.

---

# 97. Dependency Rule

Components should depend on abstractions where practical.

For example:

```text
Component
 ↓
useInventory()
 ↓
InventoryService
 ↓
API
```

rather than:

```text
Component
 ↓
fetch()
```

---

# 98. No Direct Database Access

The frontend must never directly connect to PostgreSQL or Prisma.

Incorrect:

```text
React → Prisma → Database
```

Correct:

```text
React
 ↓
API
 ↓
Game Server
 ↓
Prisma
 ↓
Database
```

---

# 99. No Game Logic Duplication

Avoid implementing authoritative rules twice.

Incorrect:

```text
Frontend calculates damage
Backend calculates damage
```

Correct:

```text
Backend calculates damage
Frontend displays damage
```

Client-side calculations may be used for:

```text
Preview
Formatting
UX hints
```

but must never be authoritative.

---

# 100. Example: Ability Preview

Frontend may display:

```text
Fireball

Estimated Damage:
80–120

Mana:
20
```

The backend remains authoritative.

Actual result:

```text
Damage:
107
```

---

# 101. Example: Inventory

Frontend:

```text
Use Potion
```

Backend:

```text
Validate item
Validate ownership
Validate quantity
Apply effect
Remove item
Save state
```

Frontend:

```text
Receive updated inventory
Render new quantity
```

---

# 102. Example: Quest

Frontend:

```text
Complete Quest
```

Backend:

```text
Validate objectives
Validate requirements
Calculate rewards
Apply rewards
Complete quest
```

Frontend:

```text
Show completion
Display rewards
Refresh quest state
```

---

# 103. Frontend Architecture Summary

```text
                    WORLD SEED
                       │
                 Application
                       │
                Application Shell
                       │
        ┌──────────────┼──────────────┐
        │              │              │
      Screens       Overlays       Modals
        │
   Feature Components
        │
   Game Components
        │
   UI Components
        │
   View Models
        │
      State
        │
 API / WebSocket Services
        │
   Game Engine
        │
      Database
```

---

# 104. Implementation Priority

Build the architecture in this order:

## Phase 1 — Foundation

```text
[ ] Vite + React + TypeScript
[ ] Application entry
[ ] Routing
[ ] Global providers
[ ] Error boundary
[ ] Design tokens
```

## Phase 2 — UI Foundation

```text
[ ] Button
[ ] Panel
[ ] Card
[ ] Modal
[ ] Tooltip
[ ] Tabs
[ ] ProgressBar
[ ] Badge
```

## Phase 3 — Application Shell

```text
[ ] ApplicationShell
[ ] TopBar
[ ] Navigation
[ ] MainContent
[ ] NotificationLayer
[ ] ModalLayer
```

## Phase 4 — State

```text
[ ] Session state
[ ] Character state
[ ] Inventory state
[ ] World state
[ ] Quest state
[ ] Dialogue state
[ ] Combat state
```

## Phase 5 — Services

```text
[ ] API client
[ ] Authentication
[ ] Character API
[ ] Inventory API
[ ] World API
[ ] Quest API
[ ] Combat API
[ ] Realtime events
```

## Phase 6 — Game UI

```text
[ ] Character
[ ] Inventory
[ ] Equipment
[ ] World
[ ] Quests
[ ] Dialogue
[ ] Skills
[ ] Combat
```

## Phase 7 — Polish

```text
[ ] Animations
[ ] Accessibility
[ ] Responsive layouts
[ ] Performance
[ ] Developer tools
[ ] Error states
[ ] Loading states
```

---

# 105. Completion Criteria

The frontend architecture is considered established when:

```text
[ ] Application Shell exists
[ ] Routing exists
[ ] UI component library exists
[ ] Game component library exists
[ ] State architecture exists
[ ] API layer exists
[ ] Realtime layer exists
[ ] View Models are defined
[ ] Error boundaries exist
[ ] Loading/error states exist
[ ] Theme system exists
[ ] Accessibility foundations exist
[ ] Components have clear ownership
[ ] No direct database access exists
[ ] No authoritative game logic exists in React
```

---

# 106. Final Architectural Principle

World Seed should treat the frontend as a **game client**, not as the game engine.

The frontend's job is to create a responsive, understandable, immersive interface around the systems defined by the engine.

The fundamental data flow is:

```text
                 PLAYER
                    │
                    ▼
               FRONTEND UI
                    │
                    ▼
                COMMAND
                    │
                    ▼
              GAME ENGINE
                    │
            ┌───────┴───────┐
            ▼               ▼
          STATE           EVENT
            │               │
            └───────┬───────┘
                    ▼
               FRONTEND
                    │
                    ▼
                 PLAYER
```

This separation allows World Seed to eventually support multiple clients — such as a web client, desktop client, mobile client, or future 2D/pixel-art client — without rewriting the underlying game systems.

**The engine owns the world.  
The frontend presents the world.  
The player interacts through the frontend.**
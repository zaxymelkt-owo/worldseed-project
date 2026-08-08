# WORLD SEED

## Coding Standards, Project Conventions & AI Development Guidelines

**Project:** World Seed  
**Document:** Coding Standards, Project Conventions & AI Development Guidelines  
**Version:** 1.0  
**Status:** Development Standard  
**Primary Language:** TypeScript  
**Frontend:** React + Vite  
**Backend:** TypeScript  
**Database:** PostgreSQL + Prisma  
**Target Environment:** macOS Development / Web Application  
**Primary Development Tools:** VS Code / Claude Code / GitHub

---

# 1. Purpose

This document establishes the development rules for **World Seed**.

It exists to ensure that:

- Human developers can understand the code.
    
- AI coding agents produce consistent implementations.
    
- Frontend and backend systems remain separated.
    
- Game logic remains authoritative within the game engine.
    
- Database logic remains isolated.
    
- Content remains data-driven.
    
- Features remain modular.
    
- Technical debt is minimized.
    
- Future developers can extend the project without rewriting existing systems.
    

This document is authoritative for implementation conventions unless a more specific architecture document overrides it.

---

# 2. Core Development Philosophy

World Seed follows five fundamental principles:

```text
1. Data-driven design
2. Separation of concerns
3. Server/engine authority
4. Modular systems
5. Explicit interfaces
```

---

# 3. The Golden Rule

> **Never solve a problem at the wrong architectural layer.**

For example:

```text
UI problem
→ Frontend

Game-rule problem
→ Game Engine

Persistence problem
→ Database / Repository

Content problem
→ Content Definition

Networking problem
→ API / Realtime Layer
```

Do not place functionality wherever it is most convenient.

Place it where it logically belongs.

---

# 4. Authority Hierarchy

World Seed uses the following authority hierarchy:

```text
                    DATABASE
                       │
                       ▼
                 GAME ENGINE
                       │
                       ▼
                  API / EVENTS
                       │
                       ▼
                   FRONTEND
                       │
                       ▼
                     USER
```

The frontend is never the ultimate authority over game state.

---

# 5. Game Engine Authority

The game engine is authoritative over:

```text
Character progression
Statistics
Damage
Healing
Mana
Stamina
Experience
Levels
Classes
Skills
Abilities
Items
Equipment
Inventory ownership
Currency
Quests
Quest completion
NPC behavior
Combat
World state
Movement validation
Status effects
Cooldowns
Rewards
Random outcomes
```

The frontend displays these values.

---

# 6. Frontend Authority

The frontend owns:

```text
Presentation
Navigation
UI state
Visual effects
Animations
Input
Menus
Panels
Tooltips
Client-side formatting
Temporary interaction state
```

The frontend does not own authoritative game rules.

---

# 7. Database Authority

The database owns persistence.

It should store things such as:

```text
Users
Players
Characters
Inventory
Equipment
Progression
Quest state
World persistence
Accounts
Sessions
Content references
```

The database should not become the game's primary logic layer.

---

# 8. Never Put Game Logic in Prisma

Do not implement game rules through database queries.

Bad:

```ts
await prisma.character.update({
  data: {
    level: character.level + 1
  }
});
```

when the level-up rules belong to the engine.

Instead:

```text
Command
 ↓
Game Engine
 ↓
Calculate progression
 ↓
Validate
 ↓
Persist resulting state
```

---

# 9. Repository Structure

The project should eventually follow a structure similar to:

```text
world-seed/
│
├── apps/
│   ├── frontend/
│   └── backend/
│
├── packages/
│   ├── content/
│   ├── shared/
│   ├── engine/
│   └── config/
│
├── prisma/
│
├── docs/
│
├── scripts/
│
├── tests/
│
├── .env.example
├── package.json
├── tsconfig.json
└── README.md
```

The exact monorepo implementation may change, but separation between application layers must remain.

---

# 10. Documentation Structure

Documentation should be stored under:

```text
docs/
```

Recommended categories:

```text
docs/
├── frontend/
├── backend/
├── engine/
├── database/
├── content/
├── api/
├── development/
└── architecture/
```

---

# 11. Naming Convention

Use descriptive names.

Prefer:

```text
CharacterStatsPanel
InventoryRepository
CombatEngine
QuestService
AbilityDefinition
```

Avoid:

```text
Thing
Manager2
Helper
Utils2
Stuff
Temp
NewSystem
FinalVersion
```

---

# 12. TypeScript Naming

### Variables

Use camelCase:

```ts
const characterLevel = 10;
const activeQuest = getQuest();
```

### Functions

Use camelCase:

```ts
calculateDamage();
validateAbility();
getCharacter();
```

### Classes

Use PascalCase:

```ts
class CombatEngine {}
class CharacterService {}
```

### Interfaces / Types

Use PascalCase:

```ts
interface CharacterState {}
type AbilityDefinition = {};
```

---

# 13. Boolean Naming

Boolean values should communicate their meaning.

Good:

```ts
isAlive
isEquipped
isLocked
hasMana
canAttack
```

Bad:

```ts
alive
locked
mana
attack
```

---

# 14. IDs

IDs should be explicit.

Prefer:

```ts
characterId
itemId
questId
abilityId
npcId
locationId
```

Avoid:

```ts
id1
thingId
dataId
objectId
```

unless the context is completely obvious.

---

# 15. Type Safety

World Seed should use TypeScript strictly.

Avoid:

```ts
any
```

unless there is a documented reason.

Prefer:

```ts
unknown
```

followed by validation.

---

# 16. No Silent Type Escapes

Avoid:

```ts
const data = response as Character;
```

when the response has not actually been validated.

Prefer:

```text
Raw Data
 ↓
Validation
 ↓
Typed Data
```

---

# 17. Shared Types

Types shared between frontend and backend should live in a shared package.

Examples:

```text
CharacterDTO
ItemDTO
QuestDTO
AbilityDTO
CombatStateDTO
```

Do not duplicate the same interface independently in multiple applications.

---

# 18. Database Types vs Game Types

Do not automatically expose Prisma models to the frontend.

Use:

```text
Prisma Model
 ↓
Repository
 ↓
Game Model
 ↓
DTO
 ↓
Frontend View Model
```

This prevents the database schema from becoming the public API.

---

# 19. Content Definitions

Game content should be data-driven.

Examples:

```text
Items
Abilities
Skills
Classes
Races
NPCs
Quests
Locations
Enemies
Status Effects
```

should generally be represented as definitions rather than hardcoded logic.

---

# 20. Avoid Hardcoded Content

Bad:

```ts
if (item.id === "iron_sword") {
  damage += 10;
}
```

Prefer:

```ts
item.stats.attack
```

or:

```ts
item.effects
```

---

# 21. Content vs Logic

Content defines:

```text
What something is
```

Systems define:

```text
What something does
```

For example:

```text
Fireball Definition
→ cost = 20 Mana
→ baseDamage = 50
→ element = Fire
```

Combat Engine:

```text
Determines actual damage.
```

---

# 22. Game Systems Must Be Modular

Major systems should be isolated.

Examples:

```text
CombatSystem
InventorySystem
QuestSystem
DialogueSystem
ProgressionSystem
SkillSystem
AbilitySystem
WorldSystem
NPCSystem
```

A system should have a clear responsibility.

---

# 23. Avoid God Classes

Do not create:

```text
WorldSeedGameManager
```

containing every game mechanic.

Instead:

```text
GameEngine
├── CombatSystem
├── InventorySystem
├── QuestSystem
├── DialogueSystem
├── ProgressionSystem
└── WorldSystem
```

---

# 24. Dependency Direction

Dependencies should generally flow inward toward the domain.

```text
UI
 ↓
Application
 ↓
Engine/API
 ↓
Domain
 ↓
Infrastructure
```

Infrastructure should not control presentation.

---

# 25. Circular Dependencies

Avoid:

```text
A → B
B → C
C → A
```

If a circular dependency appears, reconsider the architecture.

---

# 26. Functions

Functions should generally do one understandable thing.

Bad:

```ts
processCharacter();
```

if it:

```text
loads character
calculates stats
updates inventory
completes quests
sends notifications
saves database
```

Split responsibilities.

---

# 27. Function Naming

Functions should describe actions.

Examples:

```ts
calculateDamage()
validateTarget()
equipItem()
completeQuest()
grantExperience()
moveCharacter()
```

---

# 28. Pure Functions

Prefer pure functions for calculations.

Example:

```ts
calculateDamage(
  attacker,
  ability,
  defender
)
```

should ideally not modify database state.

---

# 29. Side Effects

Side effects should be explicit.

Examples:

```text
Database writes
Network requests
Logging
Events
File operations
```

Keep them outside pure calculations where practical.

---

# 30. Game Commands

Game-changing actions should use explicit commands.

Examples:

```text
CreateCharacterCommand
EquipItemCommand
UseAbilityCommand
AcceptQuestCommand
CompleteQuestCommand
MoveCharacterCommand
```

---

# 31. Commands Should Be Validated

Every command should validate:

```text
Actor
Permissions
Target
State
Requirements
Resources
Cooldowns
Rules
```

before modifying game state.

---

# 32. Events

Events communicate that something happened.

Examples:

```text
CharacterCreated
ItemEquipped
AbilityUsed
QuestCompleted
CharacterLeveledUp
CombatStarted
CombatEnded
```

Commands request.

Events report.

---

# 33. Command vs Event

Use:

```text
COMMAND
"Do this."
```

and:

```text
EVENT
"This happened."
```

Do not confuse the two.

---

# 34. Error Handling

Errors should be intentional and typed.

Avoid generic:

```ts
throw new Error("Something went wrong");
```

when a meaningful error exists.

Prefer:

```ts
InsufficientManaError
InvalidTargetError
ItemNotOwnedError
QuestRequirementsNotMetError
```

---

# 35. Player-Facing Errors

Internal errors should not be exposed directly.

Backend:

```text
InsufficientManaError
```

Frontend:

```text
Not enough Mana to use Fireball.
```

---

# 36. Logging

Use structured logging.

Useful categories:

```text
INFO
WARN
ERROR
DEBUG
```

Development logs may include detailed engine state.

Production logs should avoid sensitive information.

---

# 37. No Secrets in Source Code

Never commit:

```text
Passwords
API keys
Database credentials
JWT secrets
Private tokens
Service credentials
```

Use:

```text
.env
.env.local
```

and provide:

```text
.env.example
```

---

# 38. Environment Variables

Environment variables should be documented.

Example:

```text
DATABASE_URL=
API_URL=
VITE_API_URL=
SESSION_SECRET=
```

Never commit actual production values.

---

# 39. Git Branching

Recommended:

```text
main
 └── development
      ├── feature/character-ui
      ├── feature/inventory
      ├── feature/combat
      └── fix/inventory-sync
```

Feature branches should remain focused.

---

# 40. Commit Messages

Use descriptive commits.

Recommended format:

```text
feat: add character stats panel
fix: correct inventory synchronization
refactor: separate combat calculation
docs: add API contract
test: add inventory service tests
chore: update dependencies
```

---

# 41. Commit Scope

Avoid giant commits such as:

```text
"implemented everything"
```

Prefer:

```text
feat: add inventory state
feat: add inventory grid
feat: add item details panel
feat: connect inventory API
```

---

# 42. Pull Requests

A PR should explain:

```text
What changed?
Why?
How was it tested?
Are there architectural implications?
```

---

# 43. AI Development Rule

AI coding agents must treat the documentation as the primary specification.

Before modifying code, an AI agent should:

```text
1. Inspect the repository.
2. Locate relevant documentation.
3. Identify existing architecture.
4. Reuse existing systems.
5. Make the smallest appropriate change.
6. Run tests/type checking.
7. Report what changed.
```

---

# 44. AI Must Not Invent Architecture

An AI agent should not create a new:

```text
State system
API pattern
Database abstraction
Component framework
Game manager
Content format
```

when an existing system already fulfills the requirement.

---

# 45. AI Repository Inspection

Before implementing a feature, inspect:

```text
package.json
tsconfig.json
src/
docs/
prisma/
existing tests
existing services
existing components
```

Understand the project before changing it.

---

# 46. AI Modification Rule

Prefer modifying existing code over creating parallel implementations.

Bad:

```text
InventoryService.ts
InventoryServiceNew.ts
InventoryManager.ts
InventoryHelper.ts
```

Good:

```text
InventoryService.ts
```

with appropriate improvements.

---

# 47. AI Refactoring Rule

Do not perform unrelated refactoring while implementing a feature unless it is necessary.

For example:

> "Add equipment slots"

should not automatically become:

```text
rewrite entire UI
replace state library
rename 200 files
rewrite API
```

Keep scope controlled.

---

# 48. AI Must Preserve Existing Behavior

Unless the specification explicitly changes behavior, existing functionality should remain intact.

---

# 49. AI Must Identify Conflicts

If implementation requirements conflict with existing architecture, the agent should:

```text
Identify conflict
Explain conflict
Recommend solution
Avoid silently choosing an incompatible architecture
```

---

# 50. AI Must Not Fake Implementations

Do not create placeholder code that appears complete.

Avoid:

```ts
return mockCharacter;
```

unless explicitly marked as development/test data.

---

# 51. TODO Policy

TODOs must be specific.

Bad:

```ts
// TODO: fix this
```

Good:

```ts
// TODO(engine): Replace temporary RNG implementation
// with deterministic seeded RNG before multiplayer testing.
```

---

# 52. Temporary Code

Temporary implementations should be clearly marked:

```ts
// TEMPORARY
// Reason:
// Replacement:
// Tracking issue:
```

Temporary code should have a removal path.

---

# 53. Testing Rule

New systems should receive tests.

At minimum:

```text
Core calculation
Validation
Important state transitions
Critical user actions
```

---

# 54. Game Engine Testing

Game logic should be testable without React.

For example:

```ts
const result = calculateDamage(...);

expect(result.damage).toBe(100);
```

No browser should be required.

---

# 55. Frontend Testing

UI tests should verify:

```text
Rendering
Interaction
Loading
Error states
Disabled states
Navigation
```

Do not use frontend tests to verify authoritative game calculations.

---

# 56. Integration Testing

Integration tests should verify:

```text
Frontend
 ↓
API
 ↓
Engine
 ↓
Persistence
```

for critical workflows.

---

# 57. Test Fixtures

Create reusable fixtures for:

```text
Character
Item
Quest
NPC
Ability
Combat
World
```

Avoid constructing massive objects manually in every test.

---

# 58. Deterministic Testing

Random game mechanics should support deterministic testing.

The engine should eventually support seeded RNG.

Example:

```text
Seed
 ↓
RNG
 ↓
Combat Calculation
```

This allows bugs to be reproduced.

---

# 59. Performance Rule

Do not optimize blindly.

First:

```text
Measure
 ↓
Identify bottleneck
 ↓
Optimize
 ↓
Measure again
```

---

# 60. Frontend Performance

Avoid:

```text
Unnecessary renders
Large unvirtualized lists
Repeated API calls
Huge bundles
Unoptimized assets
```

---

# 61. Backend Performance

Avoid:

```text
N+1 queries
Unnecessary database writes
Repeated calculations
Unbounded queries
Large payloads
```

---

# 62. Database Performance

Indexes should be created for frequently queried fields.

Examples may include:

```text
userId
playerId
characterId
worldId
questId
itemId
```

but indexes should be based on actual access patterns.

---

# 63. API Design

APIs should be explicit and predictable.

Prefer:

```text
GET    /characters/:id
POST   /characters
POST   /characters/:id/equipment
GET    /characters/:id/inventory
POST   /combat/:id/actions
```

rather than arbitrary endpoint naming.

The final API contract document will define the authoritative endpoints.

---

# 64. API Responses

Responses should have consistent structures.

Success:

```json
{
  "data": {}
}
```

Error:

```json
{
  "error": {
    "code": "INSUFFICIENT_MANA",
    "message": "Not enough Mana."
  }
}
```

The exact API schema will be defined separately.

---

# 65. Versioning

Major API changes should be versioned where necessary.

Potential structure:

```text
/api/v1/
```

Do not casually break existing contracts.

---

# 66. Backward Compatibility

Content and save data should be treated as persistent contracts.

Changes to:

```text
Character
Item
Quest
World
Save
```

must consider migration.

---

# 67. Save Compatibility

World Seed should eventually support:

```text
Save Version
Migration Version
```

Example:

```text
saveVersion: 3
```

A newer engine can migrate older saves.

---

# 68. Content Versioning

Content definitions should eventually support versions.

This becomes particularly important for:

```text
Live worlds
Persistent characters
Multiplayer
```

---

# 69. Security

Never trust the client.

The client can be modified.

Therefore:

```text
Frontend request
≠
Valid action
```

Every important operation must be validated server-side.

---

# 70. Security Examples

Never trust:

```text
Client-provided damage
Client-provided currency
Client-provided XP
Client-provided item ownership
Client-provided quest completion
Client-provided character statistics
```

---

# 71. Authentication

Authentication must be handled by the backend/session system.

The frontend should receive a session representation rather than database credentials.

---

# 72. Authorization

Authentication answers:

> Who are you?

Authorization answers:

> Are you allowed to do this?

Both must be enforced server-side.

---

# 73. Player vs Character

World Seed must maintain a strict distinction:

```text
User
 ↓
Player
 ↓
Character
```

A user account is not automatically a character.

A player may eventually own multiple characters.

---

# 74. Character Identity

A character should have a stable ID.

Never use the character's display name as its primary identity.

---

# 75. Content Identity

Likewise:

```text
itemId
abilityId
questId
npcId
locationId
```

must be stable identifiers.

Display names may change.

IDs should not.

---

# 76. Localization

Do not hardcode large amounts of player-facing text directly into components.

Prefer content/localization structures.

Example:

```text
quest.description
npc.dialogue
item.description
```

This will make future localization possible.

---

# 77. Formatting

Numbers, dates, currencies, and percentages should use centralized formatting utilities.

Avoid repeating formatting logic everywhere.

---

# 78. Accessibility

All frontend features should consider:

```text
Keyboard
Screen readers
Focus
Contrast
Reduced motion
Readable text
```

Accessibility should not be postponed until the end.

---

# 79. Documentation Comments

Do not comment obvious code.

Bad:

```ts
// Increment level
level++;
```

Good:

```ts
// Level progression is applied by the engine after
// the XP threshold is crossed.
```

Comments should explain **why**, not merely **what**.

---

# 80. Public API Documentation

Complex systems should document:

```text
Purpose
Inputs
Outputs
Errors
Side effects
Dependencies
```

---

# 81. Architecture Decision Records

Major architectural decisions should eventually be documented as ADRs.

Example:

```text
ADR-001: Use React for frontend
ADR-002: Use TypeScript for engine
ADR-003: Use Prisma for persistence
ADR-004: Use command/event architecture
ADR-005: Use data-driven content
```

---

# 82. Feature Development Process

Every major feature should follow:

```text
Requirement
 ↓
Design Document
 ↓
Data Model
 ↓
API Contract
 ↓
Engine Implementation
 ↓
Frontend Implementation
 ↓
Tests
 ↓
Integration
 ↓
Documentation
```

---

# 83. Small Feature Process

For smaller features:

```text
Requirement
 ↓
Implementation
 ↓
Test
 ↓
Documentation
```

Do not create unnecessary bureaucracy for trivial changes.

---

# 84. Definition of Done

A feature is not complete merely because it works once.

A feature is complete when:

```text
[ ] Implemented
[ ] Typed
[ ] Tested
[ ] Integrated
[ ] Error handled
[ ] Documented
[ ] No obvious regressions
[ ] No temporary debugging code
```

---

# 85. Feature Checklist

Before merging a feature:

```text
Architecture
[ ] Correct layer
[ ] Existing systems reused
[ ] No unnecessary duplication

Code
[ ] TypeScript passes
[ ] Naming follows standards
[ ] No unexplained any
[ ] No dead code

Testing
[ ] Tests added/updated
[ ] Tests pass
[ ] Edge cases considered

UI
[ ] Loading state
[ ] Error state
[ ] Empty state where applicable
[ ] Accessibility considered

Security
[ ] Client input validated
[ ] Authorization checked

Documentation
[ ] Relevant docs updated
```

---

# 86. Forbidden Patterns

The following should generally be considered architectural violations:

```text
Direct database access from React
Authoritative game calculations in React
Duplicating game rules across systems
Hardcoding content into generic systems
God classes
Circular dependencies
Unvalidated client authority
Secrets committed to Git
Silent any usage
Untracked temporary code
Duplicate services
Duplicate state systems
```

---

# 87. AI-Specific Forbidden Patterns

AI coding agents must not:

```text
Invent APIs without checking existing contracts
Create duplicate components unnecessarily
Replace libraries without approval
Rewrite major architecture without approval
Delete working systems to simplify implementation
Remove tests because they are inconvenient
Disable TypeScript checks
Disable linting
Ignore build errors
Hide errors with type assertions
Introduce mock data into production paths
```

---

# 88. When AI Should Ask for Direction

An AI agent should stop and request clarification when:

```text
Two architecture documents conflict.
A requested feature requires a major architecture change.
A database migration could destroy existing data.
A security boundary would be weakened.
The intended behavior cannot be inferred safely.
A destructive operation is required.
```

For ordinary implementation details, the agent should make the smallest reasonable choice consistent with this document.

---

# 89. Development Environment

The primary development environment is:

```text
macOS
VS Code
Node.js
TypeScript
Git
GitHub
```

The application should nevertheless remain portable.

Do not introduce macOS-specific runtime dependencies unless explicitly required.

---

# 90. Build Requirements

The project should eventually provide predictable commands such as:

```bash
npm install
npm run dev
npm run build
npm run test
npm run lint
npm run typecheck
```

The exact commands may vary with the final workspace configuration.

---

# 91. CI Requirements

Continuous integration should eventually verify:

```text
Install
TypeScript
Lint
Tests
Build
Database schema validation
```

A PR should not be considered healthy if the application cannot build.

---

# 92. Repository Health

Periodically remove:

```text
Unused dependencies
Dead files
Dead exports
Temporary scripts
Obsolete documentation
Unused assets
```

---

# 93. Development Priority

When choosing between:

```text
Fast implementation
Clean architecture
```

prefer:

> **The simplest architecture that remains correct and extensible.**

Do not over-engineer hypothetical future requirements.

---

# 94. World Seed Development Principle

World Seed is intended to grow substantially.

Therefore the project should optimize for:

```text
Extensibility
Clarity
Maintainability
Determinism
Testability
Data-driven design
```

rather than merely maximizing initial development speed.

---

# 95. The World Seed Rule

When adding a new feature, ask:

```text
Where does this belong?

What owns this state?

Who is authoritative?

Can this be data-driven?

Can this be reused?

How will the engine validate it?

How will the frontend display it?

How will it be tested?

How will it be saved?
```

If those questions have clear answers, implementation should be straightforward.

---

# 96. Final Architecture

The intended World Seed architecture is:

```text
                         WORLD SEED
                             │
        ┌────────────────────┼────────────────────┐
        │                    │                    │
     FRONTEND             ENGINE              CONTENT
        │                    │                    │
        │              ┌─────┼─────┐              │
        │              │     │     │              │
        │           Combat Quest World             │
        │              │     │     │              │
        └──────────────┼─────┼─────┼──────────────┘
                       │     │     │
                       ▼     ▼     ▼
                    GAME STATE
                       │
                       ▼
                    PERSISTENCE
                       │
                       ▼
                    DATABASE
```

---

# 97. Ultimate Development Rules

The following rules summarize the entire document:

### Rule 1

> **The engine owns game logic.**

### Rule 2

> **The database owns persistence, not game rules.**

### Rule 3

> **The frontend presents state; it does not own authoritative state.**

### Rule 4

> **Content should be data-driven whenever practical.**

### Rule 5

> **Prefer small, composable systems over giant managers.**

### Rule 6

> **Reuse existing architecture before creating new architecture.**

### Rule 7

> **Never trust client input.**

### Rule 8

> **Make important actions explicit through commands and events.**

### Rule 9

> **Test game logic independently from the UI.**

### Rule 10

> **AI agents must follow the project's architecture rather than inventing their own.**

---

# 98. Final AI Instruction

Any AI coding agent working on World Seed should treat this document and the project's other architecture documents as **binding implementation constraints**.

Before writing code:

```text
READ
 ↓
UNDERSTAND
 ↓
INSPECT EXISTING IMPLEMENTATION
 ↓
PLAN
 ↓
IMPLEMENT
 ↓
TEST
 ↓
VERIFY
```

The goal is not merely to make the requested feature work.

The goal is to make it work **as part of World Seed**.

---

# 99. Closing Principle

World Seed should be built as a collection of interconnected systems rather than one enormous application.

```text
Characters
     │
     ├── Progression
     ├── Skills
     ├── Equipment
     └── Inventory
              │
              ▼
            World
              │
       ┌──────┼──────┐
       ▼      ▼      ▼
     NPCs   Quests  Combat
       │      │      │
       └──────┼──────┘
              ▼
         Game Engine
              │
              ▼
          Persistence
```

Every system should have a clear owner.

Every important state transition should be explicit.

Every piece of content should be capable of evolving.

Every client should ultimately interact with the same authoritative world.

> **Build the systems so that World Seed can grow without having to be rebuilt.**
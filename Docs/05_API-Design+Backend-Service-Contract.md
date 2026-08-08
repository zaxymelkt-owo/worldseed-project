# WORLD SEED

## API Design & Backend Service Contract

**Project:** World Seed  
**Document:** API Design & Backend Service Contract  
**Version:** 1.0  
**Status:** Implementation Blueprint  
**Backend:** TypeScript / Node.js  
**Database:** PostgreSQL + Prisma  
**Frontend:** React + TypeScript

---

# 1. Purpose

This document defines how the World Seed frontend communicates with the backend.

It establishes:

- API structure
    
- Endpoints
    
- Request formats
    
- Response formats
    
- Authentication
    
- Character APIs
    
- Inventory APIs
    
- Equipment APIs
    
- World APIs
    
- Quest APIs
    
- Dialogue APIs
    
- Progression APIs
    
- Combat APIs
    
- Error handling
    
- Validation
    
- Transactions
    
- WebSocket responsibilities
    

The goal is to ensure the frontend and backend can be developed independently without constantly changing the underlying contract.

---

# 2. Architecture

World Seed uses:

```text
React Frontend
      │
      │ HTTPS / WebSocket
      ▼
Backend API
      │
      ├── Authentication
      ├── Character Service
      ├── Inventory Service
      ├── Quest Service
      ├── World Service
      ├── Dialogue Service
      ├── Progression Service
      └── Combat Service
      │
      ▼
Prisma
      │
      ▼
PostgreSQL
```

The frontend must never directly access Prisma or PostgreSQL.

---

# 3. API Style

The initial API will use REST.

Base URL:

```text
/api/v1
```

Examples:

```text
GET    /api/v1/characters
GET    /api/v1/characters/:id
POST   /api/v1/characters
PATCH  /api/v1/characters/:id

GET    /api/v1/world
GET    /api/v1/quests
POST   /api/v1/quests/:id/accept
```

Real-time systems such as combat and multiplayer state will use WebSockets.

---

# 4. API Versioning

All public endpoints begin with:

```text
/api/v1
```

Future breaking changes become:

```text
/api/v2
```

Do not silently change the meaning of a `v1` endpoint.

---

# 5. Response Standard

Successful responses should use:

```json
{
  "success": true,
  "data": {}
}
```

Collection:

```json
{
  "success": true,
  "data": [],
  "meta": {
    "page": 1,
    "limit": 50,
    "total": 100
  }
}
```

---

# 6. Error Standard

Errors use:

```json
{
  "success": false,
  "error": {
    "code": "CHARACTER_NOT_FOUND",
    "message": "Character could not be found."
  }
}
```

Optional details:

```json
{
  "success": false,
  "error": {
    "code": "VALIDATION_ERROR",
    "message": "The request contains invalid data.",
    "details": {
      "name": "Character name is required."
    }
  }
}
```

---

# 7. HTTP Status Codes

Use:

```text
200 OK
201 Created
204 No Content
400 Bad Request
401 Unauthorized
403 Forbidden
404 Not Found
409 Conflict
422 Unprocessable Entity
429 Too Many Requests
500 Internal Server Error
```

---

# 8. Authentication

The API should eventually support:

```text
POST /api/v1/auth/register
POST /api/v1/auth/login
POST /api/v1/auth/logout
POST /api/v1/auth/refresh
GET  /api/v1/auth/me
```

Authentication should produce an authenticated user context.

Conceptually:

```text
Request
 ↓
Authentication Middleware
 ↓
User
 ↓
Player
 ↓
Character
```

---

# 9. Authentication Context

Backend requests should have access to:

```ts
interface AuthContext {
  userId: string;
  playerId: string;
}
```

Do not trust a frontend-supplied `userId`.

The backend derives the authenticated user from the authentication mechanism.

---

# 10. Character API

## List Characters

```http
GET /api/v1/characters
```

Response:

```json
{
  "success": true,
  "data": [
    {
      "id": "uuid",
      "name": "Aster",
      "level": 12,
      "race": {
        "id": "human",
        "name": "Human"
      },
      "location": {
        "id": "starter_village",
        "name": "Starter Village"
      }
    }
  ]
}
```

---

# 11. Get Character

```http
GET /api/v1/characters/:characterId
```

The response should support the Character UI.

Example:

```json
{
  "success": true,
  "data": {
    "id": "uuid",
    "name": "Aster",
    "level": 12,
    "experience": 4500,

    "race": {},
    "classes": [],
    "attributes": [],
    "resources": [],

    "skills": [],
    "abilities": [],

    "equipment": {},
    "location": {}
  }
}
```

---

# 12. Character Creation

```http
POST /api/v1/characters
```

Request:

```json
{
  "name": "Aster",
  "raceId": "human",
  "classId": "warrior"
}
```

Backend:

```text
Validate request
 ↓
Validate race
 ↓
Validate class
 ↓
Create character
 ↓
Generate starting state
 ↓
Create inventory
 ↓
Create equipment
 ↓
Grant starting items
 ↓
Place character
 ↓
Return character
```

This must be a database transaction.

---

# 13. Character Update

```http
PATCH /api/v1/characters/:characterId
```

Only fields that are actually player-editable should be exposed.

For example:

```json
{
  "name": "New Name"
}
```

Do **not** allow:

```json
{
  "level": 999,
  "experience": 999999999
}
```

through a generic character update endpoint.

Progression must go through game services.

---

# 14. Character Progression API

## Get Progression

```http
GET /api/v1/characters/:id/progression
```

Response:

```json
{
  "success": true,
  "data": {
    "level": 12,
    "experience": 4500,
    "nextLevelExperience": 6000,
    "classes": [],
    "skills": [],
    "abilities": [],
    "evolutions": []
  }
}
```

---

# 15. Add Skill Experience

The frontend should **not** directly modify skill XP.

Instead:

```text
Gameplay Event
 ↓
Backend
 ↓
Skill Service
 ↓
Skill XP calculation
 ↓
Database
```

Possible internal endpoint:

```text
POST /api/v1/characters/:id/skills/:skillId/use
```

However, many skill events should originate from gameplay services rather than user requests.

---

# 16. Ability API

```http
GET /api/v1/characters/:id/abilities
```

Response:

```json
{
  "success": true,
  "data": [
    {
      "id": "fireball",
      "name": "Fireball",
      "level": 3,
      "cooldown": 0,
      "available": true
    }
  ]
}
```

---

# 17. Ability Usage

```http
POST /api/v1/characters/:id/abilities/:abilityId/use
```

Request:

```json
{
  "targetId": "enemy-uuid"
}
```

Backend verifies:

```text
Character exists
 ↓
Ability unlocked
 ↓
Ability usable
 ↓
Cooldown available
 ↓
Resource available
 ↓
Target valid
 ↓
Execute ability
 ↓
Apply effects
 ↓
Create event
```

The frontend should never calculate authoritative damage.

---

# 18. Race Evolution API

```http
GET /api/v1/characters/:id/evolutions
```

Response:

```json
{
  "success": true,
  "data": [
    {
      "id": "high_elf",
      "name": "High Elf",
      "available": false,
      "requirements": [
        {
          "type": "level",
          "required": 20,
          "current": 15
        }
      ]
    }
  ]
}
```

---

# 19. Perform Evolution

```http
POST /api/v1/characters/:id/evolve
```

Request:

```json
{
  "evolutionId": "high_elf"
}
```

The service validates all requirements.

Never trust:

```json
{
  "requirementsMet": true
}
```

from the frontend.

---

# 20. Inventory API

## Get Inventory

```http
GET /api/v1/characters/:id/inventory
```

Response:

```json
{
  "success": true,
  "data": {
    "capacity": 40,
    "slots": [
      {
        "slot": 0,
        "item": {
          "id": "uuid",
          "definitionId": "iron_sword",
          "name": "Iron Sword",
          "quantity": 1
        }
      }
    ]
  }
}
```

---

# 21. Move Item

```http
POST /api/v1/characters/:id/inventory/move
```

Request:

```json
{
  "itemId": "uuid",
  "targetSlot": 12
}
```

Backend validates:

```text
Item belongs to character
 ↓
Slot exists
 ↓
Slot available
 ↓
Move item
```

---

# 22. Use Item

```http
POST /api/v1/characters/:id/items/:itemId/use
```

Examples:

```text
Potion
Food
Quest Item
Consumable
Tool
```

The backend determines the actual effect.

---

# 23. Equipment API

## Get Equipment

```http
GET /api/v1/characters/:id/equipment
```

---

# 24. Equip Item

```http
POST /api/v1/characters/:id/equipment/equip
```

Request:

```json
{
  "itemId": "uuid",
  "slot": "MAIN_HAND"
}
```

Backend checks:

```text
Item belongs to character
 ↓
Item is equippable
 ↓
Character can use item
 ↓
Slot is valid
 ↓
Remove existing item if necessary
 ↓
Equip item
 ↓
Recalculate derived stats
```

This should be transactional.

---

# 25. Unequip Item

```http
POST /api/v1/characters/:id/equipment/unequip
```

Request:

```json
{
  "slot": "MAIN_HAND"
}
```

---

# 26. World API

## Get World

```http
GET /api/v1/world
```

Returns high-level world information.

---

# 27. Get Location

```http
GET /api/v1/world/locations/:locationId
```

Response:

```json
{
  "success": true,
  "data": {
    "id": "starter_village",
    "name": "Starter Village",
    "zone": {},
    "description": "...",
    "npcs": [],
    "exits": []
  }
}
```

---

# 28. Move Character

```http
POST /api/v1/characters/:id/move
```

Request:

```json
{
  "locationId": "forest_entrance"
}
```

Backend validates:

```text
Location exists
 ↓
Character can travel there
 ↓
Travel requirements
 ↓
Update character location
 ↓
Create world event
```

---

# 29. World State

```http
GET /api/v1/world/state
```

Returns:

```json
{
  "success": true,
  "data": {
    "gameTime": 12450,
    "season": "SPRING",
    "weather": "CLEAR",
    "activeEvents": []
  }
}
```

---

# 30. Quest API

## Available Quests

```http
GET /api/v1/characters/:id/quests/available
```

---

# 31. Active Quests

```http
GET /api/v1/characters/:id/quests/active
```

---

# 32. Quest Details

```http
GET /api/v1/quests/:questId
```

---

# 33. Accept Quest

```http
POST /api/v1/characters/:id/quests/:questId/accept
```

Backend validates:

```text
Quest exists
 ↓
Quest available
 ↓
Prerequisites met
 ↓
Character has not exceeded limits
 ↓
Create CharacterQuest
```

---

# 34. Quest Objective Progress

The frontend should primarily receive progress updates.

Example:

```json
{
  "objectiveId": "kill_slimes",
  "current": 7,
  "required": 10,
  "completed": false
}
```

Gameplay systems should update objectives.

For example:

```text
Combat Service
 ↓
Enemy defeated
 ↓
Quest Service
 ↓
Check active objectives
 ↓
Increment progress
```

---

# 35. Complete Quest

```http
POST /api/v1/characters/:id/quests/:questId/complete
```

The backend verifies all objectives.

The frontend cannot force completion.

---

# 36. NPC API

```http
GET /api/v1/npcs/:npcId
```

Response:

```json
{
  "success": true,
  "data": {
    "id": "mira",
    "name": "Mira",
    "location": {},
    "faction": {},
    "dialogues": []
  }
}
```

---

# 37. Dialogue API

## Start Dialogue

```http
POST /api/v1/dialogue/start
```

Request:

```json
{
  "npcId": "mira",
  "characterId": "uuid"
}
```

Response:

```json
{
  "success": true,
  "data": {
    "sessionId": "uuid",
    "node": {
      "id": "greeting",
      "speaker": "Mira",
      "text": "Welcome."
    },
    "choices": []
  }
}
```

---

# 38. Dialogue Choice

```http
POST /api/v1/dialogue/:sessionId/choice
```

Request:

```json
{
  "choiceId": "ask_about_quest"
}
```

The backend evaluates:

```text
Conditions
 ↓
Choice
 ↓
Effects
 ↓
Next dialogue node
```

---

# 39. Dialogue Effects

Dialogue may produce:

```text
Quest acceptance
Quest progress
Items
Currency
Reputation
Relationships
World events
Character flags
Unlocks
```

These effects should execute through backend services.

---

# 40. Reputation API

```http
GET /api/v1/characters/:id/reputation
```

Response:

```json
{
  "success": true,
  "data": [
    {
      "factionId": "adventurers_guild",
      "value": 125,
      "rank": "FRIENDLY"
    }
  ]
}
```

---

# 41. Combat API

Combat should be split between REST and WebSockets.

REST handles:

```text
Create combat
Get combat state
Surrender
Historical combat data
```

WebSockets handle:

```text
Actions
Turns
Damage
Animations/events
State changes
```

---

# 42. Start Combat

```http
POST /api/v1/combat/start
```

Request:

```json
{
  "characterId": "uuid",
  "targetId": "enemy-uuid"
}
```

Response:

```json
{
  "success": true,
  "data": {
    "combatId": "uuid",
    "state": "ACTIVE"
  }
}
```

---

# 43. Combat WebSocket

Conceptually:

```text
wss://api.worldseed.game/ws
```

Messages:

```json
{
  "type": "combat.action",
  "combatId": "uuid",
  "data": {
    "abilityId": "fireball",
    "targetId": "enemy"
  }
}
```

---

# 44. Combat Events

Server sends:

```json
{
  "type": "combat.event",
  "data": {
    "event": "DAMAGE",
    "actorId": "player",
    "targetId": "enemy",
    "amount": 42
  }
}
```

The frontend uses this to update the Combat UI.

---

# 45. Server Authority

World Seed must use a server-authoritative model.

The client may request:

```text
"Use Fireball."
```

The server decides:

```text
Can they use Fireball?
 ↓
Is target valid?
 ↓
Is cooldown ready?
 ↓
Is mana sufficient?
 ↓
Calculate damage
 ↓
Apply damage
 ↓
Broadcast result
```

Never trust client-side combat calculations.

---

# 46. Game Events

Important actions should produce events.

Examples:

```text
CHARACTER_CREATED
LEVEL_UP
ITEM_ACQUIRED
ITEM_EQUIPPED
ITEM_USED
QUEST_ACCEPTED
QUEST_COMPLETED
ABILITY_USED
ENEMY_DEFEATED
CHARACTER_EVOLVED
DIALOGUE_COMPLETED
LOCATION_CHANGED
```

---

# 47. Event Structure

```json
{
  "type": "CHARACTER_EVOLVED",
  "actorId": "uuid",
  "targetId": "uuid",
  "data": {
    "oldRace": "human",
    "newRace": "high_elf"
  },
  "timestamp": "2026-08-07T00:00:00Z"
}
```

Events provide:

```text
Audit history
Analytics
Quest triggers
Achievements
Notifications
World reactions
Debugging
```

---

# 48. Service Architecture

Backend services:

```text
AuthService
CharacterService
ProgressionService
InventoryService
EquipmentService
ItemService
WorldService
QuestService
DialogueService
NPCService
FactionService
ReputationService
CombatService
AbilityService
EconomyService
AchievementService
EventService
```

---

# 49. Service Responsibility

Each service owns its domain.

Example:

```text
InventoryService
```

handles:

```text
Add item
Remove item
Move item
Stack items
Split stacks
Validate inventory capacity
```

It should not handle:

```text
Quest progression
Combat damage
Dialogue
```

---

# 50. Controller Responsibility

Controllers should remain thin.

Bad:

```text
Controller
 ├── validates race
 ├── calculates stats
 ├── creates inventory
 ├── creates equipment
 ├── grants items
 └── writes database
```

Good:

```text
Controller
    ↓
Validate request
    ↓
CharacterService.create()
```

The service owns the operation.

---

# 51. Repository Responsibility

Repositories handle database access.

Example:

```ts
characterRepository.findById()
characterRepository.create()
characterRepository.update()
```

Repositories should not decide game rules.

---

# 52. Recommended Backend Structure

```text
src/
│
├── api/
│   ├── routes/
│   ├── controllers/
│   └── middleware/
│
├── services/
│   ├── character/
│   ├── inventory/
│   ├── equipment/
│   ├── progression/
│   ├── quests/
│   ├── dialogue/
│   ├── world/
│   └── combat/
│
├── repositories/
│
├── schemas/
│   └── zod/
│
├── websocket/
│
├── events/
│
├── utils/
│
└── server.ts
```

---

# 53. Request Validation

Every externally supplied request should be validated before reaching a service.

Example:

```ts
const CreateCharacterSchema = z.object({
  name: z.string().min(1).max(32),
  raceId: z.string(),
  classId: z.string(),
});
```

---

# 54. Validation Flow

```text
HTTP Request
     ↓
Authentication
     ↓
Rate Limit
     ↓
Zod Validation
     ↓
Controller
     ↓
Service
     ↓
Repository
     ↓
Prisma
```

---

# 55. Authorization

Authentication asks:

> Who are you?

Authorization asks:

> Are you allowed to do this?

Example:

```text
User A
 ↓
Character A
```

User A cannot modify:

```text
Character B
```

even if User A knows Character B's UUID.

Every character endpoint must verify ownership or appropriate permissions.

---

# 56. Administrative APIs

Administrative functionality should be separated.

Example:

```text
/api/v1/admin/...
```

Potential endpoints:

```text
POST /admin/items
PATCH /admin/items/:id
POST /admin/quests
PATCH /admin/npcs/:id
POST /admin/world/events
```

These should require elevated permissions.

---

# 57. Rate Limiting

Public endpoints should eventually use rate limits.

Especially:

```text
Authentication
Dialogue
Character creation
Combat actions
Item usage
Trading
```

The exact limits should be configured separately from the API contract.

---

# 58. Pagination

Large collections should never return unlimited data.

Use:

```text
?page=1&limit=50
```

or cursor pagination for larger datasets.

Examples:

```text
Game events
Combat history
Transactions
Inventory history
Quest history
```

---

# 59. Caching

Static definitions are good candidates for caching:

```text
Races
Classes
Items
Abilities
Skills
Quest Definitions
Dialogue Definitions
```

Runtime state should generally remain authoritative in the database/server.

---

# 60. API DTOs

Do not expose Prisma models directly to the frontend.

Instead:

```text
Prisma Model
     ↓
Service
     ↓
DTO
     ↓
API Response
```

This prevents database implementation details from becoming frontend dependencies.

---

# 61. Example DTO

Instead of exposing the entire Prisma `Character`:

```ts
interface CharacterSummaryDTO {
  id: string;
  name: string;
  level: number;

  race: {
    id: string;
    name: string;
  };

  location: {
    id: string;
    name: string;
  };
}
```

---

# 62. Full Character DTO

The Character screen may request:

```text
Character
 ├── Identity
 ├── Race
 ├── Classes
 ├── Level
 ├── Experience
 ├── Attributes
 ├── Resources
 ├── Skills
 ├── Abilities
 ├── Equipment
 ├── Status Effects
 └── Location
```

The backend can provide a specialized endpoint rather than forcing the frontend to make 12 requests.

---

# 63. UI-Oriented Endpoints

Some endpoints should be designed around actual UI needs.

Example:

```http
GET /api/v1/characters/:id/dashboard
```

This could return:

```text
Character Summary
Current HP
Current Mana
Level
XP
Location
Active Quests
Equipment
Status Effects
Available Actions
```

The endpoint is a read model, not necessarily a direct representation of a database model.

---

# 64. Frontend State Model

The frontend should separate:

```text
Server State
```

from:

```text
UI State
```

Server state:

```text
Character
Inventory
Quests
World
Combat
```

UI state:

```text
Selected tab
Open menu
Hovered item
Dialogue window state
Inventory sorting
Map zoom
```

---

# 65. Optimistic Updates

Use optimistic updates carefully.

Safe examples:

```text
Opening menu
Changing UI tabs
Sorting inventory
```

Avoid optimistic updates for:

```text
Damage
Currency
XP
Item ownership
Quest completion
Evolution
Equipment stats
```

Those should wait for server confirmation.

---

# 66. API Security Principle

The frontend is an untrusted client.

Even if the frontend says:

```json
{
  "damage": 999999
}
```

the server ignores it.

The client requests:

```text
Use Ability X on Target Y.
```

The server calculates the result.

---

# 67. Offline / Connection Handling

The frontend should expect:

```text
Connection lost
Request timeout
Server unavailable
WebSocket disconnect
Session expiration
```

The backend should provide consistent errors.

The frontend should never assume:

```text
request succeeded
```

until confirmation is received.

---

# 68. Logging

Backend logs should include:

```text
Request ID
User ID
Character ID
Endpoint
Duration
Success/failure
Error code
```

Avoid logging:

```text
Passwords
Authentication secrets
Sensitive tokens
```

---

# 69. Observability

Eventually integrate:

```text
Application Logs
Error Tracking
Performance Monitoring
Database Monitoring
WebSocket Monitoring
```

Critical game operations should be traceable.

---

# 70. API Testing

Each endpoint should have:

```text
Valid request test
Invalid request test
Unauthorized test
Forbidden test
Not-found test
Database failure test
Business-rule failure test
```

Example:

```text
POST /characters/:id/evolve
```

must test:

```text
Evolution valid
Evolution unavailable
Wrong race
Insufficient level
Missing item
Already evolved
Unauthorized character
```

---

# 71. Initial API Implementation Priority

Build in this order:

```text
1. Authentication
2. Character
3. Progression
4. Inventory
5. Equipment
6. World
7. Quests
8. NPC / Dialogue
9. Combat
10. Economy
11. Achievements
12. Administrative APIs
```

---

# 72. First Playable API Slice

The minimum functioning game loop should be:

```text
POST /auth/login
       ↓
GET /characters
       ↓
POST /characters
       ↓
GET /characters/:id
       ↓
GET /characters/:id/inventory
       ↓
GET /world/locations/:id
       ↓
GET /characters/:id/quests/available
```

This creates the foundation for connecting the frontend.

---

# 73. Second Playable Slice

Add:

```text
Dialogue
 ↓
Quest
 ↓
Combat
 ↓
Reward
 ↓
Inventory
 ↓
Experience
 ↓
Level Up
```

---

# 74. Third Playable Slice

Add:

```text
Equipment
 ↓
Stat changes
 ↓
Abilities
 ↓
Combat
 ↓
Loot
```

---

# 75. Fourth Playable Slice

Add World Seed's deeper systems:

```text
Race Evolution
Class Evolution
Power Systems
Relationships
Reputation
World Events
```

---

# 76. API Contract Principle

The API should expose **intent**, not raw database manipulation.

Good:

```text
POST /characters/:id/evolve
```

Bad:

```text
PATCH /characters/:id
{
  "raceId": "high_elf"
}
```

Good:

```text
POST /characters/:id/equipment/equip
```

Bad:

```text
PATCH /equipment/:id
```

The backend must control game state transitions.

---

# 77. Final Architecture

```text
                   WORLD SEED CLIENT
                          │
                    React / TS
                          │
                 REST + WebSocket
                          │
                   ┌──────▼──────┐
                   │ API Layer   │
                   └──────┬──────┘
                          │
                   ┌──────▼──────┐
                   │   Services  │
                   └──────┬──────┘
                          │
             ┌────────────┼────────────┐
             │            │            │
        Character      World        Combat
        Inventory      Quest        Dialogue
        Progression    Economy      NPC
             │            │            │
             └────────────┼────────────┘
                          │
                   ┌──────▼──────┐
                   │ Repositories│
                   └──────┬──────┘
                          │
                      Prisma
                          │
                    PostgreSQL
```

---

# 78. Definition of Done

The API layer is ready for frontend integration when:

```text
[ ] API server starts
[ ] Database connection works
[ ] Authentication works
[ ] API versioning exists
[ ] Request validation exists
[ ] Error format is standardized
[ ] Character creation works
[ ] Character retrieval works
[ ] Character progression works
[ ] Inventory retrieval works
[ ] Item movement works
[ ] Equipment works
[ ] World location retrieval works
[ ] Character movement works
[ ] Quest retrieval works
[ ] Quest acceptance works
[ ] Dialogue can begin
[ ] Dialogue choices work
[ ] Combat API exists
[ ] WebSocket architecture exists
[ ] Authorization prevents cross-player access
[ ] Transactions protect important operations
[ ] DTOs separate Prisma from frontend
[ ] API integration tests pass
```

---

# 79. Guiding Principle

World Seed's backend should follow one central rule:

> **The client requests actions. The server determines whether those actions are possible and what actually happens.**

The frontend describes the player's intent.

The backend owns the rules.

Prisma owns persistence.

PostgreSQL owns durable state.

This separation allows World Seed's mechanics to become increasingly complex without making the frontend responsible for game integrity.
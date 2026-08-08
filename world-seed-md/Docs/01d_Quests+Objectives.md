# World Seed

## Frontend Design Specification — Quests + Objectives

**Version:** 0.5.0  
**Status:** Design Draft  
**Scope:** Quest Journal + Objectives + Quest Tracking  
**Last Updated:** August 7, 2026

---

# 271. Quest System Philosophy

The Quest system answers:

> **"What am I trying to accomplish, why am I doing it, and what happens if I succeed?"**

The Quest UI should not make World Seed feel like a checklist simulator.

A quest can represent:

- A simple task
    
- A personal goal
    
- A story chapter
    
- A character relationship
    
- A world event
    
- A faction objective
    
- An investigation
    
- A dungeon expedition
    
- A hidden objective
    
- A multi-stage storyline
    
- A branching narrative
    
- A completely player-created objective
    

The frontend must therefore support both:

```text
Simple Quest
     ↓
"Gather 5 herbs"
```

and:

```text
Complex Quest
     ↓
Chapter
 ├── Objective
 ├── Hidden Objective
 ├── Choice
 ├── Branch
 ├── Consequence
 └── World Event
```

---

# 272. Quest System Relationship

Quests sit between several major World Seed systems.

```text
                       CHARACTER
                           │
                           │
                           ▼
NPC ────────────────► QUEST ◄──────────────── WORLD
│                       │                       │
│                       │                       │
▼                       ▼                       ▼
DIALOGUE             OBJECTIVES              MAP
                        │                       │
                        │                       │
                        ▼                       ▼
                    REWARDS ◄────────────── LOCATIONS
                        │
            ┌───────────┼───────────┐
            ▼           ▼           ▼
        Inventory    Skills     Character
```

The Quest system should therefore be designed as a **cross-system feature**.

---

# 273. Quest Types

World Seed should support configurable quest types.

Potential default types:

```text
Main Story
Side Quest
Character Quest
Faction Quest
World Quest
Event Quest
Dungeon Quest
Exploration Quest
Collection Quest
Hunting Quest
Crafting Quest
Delivery Quest
Investigation
Tutorial
Hidden Quest
Repeatable Quest
Daily Quest
Weekly Quest
```

The type system should be extensible.

---

# 274. Quest Categories

Quest type and quest category should be separate concepts.

Example:

```text
Type:
Character Quest

Category:
Romance
```

or:

```text
Type:
Side Quest

Category:
Exploration
```

This allows the UI to filter quests flexibly.

---

# 275. Quest States

A quest may exist in several states.

```text
Unavailable
     ↓
Available
     ↓
Accepted
     ↓
Active
     ↓
Completed
```

Alternative outcomes:

```text
Active
 ├── Completed
 ├── Failed
 ├── Abandoned
 ├── Expired
 └── Permanently Missed
```

The UI should clearly distinguish these states.

---

# 276. Quest Lifecycle

Standard flow:

```text
Quest Exists
     ↓
Player Discovers Quest
     ↓
Quest Available
     ↓
Player Accepts
     ↓
Quest Active
     ↓
Objectives Progress
     ↓
Objectives Complete
     ↓
Quest Completion
     ↓
Rewards
     ↓
World State Changes
```

Not every quest needs to follow this exact lifecycle.

---

# 277. SCR-014 — Quest Journal

Recommended desktop layout:

```text
┌──────────────────────────────────────────────────────────────────────────┐
│ QUEST JOURNAL                                      [Search] [Filters]    │
├───────────────────┬──────────────────────────────────────────────────────┤
│                   │                                                      │
│ QUESTS            │              QUEST DETAILS                           │
│                   │                                                      │
│ Main Story        │  The Silverleaf Mystery                             │
│ Side Quests       │  Main Story • Chapter 2                             │
│ Character         │                                                      │
│ Faction           │  ───────────────────────────────────────             │
│ World             │                                                      │
│ Completed         │  "Something has disturbed the forest..."             │
│                   │                                                      │
│                   │  OBJECTIVES                                          │
│                   │  ✓ Speak with Mira                                   │
│                   │  ○ Investigate the shrine                            │
│                   │  ○ Discover what happened                            │
│                   │                                                      │
│                   │  [Track Quest]                                       │
│                   │                                                      │
└───────────────────┴──────────────────────────────────────────────────────┘
```

---

# 278. Quest Journal Regions

The Quest Journal contains:

1. Quest Header
    
2. Quest Categories
    
3. Quest List
    
4. Quest Details
    
5. Objectives
    
6. Quest Progress
    
7. Rewards
    
8. Quest History
    
9. Tracking Controls
    

---

# 279. Quest Header

Example:

```text
QUEST JOURNAL

[Search] [Filter] [Sort]
```

Optional:

```text
[Active] [Completed] [Failed]
```

---

# 280. Quest List

Each quest should have a compact representation.

Example:

```text
★ The Silverleaf Mystery
   Main Story
   2 / 3 Objectives

! Lost Merchant
   Side Quest
   1 / 4 Objectives

◆ Voice Beneath the Mountain
   Character Quest
   New
```

The list should prioritize:

- Quest name
    
- Quest type
    
- Progress
    
- Priority
    
- New/updated state
    

---

# 281. Quest Priority

Quests may have priority states.

```text
Low
Normal
High
Critical
Urgent
```

Urgency may also be represented by:

```text
Time Remaining: 01:42:17
```

The UI should avoid excessive visual noise.

---

# 282. Quest Tracking

Players may select quests to track.

Example:

```text
[✓ Tracking]

The Silverleaf Mystery
```

The tracked quest can then appear on:

- HUD
    
- Map
    
- World
    
- Navigation
    
- Notifications
    

---

# 283. Tracked Quest HUD

Example:

```text
┌─────────────────────────────┐
│ THE SILVERLEAF MYSTERY      │
│                             │
│ ✓ Speak with Mira           │
│ ○ Investigate the shrine    │
│ ○ Discover the truth        │
│                             │
│ 1.2 km                      │
└─────────────────────────────┘
```

Only a small number of quests should normally be tracked simultaneously.

---

# 284. Quest Detail Panel

The detail panel should contain:

```text
Quest Identity
     ↓
Description
     ↓
Objectives
     ↓
Progress
     ↓
Requirements
     ↓
Rewards
     ↓
Consequences / Choices
     ↓
History
```

Not every quest will have every section.

---

# 285. Quest Identity

Example:

```text
THE SILVERLEAF MYSTERY

Main Story
Chapter 2

Recommended Level: 12
```

Optional:

```text
Faction:
Silverleaf Council
```

---

# 286. Quest Description

Quest descriptions should preserve narrative context.

Example:

```text
The forest has become strangely quiet.

Mira believes something beneath the old
shrine is disturbing the surrounding wildlife.

She has asked you to investigate.
```

The description may change as the quest progresses.

---

# 287. Dynamic Quest Description

A quest can have different descriptions based on state.

```text
Before Discovery
        ↓
After First Clue
        ↓
After Major Revelation
        ↓
Final Objective
```

This should be supported by the data model.

---

# 288. Objective System

Objectives are the actual tasks that advance a quest.

Examples:

```text
Speak to NPC
Reach Location
Collect Item
Use Item
Defeat Enemy
Defeat Group
Survive
Escort NPC
Protect Location
Discover Area
Investigate Object
Interact with Object
Craft Item
Learn Skill
Reach Level
Equip Item
Make Choice
Complete Quest
Wait for Event
```

The objective system should be extensible.

---

# 289. Objective States

```text
Locked
Available
Active
Completed
Failed
Hidden
```

Example:

```text
✓ Speak with Mira
○ Investigate the Shrine
? Discover what is beneath it
```

---

# 290. Objective Progress

Objectives may have numerical progress.

Example:

```text
Gather Moonflowers

3 / 10
██████░░░░░░
```

Other examples:

```text
Defeat Wolves
7 / 12

Explore Forest
68%

Travel
2.4 / 5.0 km
```

---

# 291. Objective Display

Standard:

```text
○ Investigate the Moonlit Shrine
```

Progress:

```text
○ Gather Moonflowers
  3 / 10
```

Completed:

```text
✓ Speak with Mira
```

Failed:

```text
✕ Protect the Merchant
```

Hidden:

```text
? Unknown Objective
```

---

# 292. Hidden Objectives

World Seed should support objectives that are not initially visible.

Example:

```text
Known:

○ Investigate the shrine

Unknown:

?
```

After discovering a clue:

```text
○ Investigate the shrine
○ Search beneath the altar
```

The UI should reveal objectives naturally.

---

# 293. Secret Objectives

Some objectives may remain completely hidden until triggered.

Example:

```text
Player:
"What happens if I touch the forbidden crystal?"

System:
Secret Objective Unlocked

◆ The Crystal Remembers
```

This allows exploration and experimentation to produce quests.

---

# 294. Objective Dependencies

Objectives may depend on previous objectives.

Example:

```text
Speak with Mira
      ↓
Investigate Shrine
      ↓
Find Hidden Passage
      ↓
Enter Ruins
      ↓
Defeat Guardian
```

The frontend should communicate locked objectives without necessarily revealing spoilers.

---

# 295. Branching Objectives

Quests may branch.

Example:

```text
Investigate the Shrine
          │
     ┌────┴────┐
     ▼         ▼
Help Mira   Take the Relic
     │         │
     ▼         ▼
Path A       Path B
```

The UI should represent active branches without exposing hidden information prematurely.

---

# 296. Quest Choices

A quest may require a meaningful decision.

Example:

```text
THE SILVERLEAF MYSTERY

You discover that Mira has been hiding
the truth about the shrine.

What will you do?

[Expose Mira]
[Protect Mira]
[Investigate Further]
```

The Quest UI should not necessarily reveal the consequences.

---

# 297. Choice Consequences

After a choice:

```text
Choice Made:
Protect Mira

Consequences:
• Silverleaf Council reputation changed
• Mira relationship changed
• New quest unlocked
```

Immediate consequences may be shown.

Hidden future consequences may remain hidden.

---

# 298. Quest Chains

Quests may form chains.

Example:

```text
THE SILVERLEAF STORY

1. The Missing Merchant          ✓
2. The Silent Forest             ✓
3. The Silverleaf Mystery        ●
4. Beneath the Shrine            🔒
5. The Root of the Problem       🔒
```

The chain should be visible when appropriate.

---

# 299. Quest Chapters

Large storylines can be divided into chapters.

```text
ARC I — THE AWAKENING

Chapter 1
Chapter 2
Chapter 3
```

Chapter progression can be displayed separately from individual quests.

---

# 300. Quest Relationships

Quests can reference other quests.

Examples:

```text
Prerequisite Quest
Follow-up Quest
Parent Quest
Child Quest
Parallel Quest
Alternative Quest
```

The frontend may visualize these relationships.

---

# 301. Quest Map Integration

Tracked objectives should automatically integrate with the Map.

Example:

```text
Quest:
The Silverleaf Mystery

Objective:
Investigate Shrine

Map:

             Shrine
               ★
               │
               │ 1.2 km
               │
             ▲ YOU
```

Selecting the objective should optionally center the Map on its destination.

---

# 302. Quest World Integration

The World should provide quest indicators.

Examples:

```text
NPC:
!

Quest Available

NPC:
?

Quest Objective

NPC:
✓

Quest Complete
```

The World UI should not display every quest marker simultaneously.

---

# 303. Quest Marker Rules

Markers should be based on player knowledge.

For example:

Before discovering an NPC:

```text
No marker
```

After receiving a rumor:

```text
?
```

After accepting quest:

```text
!
```

After objective completion:

```text
✓
```

---

# 304. Quest Navigation

Selecting:

```text
Quest → Objective
```

should offer:

```text
[Show on Map]
[Set Destination]
[Track]
```

Potentially:

```text
[Auto Navigate]
```

if World Seed eventually supports automatic navigation.

---

# 305. Quest Requirements

A quest may require:

- Level
    
- Class
    
- Race
    
- Skill
    
- Item
    
- Previous quest
    
- Reputation
    
- Location
    
- Time
    
- Relationship
    
- Faction
    
- World state
    

Example:

```text
Requirements

Level 15
✓ Previous Quest Completed
✕ Silverleaf Reputation 20
```

---

# 306. Requirement Visibility

Requirements may themselves be hidden.

Example:

```text
Requirements:

Level 15
Previous Quest: ✓
????
```

The UI must support partially known requirements.

---

# 307. Quest Rewards

Rewards may include:

```text
Experience
Currency
Items
Equipment
Skills
Abilities
Titles
Reputation
Relationship
Unlocks
Locations
Classes
Evolution
Lore
```

This is especially important for World Seed's progression system.

---

# 308. Reward Preview

Example:

```text
REWARDS

Experience
+1,200 XP

Currency
+500 Gold

Items
Moonsteel Fragment ×3

Reputation
Silverleaf Council +10

Unlock
Moonlight Shrine
```

Unknown rewards may appear as:

```text
?
Unknown Reward
```

---

# 309. Hidden Rewards

Some rewards should not be revealed.

Example:

```text
Standard Reward
+500 Gold

Hidden:
???
```

This supports discovery-based quest design.

---

# 310. Evolution Rewards

Because World Seed includes character evolution, quests may unlock evolutionary paths.

Example:

```text
QUEST COMPLETE

New Evolution Available

Fairy → High Fairy

Requirements discovered.

[View Evolution]
```

The Quest system should trigger the appropriate Character/Evolution UI rather than implementing evolution itself.

---

# 311. Skill Rewards

Example:

```text
New Skill Unlocked

Moonlit Step

Type:
Active Skill

[View Skill]
```

Again, the Quest system should issue the reward; the Skill system owns the skill data.

---

# 312. Quest Completion

Completion should feel significant.

Example:

```text
┌─────────────────────────────────────┐
│                                     │
│          QUEST COMPLETE             │
│                                     │
│      THE SILVERLEAF MYSTERY         │
│                                     │
│          +1,200 Experience           │
│          +500 Gold                   │
│          +10 Reputation              │
│                                     │
│             [Continue]               │
│                                     │
└─────────────────────────────────────┘
```

For major story quests, the completion presentation may be more dramatic.

---

# 313. Quest Failure

Quest failure should be clearly communicated.

```text
QUEST FAILED

Protect the Merchant

The merchant died before reaching
Silverleaf Village.

Consequences:
• Merchant unavailable
• Route remains dangerous
```

Not every failed quest should be permanently lost.

---

# 314. Abandoning Quests

If allowed:

```text
Abandon Quest?

You can return to this quest later.

[Cancel]
[Abandon]
```

Some quests may not be abandonable.

---

# 315. Expiring Quests

Time-sensitive quests should display their deadline.

```text
The Village Under Siege

Time Remaining:
01:42:17
```

Warning states:

```text
Normal
Warning
Critical
Expired
```

---

# 316. Repeatable Quests

Repeatable quests should communicate reset state.

```text
Daily Hunt

Completed

Available again:
Tomorrow
```

or:

```text
Weekly Dungeon

Next Reset:
2d 14h
```

---

# 317. Quest History

Completed quests may be archived.

History can display:

```text
Completed
Failed
Abandoned
Expired
```

Each entry may preserve:

- Quest description
    
- Choices
    
- Rewards
    
- Completion date
    
- Consequences
    
- Important decisions
    

This creates a persistent player history.

---

# 318. Quest Timeline

Major storylines may have a timeline.

```text
WORLD HISTORY

Day 42
│
├── The Silent Forest
│
Day 44
│
├── The Silverleaf Mystery
│
Day 46
│
└── The Shrine Opens
```

This may later integrate with the Lore system.

---

# 319. Quest Notes

Players may eventually be able to add personal notes.

Example:

```text
MY NOTES

"Merchant mentioned something about
the northern ruins."

[Add Note]
```

This is optional but fits an exploration-heavy RPG extremely well.

---

# 320. Quest Search

Search should support:

- Quest name
    
- NPC
    
- Location
    
- Faction
    
- Objective
    
- Reward
    
- Type
    
- Tags
    

Example:

```text
Search:
"Silverleaf"
```

Results:

```text
The Silverleaf Mystery
Silverleaf Merchant
Silverleaf Council Favor
```

---

# 321. Quest Filters

Potential filters:

```text
☑ Active
☐ Completed
☐ Failed
☐ Hidden
☐ Main Story
☐ Side Quest
☐ Character
☐ Faction
☐ World
```

Additional:

```text
Tracked
Nearby
Time Limited
Ready to Complete
```

---

# 322. Quest Sorting

Sort by:

```text
Priority
Recently Updated
Distance
Recommended Level
Progress
Type
Time Remaining
```

---

# 323. Quest Notification System

Quest events should produce notifications.

Examples:

```text
Quest Updated
Objective Complete
New Quest
Quest Failed
Quest Complete
New Quest Branch
New Reward
New Quest Available Nearby
```

Example:

```text
┌─────────────────────────────┐
│ OBJECTIVE COMPLETE          │
│                             │
│ ✓ Speak with Mira           │
│                             │
│ New Objective Unlocked      │
└─────────────────────────────┘
```

---

# 324. Quest Notification Priority

Notifications should have priorities.

```text
Low
Normal
Important
Critical
```

A major story revelation should not be presented the same way as:

```text
"Gathering objective: 2/10"
```

---

# 325. Quest HUD

The HUD should remain compact.

Example:

```text
┌─────────────────────────────┐
│ THE SILVERLEAF MYSTERY      │
│                             │
│ ✓ Speak with Mira           │
│ ○ Investigate Shrine        │
│                             │
│ ★ 1.2 km                    │
└─────────────────────────────┘
```

The player should be able to:

```text
Collapse
Expand
Untrack
Open Quest
Show Map
```

---

# 326. Objective Mini-Display

For extremely compact UI:

```text
○ Investigate Shrine
```

Progress:

```text
○ Gather Herbs 3/10
```

Complete:

```text
✓ Speak with Mira
```

---

# 327. Quest Pinning

Players may pin important quests.

Pinned quests appear:

- Higher in journal
    
- On HUD
    
- On map
    
- In notifications
    

This is separate from tracking.

---

# 328. Quest Tags

Quests can have tags.

Example:

```text
#MainStory
#Forest
#Mystery
#Silverleaf
#Chapter2
```

Tags make filtering and organization easier.

---

# 329. Quest Data Model

Conceptual model:

```typescript
interface Quest {
    id: string;

    name: string;

    type: QuestType;

    category?: string;

    description?: string;

    state: QuestState;

    objectives: QuestObjective[];

    requirements?: QuestRequirement[];

    rewards?: QuestReward[];

    prerequisites?: string[];

    parentQuestId?: string;

    tags?: string[];

    priority?: QuestPriority;

    tracked?: boolean;

    hidden?: boolean;
}
```

---

# 330. Quest Objective Model

```typescript
interface QuestObjective {
    id: string;

    name: string;

    description?: string;

    type: ObjectiveType;

    state: ObjectiveState;

    current?: number;

    target?: number;

    hidden?: boolean;

    optional?: boolean;

    locationId?: string;

    targetEntityId?: string;

    dependencies?: string[];
}
```

---

# 331. Objective Types

Conceptual:

```typescript
type ObjectiveType =
    | "talk"
    | "travel"
    | "collect"
    | "use"
    | "defeat"
    | "escort"
    | "protect"
    | "discover"
    | "investigate"
    | "interact"
    | "craft"
    | "learn"
    | "reachLevel"
    | "equip"
    | "choice"
    | "completeQuest"
    | "survive"
    | "wait"
    | "custom";
```

`custom` is important.

It allows World Seed to introduce unusual quest mechanics without rebuilding the frontend.

---

# 332. Quest Reward Model

```typescript
interface QuestReward {
    id: string;

    type: RewardType;

    amount?: number;

    itemId?: string;

    unlockId?: string;

    hidden?: boolean;

    description?: string;
}
```

---

# 333. Reward Types

```text
Experience
Currency
Item
Equipment
Skill
Ability
Title
Reputation
Relationship
Unlock
Evolution
Location
Lore
Custom
```

---

# 334. Quest Requirement Model

```typescript
interface QuestRequirement {
    type: RequirementType;

    value?: unknown;

    visible: boolean;

    satisfied: boolean;
}
```

This allows requirements to evolve with the game.

---

# 335. Quest Tracking State

Tracking should be separate from quest state.

```typescript
interface QuestTrackingState {
    questId: string;

    tracked: boolean;

    pinned: boolean;

    selectedObjectiveId?: string;
}
```

A completed quest can still be viewed historically without being active.

---

# 336. Quest Map Integration Model

```typescript
interface QuestMapTarget {
    questId: string;

    objectiveId: string;

    locationId?: string;

    coordinates?: WorldCoordinates;

    markerType: string;
}
```

This lets the Map system remain independent.

---

# 337. Quest Event Model

Quest events can drive UI updates.

Examples:

```typescript
type QuestEvent =
    | "questAvailable"
    | "questAccepted"
    | "objectiveUpdated"
    | "objectiveCompleted"
    | "questUpdated"
    | "questCompleted"
    | "questFailed"
    | "questExpired"
    | "questBranchUnlocked"
    | "rewardGranted";
```

---

# 338. Quest Component Tree

```text
<QuestJournal>
│
├── <QuestHeader>
│   ├── <QuestSearch>
│   ├── <QuestFilters>
│   └── <QuestSort>
│
├── <QuestLayout>
│   │
│   ├── <QuestCategoryList>
│   │
│   ├── <QuestList>
│   │   └── <QuestListItem>
│   │
│   └── <QuestDetailPanel>
│       ├── <QuestIdentity>
│       ├── <QuestDescription>
│       ├── <QuestObjectives>
│       │   └── <ObjectiveItem>
│       ├── <QuestRequirements>
│       ├── <QuestRewards>
│       ├── <QuestChoices>
│       ├── <QuestHistory>
│       └── <QuestActions>
│
└── <QuestFooter>
```

---

# 339. HUD Component Tree

```text
<QuestTracker>
│
├── <TrackedQuestHeader>
├── <ObjectiveList>
│   └── <ObjectiveMiniItem>
│
├── <QuestProgress>
│
└── <QuestTrackerActions>
    ├── <OpenQuest>
    ├── <ShowMap>
    └── <Untrack>
```

---

# 340. Quest Completion Flow

```text
Objective Complete
        ↓
Quest State Evaluated
        ↓
Are all required objectives complete?
        │
     ┌──┴──┐
     NO    YES
     │      │
     ▼      ▼
 Continue  Quest Complete
              │
              ▼
           Rewards
              │
              ▼
       World State Update
              │
              ▼
       New Quest / Branch
```

---

# 341. Quest Branch Flow

```text
Choice
  ↓
Branch Selected
  ↓
Quest State Updated
  ↓
Old Branch Closed
  ↓
New Objectives
  ↓
New World State
  ↓
Potential New Quest
```

The frontend should visualize the result, but the game system owns the logic.

---

# 342. Quest-to-World Flow

```text
Quest
 ↓
Objective
 ↓
Map Target
 ↓
World Location
 ↓
Interaction
 ↓
Objective Update
 ↓
Quest Update
```

This is one of the most important loops in World Seed.

---

# 343. Quest-to-Inventory Flow

Example:

```text
Quest Objective
      ↓
Collect Moonflower ×10
      ↓
Inventory
      ↓
10 / 10
      ↓
Objective Complete
```

The Quest system should listen to authoritative inventory/game-state changes rather than directly modifying inventory.

---

# 344. Quest-to-Character Flow

Example:

```text
Quest Complete
      ↓
+1,200 XP
      ↓
Character Progression
      ↓
Level Up
      ↓
Character UI
```

Potentially:

```text
Quest Complete
      ↓
Evolution Requirement Met
      ↓
Evolution Available
```

---

# 345. Quest-to-Faction Flow

```text
Quest Complete
      ↓
Faction Reputation +10
      ↓
Faction State Updated
      ↓
New Quests / Shops / Access
```

The Quest UI may show:

```text
Silverleaf Council
Reputation +10
```

---

# 346. Quest-to-Lore Flow

Major quests may unlock lore.

Example:

```text
Quest Complete

New Lore Discovered:
"The First World Seed"
```

The player can select:

```text
[View Lore]
```

The Lore system owns the actual entry.

---

# 347. Quest UI Rule

The Quest frontend must **never become the authority for quest logic**.

Correct architecture:

```text
Game State
    ↓
Quest System
    ↓
Quest State
    ↓
Frontend
    ↓
Presentation
```

Not:

```text
Frontend
    ↓
"I think the quest is complete."
```

The server/game state should determine completion.

---

# 348. Quest Performance

The Quest system should efficiently handle:

- Hundreds of quests
    
- Long quest chains
    
- Large objective lists
    
- Dynamic updates
    
- Multiple tracked quests
    
- Frequent progress changes
    

Only relevant quest components should re-render.

---

# 349. Accessibility

Quest interfaces must support:

- Keyboard navigation
    
- Screen readers
    
- Clear objective states
    
- Text equivalents for icons
    
- Non-color completion states
    
- Readable progress indicators
    
- Accessible quest markers
    

Example:

Instead of:

```text
🟢
```

use:

```text
✓ Objective Complete
```

---

# 350. Reduced Motion

Quest notifications and completion effects should respect reduced-motion preferences.

For example:

Normal:

```text
Quest Complete
     ↓
Animated reveal
```

Reduced Motion:

```text
Quest Complete
```

---

# 351. Quest Journal Requirements

The Quest Journal is complete when:

- Quests can be listed.
    
- Quests can be categorized.
    
- Quests can be searched.
    
- Quests can be filtered.
    
- Quests can be sorted.
    
- Quest details can be viewed.
    
- Objectives can be displayed.
    
- Objective progress can be displayed.
    
- Hidden objectives are supported.
    
- Optional objectives are supported.
    
- Quest requirements are supported.
    
- Quest rewards are supported.
    
- Quest tracking works.
    
- Quest history works.
    
- Quest branches can be represented.
    
- Quest states are represented.
    

---

# 352. Objective Requirements

The Objective system is complete when:

- Multiple objective types are supported.
    
- Numerical progress is supported.
    
- Hidden objectives are supported.
    
- Optional objectives are supported.
    
- Dependencies are supported.
    
- Completion states are supported.
    
- Failure states are supported.
    
- Objectives can point to Map locations.
    
- Objectives can point to World entities.
    
- Objective updates can trigger UI events.
    

---

# 353. Quest HUD Requirements

The Quest Tracker is complete when:

- A quest can be tracked.
    
- Objectives can be displayed.
    
- Progress is visible.
    
- Map navigation works.
    
- Quest Journal can be opened.
    
- Quest can be untracked.
    
- Multiple tracked quests can be supported.
    
- Notifications can be generated.
    

---

# 354. Reusable Quest Components

This system establishes:

```text
QuestList
QuestListItem
QuestDetailPanel
QuestObjective
ObjectiveProgress
QuestReward
QuestRequirement
QuestTracker
QuestMarker
QuestNotification
QuestCompletion
QuestFailure
QuestChoice
QuestBranch
QuestSearch
QuestFilter
QuestSort
QuestHistory
QuestTimeline
QuestMapTarget
```

---

# 355. Current World Seed Frontend Architecture

The project now has:

```text
WORLD SEED
│
├── APPLICATION SHELL
│   ├── Navigation
│   ├── Notifications
│   ├── Settings
│   └── Character HUD
│
├── CHARACTER
│   ├── Character Overview
│   ├── Attributes
│   ├── Progression
│   └── Evolution
│
├── INVENTORY
│   ├── Items
│   ├── Storage
│   └── Item Details
│
├── EQUIPMENT
│   ├── Equipment Slots
│   ├── Comparison
│   └── Equipment Effects
│
├── WORLD
│   ├── World Renderer
│   ├── Entities
│   ├── Environment
│   └── Interaction
│
├── MAP
│   ├── Geography
│   ├── Locations
│   ├── Routes
│   ├── Discovery
│   └── Markers
│
└── QUESTS
    ├── Quest Journal
    ├── Objectives
    ├── Tracking
    ├── Branches
    └── Rewards
```

---

# 356. Cross-System Gameplay Loop

These systems now form the beginning of the core World Seed gameplay loop:

```text
                     ┌───────────────┐
                     │     WORLD     │
                     └───────┬───────┘
                             │
                        Discover
                             │
                             ▼
                     ┌───────────────┐
                     │      NPC      │
                     └───────┬───────┘
                             │
                           Quest
                             │
                             ▼
                     ┌───────────────┐
                     │     QUEST     │
                     └───────┬───────┘
                             │
                         Objective
                             │
              ┌──────────────┼──────────────┐
              ▼              ▼              ▼
            WORLD          MAP          INVENTORY
              │              │              │
              └──────────────┼──────────────┘
                             │
                         Completion
                             │
                             ▼
                     ┌───────────────┐
                     │    REWARD     │
                     └───────┬───────┘
                             │
          ┌──────────────────┼──────────────────┐
          ▼                  ▼                  ▼
      CHARACTER          EQUIPMENT           WORLD
          │                                     │
          └──────────────────┬──────────────────┘
                             ▼
                         NEW CONTENT
```

This loop should be considered one of the **core interaction loops of World Seed**.

---

# 357. Next Design Target

The next major frontend system should be:

# Dialogue + NPC Interaction

This should define:

- NPC interaction windows
    
- Dialogue boxes
    
- Dialogue choices
    
- Dialogue history
    
- Dialogue branches
    
- Character portraits
    
- NPC information
    
- Relationship state
    
- Reputation
    
- Dialogue requirements
    
- Skill checks
    
- Race/class-specific dialogue
    
- Hidden dialogue
    
- Quest integration
    
- Shop integration
    
- Recruitment
    
- Party interaction
    

The intended interaction becomes:

```text
WORLD
  │
  ▼
NPC
  │
  ▼
INTERACTION
  │
  ▼
DIALOGUE
  │
  ├── Quest
  ├── Shop
  ├── Information
  ├── Recruitment
  ├── Relationship
  ├── Faction
  └── Choice
       │
       ▼
   WORLD STATE
```

This is particularly important for World Seed because **NPCs should be able to act as gateways into many different systems rather than simply existing as quest dispensers.**
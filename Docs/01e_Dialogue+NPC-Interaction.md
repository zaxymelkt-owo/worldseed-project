# World Seed

## Frontend Design Specification — Dialogue + NPC Interaction

**Version:** 0.6.0  
**Status:** Design Draft  
**Scope:** NPC Interaction + Dialogue + Conversation UI  
**Last Updated:** August 7, 2026

---

# 358. Dialogue System Philosophy

The Dialogue system answers:

> **"What can this character say to me, and what can I say or do in response?"**

The NPC Interaction system answers:

> **"What can I do with this character?"**

These should be related, but separate.

An NPC might support:

```text
Talk
Trade
Recruit
Fight
Inspect
Give Item
Receive Item
Quest
Train
Join Faction
Follow
Party
Relationship
```

Dialogue is therefore one **interaction type**, not the entire NPC system.

---

# 359. NPC Interaction Relationship

```text
                         NPC
                          │
             ┌────────────┼────────────┐
             │            │            │
             ▼            ▼            ▼
          Dialogue      Trade        Quest
             │            │            │
             ▼            ▼            ▼
          Choices       Shop        Objectives
             │
             ▼
        World State
```

Additional systems can attach to the NPC without requiring changes to the core dialogue interface.

---

# 360. Dialogue Goals

The Dialogue system should support:

1. Linear conversations.
    
2. Branching conversations.
    
3. Player choices.
    
4. Conditional dialogue.
    
5. Skill checks.
    
6. Race/class-specific dialogue.
    
7. Relationship-specific dialogue.
    
8. Faction-specific dialogue.
    
9. Quest-dependent dialogue.
    
10. Hidden dialogue.
    
11. Dialogue consequences.
    
12. Multiple speakers.
    
13. Dialogue history.
    
14. Localization.
    
15. Voice/audio support later.
    
16. NPC portraits or sprites.
    
17. World-state changes.
    

---

# 361. SCR-015 — NPC Interaction

When approaching an NPC:

```text
┌─────────────────────────────────────────────┐
│                                             │
│                    NPC                      │
│                     ●                       │
│                     │                       │
│                     ▼                       │
│              ┌───────────────┐              │
│              │ E  Talk       │              │
│              │ F  Inspect    │              │
│              └───────────────┘              │
│                                             │
└─────────────────────────────────────────────┘
```

The interaction prompt should only show actions currently available.

---

# 362. NPC Interaction Menu

For multiple actions:

```text
┌─────────────────────────────┐
│ MIRA                        │
├─────────────────────────────┤
│ E   Talk                    │
│ T   Trade                   │
│ Q   Quest                   │
│ I   Inspect                 │
│ R   Relationship            │
│                             │
│ Esc Close                   │
└─────────────────────────────┘
```

This menu should be contextual.

A hostile NPC may instead show:

```text
Attack
Intimidate
Flee
Inspect
```

---

# 363. Interaction Distance

NPC interactions should support proximity.

Conceptually:

```text
Too Far
   ↓
Nearby
   ↓
Interactable
   ↓
Interaction Prompt
```

The exact distance is controlled by the game system.

---

# 364. NPC Identity

Every NPC interaction should establish who the player is interacting with.

Example:

```text
Mira
Traveling Merchant

Level 18
Silverleaf

Friendly
```

Not all information needs to be visible.

---

# 365. NPC Information Visibility

NPC information can have discovery states.

```text
Unknown
   ↓
Recognized
   ↓
Known
   ↓
Well Known
```

For example:

Before meeting:

```text
Unknown Traveler
```

After introduction:

```text
Mira
Traveling Merchant
```

After learning more:

```text
Mira
Traveling Merchant
Former Silverleaf Scout
```

---

# 366. SCR-016 — Dialogue Interface

Recommended layout:

```text
┌──────────────────────────────────────────────────────────────────────────┐
│                                                                          │
│                         WORLD SCENE                                      │
│                                                                          │
│                            NPC                                           │
│                             ●                                            │
│                                                                          │
│                                                                          │
├──────────────────────────────────────────────────────────────────────────┤
│ MIRA — Traveling Merchant                                                │
│                                                                          │
│ "You don't look like you're from around here."                          │
│                                                                          │
│                                                                          │
│  > I'm looking for the Silverleaf Shrine.                               │
│    What happened to this forest?                                        │
│    Who are you?                                                         │
│    [Leave]                                                              │
│                                                                          │
└──────────────────────────────────────────────────────────────────────────┘
```

The world may remain visible behind the dialogue.

---

# 367. Dialogue Presentation Modes

World Seed should support several presentation modes.

### World Dialogue

Dialogue appears over the current world.

### Dialogue Panel

A larger dialogue interface covers part of the screen.

### Fullscreen Conversation

Used for major story sequences.

### Minimal Dialogue

Used for short NPC interactions.

The underlying dialogue system should be the same.

---

# 368. Dialogue Speaker

Each dialogue line should identify the speaker.

```text
MIRA
"Something has been disturbing the forest."
```

Optional:

```text
MIRA
Traveling Merchant
```

---

# 369. NPC Portrait

NPCs may have portraits.

Example:

```text
┌───────────────┐
│               │
│    PORTRAIT   │
│               │
└───────────────┘
Mira
```

Portraits should be optional.

The system should support:

```text
Portrait
Sprite
Animated Portrait
Live Character Model
No Portrait
```

---

# 370. Dialogue Expression

NPC portraits may have expressions.

Examples:

```text
Neutral
Happy
Sad
Angry
Confused
Surprised
Fearful
Embarrassed
Serious
```

The dialogue data should be able to request an expression.

---

# 371. Dialogue Speaker State

Example:

```typescript
interface DialogueSpeaker {
    characterId: string;

    name: string;

    title?: string;

    portrait?: string;

    expression?: string;

    position?: "left" | "center" | "right";
}
```

---

# 372. Dialogue Line

```typescript
interface DialogueLine {
    id: string;

    speakerId: string;

    text: string;

    expression?: string;

    voiceId?: string;

    duration?: number;

    choices?: DialogueChoice[];
}
```

---

# 373. Dialogue Choices

Choices should be first-class objects.

```typescript
interface DialogueChoice {
    id: string;

    text: string;

    requirements?: DialogueRequirement[];

    consequences?: DialogueConsequence[];

    nextNodeId?: string;

    hidden?: boolean;
}
```

---

# 374. Basic Dialogue Flow

```text
NPC
 ↓
Dialogue Node
 ↓
NPC Line
 ↓
Player Choice
 ↓
Dialogue Node
 ↓
NPC Line
 ↓
Player Choice
 ↓
Conclusion
```

---

# 375. Dialogue Nodes

Dialogue should use a node-based structure.

Example:

```text
Node A
 │
 ├── Choice 1 ──► Node B
 │
 ├── Choice 2 ──► Node C
 │
 └── Choice 3 ──► Node D
```

This supports branching conversations.

---

# 376. Dialogue Graph

A complex conversation might look like:

```text
                         START
                           │
                           ▼
                      NPC Greeting
                           │
                    ┌──────┼──────┐
                    ▼      ▼      ▼
                 Ask      Quest   Leave
                About     Topic
                Forest      │
                    │       ▼
                    │    Quest
                    │   Accepted
                    │
                    ▼
                 Hidden
                 Branch
```

The frontend displays the current node.

The dialogue engine manages the graph.

---

# 377. Dialogue Requirements

Dialogue choices can require:

- Character level
    
- Race
    
- Class
    
- Skill
    
- Item
    
- Quest
    
- Quest state
    
- Faction reputation
    
- Relationship
    
- Previous dialogue choice
    
- World state
    
- Location
    
- Time
    
- Weather
    
- Ability
    

Example:

```text
Dialogue Choices

> Tell me about the shrine.

> I know what you did.          [Requires Investigation]

> As a member of the Council... [Requires Reputation 25]

> [Fairy] You can tell me.      [Race-specific]
```

---

# 378. Requirement Display

Requirements may be displayed or hidden.

Visible:

```text
> Tell me the truth.
  Requires: Silverleaf Reputation 20
```

Hidden:

```text
> Tell me the truth.
```

The game decides whether the requirement should be exposed.

---

# 379. Disabled Choices

A choice can be visible but unavailable.

Example:

```text
> Open the sealed door.
  🔒 Requires: Ancient Key
```

Alternatively, the choice can disappear entirely.

This should be configurable.

---

# 380. Hidden Dialogue

Some dialogue should only appear if the player satisfies a hidden condition.

Example:

```text
Normal:

> Who are you?

Hidden:

> "You're one of the ones who came from another world..."
```

The second option may only appear if the player possesses a particular knowledge state.

---

# 381. Race-Specific Dialogue

World Seed's species system makes this particularly important.

Example:

```text
Human:
> "I've never seen someone like you."

Elf:
> "Your people haven't changed much."

Dwarf:
> "A surface-dweller?"

Fairy:
> "You're tiny!"
```

Race-specific dialogue can alter:

- Available choices
    
- NPC attitude
    
- Information
    
- Quest availability
    
- Relationships
    

---

# 382. Class-Specific Dialogue

Classes may unlock unique dialogue.

Example:

```text
Mage:
> "This mana signature is artificial."

Warrior:
> "Show me your weapon."

Ranger:
> "These tracks aren't natural."

Sorcerer:
> "That's cursed energy."

Monk:
> "Your breathing is irregular."
```

The frontend only needs to display the appropriate choice.

---

# 383. Ability-Specific Dialogue

Special abilities may reveal dialogue.

Example:

```text
[Appraisal]

> "That artifact is hiding something."

[Telepathy]

> "I heard what you were thinking."

[Divine Sight]

> "Your soul is fractured."
```

This can make progression feel meaningful.

---

# 384. Relationship System

Dialogue should integrate with NPC relationships.

Example:

```text
Mira
Relationship: Friendly

Trust       ███████░░░
Respect     █████░░░░░
Affection   ███░░░░░░░
```

The exact relationship dimensions should be determined by the game's design.

---

# 385. Relationship States

Potential broad states:

```text
Unknown
Hostile
Suspicious
Neutral
Acquainted
Friendly
Trusted
Devoted
```

These are presentation states, not necessarily the underlying numerical system.

---

# 386. Relationship Changes

Dialogue choices can alter relationships.

Example:

```text
Choice:

"You're hiding something."

Relationship:
Trust -2
Respect +1
```

The player may or may not be told the exact numerical change.

---

# 387. Relationship Feedback

Possible UI:

```text
Mira's opinion changed.

Trust ↑
```

Or subtle:

```text
Mira pauses before answering.
```

For immersion-heavy scenes, the second approach may be preferable.

---

# 388. NPC Memory

NPCs should be able to remember relevant player actions.

Examples:

```text
Player helped Mira.
Player insulted Mira.
Player betrayed the Council.
Player saved Silverleaf.
Player stole from Mira.
```

Dialogue can then change based on those memories.

---

# 389. Memory UI

The player does not necessarily need to see raw memory data.

Instead:

```text
Mira remembers what you did.
```

Advanced UI may show:

```text
Known History
• Helped Mira
• Joined Silverleaf Council
• Defeated Forest Guardian
```

---

# 390. Dialogue History

Players should be able to review previous dialogue.

Example:

```text
DIALOGUE HISTORY

Mira:
"The forest has been silent for three days."

You:
"What happened?"

Mira:
"Nobody knows."
```

Useful for:

- Long conversations
    
- Lore
    
- Complex investigations
    
- Accessibility
    
- Players who accidentally skip dialogue
    

---

# 391. Dialogue Log

The dialogue log should optionally retain recent conversations.

```text
[Dialogue Log]

Mira — Traveling Merchant
"You don't look like you're from around here."

Player
"I'm looking for the shrine."

Mira
"Then you're looking in the wrong place."
```

---

# 392. Dialogue Speed

Support:

```text
Slow
Normal
Fast
Instant
```

Players should also be able to:

```text
Click → Complete line
Click again → Advance
```

---

# 393. Auto-Advance

Optional:

```text
[Auto]
```

Auto-advance settings may include:

```text
Off
Slow
Normal
Fast
```

---

# 394. Text Presentation

Dialogue should prioritize readability.

Potential controls:

```text
Text Size
Dialogue Speed
Font
Text Background
Window Opacity
```

These can inherit from global accessibility settings.

---

# 395. Voice Support

The frontend should eventually support voiced dialogue.

```text
NPC
 ↓
Dialogue Line
 ↓
Voice Playback
 ↓
Text
```

The system should not require voice assets.

A line may simply have:

```text
voiceId: null
```

---

# 396. Voice Controls

Potential:

```text
Voice Volume
Mute Voice
Auto Advance
Skip
Replay
```

---

# 397. Dialogue Skipping

Players should be able to skip dialogue they've already encountered.

Important:

Skipping dialogue should not necessarily skip gameplay consequences.

```text
Skip Text
   ↓
Dialogue State Still Advances
```

---

# 398. Dialogue Choices and Consequences

Example:

```text
Mira:
"You can help me, or you can walk away."

Choices:

> I'll help.
> Not my problem.
> What's in it for me?
```

Choice consequences might include:

```text
Quest Accepted
Relationship Change
Faction Change
World State Change
New Dialogue
```

---

# 399. Dialogue Consequence Model

```typescript
interface DialogueConsequence {
    type: ConsequenceType;

    targetId?: string;

    value?: unknown;

    hidden?: boolean;
}
```

Possible types:

```text
Quest
Relationship
Faction
Item
Currency
WorldState
Knowledge
Reputation
Unlock
Flag
```

---

# 400. Dialogue-to-Quest Flow

```text
NPC
 ↓
Talk
 ↓
Dialogue
 ↓
Quest Offer
 ↓
Accept
 ↓
Quest Created
 ↓
Quest Journal
```

The dialogue interface can display:

```text
QUEST AVAILABLE

The Silverleaf Mystery

[Accept]
[Decline]
[Ask Questions]
```

---

# 401. Quest Dialogue

Active quests should change NPC dialogue.

Example:

Before:

```text
Mira:
"Have you heard about the forest?"
```

During:

```text
Mira:
"Have you found anything at the shrine?"
```

After:

```text
Mira:
"You solved it. I owe you one."
```

---

# 402. Dialogue-to-Shop Flow

```text
NPC
 ↓
Talk
 ↓
"Would you like to see my goods?"
 ↓
Shop UI
```

The dialogue system opens the Shop system.

It does not implement inventory or pricing itself.

---

# 403. Dialogue-to-Recruitment Flow

Example:

```text
Dialogue
 ↓
"I'll join you."
 ↓
Recruitment Confirmation
 ↓
Party System
```

The UI may display:

```text
Mira wants to join your party.

[Accept]
[Decline]
```

---

# 404. Dialogue-to-Combat Flow

Some conversations may lead to combat.

Example:

```text
Dialogue
 ↓
"You've gone too far."
 ↓
Hostility
 ↓
Combat
```

The dialogue system should emit a state change.

The Combat system owns combat.

---

# 405. Dialogue-to-Training Flow

NPC trainers can expose abilities.

```text
Trainer
 ↓
Dialogue
 ↓
Training
 ↓
Skill UI
```

Example:

```text
MASTER REN

Available Training

• Basic Qi Control
• Iron Body
• Breath Technique
```

---

# 406. NPC Relationship Panel

Optional panel:

```text
┌──────────────────────────────┐
│ MIRA                         │
│                              │
│ Traveling Merchant           │
│                              │
│ Relationship                 │
│ Friendly                     │
│                              │
│ Trust       ███████░░░        │
│ Respect     █████░░░░░        │
│                              │
│ Known History                │
│ • Helped Mira                │
│ • Visited Silverleaf         │
└──────────────────────────────┘
```

This can eventually connect to the Character/NPC profile system.

---

# 407. NPC Character Profile

NPCs should use a structure similar to player characters where appropriate.

```typescript
interface NPCProfile {
    id: string;

    name: string;

    title?: string;

    race?: string;

    level?: number;

    factionId?: string;

    locationId?: string;

    portrait?: string;

    description?: string;
}
```

Not every NPC needs every field.

---

# 408. NPC State

Separate identity from current state.

```typescript
interface NPCState {
    characterId: string;

    disposition: string;

    relationship?: RelationshipState;

    currentLocationId?: string;

    availableInteractions: string[];

    alive: boolean;

    active: boolean;
}
```

---

# 409. NPC Interaction Model

```typescript
interface NPCInteraction {
    id: string;

    type:
        | "talk"
        | "trade"
        | "quest"
        | "recruit"
        | "inspect"
        | "train"
        | "party"
        | "fight"
        | "give"
        | "receive";

    available: boolean;

    requirements?: DialogueRequirement[];
}
```

This lets NPCs dynamically change what they can do.

---

# 410. Dialogue State

```typescript
interface DialogueState {
    dialogueId: string;

    currentNodeId: string;

    speakerId?: string;

    choices?: DialogueChoice[];

    history: DialogueHistoryEntry[];

    startedAt: string;

    completed: boolean;
}
```

---

# 411. Dialogue History Model

```typescript
interface DialogueHistoryEntry {
    speakerId: string;

    text: string;

    timestamp?: string;

    selectedChoiceId?: string;
}
```

---

# 412. Dialogue Requirement Model

```typescript
interface DialogueRequirement {
    type: RequirementType;

    targetId?: string;

    value?: unknown;

    visible: boolean;
}
```

Possible requirements:

```text
Level
Race
Class
Skill
Ability
Item
Quest
Quest State
Faction
Reputation
Relationship
World State
Location
Time
Knowledge
```

---

# 413. Dialogue Choice Model

Example:

```typescript
interface DialogueChoice {
    id: string;

    text: string;

    available: boolean;

    hidden: boolean;

    requirements?: DialogueRequirement[];

    nextNodeId?: string;

    consequences?: DialogueConsequence[];
}
```

---

# 414. Dialogue Component Tree

```text
<DialogueView>
│
├── <DialogueScene>
│
├── <SpeakerPresentation>
│   ├── <SpeakerPortrait>
│   ├── <SpeakerName>
│   └── <SpeakerTitle>
│
├── <DialogueText>
│
├── <DialogueChoices>
│   └── <DialogueChoice>
│
├── <DialogueControls>
│   ├── <AutoAdvance>
│   ├── <DialogueLog>
│   └── <Skip>
│
└── <DialogueContextActions>
    ├── <QuestAction>
    ├── <TradeAction>
    └── <RelationshipAction>
```

---

# 415. NPC Interaction Component Tree

```text
<NPCInteraction>
│
├── <NPCPrompt>
│
├── <NPCInteractionMenu>
│   ├── <TalkAction>
│   ├── <TradeAction>
│   ├── <QuestAction>
│   ├── <RecruitAction>
│   ├── <InspectAction>
│   └── <OtherActions>
│
└── <NPCQuickProfile>
```

---

# 416. Dialogue Flow

```text
NPC Detected
     ↓
Interaction Prompt
     ↓
Player Selects "Talk"
     ↓
Dialogue Initializes
     ↓
Determine Available Dialogue
     ↓
Display Line
     ↓
Display Choices
     ↓
Player Choice
     ↓
Evaluate Consequences
     ↓
Next Dialogue Node
     ↓
Repeat
     ↓
Dialogue Ends
     ↓
World State Updated
```

---

# 417. Dialogue Availability

When dialogue begins, the game should determine:

```text
Who is speaking?
What does the NPC know?
What does the player know?
What quests are active?
What quests are completed?
What is the relationship?
What faction state exists?
What world state exists?
What choices have been made?
What abilities does the player have?
```

The frontend receives the resulting dialogue state.

---

# 418. Knowledge System

Dialogue should support a player knowledge system.

For example:

```text
Knowledge:
Silverleaf Shrine
Ancient World Seed
Mira's Secret
Council Betrayal
```

Knowledge can unlock dialogue.

Example:

```text
If player knows "Mira's Secret":

> "I know what happened at the shrine."
```

---

# 419. Knowledge UI

Knowledge generally does not need to appear during dialogue.

However, the system may eventually provide:

```text
Journal
 └── Knowledge
      ├── People
      ├── Places
      ├── Events
      ├── Factions
      └── Mysteries
```

This could become a later frontend section.

---

# 420. Dialogue Flags

The system should support persistent flags.

Example:

```text
mira_helped = true
silverleaf_shrine_seen = true
council_trusted = false
```

The frontend should never manipulate these directly.

The game state system owns them.

---

# 421. Dialogue Branch Persistence

A player's previous choice can affect later conversations.

Example:

```text
Chapter 1
   ↓
Player protects Mira
   ↓
Flag stored
   ↓
Chapter 4
   ↓
Mira remembers
   ↓
Unique dialogue
```

This is essential for long-form storytelling.

---

# 422. NPC Memory vs Global Flags

Use both where appropriate.

```text
Global Flag
    ↓
"Silverleaf was saved."
```

NPC Memory:

```text
Mira remembers:
"You saved my village."
```

This allows individual NPCs to have personal perspectives on shared events.

---

# 423. Dynamic NPC Dialogue

NPC dialogue may change based on:

```text
Time
Weather
Location
Player Level
Player Race
Player Class
Player Equipment
Quest State
Faction
Relationship
World Event
NPC Schedule
Previous Choices
```

This creates the feeling of a living world.

---

# 424. Time-Aware Dialogue

Example:

Morning:

```text
"Good morning."
```

Night:

```text
"What are you doing out this late?"
```

During an event:

```text
"There's a dragon above the city!"
```

The frontend simply renders the current dialogue node.

---

# 425. NPC Schedule Integration

An NPC may not always be available.

Example:

```text
Mira
Current Location:
Silverleaf Market
```

Later:

```text
Mira
Current Location:
Silverleaf Inn
```

If the NPC is unavailable:

```text
Mira is not here.

Last known location:
Silverleaf Market
```

This integrates with World + Map.

---

# 426. NPC Movement

NPC movement can update:

- World location
    
- Map marker
    
- Dialogue availability
    
- Quest targets
    
- Shop availability
    

The frontend should subscribe to authoritative state.

---

# 427. NPC Death / Removal

If an NPC can die:

```text
NPC State
 ↓
Alive
 ↓
Dead
```

Dialogue should no longer be available unless the game specifically provides another interaction.

Quest states may change accordingly.

---

# 428. NPC Replacement

If a quest changes an NPC:

```text
Mira
 ↓
Leaves Silverleaf
 ↓
New Location
 ↓
New Dialogue
```

The NPC identity remains the same.

---

# 429. NPC Hostility

NPC disposition can dynamically change.

```text
Friendly
 ↓
Suspicious
 ↓
Hostile
```

Interaction menu changes:

```text
Talk
Trade
Quest
```

becomes:

```text
Fight
Flee
Intimidate
```

---

# 430. Dialogue Combat Check

Dialogue may allow the player to avoid combat.

Example:

```text
Bandit Leader:

"Give me your gold."

Choices:

> Fight me.
> Intimidate him.
> Pay him.
> Attempt to deceive him.
> Leave.
```

Possible requirements:

```text
Intimidate:
Strength 20

Deceive:
Charisma 15

Knowledge:
Bandit Leader Secret
```

---

# 431. Skill Check Presentation

Skill checks can be explicit:

```text
> Intimidate him.

Strength Check
20 required
Your Strength: 24
✓ Success
```

Or hidden:

```text
> "You're not going to rob me."
```

The outcome may be determined without showing the formula.

Both approaches should be supported.

---

# 432. Dice / Random Checks

If World Seed uses random checks:

```text
Charisma Check
+7

Roll:
14

Total:
21
```

The dialogue UI should support displaying these results.

---

# 433. Dialogue Consequence Notification

After a choice:

```text
Relationship Increased

Mira
Trust +1
```

Or:

```text
New Knowledge Acquired

Silverleaf Shrine
```

These should use the global notification system.

---

# 434. Dialogue Completion

Normal:

```text
Dialogue Ends
```

Major:

```text
Conversation Complete

New Quest
The Silverleaf Mystery

[Continue]
```

The completion presentation should match the significance of the conversation.

---

# 435. Dialogue Interruption

World events may interrupt dialogue.

Example:

```text
Mira:
"The shrine is—"

          [ROAR]

Mira:
"...we need to move."
```

The system should support dialogue interruption and resumption.

---

# 436. Multi-NPC Dialogue

The dialogue system should support multiple speakers.

Example:

```text
Mira:
"We need to leave."

Ren:
"No."

Mira:
"You want to stay here?"

Ren:
"I didn't say that."
```

The speaker presentation changes dynamically.

---

# 437. Group Conversation

For party conversations:

```text
┌───────────────────────────────────────┐
│ MIRA                                  │
│ "What do you think?"                  │
│                                       │
│  > Agree with Mira                    │
│    Ask Ren                             │
│    Remain silent                      │
└───────────────────────────────────────┘
```

Party members can participate in dialogue.

---

# 438. Companion Dialogue

Companions may react to player choices.

Example:

```text
You chose to help the villagers.

Mira:
"That was the right thing to do."

Ren:
"We wasted time."
```

Companion reactions may alter:

- Relationship
    
- Morale
    
- Loyalty
    
- Future dialogue
    

---

# 439. Dialogue and Party

Future Party UI may show:

```text
Party
 ├── Character
 ├── Companion
 ├── Companion
 └── Companion
```

Dialogue can temporarily highlight relevant companions.

---

# 440. NPC Recruitment

Recruitment should be treated as a state transition.

```text
NPC
 ↓
Recruitment Dialogue
 ↓
Requirements
 ↓
Acceptance
 ↓
NPC becomes Companion
```

The NPC may then appear in:

- Party
    
- Character system
    
- World
    
- Dialogue
    
- Relationship system
    

---

# 441. NPC Shop Transition

Example:

```text
Mira:

"Want to see what I've found?"

[View Shop]
```

The Shop system opens without requiring a completely separate NPC interface.

---

# 442. NPC Training Transition

```text
Master Ren:

"You have potential."

[Train]
```

Opens:

```text
Training Interface
```

The training system controls available abilities.

---

# 443. NPC Inspect

Inspect should provide contextual information.

Example:

```text
Mira
Traveling Merchant

Race:
Human

Level:
18

Disposition:
Friendly

Known Faction:
Silverleaf Traders
```

Some information may require abilities like Appraisal.

---

# 444. Appraisal Integration

Without Appraisal:

```text
Mira
Human
Level: ???
```

With Appraisal:

```text
Mira
Human
Level: 18
Class: Merchant
Threat: Low
```

With advanced Appraisal:

```text
Mira
Human
Level: 18

Class:
Merchant

Skills:
Tradecraft
Negotiation
Hidden: ???
```

This makes character abilities meaningful in UI interaction.

---

# 445. NPC Information Privacy

Not every NPC should expose complete information.

The game can classify information:

```text
Public
Known
Hidden
Secret
Unknown
```

The frontend renders the appropriate state.

---

# 446. Dialogue Accessibility

Dialogue must support:

- Keyboard navigation
    
- Screen readers
    
- Adjustable text size
    
- Adjustable dialogue speed
    
- Dialogue history
    
- Skip controls
    
- Auto advance
    
- High contrast
    
- Reduced motion
    
- Non-color state indicators
    

---

# 447. Localization

Dialogue should never be hard-coded into UI components.

Instead:

```typescript
{
    textKey: "dialogue.mira.shrine.greeting"
}
```

The localization system resolves the text.

This will be particularly important if World Seed eventually supports multiple languages.

---

# 448. Dialogue Text Formatting

The dialogue renderer should support limited formatting.

Potential:

```text
Bold
Italic
Emphasis
Names
Items
Locations
Skills
```

Example:

```text
"The shrine contains a
[Moonsteel Fragment]."
```

Clickable references may eventually open related information.

---

# 449. Dialogue Links

Dialogue may reference game entities.

Example:

```text
Mira:

"The [Silverleaf Shrine] was built before
the founding of [Elysia]."
```

Selecting the link could open:

```text
Location Detail
```

or:

```text
Lore Entry
```

---

# 450. Dialogue Component Requirements

The Dialogue system is complete when:

- NPC speaker identity is displayed.
    
- Dialogue text is displayed.
    
- Multiple speakers are supported.
    
- Portraits are supported.
    
- Expressions are supported.
    
- Choices are supported.
    
- Branches are supported.
    
- Requirements are supported.
    
- Hidden choices are supported.
    
- Consequences are supported.
    
- Dialogue history exists.
    
- Dialogue can be skipped.
    
- Dialogue speed is configurable.
    
- Quest integration works.
    
- World state integration works.
    
- Relationship integration works.
    
- NPC interaction actions can open other systems.
    

---

# 451. NPC Interaction Requirements

The NPC interaction system is complete when:

- NPCs can be selected.
    
- Available interactions are shown.
    
- Interactions are contextual.
    
- NPC profiles can be displayed.
    
- NPC location can be displayed.
    
- NPC state can change.
    
- NPC relationships can be displayed.
    
- Dialogue can be initiated.
    
- Shops can be opened.
    
- Quests can be opened.
    
- Recruitment can be initiated.
    
- Training can be initiated.
    
- Combat can be initiated where appropriate.
    

---

# 452. Reusable Dialogue Components

This system establishes:

```text
DialogueView
DialogueScene
DialogueBox
DialogueText
DialogueChoice
DialogueChoiceList
DialogueSpeaker
SpeakerPortrait
SpeakerName
SpeakerExpression
DialogueHistory
DialogueControls
DialogueRequirement
DialogueConsequence
DialogueNotification
DialogueCheck
DialogueBranch
DialogueTransition
```

---

# 453. Reusable NPC Components

```text
NPCPrompt
NPCInteractionMenu
NPCQuickProfile
NPCProfile
NPCPortrait
NPCRelationship
NPCMemory
NPCStatus
NPCMarker
NPCLocation
NPCInteractionAction
```

---

# 454. Cross-System Architecture

World Seed now has a more complete interaction chain:

```text
                         WORLD
                           │
                           ▼
                          NPC
                           │
                    ┌──────┴──────┐
                    │             │
                    ▼             ▼
                INTERACT        INSPECT
                    │
          ┌─────────┼──────────┐
          ▼         ▼          ▼
       DIALOGUE    TRADE      QUEST
          │
          ▼
       CHOICES
          │
    ┌─────┼───────────┐
    ▼     ▼           ▼
 QUEST  RELATIONSHIP  WORLD
    │        │          │
    └────────┼──────────┘
             ▼
         CONSEQUENCES
             │
     ┌───────┼────────┐
     ▼       ▼        ▼
 CHARACTER INVENTORY MAP
```

---

# 455. Dialogue as a Gameplay System

Dialogue should not be treated as purely narrative.

It can be a gameplay mechanic.

For example:

```text
Player Knowledge
       ↓
Unique Dialogue
       ↓
New Choice
       ↓
Different Outcome
       ↓
Different Quest
       ↓
Different World State
```

This allows dialogue to become part of progression.

---

# 456. NPCs as System Gateways

A single NPC may connect many systems.

Example:

```text
MIRA
│
├── Dialogue
├── Quest
├── Shop
├── Faction
├── Relationship
├── Recruitment
├── Party
├── Lore
└── World Event
```

This means NPCs can become meaningful hubs within the player's experience.

---

# 457. World Seed Core Interaction Loop

The frontend architecture now supports:

```text
EXPLORE
   ↓
DISCOVER NPC
   ↓
INTERACT
   ↓
DIALOGUE
   ↓
CHOICE
   ↓
QUEST / INFORMATION / RELATIONSHIP
   ↓
EXPLORE
   ↓
OBJECTIVE
   ↓
REWARD
   ↓
CHARACTER PROGRESSION
   ↓
NEW ABILITIES
   ↓
NEW DIALOGUE OPTIONS
   ↓
EXPLORE
```

This creates a feedback loop between **progression and world interaction**.

---

# 458. Recommended Next Design Target

The next major frontend section should be:

# Character Progression + Skills + Abilities

This should bring together the systems we've already defined.

It should cover:

- Attributes
    
- Stats
    
- Leveling
    
- Experience
    
- Classes
    
- Class evolution
    
- Skills
    
- Abilities
    
- Passive abilities
    
- Active abilities
    
- Magic
    
- Power systems
    
- Skill trees
    
- Unlock requirements
    
- Ability discovery
    
- Ability evolution
    
- Titles
    
- Achievements
    
- Character milestones
    
- Evolution UI
    

The important part is that World Seed's progression system should support **multiple power systems simultaneously**rather than forcing every character into a traditional RPG class structure.

For example:

```text
Human
│
├── Warrior
│
├── Mage
│
├── Sorcerer
│
├── Monk
│
├── Ranger
│
├── Chakra User
│
├── Qi Cultivator
│
├── Stand User
│
├── Hamon User
│
├── Breath User
│
└── Custom / Hybrid
```

That system will become the foundation for how **World Seed characters actually grow from ordinary beings into increasingly supernatural/evolved entities.**
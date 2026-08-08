# World Seed

## Frontend Design Specification — Combat + Action UI

**Version:** 0.8.0  
**Status:** Design Draft  
**Scope:** Combat Interface, Action Bar, Targeting, Resources, Abilities, Status Effects, Combat Feedback, Enemy UI, Party Combat, and Combat States  
**Last Updated:** August 7, 2026

---

# 553. Combat UI Philosophy

Combat in World Seed should not be designed around a single combat archetype.

The system must support:

```text
Sword Combat
Magic
Archery
Martial Arts
Qi
Chakra
Cursed Energy
Hamon
Breathing Styles
Summoning
Psychic Powers
Divine Powers
Transformation
Hybrid Combat
```

The frontend should therefore provide a **universal combat framework** rather than a universal set of abilities.

For example:

```text
Warrior
    ↓
Attack
Block
Dodge
Parry
Skill

Mage
    ↓
Spell
Spell
Barrier
Teleport
Mana Control

Qi Cultivator
    ↓
Technique
Qi Reinforcement
Martial Art
Movement Technique
Qi Burst
```

All three use the same combat interface architecture.

---

# 554. Combat Screen

The primary combat screen should provide information without covering the battlefield.

Conceptually:

```text
┌──────────────────────────────────────────────────────────────┐
│ ENEMY                         WORLD                           │
│                                                              │
│ [Enemy Name]                                                  │
│ ████████████████░░░  HP                                      │
│                                                              │
│                                                              │
│                         BATTLEFIELD                           │
│                                                              │
│                  PLAYER                                      │
│                                                              │
│                                                              │
│ [HP] ███████████░░                                         │
│ [MP] ████████░░░░                                         │
│                                                              │
│ [1] [2] [3] [4] [5] [6] [7] [8]                             │
│                                                              │
│ Status      Target       Combat Log       Menu               │
└──────────────────────────────────────────────────────────────┘
```

---

# 555. SCR-020 — Combat HUD

The Combat HUD should contain:

```text
Player Status
Target Status
Resource Bars
Action Bar
Cooldowns
Status Effects
Target Information
Combat Notifications
Combat Log
Party Information
Combat Menu
```

Not every element needs to be visible simultaneously.

---

# 556. Player Status Panel

The player's status should be immediately readable.

```text
┌───────────────────────────────┐
│ Sébätin                       │
│ Level 24 • Spellblade         │
│                               │
│ HP  ███████████████░  820/900 │
│ MP  ███████████░░░░░  420/600 │
│ Qi  ███████░░░░░░░░░  180/400 │
└───────────────────────────────┘
```

The resource display should be dynamic.

A character who does not possess Qi should not display a Qi bar.

---

# 557. Dynamic Resource System

World Seed should not hard-code:

```text
HP
MP
Stamina
```

as the only resources.

Instead:

```typescript
interface CharacterResource {
    resourceId: string;
    current: number;
    maximum: number;
    regenerationRate?: number;
    displayPriority?: number;
}
```

Possible resources:

```text
Health
Mana
Stamina
Qi
Chakra
Cursed Energy
Hamon
Spirit
Soul
Rage
Divine Energy
```

---

# 558. Resource Presentation

The UI should automatically determine which resources to show.

Example:

```text
Mage

HP
Mana
```

```text
Warrior

HP
Stamina
```

```text
Qi Cultivator

HP
Qi
```

```text
Hybrid

HP
Mana
Qi
Stamina
```

The frontend should support arbitrary combinations.

---

# 559. Resource Overflow

Some systems may allow resources above their normal maximum.

Example:

```text
Mana:
1,200 / 1,000
```

The interface should support:

```text
Current > Maximum
Temporary Maximum
Overcharge
Shielded Resource
```

without assuming every resource behaves identically.

---

# 560. Shield / Barrier

Temporary defensive resources should be visually separated from HP.

Example:

```text
HP
████████████░░

Barrier
█████░░░░░░░░
```

The player should immediately understand:

```text
Barrier → consumed first
HP → consumed afterward
```

---

# 561. Player Status Effects

Status effects should appear near the player status panel.

Example:

```text
[🔥 Burning] [⚡ Haste] [🛡 Barrier] [☠ Poison]
```

Each icon should support:

```text
Duration
Stacks
Source
Effect
Severity
```

---

# 562. Status Effect Tooltip

```text
BURNING

Duration:
4.2 seconds

Stacks:
2

Effect:
Lose 12 HP every second.

Source:
Fireball
```

---

# 563. Stackable Effects

The UI must support stacking.

Example:

```text
Poison ×4
Bleeding ×2
Burning ×3
```

The stack count should be immediately visible.

---

# 564. Buff / Debuff Separation

Positive and negative effects should be visually distinguishable.

```text
BUFFS
[Haste] [Strength] [Barrier]

DEBUFFS
[Poison] [Burning] [Slow]
```

The exact visual language can be established in the visual-design document.

---

# 565. Target System

The player should always know what they are targeting.

```text
TARGET

Forest Guardian
Level 31

HP
██████████████░░

Status:
[Poison]
[Enraged]
```

---

# 566. Target Selection

Target selection should support:

```text
Nearest Enemy
Previous Target
Next Target
Mouse Selection
Click Selection
Controller Selection
Ability-Based Targeting
Area Targeting
Self Targeting
Ally Targeting
```

---

# 567. Target Indicator

The battlefield should display an unobtrusive target indicator.

Example:

```text
        Forest Guardian
             ▲
        ───────────
        TARGETED
```

The indicator should not obscure the character model.

---

# 568. Target Information

Depending on the player's abilities, target information may vary.

Basic:

```text
Name
Level
HP
```

Advanced:

```text
Race
Class
Resources
Buffs
Debuffs
Resistances
Weaknesses
Abilities
```

This creates opportunities for abilities like **Appraisal**.

---

# 569. Information Visibility

A player should not automatically know everything about an enemy.

Example:

```text
Forest Guardian
Level ???

HP:
████████░░░░
```

After Appraisal:

```text
Forest Guardian
Level 31

HP:
██████████████░░

Weakness:
Fire

Resistance:
Nature

Known Ability:
Regeneration
```

---

# 570. Action Bar

The action bar is the central control interface.

```text
┌──────────────────────────────────────────────────────────────┐
│ [1] [2] [3] [4] [5] [6] [7] [8] [9] [0]                   │
│ Fire  Dash Barrier Heal Sword Aura Potion                   │
└──────────────────────────────────────────────────────────────┘
```

---

# 571. Action Slot

Every action slot should support:

```text
Icon
Keybind
Cooldown
Resource Cost
Charges
Stack Count
Disabled State
Casting State
Toggle State
```

Example:

```text
┌───────┐
│   🔥  │
│       │
│  3.2  │
└───────┘
```

---

# 572. Action Types

The action bar should support:

```text
Ability
Skill
Item
Weapon Attack
Consumable
Equipment Action
Transformation
Power System Technique
Interaction
```

---

# 573. Action Slot States

Each action should have distinct states.

```text
Available
Unavailable
Cooldown
Insufficient Resource
Casting
Channeling
Locked
Disabled
Out of Range
Invalid Target
```

The UI should communicate the reason an action cannot be performed.

---

# 574. Insufficient Resource

Instead of simply disabling an ability:

```text
Fireball
```

the UI should communicate:

```text
Requires:
18 Mana

Current:
12 Mana
```

---

# 575. Cooldowns

Cooldowns should be visually obvious.

Example:

```text
[🔥]
 3.2
```

As the cooldown approaches completion:

```text
3.2
 ↓
2.0
 ↓
1.0
 ↓
READY
```

---

# 576. Charges

Abilities may use charges instead of cooldowns.

```text
[Teleport]
3 / 3
```

After use:

```text
2 / 3
```

---

# 577. Recharging Abilities

Some abilities may recharge individually.

```text
[Dash]
1 / 2

Recharge:
4.3s
```

The UI should support both cooldown and charge-based systems.

---

# 578. Casting

Spell or technique casting should have a cast indicator.

```text
FIREBALL

Casting...

████████████░░░

1.2s
```

---

# 579. Channeling

Channeling should be visually different from normal casting.

```text
METEOR

CHANNELING

████████░░░░░░░

Interruptible
```

The player should know:

```text
Can I move?
Can I attack?
Can I be interrupted?
```

---

# 580. Interruptions

Possible interruption states:

```text
Stunned
Silenced
Knocked Down
Interrupted
Movement Cancelled
Resource Depleted
Target Lost
```

Example:

```text
CAST INTERRUPTED

Meteor
Interrupted by:
Stagger
```

---

# 581. Ability Targeting

Different abilities require different targeting systems.

### Single Target

```text
Click Enemy
```

### Area

```text
Place Area
      ↓
Confirm
```

### Cone

```text
      /\
     /  \
    /    \
```

### Line

```text
──────────────►
```

### Self

```text
Automatically targets player
```

---

# 582. Ground Targeting

For area abilities:

```text
            ┌──────────┐
            │   AoE    │
            │          │
            └──────────┘
```

The player should see:

```text
Range
Radius
Affected Targets
Damage Preview
```

before confirmation when appropriate.

---

# 583. Area Preview

Example:

```text
FIRESTORM

Damage:
80–120

Radius:
5m

Targets:
3

████████████████
```

---

# 584. Directional Abilities

Abilities such as sword slashes or breath attacks should display direction.

```text
        PLAYER
          ▲
          │
       ATTACK
     ─────────►
```

---

# 585. Movement Actions

Movement should be integrated with combat.

Possible actions:

```text
Walk
Run
Dash
Dodge
Roll
Teleport
Leap
Fly
Blink
Charge
```

---

# 586. Movement Resource

Some movement abilities consume resources.

Example:

```text
Dash

Stamina:
20

Current:
15

Unavailable
```

The UI should explain why.

---

# 587. Combat Movement State

The player status system should expose:

```text
Normal
Moving
Running
Dodging
Airborne
Stunned
Knocked Down
Casting
Channeling
Dead
```

Other systems can react to these states.

---

# 588. Combat State Machine

The frontend should represent the combat state received from the game engine.

```text
CombatState
│
├── Exploration
├── CombatStart
├── ActiveCombat
├── Victory
├── Defeat
└── Escape
```

Within ActiveCombat:

```text
Idle
Attacking
Casting
Dodging
Stunned
Downed
Dead
```

---

# 589. Combat Start

Combat should have a clear transition.

```text
           ENCOUNTER

       Forest Guardian

              VS

           Sébätin
```

Then transition into the combat HUD.

---

# 590. Combat Victory

Victory should provide useful information without immediately blocking the player.

```text
VICTORY

Forest Guardian Defeated

XP             +1,240
Gold           +85
Sword XP       +140
Magic XP       +75

Items:
• Forest Core
• Guardian Hide

[Continue]
```

---

# 591. Combat Defeat

```text
DEFEATED

You have fallen.

Cause:
Forest Guardian

Damage Taken:
1,420

[Respawn]
[Return to Checkpoint]
[View Details]
```

Actual death rules belong to the game system.

---

# 592. Combat Escape

```text
ESCAPED

You successfully fled
the encounter.

Distance:
124m
```

---

# 593. Damage Feedback

Combat should provide immediate feedback.

Examples:

```text
-84
CRITICAL -142
MISS
BLOCK
DODGE
RESIST
IMMUNE
HEALED +120
```

Damage numbers should be:

- brief
    
- readable
    
- non-blocking
    
- configurable
    

---

# 594. Damage Information

Players should be able to inspect detailed combat information.

Example:

```text
142 DAMAGE

Base:
100

Critical:
×1.5

Fire Bonus:
+20

Target Resistance:
-28

Final:
142
```

This should not clutter the normal combat view.

---

# 595. Critical Hits

Critical attacks should receive enhanced feedback.

```text
CRITICAL!

-248
```

The frontend should not rely entirely on color to communicate critical damage.

---

# 596. Healing Feedback

Healing should be similarly visible.

```text
+180 HP
```

Overhealing:

```text
+180 HP
+40 Shield
```

---

# 597. Combat Log

A collapsible combat log should provide exact information.

```text
COMBAT LOG

21:42:01
You cast Fireball.

21:42:01
Forest Guardian takes 84 Fire damage.

21:42:02
Forest Guardian uses Regeneration.

21:42:03
You dodge Root Snare.
```

---

# 598. Combat Log Filters

```text
[All]
[Damage]
[Healing]
[Abilities]
[Status]
[System]
```

---

# 599. Combat Log Detail

Selecting an event can reveal:

```text
FIREBALL

Caster:
Sébätin

Target:
Forest Guardian

Base Damage:
60

Magic Power:
+22

Fire Affinity:
+14

Resistance:
-12

Final Damage:
84
```

---

# 600. Party Combat

World Seed should support party-based combat.

```text
PARTY

Sébätin
HP ██████████

Ari
HP ████████░░

Mira
HP █████████░

Kael
HP ███░░░░░░░
```

---

# 601. Party Member Interaction

Selecting a party member should allow:

```text
Target
Inspect
Heal
Buff
Follow
Trade
Command
```

depending on abilities and gameplay rules.

---

# 602. Party Member Status Effects

Party members should display important effects.

```text
Ari
HP ███████░░░

[Poison]
[Haste]
```

The UI should avoid displaying every minor effect unless the player requests detailed information.

---

# 603. Party Targeting

Healing abilities should allow:

```text
Self
Ally
Party
Area
```

Example:

```text
Heal

Target:
Ari

HP:
420 / 800

[Confirm]
```

---

# 604. Enemy Groups

When multiple enemies exist:

```text
TARGETS

① Forest Wolf
② Forest Wolf
③ Alpha Wolf
④ Goblin Scout
```

The player should be able to cycle between targets.

---

# 605. Enemy Group Health

The UI should not show enormous amounts of enemy information.

Default:

```text
Alpha Wolf
██████████░░
```

Detailed inspection can reveal:

```text
Level
HP
Status
Abilities
Weaknesses
Resistances
```

---

# 606. Boss UI

Boss encounters should receive a specialized interface.

```text
╔══════════════════════════════════════════════════╗
║              FOREST GUARDIAN                     ║
║ Level 31                                         ║
║                                                  ║
║ ███████████████████████░░░░░                    ║
║                                                  ║
║ Phase 2                         ENRAGED          ║
╚══════════════════════════════════════════════════╝
```

---

# 607. Boss Phases

Boss UI should support:

```text
Phase 1
Phase 2
Phase 3
Enraged
Desperate
Final Form
Transformation
```

---

# 608. Boss Phase Transition

```text
FOREST GUARDIAN

PHASE 2

"The forest itself answers
its master's call."
```

The transition should be noticeable without becoming intrusive.

---

# 609. Boss Mechanics

The UI may communicate mechanics such as:

```text
Incoming Attack
Safe Zone
Weak Point
Charge Attack
Interrupt Window
Enrage Timer
```

---

# 610. Weak Points

If discovered:

```text
WEAK POINT

Core

+25% Damage
```

If not discovered:

```text
???
```

This connects combat with exploration, abilities, Appraisal, and knowledge systems.

---

# 611. Environmental Combat

Combat should not exist independently from the world.

Potential environmental interactions:

```text
Fire + Grass
Water + Lightning
Ice + Water
Wind + Fire
Darkness + Light
Terrain
Weather
Time
Elevation
Destruction
```

The UI should communicate meaningful interactions.

Example:

```text
ENVIRONMENTAL EFFECT

Rain

Fire Damage:
-20%

Lightning Damage:
+15%
```

---

# 612. Combat Environment Status

```text
WEATHER
Rain

TERRAIN
Forest

TIME
Night

SPECIAL
Mana-rich environment
```

This could appear in a small expandable panel.

---

# 613. Elemental Interaction

Abilities should communicate interaction when useful.

Example:

```text
Fireball

Target:
Wet

Interaction:

Steam Burst

Potential Effect:
Area Blindness
```

The system should make interactions discoverable rather than requiring players to memorize every rule.

---

# 614. Combat Pause

If World Seed supports pause:

```text
PAUSED

[Resume]
[Combat Log]
[Abilities]
[Character]
[Settings]
[Quit]
```

If multiplayer exists, pause behavior should be determined separately.

---

# 615. Combat Menu

The combat menu should expose:

```text
Character
Inventory
Equipment
Skills
Abilities
Quest
Map
Party
Combat Log
Settings
```

Some menus may be restricted during combat.

---

# 616. Inventory During Combat

Combat access should be configurable.

For example:

```text
Potion
Food
Scroll
Equipment
```

could be accessible while:

```text
Changing Equipment
Selling
Crafting
```

is prohibited.

---

# 617. Consumables

Consumables should show:

```text
Potion
x12

Restore:
150 HP
```

If unavailable:

```text
Potion
x0

Unavailable
```

---

# 618. Quick Item Slots

Example:

```text
[Q] Health Potion
[E] Mana Potion
[R] Antidote
```

The player should be able to configure these.

---

# 619. Weapon Actions

Equipment can provide actions.

Example:

```text
Equipped:

Flameblade

Actions:

[1] Slash
[2] Flame Slash
[3] Guard
```

This connects the Equipment UI to the Combat UI.

---

# 620. Equipment State

If a weapon breaks or becomes unusable:

```text
FLAMEBLADE

Durability:
0 / 100

BROKEN

Weapon attacks disabled.
```

The combat UI should immediately reflect this.

---

# 621. Transformation

Some characters may possess transformation abilities.

Example:

```text
TRANSFORM

Human
      ↓
Awakened Form
      ↓
Divine Form
```

During transformation:

```text
FORM:
Awakened

Duration:
28s

Resource:
85%
```

---

# 622. Transformation UI

```text
AWAKENED FORM

████████████░░

Duration:
18.2s

Effects:

+25% Damage
+20% Speed
+40% Mana
```

---

# 623. Power-System Combat UI

Different power systems should modify the action bar rather than create separate combat interfaces.

Example:

```text
Mana:
[Fireball] [Barrier] [Teleport]

Qi:
[Iron Body] [Qi Strike] [Flash Step]

Chakra:
[Clone] [Fire Style] [Substitution]
```

The core combat HUD remains the same.

---

# 624. Multiple Power Systems

A hybrid character may have:

```text
[Fireball]
[Qi Strike]
[Shadow Step]
[Heal]
[Chakra Clone]
```

The player should be able to distinguish the origin of each ability.

Ability tooltip:

```text
QI STRIKE

Power System:
Qi

Cost:
35 Qi
```

---

# 625. Combat Resource Management

The player should be able to understand:

```text
What do I have?
What does this ability cost?
How quickly does it regenerate?
What happens if I run out?
```

Example:

```text
Qi
220 / 400

Regeneration:
+8 / sec

Qi Strike:
-35

Iron Body:
-10 / sec
```

---

# 626. Combo System

The combat system may eventually support ability chains.

Example:

```text
Slash
  ↓
Heavy Slash
  ↓
Qi Strike
  ↓
Finisher
```

The UI can display:

```text
COMBO ×4

+12% Damage
```

---

# 627. Combo Window

```text
NEXT:

Qi Strike

██████░░░

0.8s
```

This tells the player how long they have to continue a combo.

---

# 628. Combat Streaks

Potential systems:

```text
Combo
Kill Streak
Perfect Dodge
Perfect Block
No-Hit
Style Rating
```

These should be optional rather than universally required.

---

# 629. Defensive Combat

Combat should support:

```text
Block
Parry
Dodge
Counter
Barrier
Resistance
Invulnerability
Absorption
Reflection
```

---

# 630. Block Feedback

```text
BLOCKED

Damage:
84 → 21

Blocked:
63
```

---

# 631. Parry Feedback

```text
PERFECT PARRY

Enemy Staggered

Counter Window:
1.4s
```

---

# 632. Dodge Feedback

```text
DODGED

Root Snare
```

Minimal feedback is preferable during frequent events.

---

# 633. Crowd Control

Supported states may include:

```text
Stun
Silence
Root
Slow
Freeze
Sleep
Fear
Charm
Confusion
Knockback
Knockdown
Bind
Blind
```

The action bar should immediately reflect disabled abilities.

Example:

```text
SILENCED

Magic abilities unavailable.
```

---

# 634. Death State

When HP reaches zero:

```text
HP
0 / 900

STATE:
DOWNED
```

Depending on game rules, the character may:

```text
Die
Bleed Out
Await Revival
Enter Spirit Form
Respawn
```

---

# 635. Downed State

For party-based systems:

```text
Sébätin

DOWNED

Revive available:
12.4s
```

Party members can interact with the downed character.

---

# 636. Combat Accessibility

The UI should support:

```text
Adjustable UI Scale
Reduced Screen Effects
Reduced Damage Numbers
Reduced Camera Shake
Colorblind-Friendly Indicators
Text Combat Log
Toggle Floating Numbers
Controller Navigation
Keyboard Shortcuts
```

---

# 637. Camera Feedback

Combat camera effects should be configurable.

Potential effects:

```text
Hit Shake
Critical Shake
Boss Attack
Ultimate
Transformation
Death
```

Settings:

```text
Camera Shake
[Off] [Low] [Medium] [High]
```

---

# 638. Combat Effects

Players should be able to reduce:

```text
Particles
Screen Flash
Bloom
Damage Numbers
Ability Effects
Environmental Effects
```

This becomes increasingly important when multiple players use high-power abilities simultaneously.

---

# 639. Combat Notifications

Important events can appear in the center/top of the screen.

Examples:

```text
NEW ABILITY
LEVEL UP
BOSS ENRAGED
PHASE 2
LOW HEALTH
POWER AWAKENED
COMBO
CRITICAL
```

Minor events should remain in the combat log.

---

# 640. Low Health Warning

When health becomes critical:

```text
HP
████░░░░░░░░

LOW HEALTH
```

The warning should be configurable.

---

# 641. Combat Objectives

Combat may have objectives beyond:

```text
Kill Enemy
```

Examples:

```text
Protect NPC
Survive 60 seconds
Destroy Crystal
Escape
Capture Location
Interrupt Ritual
Keep Ally Alive
Defeat Boss Without Killing Minions
```

---

# 642. Combat Objective UI

```text
OBJECTIVE

Protect Mira

Mira HP:
████████░░

Time Remaining:
02:31
```

This connects directly to the Quest + Objectives system.

---

# 643. Combat Quest Integration

Quest objectives should update automatically.

Example:

```text
QUEST

"The Forest Threat"

Objective:
Defeat Forest Guardian

Progress:
0 / 1
```

After victory:

```text
✓ Forest Guardian Defeated
```

No manual interaction should be required.

---

# 644. Combat Rewards Integration

After combat:

```text
QUEST COMPLETE

The Forest Threat

Rewards:

+1,200 XP
+150 Gold
Forest Guardian Core
```

The reward system should feed directly into Character Progression and Inventory.

---

# 645. Combat Architecture

Recommended frontend structure:

```text
<CombatScreen>
│
├── <CombatWorld>
│
├── <PlayerStatus>
│   ├── <ResourceBars>
│   ├── <StatusEffects>
│   └── <CombatState>
│
├── <TargetStatus>
│   ├── <TargetInfo>
│   ├── <TargetHealth>
│   └── <TargetEffects>
│
├── <PartyStatus>
│
├── <ActionBar>
│   ├── <ActionSlot>
│   ├── <CooldownOverlay>
│   └── <ResourceCost>
│
├── <CombatNotifications>
│
├── <CombatLog>
│
├── <CombatObjectives>
│
└── <CombatMenu>
```

---

# 646. Combat State Model

```typescript
interface CombatState {
    active: boolean;

    phase: CombatPhase;

    player: CombatantState;

    allies: CombatantState[];

    enemies: CombatantState[];

    currentTarget?: string;

    objectives: CombatObjective[];

    combatLog: CombatLogEntry[];
}
```

---

# 647. Combatant State

```typescript
interface CombatantState {
    id: string;

    name: string;

    level?: number;

    health: ResourceState;

    resources: ResourceState[];

    statusEffects: StatusEffect[];

    state: CombatantStateType;

    position?: Position;

    targetId?: string;
}
```

---

# 648. Action State

```typescript
interface CombatAction {
    id: string;

    name: string;

    type: CombatActionType;

    abilityId?: string;

    itemId?: string;

    keybind?: string;

    cooldown?: CooldownState;

    charges?: ChargeState;

    resourceCosts?: ResourceCost[];

    enabled: boolean;

    disabledReason?: string;
}
```

---

# 649. Combat Events

Combat should communicate through events.

```typescript
type CombatEvent =
    | "combat.started"
    | "combat.ended"
    | "combat.damage"
    | "combat.heal"
    | "combat.miss"
    | "combat.block"
    | "combat.parry"
    | "combat.dodge"
    | "combat.status_applied"
    | "combat.status_removed"
    | "combat.cast_started"
    | "combat.cast_completed"
    | "combat.cast_interrupted"
    | "combat.target_changed"
    | "combat.phase_changed"
    | "combat.defeated";
```

---

# 650. Combat UI Data Flow

```text
PLAYER ACTION
      ↓
INPUT SYSTEM
      ↓
COMBAT SYSTEM
      ↓
VALIDATE ACTION
      ↓
EXECUTE ABILITY
      ↓
GAME STATE UPDATE
      ↓
COMBAT EVENT
      ↓
COMBAT UI
```

The frontend should **not** determine whether an attack actually succeeds.

For example, the frontend may request:

```text
"Cast Fireball"
```

The game system determines:

```text
Is the player alive?
Does the player know Fireball?
Enough Mana?
Valid target?
In range?
Silenced?
Cooldown complete?
```

The frontend then displays the result.

---

# 651. Client vs Game Logic

### Frontend

Responsible for:

```text
Displaying HP
Displaying cooldowns
Displaying actions
Displaying targets
Displaying animations
Receiving input
Displaying results
```

### Game Logic

Responsible for:

```text
Damage
Hit Chance
Critical Chance
Resistance
Resource Costs
Cooldowns
Status Effects
Combat Rules
AI
Death
Victory
```

This separation is critical.

---

# 652. Responsive Combat UI

World Seed may eventually run on:

```text
Desktop
Laptop
Tablet
Mobile
Controller
Keyboard + Mouse
```

The combat UI should therefore use responsive layouts.

Desktop:

```text
Full HUD
```

Smaller screen:

```text
Condensed HUD
Expandable Panels
```

---

# 653. Keyboard Controls

Potential defaults:

```text
1–0     Action Bar
Q       Quick Item
E       Interact
Tab     Target
F       Target Nearest
R       Reload/Secondary
Space   Dodge/Jump
Esc     Menu
```

These should be configurable.

---

# 654. Controller Controls

The architecture should eventually support:

```text
Face Buttons
Triggers
Bumpers
D-Pad
Analog Targeting
Radial Menus
```

A radial ability menu could be used when action slots exceed available buttons.

---

# 655. Radial Ability Menu

```text
              [Fireball]

       [Heal]       [Dash]

             [Player]

       [Barrier]    [Slash]

              [Potion]
```

This is especially useful for controller support.

---

# 656. Combat UI Customization

Players should eventually be able to:

```text
Move HUD Elements
Resize Elements
Hide Elements
Change Action Bar Layout
Change Keybinds
Change Resource Display
Change Combat Log Position
Change Damage Number Settings
```

---

# 657. Minimal HUD Mode

For players who prefer immersion:

```text
        Battlefield

                 Target

              Player

         [Action Bar]
```

Most information appears only when needed.

---

# 658. Detailed HUD Mode

For advanced players:

```text
Player
Target
Party
Resources
Status
Buffs
Debuffs
Combat Log
Objectives
Action Bar
Enemy Information
Environmental Effects
```

---

# 659. Combat Information Hierarchy

The UI should prioritize:

```text
1. Am I alive?
2. What am I targeting?
3. What can I do right now?
4. What is threatening me?
5. What resources do I have?
6. What effects are active?
7. What is happening in the battle?
8. What happened previously?
```

---

# 660. Combat Loop

The complete frontend loop becomes:

```text
                   ENCOUNTER
                       ↓
                  TARGET ENEMY
                       ↓
                 VIEW RESOURCES
                       ↓
                 SELECT ACTION
                       ↓
                  TARGET / AIM
                       ↓
                   EXECUTE
                       ↓
              ┌────────┴────────┐
              ↓                 ↓
           SUCCESS            FAILURE
              ↓                 ↓
          FEEDBACK          ERROR STATE
              ↓                 ↓
         GAME EVENTS       PLAYER REACTS
              │                 │
              └────────┬────────┘
                       ↓
                  COMBAT STATE
                       ↓
                CONTINUE FIGHT
                       ↓
              ┌────────┴────────┐
              ↓                 ↓
            VICTORY           DEFEAT
              ↓                 ↓
          REWARDS            DEATH
              ↓                 ↓
        PROGRESSION          RECOVERY
              ↓                 ↓
              └────────┬────────┘
                       ↓
                     WORLD
```

---

# 661. Relationship to World Seed Systems

Combat becomes the intersection point of nearly every major system.

```text
                       CHARACTER
                           │
                    ┌──────┴──────┐
                    ▼             ▼
                EQUIPMENT      PROGRESSION
                    │             │
                    └──────┬──────┘
                           ▼
                         COMBAT
                           │
          ┌────────────────┼────────────────┐
          ▼                ▼                ▼
        SKILLS          ABILITIES         ITEMS
          │                │                │
          └────────────────┼────────────────┘
                           ▼
                         WORLD
                           │
             ┌─────────────┼─────────────┐
             ▼             ▼             ▼
           QUESTS         NPCs         ENEMIES
             │             │             │
             └─────────────┼─────────────┘
                           ▼
                        REWARDS
                           │
                           ▼
                     PROGRESSION
```

---

# 662. Core Design Principle

Combat should never feel like a separate minigame attached to World Seed.

It should feel like the natural result of:

```text
Character
+
World
+
Abilities
+
Equipment
+
Knowledge
+
Environment
+
Player Decisions
```

The same character that exists in the Character UI is the character that exists in combat.

The same world represented by the World Map is the battlefield.

The same abilities learned through progression become combat actions.

The same quests that exist in the Quest UI create combat objectives.

The same NPCs encountered through Dialogue can become allies, enemies, bosses, or combat objectives.

---

# 663. Final Combat Frontend Requirements

The initial implementation should support:

### Core

- Combat HUD
    
- Player HP
    
- Dynamic resources
    
- Target selection
    
- Enemy HP
    
- Action bar
    
- Ability activation
    
- Cooldowns
    
- Resource costs
    
- Basic status effects
    
- Combat notifications
    
- Combat log
    
- Victory / defeat states
    

### Advanced

- Party combat
    
- Boss health bars
    
- Boss phases
    
- Area targeting
    
- Casting
    
- Channeling
    
- Interruptions
    
- Environmental effects
    
- Combo systems
    
- Transformations
    
- Multiple power systems
    
- Dynamic resources
    
- Combat objectives
    
- Advanced enemy information
    

### Future

- Ability fusion
    
- Custom abilities
    
- Complex elemental interactions
    
- Advanced AI indicators
    
- Controller radial menus
    
- Full HUD customization
    
- Multiplayer combat
    
- Large-scale battles
    

````

---

# 664. The World Seed Combat Architecture

The most important architectural concept is:

```text
             ┌──────────────────────┐
             │      GAME STATE      │
             └──────────┬───────────┘
                        │
            ┌───────────┼───────────┐
            │           │           │
            ▼           ▼           ▼
       CHARACTER      WORLD       COMBAT
            │           │           │
            └───────────┼───────────┘
                        ▼
                  COMBAT EVENTS
                        │
                        ▼
                  COMBAT HUD
                        │
             ┌──────────┼──────────┐
             ▼          ▼          ▼
          STATUS      ACTIONS     TARGETS
             │          │          │
             └──────────┼──────────┘
                        ▼
                   PLAYER INPUT
                        │
                        ▼
                   GAME SYSTEM
````
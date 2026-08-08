# Frontend Design Specification — Inventory & Equipment

**Version:** 0.3.0  
**Status:** Design Draft  
**Scope:** Inventory + Equipment  
**Last Updated:** August 7, 2026

---

# 105. Inventory & Equipment Philosophy

Inventory and Equipment are two closely related but distinct systems.

### Inventory

Answers:

> "What does my character possess?"

### Equipment

Answers:

> "What is my character currently using?"

The frontend should make moving between these systems extremely easy.

The interface should support simple inventory management while remaining capable of representing highly complex items.

World Seed items may eventually contain:

- Physical properties
    
- Magical properties
    
- Rarity
    
- Quality
    
- Durability
    
- Enchantments
    
- Skills
    
- Abilities
    
- Requirements
    
- Crafting information
    
- Lore
    
- Ownership
    
- Origin
    
- History
    
- Evolution
    
- Quest relevance
    
- Custom properties
    

The UI must therefore be **data-driven and extensible**.

---

# 106. Inventory Architecture

```text
Inventory
│
├── Items
│   ├── Weapons
│   ├── Armor
│   ├── Accessories
│   ├── Consumables
│   ├── Materials
│   ├── Quest Items
│   ├── Tools
│   └── Miscellaneous
│
├── Currency
│
├── Storage
│
└── Item Details
```

Equipment:

```text
Equipment
│
├── Equipment Slots
├── Equipped Items
├── Equipment Comparison
├── Equipment Effects
└── Equipment Management
```

---

# 107. SCR-010 — Inventory

The Inventory is a primary navigation destination.

Recommended layout:

```text
┌──────────────────────────────────────────────────────────────────────────┐
│ INVENTORY                                               [Search] [Sort]  │
├───────────────────────┬──────────────────────────────────────────────────┤
│                       │                                                  │
│ CATEGORIES            │                 ITEM GRID                        │
│                       │                                                  │
│ All                   │  ┌────┐ ┌────┐ ┌────┐ ┌────┐ ┌────┐            │
│ Weapons               │  │    │ │    │ │    │ │    │ │    │            │
│ Armor                 │  │ ⚔  │ │ 🛡 │ │ ✦  │ │ 🧪 │ │ ?  │            │
│ Accessories           │  └────┘ └────┘ └────┘ └────┘ └────┘            │
│ Consumables           │                                                  │
│ Materials             │  ┌────┐ ┌────┐ ┌────┐ ┌────┐ ┌────┐            │
│ Quest Items           │  │    │ │    │ │    │ │    │ │    │            │
│ Tools                 │  │    │ │    │ │    │ │    │ │    │            │
│ Miscellaneous         │  └────┘ └────┘ └────┘ └────┘ └────┘            │
│                       │                                                  │
│                       │                                                  │
├───────────────────────┴──────────────────────────────────────────────────┤
│ 42 / 100 Slots                                      Gold: 1,240         │
└──────────────────────────────────────────────────────────────────────────┘
```

---

# 108. Inventory Regions

The Inventory consists of:

1. Inventory Header
    
2. Category Navigation
    
3. Search/Filter Controls
    
4. Item Grid
    
5. Item Detail Panel
    
6. Capacity Indicator
    
7. Currency Display
    

The Item Detail Panel may be hidden until an item is selected.

---

# 109. Inventory Header

The header contains:

```text
INVENTORY

[Search]
[Filter]
[Sort]
[View]
```

Optional:

```text
[Storage]
[Equipment]
```

---

# 110. Category Navigation

Default categories:

- All
    
- Weapons
    
- Armor
    
- Accessories
    
- Consumables
    
- Materials
    
- Quest Items
    
- Tools
    
- Miscellaneous
    

The category system must support future additions.

For example:

- Books
    
- Relics
    
- Soul Items
    
- Magical Components
    
- Currency Items
    
- Seeds
    
- Pets
    
- Mounts
    

The frontend must not hard-code a fixed category list.

---

# 111. Item Grid

The default Inventory presentation should be a grid.

Example:

```text
┌───────┐
│       │
│  ⚔    │
│       │
│   12  │
└───────┘
```

Each slot may contain:

- Item icon
    
- Quantity
    
- Rarity indicator
    
- Bound indicator
    
- Equipped indicator
    
- Favorite indicator
    
- Quest indicator
    
- Lock indicator
    

---

# 112. Item Slot

The reusable `ItemSlot` component should support:

```text
ItemSlot
│
├── Icon
├── Quantity
├── Rarity
├── State
├── Badges
└── Selection
```

Possible states:

- Empty
    
- Occupied
    
- Selected
    
- Hovered
    
- Disabled
    
- Locked
    
- Equipped
    
- Quest
    
- Favorite
    

---

# 113. Item Card

The `ItemCard` component is a more detailed representation than `ItemSlot`.

Example:

```text
┌───────────────────────────────┐
│ ⚔                             │
│                               │
│ Moonsteel Sword               │
│ Rare                          │
│                               │
│ ATK +42                       │
│                               │
│ Level Requirement: 10         │
└───────────────────────────────┘
```

Item Cards may be used in:

- Inventory
    
- Equipment
    
- Loot
    
- Shops
    
- Crafting
    
- Rewards
    
- Quest interfaces
    

---

# 114. Item Rarity

World Seed should support configurable rarity tiers.

Potential default tiers:

```text
Common
Uncommon
Rare
Epic
Legendary
Mythic
Unique
Divine
Unknown
```

This list is not final.

Rarity should be represented through:

- Border
    
- Icon
    
- Label
    
- Typography
    
- Optional visual effect
    

Rarity should **never rely solely on color**.

---

# 115. Unknown Items

World Seed supports discovery.

An item may initially be unknown.

Example:

```text
┌─────────────────────────┐
│                         │
│          ?              │
│                         │
│      Unknown Item       │
│                         │
└─────────────────────────┘
```

Unknown information may include:

- Name
    
- Rarity
    
- Effects
    
- Origin
    
- Lore
    
- Requirements
    

The frontend must support partial item identification.

---

# 116. Item Identification

An item may transition through:

```text
Unknown
   ↓
Discovered
   ↓
Identified
   ↓
Fully Understood
```

The frontend should display only information the player has access to.

---

# 117. Search

Inventory search should support:

- Item name
    
- Description
    
- Type
    
- Tags
    
- Material
    
- Effects
    
- Creator
    
- Origin
    

Search should update results dynamically.

Example:

```text
Search: "fire"

Results:

Fire Crystal
Flame Sword
Fire Resistance Potion
Ashen Cloth
```

---

# 118. Filtering

Filters may include:

- Category
    
- Rarity
    
- Level requirement
    
- Equipment slot
    
- Usable
    
- Equippable
    
- Quest item
    
- Bound/unbound
    
- Favorite
    
- Weight
    
- Value
    

Filters should be combinable.

Example:

```text
Weapons
+
Rare+
+
Level ≤ 20
```

---

# 119. Sorting

Supported sorting options:

- Name
    
- Rarity
    
- Value
    
- Weight
    
- Level
    
- Quantity
    
- Recently acquired
    
- Recently used
    

The player's sorting preference may be persisted.

---

# 120. Inventory View Modes

The Inventory should eventually support:

### Grid

Best for visual browsing.

### List

Best for detailed information.

### Compact

Best for large inventories.

Example:

```text
GRID
[⚔] [🛡] [🧪] [✦]

LIST
Moonsteel Sword    Rare    ATK +42
Iron Shield        Common  DEF +18
Healing Potion     Common  Restore 50 HP
```

The selected view mode may be stored as a user preference.

---

# 121. Item Selection

Selecting an item should display its details.

The detail panel may appear:

- On the right side
    
- As an overlay
    
- As a modal
    
- In a dedicated page
    

Default desktop behavior:

**Right-side detail panel.**

---

# 122. Item Detail Panel

Recommended layout:

```text
┌────────────────────────────────────┐
│ MOONSTEEL SWORD                    │
│ Rare                               │
├────────────────────────────────────┤
│                                    │
│              [ICON]                │
│                                    │
├────────────────────────────────────┤
│ Attack                 +42         │
│ Durability             87 / 100    │
│ Weight                 4.2         │
│ Value                  850         │
├────────────────────────────────────┤
│ Requirements                       │
│ Level 10                           │
│ Strength 14                        │
├────────────────────────────────────┤
│ Effects                            │
│ Moonlight Edge                     │
│                                    │
├────────────────────────────────────┤
│ Description                        │
│ A blade forged beneath...          │
├────────────────────────────────────┤
│ [Equip] [Use] [Drop]               │
└────────────────────────────────────┘
```

---

# 123. Item Information Hierarchy

The detail panel should prioritize:

1. Name
    
2. Type
    
3. Rarity
    
4. Icon/visual
    
5. Primary statistics
    
6. Requirements
    
7. Effects
    
8. Description
    
9. Lore
    
10. Technical information
    

The player should be able to understand the item's practical purpose quickly.

---

# 124. Item Actions

Available actions depend on item type and state.

Possible actions:

- Equip
    
- Unequip
    
- Use
    
- Consume
    
- Read
    
- Inspect
    
- Compare
    
- Sell
    
- Trade
    
- Drop
    
- Destroy
    
- Favorite
    
- Move
    
- Store
    

The frontend must receive valid actions from the game system rather than assuming every item supports every action.

---

# 125. Action State

Example:

```text
Item: Moonsteel Sword

Available:
✓ Equip
✓ Compare
✓ Favorite
✓ Move

Unavailable:
✕ Use
✕ Consume

Hidden:
Trade
```

The distinction between unavailable and hidden actions is intentional.

---

# 126. Item Confirmation

Potentially destructive actions require confirmation.

Examples:

```text
Drop Item

Are you sure you want to drop:

Moonsteel Sword ×1

[Cancel] [Drop]
```

For extremely valuable or unique items, an additional confirmation may be required.

---

# 127. Favorite Items

Players should be able to favorite items.

Favorited items may:

- Display a star
    
- Appear in a Favorites filter
    
- Be protected from bulk actions
    
- Require confirmation before destruction
    

---

# 128. Quest Items

Quest items should be clearly identifiable.

Example:

```text
[QUEST]
Ancient Key
```

The item detail panel should identify associated quests when appropriate.

---

# 129. Bound Items

Items may have ownership restrictions.

Possible states:

```text
Unbound
Bound to Character
Bound to Account
Quest Bound
Soulbound
```

The UI should clearly communicate trading restrictions.

---

# 130. Item Durability

Equipment with durability should display:

```text
Durability
████████████░░
87 / 100
```

Durability states:

- Normal
    
- Worn
    
- Damaged
    
- Critical
    
- Broken
    

Broken equipment should remain visually distinguishable.

---

# 131. Weight and Carry Capacity

If World Seed uses a weight-based inventory system, the bottom of the Inventory should display:

```text
Carry Weight

42.8 / 75.0
██████████░░░░
```

States:

### Normal

Within capacity.

### Heavy

Approaching capacity.

### Overloaded

Exceeding capacity.

The exact mechanics are controlled by the game system.

---

# 132. Inventory Capacity

If slot-based capacity is used:

```text
42 / 100 Slots
```

If weight-based capacity is used:

```text
42.8 / 75.0 Weight
```

The frontend should support both models.

It should also support future hybrid systems.

---

# 133. Storage

Characters may have access to external storage.

Potential storage sources:

- Personal storage
    
- Bank
    
- Guild storage
    
- House
    
- Camp
    
- Shared storage
    
- Special magical storage
    

The same Inventory components should be reusable.

Example:

```text
Inventory
     ↕
Storage
```

---

# 134. Inventory Transfer

Items may be transferred through:

- Click actions
    
- Drag and drop
    
- Quantity dialogs
    
- Context menus
    

Example:

```text
Inventory                 Storage

[⚔] [🧪] [🛡]      →      [📦] [📦] [📦]
```

---

# 135. Quantity Dialog

For stackable items:

```text
Move Item

Healing Potion

Quantity:
[ 25 ]

[Cancel] [Move]
```

Buttons:

- Minimum
    
- Half
    
- Maximum
    

may be provided.

---

# 136. Drag and Drop

Drag-and-drop may be used for:

- Moving items
    
- Equipping items
    
- Unequipping items
    
- Reordering
    
- Moving to storage
    
- Moving between containers
    

Drag operations should provide visual feedback.

Example:

```text
DRAGGING
     ↓
[Moonsteel Sword]
     ↓
[Main Hand]
```

---

# 137. Equipment Interface

Equipment is accessible through:

- Character Overview
    
- Character Navigation
    
- Inventory item action
    
- Equipment shortcut
    

---

# 138. SCR-011 — Equipment Layout

Recommended desktop layout:

```text
┌─────────────────────────────────────────────────────────────────────┐
│ EQUIPMENT                                                           │
├──────────────────────────────┬──────────────────────────────────────┤
│                              │                                      │
│          CHARACTER           │          EQUIPMENT                   │
│                              │                                      │
│             [HEAD]           │ Head        [Helmet]                │
│          [WEAPON] [OFFHAND]  │ Chest       [Armor]                 │
│             [CHEST]           │ Hands       [Gloves]                │
│          [ACCESSORY]          │ Legs        [Pants]                 │
│                              │ Feet        [Boots]                 │
│                              │ Main Hand   [Sword]                 │
│                              │ Off Hand    [Shield]                │
│                              │ Accessory   [Ring]                  │
│                              │ Accessory   [Amulet]                │
│                              │                                      │
├──────────────────────────────┴──────────────────────────────────────┤
│ EQUIPMENT STATS                                                     │
│ Attack +42   Defense +31   Magic +18   Weight 24.2                  │
└─────────────────────────────────────────────────────────────────────┘
```

The exact slots are data-driven.

---

# 139. Equipment Slot System

The frontend should not hard-code:

```text
Head
Chest
Legs
Feet
```

as the only possible slots.

Instead:

```typescript
interface EquipmentSlot {
    id: string;
    name: string;
    category: string;
    acceptedItemTypes: string[];
    item?: ItemReference;
}
```

This allows unusual equipment systems.

Examples:

```text
Weapon
Off-Hand
Ring
Necklace
Back
Wings
Tail
Aura
Soul
Core
Relic
```

---

# 140. Race-Specific Equipment

World Seed may eventually support species-specific equipment slots.

For example:

```text
Fairy
├── Wings
├── Core
└── Nature Bond
```

or:

```text
Dwarf
├── Tool Belt
├── Forge Relic
└── Heritage Item
```

The frontend should support these without creating separate Equipment screens.

---

# 141. Equipment Slot States

Each slot supports:

### Empty

```text
[ + ]
```

### Equipped

```text
[⚔ Sword]
```

### Locked

```text
[🔒]
```

### Disabled

Slot exists but cannot currently be used.

### Conditional

Slot becomes available based on character state.

---

# 142. Equipment Comparison

Selecting an item that can be equipped should automatically provide comparison.

Example:

```text
CURRENT                     NEW

Iron Sword                  Moonsteel Sword

ATK +18                     ATK +42
Weight 3.2                  Weight 4.2
Durability 54               Durability 87

──────────────────────────────────────

Attack                  +24
Weight                  +1.0
Durability              +33
```

Stat changes should be readable without requiring the player to calculate them manually.

---

# 143. Comparison Rules

The comparison system should support:

- Base statistics
    
- Modified statistics
    
- Effects
    
- Requirements
    
- Set bonuses
    
- Enchantments
    
- Durability
    
- Weight
    

The comparison component should be reusable outside Equipment.

---

# 144. Equipment Effects

Equipment may affect:

- Attributes
    
- Resources
    
- Skills
    
- Abilities
    
- Resistances
    
- Movement
    
- Appearance
    
- Evolution
    
- Class eligibility
    

The UI should display relevant effects without assuming a fixed effect list.

---

# 145. Set Equipment

The frontend should support equipment sets.

Example:

```text
MOONLIGHT SET

✓ Moonlight Sword
✓ Moonlight Armor
✕ Moonlight Crown
✕ Moonlight Boots

2 / 4 pieces

2-Piece Bonus
+5% Magic Damage

4-Piece Bonus
???
```

Unknown bonuses should remain unknown.

---

# 146. Equipment Appearance

Equipment may affect the character's visual representation.

The Character Renderer should be capable of receiving:

```text
Base Appearance
+
Equipment Appearance
+
Cosmetic Appearance
+
Effects
```

This allows the visual character model to change when equipment changes.

---

# 147. Cosmetic Equipment

Gameplay equipment and cosmetic appearance should be conceptually separable.

Potential system:

```text
Gameplay Equipment
        +
Cosmetic Equipment
        ↓
Character Appearance
```

This allows players to potentially display one appearance while using another item's statistics.

Whether World Seed implements this feature is **TODO**.

---

# 148. Equipment Restrictions

The frontend should display requirements.

Examples:

```text
Requires:

Level 20
Strength 25
Race: Dwarf
Class: Warrior
```

If requirements are not satisfied:

```text
✕ Strength 25
Current: 18
```

The interface should explain the missing requirement where possible.

---

# 149. Equipment Actions

Available actions:

- Equip
    
- Unequip
    
- Compare
    
- Inspect
    
- Repair
    
- Upgrade
    
- Enchant
    
- Refine
    
- Favorite
    
- Move
    
- Store
    

Actual availability depends on game systems.

---

# 150. Repair

If durability exists, equipment may support repair.

Example:

```text
Repair Moonsteel Sword

Durability:
32 / 100

Repair Cost:
25 Gold

Materials:
Iron Fragment ×2

[Cancel] [Repair]
```

---

# 151. Upgrade

Equipment may eventually support upgrades.

Potential interface:

```text
MOONSTEEL SWORD

Current:
ATK +42

Upgrade → +1

Cost:
Moonstone ×3
Gold ×500

Result:
ATK +46

[Upgrade]
```

The interface should clearly show the expected result before committing.

---

# 152. Enchantment

Potential future system:

```text
Moonsteel Sword

Enchantment Slots
○ Empty
○ Fire Damage
○ Empty

Available Enchantments
──────────────────────
Flame Edge
Frost Edge
Vampiric
Sharpness
```

This interface should remain independent from the base Equipment component.

---

# 153. Item Lore

World Seed items may contain lore.

Lore should be visually secondary to gameplay information.

Example:

```text
DESCRIPTION

A blade forged from moonsteel.

──────────────

LORE

The first moonsteel weapons were said to have
been created during the Long Night...
```

Lore can optionally be expandable.

---

# 154. Item History

Rare or unique items may have history.

Potential information:

```text
ITEM HISTORY

Created by:
Unknown

First discovered:
The Silver Forest

Previous Owners:
???

Notable Events:
???
```

Unknown information must remain explicitly unknown.

---

# 155. Unique Items

Unique items may have additional UI.

Example:

```text
[UNIQUE]

WORLDSEED

This item appears to possess properties
that do not correspond to conventional
item classifications.
```

Unique items may have custom interfaces if necessary.

---

# 156. Inventory Notifications

When an item is acquired:

```text
┌─────────────────────────────┐
│ ITEM ACQUIRED               │
│                             │
│ [⚔] Moonsteel Sword         │
│ Rare                        │
│                             │
│ Quantity: 1                 │
└─────────────────────────────┘
```

The notification should not block gameplay unnecessarily.

---

# 157. Loot Interface

Loot may be presented as:

### Automatic acquisition

Items immediately enter inventory.

### Loot window

```text
┌─────────────────────────────┐
│ LOOT                        │
├─────────────────────────────┤
│ ⚔ Moonsteel Sword           │
│ 🧪 Healing Potion ×3         │
│ ✦ Moon Crystal              │
│                             │
│ [Take All]                  │
└─────────────────────────────┘
```

### Individual selection

The player chooses items.

The appropriate mode is determined by the game system.

---

# 158. Item Tooltips

Tooltips are one of the most important reusable components.

Compact tooltip:

```text
Moonsteel Sword
Rare
ATK +42
```

Expanded tooltip:

```text
Moonsteel Sword
Rare

ATK +42
Weight 4.2
Durability 87/100

Level Requirement: 10

Moonlight Edge
+10% damage at night

A blade forged beneath moonlight.
```

Tooltip complexity should adapt to context.

---

# 159. Tooltip Behavior

Tooltips should:

- Appear after a short hover delay
    
- Avoid covering the selected item
    
- Remain within the viewport
    
- Support keyboard focus
    
- Support touch alternatives where applicable
    
- Never be the only way to access critical information
    

---

# 160. Inventory Context Menu

Optional right-click menu:

```text
Moonsteel Sword

Equip
Compare
Favorite
Move
Inspect
Store
Drop
```

The context menu should only display valid actions.

---

# 161. Inventory Bulk Actions

Future support:

- Select multiple items
    
- Move multiple
    
- Sell multiple
    
- Store multiple
    
- Mark favorites
    
- Destroy multiple
    

Bulk destructive actions require confirmation.

---

# 162. Inventory Sorting Persistence

The frontend may remember:

- Last category
    
- Last sorting mode
    
- Last view mode
    
- Filter state
    

These preferences should be associated with the player's UI settings.

---

# 163. Keyboard Shortcuts

Potential future shortcuts:

```text
I       Inventory
C       Character
M       Map
Q       Quests
K       Skills
Esc     Close overlay
```

The exact shortcuts are **TODO**.

Shortcuts must not interfere with text entry.

---

# 164. Controller Support

Controller support is not required for the initial version.

However, the component architecture should avoid making controller navigation impossible later.

---

# 165. Accessibility

Inventory must support:

- Keyboard navigation
    
- Focus states
    
- Screen-reader labels
    
- Item quantity announcements
    
- Non-color rarity indicators
    
- Alternative interaction for drag-and-drop
    
- Clear item requirements
    
- Reduced animation
    

Example:

Instead of only showing:

```text
[Purple Sword]
```

the interface should expose:

```text
Moonsteel Sword — Rare — Attack +42
```

to assistive technology.

---

# 166. Inventory Component Tree

```text
<InventoryPage>
│
├── <InventoryHeader>
│   ├── <SearchInput>
│   ├── <FilterMenu>
│   ├── <SortMenu>
│   └── <ViewModeToggle>
│
├── <InventoryLayout>
│   │
│   ├── <InventoryCategories>
│   │
│   ├── <InventoryGrid>
│   │   └── <ItemSlot>
│   │
│   └── <ItemDetailPanel>
│       ├── <ItemIcon>
│       ├── <ItemIdentity>
│       ├── <ItemStats>
│       ├── <ItemRequirements>
│       ├── <ItemEffects>
│       ├── <ItemDescription>
│       └── <ItemActions>
│
└── <InventoryFooter>
    ├── <CapacityIndicator>
    └── <CurrencyDisplay>
```

---

# 167. Equipment Component Tree

```text
<EquipmentPage>
│
├── <EquipmentHeader>
│
├── <EquipmentLayout>
│   │
│   ├── <CharacterRenderer>
│   │
│   ├── <EquipmentSlots>
│   │   └── <EquipmentSlot>
│   │
│   └── <EquipmentDetailPanel>
│
├── <EquipmentStats>
│
└── <EquipmentActions>
```

---

# 168. Item Data Model — Frontend

Conceptual frontend model:

```typescript
interface Item {
    id: string;

    name: string;

    type: ItemType;

    category: ItemCategory;

    quantity: number;

    rarity?: ItemRarity;

    icon?: string;

    description?: string;

    lore?: string;

    weight?: number;

    value?: number;

    durability?: DurabilityState;

    requirements?: ItemRequirement[];

    effects?: ItemEffect[];

    tags?: string[];

    bound?: ItemBinding;

    identified: boolean;

    actions: ItemAction[];
}
```

---

# 169. Equipment Data Model

```typescript
interface EquippedItem {
    itemId: string;
    slotId: string;

    appearance?: EquipmentAppearance;

    activeEffects?: ItemEffect[];
}
```

---

# 170. Inventory Data Model

```typescript
interface Inventory {
    id: string;

    items: InventoryItem[];

    capacity?: InventoryCapacity;

    currency: Currency[];

    storage?: StorageReference[];
}
```

---

# 171. Inventory Item

```typescript
interface InventoryItem {
    item: Item;

    quantity: number;

    position?: number;

    favorite?: boolean;

    locked?: boolean;
}
```

---

# 172. Equipment Comparison Model

```typescript
interface ItemComparison {
    current?: Item;
    candidate: Item;

    statChanges: StatChange[];

    effectChanges: EffectChange[];

    requirementChanges: RequirementChange[];
}
```

The comparison component should consume this structure rather than calculating game mechanics itself.

---

# 173. Frontend Rule

The frontend must not determine whether an item can actually be equipped.

Instead:

```text
Player selects item
        ↓
Frontend requests / receives action state
        ↓
Game system validates
        ↓
Frontend receives result
        ↓
UI updates
```

This prevents cheating and keeps the frontend synchronized with authoritative game state.

---

# 174. Error Handling

Possible inventory errors:

### Inventory Full

```text
Your inventory is full.
```

### Cannot Equip

```text
This item cannot be equipped.
Reason:
Strength requirement not met.
```

### Item Missing

```text
This item is no longer available.
```

### Network Failure

```text
The inventory could not be synchronized.

[Retry]
```

---

# 175. Optimistic UI

Simple visual actions may use optimistic updates where safe.

For example:

```text
Favorite Item
      ↓
UI immediately shows ★
      ↓
Server confirms
```

Gameplay-critical operations such as:

- Equipping
    
- Selling
    
- Destroying
    
- Trading
    
- Upgrading
    

should be carefully synchronized with authoritative state.

---

# 176. Performance

Inventory may eventually contain hundreds or thousands of items.

The frontend should therefore support:

- Virtualized lists
    
- Lazy-loaded item icons
    
- Efficient filtering
    
- Memoized item components
    
- Efficient drag-and-drop
    
- Cached item metadata
    

The entire inventory should not re-render when a single item changes.

---

# 177. Mobile / Small Screen Behavior

Although desktop is the primary target, Inventory should remain usable at smaller resolutions.

Desktop:

```text
Categories | Grid | Detail
```

Small:

```text
Categories
     ↓
Grid
     ↓
Selected Item
```

The detail panel becomes an overlay or drawer.

---

# 178. Inventory Design Requirements

Inventory is complete when:

- Items can be displayed.
    
- Items can be categorized.
    
- Items can be searched.
    
- Items can be filtered.
    
- Items can be sorted.
    
- Items can be selected.
    
- Item details can be viewed.
    
- Item actions are displayed dynamically.
    
- Unknown items are supported.
    
- Rarity is supported.
    
- Quantity is supported.
    
- Capacity is supported.
    
- Currency is supported.
    
- Item states are supported.
    
- Tooltips are supported.
    
- Inventory and storage can share components.
    
- Accessibility requirements are met.
    

---

# 179. Equipment Design Requirements

Equipment is complete when:

- Equipment slots are data-driven.
    
- Items can be displayed in slots.
    
- Empty/locked/disabled states work.
    
- Equipment can be inspected.
    
- Item comparison works.
    
- Equipment effects can be displayed.
    
- Requirements can be displayed.
    
- Equipment appearance can be represented.
    
- Race-specific/custom slots are supported.
    
- The UI does not contain authoritative equipment logic.
    

---

# 180. Reusable Components Created by This System

Inventory + Equipment establishes several foundational components for the rest of World Seed:

```text
ItemSlot
ItemCard
ItemTooltip
ItemDetailPanel
ItemActionMenu
ItemComparison
ItemRequirement
ItemEffect
EquipmentSlot
EquipmentGrid
InventoryGrid
FilterMenu
SortMenu
SearchInput
QuantitySelector
CapacityIndicator
CurrencyDisplay
StatusBadge
RarityIndicator
ConfirmDialog
LootWindow
```

These components should be treated as part of the World Seed core UI library.

---

# 181. Future Systems Built on Inventory Components

The same components should eventually support:

```text
Inventory
   │
   ├── Equipment
   ├── Shops
   ├── Trading
   ├── Loot
   ├── Crafting
   ├── Rewards
   ├── Quests
   ├── Storage
   ├── Guild Storage
   ├── Mail
   └── Item Collections
```

This is why Inventory should be implemented as a reusable system rather than a single page.

---

# 182. Next Design Target

The next major frontend system is:

## World + Map

This should define:

- World viewport
    
- Map
    
- Regions
    
- Locations
    
- Points of interest
    
- Fog of war
    
- Exploration
    
- NPC markers
    
- Creature markers
    
- Quest markers
    
- Player position
    
- Party members
    
- Fast travel
    
- Environmental information
    
- Day/night presentation
    
- Weather
    
- World events
    

The World interface should connect the systems we've now designed:

```text
Character
     │
     ▼
Inventory
     │
     ▼
Equipment
     │
     ▼
World
     │
     ▼
Location
     │
     ▼
NPC / Creature
     │
     ▼
Quest / Dialogue / Combat
```
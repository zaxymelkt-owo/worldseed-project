# Frontend Design Specification — World + Map

**Version:** 0.4.0  
**Status:** Design Draft  
**Scope:** World Interface + Map System  
**Last Updated:** August 7, 2026

---

# 183. World + Map Philosophy

The World interface answers:

> **"Where am I, what is around me, and what can I do here?"**

The Map answers:

> **"Where can I go, and how does the world connect?"**

These systems should feel related but should not be identical.

The **World View** represents the player's immediate experience.

The **Map View** represents geographical understanding.

```text
WORLD
 │
 ├── Current Location
 ├── Environment
 ├── Nearby Entities
 ├── Player
 ├── NPCs
 ├── Creatures
 ├── Objects
 └── Events

MAP
 │
 ├── Region
 ├── Locations
 ├── Routes
 ├── Points of Interest
 ├── Discovered Areas
 ├── Undiscovered Areas
 └── Navigation
```

---

# 184. World Interface Goals

The World interface should communicate:

1. Where the player is.
    
2. What the player can currently see.
    
3. What exists nearby.
    
4. What the player can interact with.
    
5. What environmental conditions exist.
    
6. What direction the player can travel.
    
7. What events are occurring.
    
8. What immediate actions are available.
    

The interface should avoid turning the world into a spreadsheet.

---

# 185. SCR-012 — World View

Primary concept:

```text
┌──────────────────────────────────────────────────────────────────────────┐
│ WORLD                         Silverleaf Forest • Dawn                    │
├──────────┬───────────────────────────────────────────────────────────────┤
│          │                                                               │
│          │                                                               │
│          │                 WORLD VIEW                                    │
│          │                                                               │
│          │            🌲       🌲             🌲                         │
│          │                                                               │
│          │                    ◉                                          │
│          │                  PLAYER                                       │
│          │                                                               │
│          │       NPC ◉                         ?                        │
│          │                                                               │
│          │                         🐺                                    │
│          │                                                               │
│          │                                                               │
├──────────┴───────────────────────────────────────────────────────────────┤
│ HP ███████  MP ██████  LV 12     Silverleaf Forest       [Map] [Menu]   │
└──────────────────────────────────────────────────────────────────────────┘
```

The actual world rendering may eventually be:

- 2D pixel art
    
- 2D illustrated environment
    
- Animated 2D environment
    
- Isometric environment
    
- 3D environment
    

The shell should remain independent of the rendering technology.

---

# 186. World Renderer Abstraction

The application should treat the actual world renderer as a replaceable subsystem.

Conceptually:

```text
<WorldView>
    │
    └── <WorldRenderer>
            │
            ├── PixelRenderer
            ├── IllustrationRenderer
            ├── IsometricRenderer
            └── Renderer3D
```

This prevents the frontend architecture from becoming dependent on one visual implementation.

---

# 187. World View Layers

The world should be rendered in layers.

```text
Layer 0 — Background
Layer 1 — Terrain
Layer 2 — Environment
Layer 3 — Structures
Layer 4 — NPCs / Creatures
Layer 5 — Player
Layer 6 — Effects
Layer 7 — Interaction Indicators
Layer 8 — World HUD
```

This allows visual elements to be updated independently.

---

# 188. Current Location

The current location should always be identifiable.

Example:

```text
Silverleaf Forest
Verdant Continent
```

More detailed:

```text
Elysia
└── Verdant Continent
    └── Silverleaf Forest
        └── Eastern Clearing
```

The breadcrumb may be clickable.

---

# 189. Location Breadcrumb

Example:

```text
World
› Verdant Continent
› Silverleaf Forest
› Eastern Clearing
```

Clicking an ancestor opens the corresponding geographical view.

---

# 190. Location Information

Every location may have:

```typescript
interface Location {
    id: string;

    name: string;

    type: LocationType;

    parentId?: string;

    description?: string;

    coordinates?: WorldCoordinates;

    discovered: boolean;

    accessible: boolean;

    environment?: EnvironmentState;

    pointsOfInterest?: string[];

    exits?: LocationExit[];
}
```

---

# 191. Location Types

The frontend should support different location categories.

Examples:

```text
World
Continent
Region
Country
Province
City
Town
Village
Dungeon
Forest
Mountain
Ocean
Island
Building
Room
Settlement
Landmark
```

The actual hierarchy is determined by World Seed's world model.

---

# 192. Location Hierarchy

A location may contain another location.

Example:

```text
Elysia
│
├── Verdant Continent
│   │
│   ├── Silverleaf Forest
│   │   ├── Eastern Clearing
│   │   ├── Ancient Oak
│   │   └── Moonlit Shrine
│   │
│   └── Ironvale Mountains
│
└── Azure Sea
```

This hierarchy is critical for the Map system.

---

# 193. World Coordinates

The frontend should use a standardized coordinate system.

Conceptually:

```typescript
interface WorldCoordinates {
    x: number;
    y: number;

    z?: number;
}
```

`z` may be used for:

- Height
    
- Floors
    
- Underground areas
    
- Alternate planes
    
- Vertical world layers
    

---

# 194. Player Position

The player's current position should be represented separately from the visual player model.

```typescript
interface PlayerPosition {
    worldId: string;

    locationId?: string;

    coordinates: WorldCoordinates;

    facing?: Direction;
}
```

This allows the same positional information to be used by:

- World View
    
- Map
    
- Navigation
    
- Party
    
- Quest systems
    
- NPC proximity
    
- Combat
    
- Fast travel
    

---

# 195. Player Marker

On maps, the player should have a distinctive marker.

Example:

```text
             ▲
             │
          YOU ARE
           HERE
```

The marker may communicate:

- Position
    
- Direction
    
- Movement
    
- Party status
    
- Current destination
    

---

# 196. Camera

The World View should support:

- Player-centered camera
    
- Free camera
    
- Follow camera
    
- Zoom
    
- Pan
    

Default:

**Player-centered.**

The player-centered camera may automatically follow movement.

---

# 197. Camera Controls

Potential controls:

```text
Mouse Wheel
    → Zoom

Mouse Drag
    → Pan

Click Player
    → Recenter

Double Click
    → Focus

Keyboard
    → Navigation
```

Exact controls remain configurable.

---

# 198. World Zoom Levels

The world may support several levels.

```text
Close
 ↓
Normal
 ↓
Wide
 ↓
Regional
```

At different zoom levels, different information may become visible.

---

# 199. Level of Detail

Example:

```text
CLOSE
────────────────────
Player
NPC
Items
Creatures
Interactive Objects

NORMAL
────────────────────
Player
NPC
Major Creatures
Structures
Points of Interest

WIDE
────────────────────
Settlements
Landmarks
Routes
Regions
```

This prevents the world from becoming cluttered.

---

# 200. Nearby Entity System

Nearby entities should be represented through a common interface.

```typescript
interface WorldEntity {
    id: string;

    type: WorldEntityType;

    position: WorldCoordinates;

    name?: string;

    visible: boolean;

    interactable: boolean;

    marker?: WorldMarker;
}
```

Possible entity types:

```text
Player
NPC
Creature
Item
Object
Quest
Location
Portal
Resource
Event
Structure
```

---

# 201. Entity Markers

Markers should communicate what exists without overwhelming the world.

Examples:

```text
NPC        ●
Quest      !
Enemy      ⚔
Merchant   $
Resource   ✦
Dungeon    ◆
Travel     →
Event      ★
Player     ▲
Party      ●
```

Icons should be supplemented with accessible labels.

---

# 202. Marker States

A marker can be:

- Hidden
    
- Visible
    
- Nearby
    
- Selected
    
- Active
    
- Completed
    
- Locked
    
- Unknown
    
- Hostile
    
- Friendly
    

---

# 203. Unknown Entities

World Seed should support discovery.

Example:

```text
        ?
     Unknown
```

The player may see an unknown location without knowing:

- Its name
    
- Its type
    
- Its danger
    
- Its contents
    
- Its history
    

Discovery can reveal additional information.

---

# 204. Fog of War

The map should support undiscovered areas.

Conceptually:

```text
┌──────────────────────────────────────┐
│ ███████████░░░░░░░░░░░░░░           │
│ ████████░░░░░░░░░░░░░░░░░           │
│ ██████░░░░ PLAYER ░░░░░░░           │
│ ████████░░░░░░░░░░░░░░░░░           │
└──────────────────────────────────────┘
```

Fog of war may conceal:

- Terrain
    
- Locations
    
- Routes
    
- NPCs
    
- Resources
    
- Creatures
    
- Events
    

The exact visibility rules belong to the game system.

---

# 205. Discovery State

Locations can exist in several states:

```text
Unknown
   ↓
Seen
   ↓
Discovered
   ↓
Visited
   ↓
Explored
   ↓
Mastered
```

Not every World Seed system needs to use all states.

The frontend should support them.

---

# 206. World Environment

The World View should communicate environmental state.

Potential information:

```text
Time: Dawn
Weather: Light Rain
Temperature: 14°C
Season: Spring
```

Other environmental states may include:

- Wind
    
- Fog
    
- Snow
    
- Storm
    
- Magical conditions
    
- World events
    
- Environmental hazards
    

---

# 207. Day / Night

The UI should respond visually to world time.

Possible states:

```text
Dawn
Morning
Noon
Afternoon
Dusk
Night
Midnight
```

The world renderer controls the primary visual change.

The HUD may display the current phase.

---

# 208. Weather

Weather can affect:

- Visual presentation
    
- NPC behavior
    
- Travel
    
- Combat
    
- Resources
    
- Quests
    
- Visibility
    

The frontend should only display the current state.

It should not contain weather mechanics.

---

# 209. World Status Panel

Optional expandable panel:

```text
┌───────────────────────────────┐
│ EASTERN CLEARING              │
│                               │
│ Dawn                          │
│ Light Rain                    │
│                               │
│ Population: Low              │
│ Threat: Moderate              │
│                               │
│ Nearby:                       │
│ • Silverleaf Forest           │
│ • Ancient Oak                 │
│ • Unknown Shrine              │
└───────────────────────────────┘
```

---

# 210. Interaction System

Interactive entities should provide feedback.

Example:

```text
Player approaches NPC

          ↓

       [NPC]
          │
          ▼

    "Talk to Mira"
```

Interaction prompts should only appear when appropriate.

---

# 211. Interaction Prompt

Example:

```text
┌─────────────────────────────┐
│ E  Talk                     │
│                             │
│ Mira, Traveling Merchant    │
└─────────────────────────────┘
```

The input key should be configurable.

---

# 212. Interaction Target

The frontend should receive interaction options from the game system.

```typescript
interface InteractionTarget {
    entityId: string;

    actions: InteractionAction[];
}
```

Example:

```text
Mira

Talk
Trade
Inspect
Quest
```

The UI should not assume every NPC supports all actions.

---

# 213. World Context Menu

Optional:

```text
Mira

Talk
Trade
Inspect
Follow
Invite
```

Context actions depend on:

- Player
    
- Target
    
- Location
    
- Game state
    
- Permissions
    

---

# 214. Map Philosophy

The Map should not simply be a static picture.

It should be an **interactive representation of the world's discovered geography**.

The player should be able to:

- Explore
    
- Search
    
- Navigate
    
- Select locations
    
- View routes
    
- Set destinations
    
- Inspect discovered information
    
- Track quests
    
- Locate party members
    

---

# 215. SCR-013 — Map

Primary layout:

```text
┌──────────────────────────────────────────────────────────────────────────┐
│ MAP                                      [Search] [Filters] [Layers]     │
├───────────────┬──────────────────────────────────────────────────────────┤
│               │                                                          │
│ LOCATIONS     │                                                          │
│               │                         MAP                              │
│ Current       │                                                          │
│ Favorites     │                    ▲ YOU                                │
│ Cities        │                                                          │
│ Dungeons      │              ◆                                             │
│ Quests        │                                                          │
│               │        ●                    ★                            │
│               │                                                          │
│               │             ──────────────                               │
│               │                                                          │
├───────────────┴──────────────────────────────────────────────────────────┤
│ Silverleaf Forest                         [Set Destination] [Travel]     │
└──────────────────────────────────────────────────────────────────────────┘
```

---

# 216. Map Modes

The Map should support multiple geographical scopes.

```text
Local
 ↓
Region
 ↓
Continent
 ↓
World
```

Selecting a location can zoom into it.

---

# 217. Map Navigation

Players should be able to:

- Pan
    
- Zoom
    
- Click locations
    
- Double-click to zoom
    
- Search
    
- Set destination
    
- Return to player
    
- Change map layer
    

---

# 218. Map Search

Search examples:

```text
Search:
"Silverleaf"
```

Results:

```text
Silverleaf Forest
Silverleaf Village
Silverleaf Shrine
Silverleaf Herb
```

Search should distinguish between:

- Locations
    
- NPCs
    
- Quests
    
- Resources
    
- Points of interest
    

---

# 219. Map Filters

Potential filters:

```text
☑ Settlements
☑ Dungeons
☑ Quests
☑ NPCs
☑ Resources
☑ Shops
☑ Fast Travel
☐ Enemies
☐ Party Members
```

Filters should be configurable.

---

# 220. Map Layers

Possible layers:

### Geography

Terrain and geographical boundaries.

### Political

Countries, territories, factions.

### Travel

Routes, roads, portals.

### Quest

Quest-related locations.

### Resources

Gathering resources.

### Social

Players, party, guilds.

### Danger

Threat levels.

### Magical

Magical locations or phenomena.

The availability of each layer depends on player knowledge and game state.

---

# 221. Map Location Marker

A selected location should display a detail card.

```text
┌────────────────────────────────┐
│ SILVERLEAF VILLAGE             │
├────────────────────────────────┤
│ Settlement                     │
│ Discovered                     │
│                                │
│ Distance: 4.2 km               │
│ Travel Time: ~35 min           │
│                                │
│ ★ Inn                          │
│ ★ General Store                │
│ ★ Guild Hall                   │
│                                │
│ [Set Destination]              │
└────────────────────────────────┘
```

---

# 222. Location Detail

The location panel may contain:

- Name
    
- Type
    
- Description
    
- Discovery state
    
- Distance
    
- Travel time
    
- Known services
    
- Known NPCs
    
- Known quests
    
- Threat
    
- Weather
    
- Population
    
- Faction
    
- Fast travel availability
    

Unknown information remains hidden or marked unknown.

---

# 223. Destination System

The player can select a destination.

```text
Current:
Eastern Clearing

Destination:
Silverleaf Village

Distance:
4.2 km

Estimated Travel:
35 minutes

[Set Destination]
```

Once selected:

```text
Destination:
Silverleaf Village
```

The World View may display an indicator.

---

# 224. Navigation Route

The route system should support:

```text
Current Position
       ↓
Waypoint
       ↓
Waypoint
       ↓
Destination
```

Routes may contain:

- Roads
    
- Trails
    
- Rivers
    
- Portals
    
- Fast travel
    
- Dangerous regions
    
- Blocked paths
    

---

# 225. Route States

A route can be:

- Available
    
- Discovered
    
- Unknown
    
- Blocked
    
- Dangerous
    
- Restricted
    
- Requires quest
    
- Requires item
    
- Requires ability
    

The frontend should clearly communicate these states.

---

# 226. Travel Preview

Before travel:

```text
┌──────────────────────────────────────┐
│ TRAVEL TO SILVERLEAF VILLAGE         │
├──────────────────────────────────────┤
│ Distance             4.2 km          │
│ Estimated Time       35 min          │
│ Route Difficulty     Normal          │
│ Danger               Moderate        │
│                                      │
│ Possible Events                      │
│ ? Unknown                           │
│                                      │
│ [Cancel]            [Begin Travel]  │
└──────────────────────────────────────┘
```

The amount of information shown depends on what the player knows.

---

# 227. Fast Travel

Fast travel should have a dedicated visual state.

Example:

```text
Silverleaf Village

Fast Travel Available

Cost:
10 Mana
or
50 Gold

[Fast Travel]
```

If unavailable:

```text
Fast Travel
LOCKED

You must visit this location first.
```

---

# 228. Waypoints

Players should be able to place custom waypoints.

```text
[★]
Personal Waypoint
```

Waypoint categories may include:

- Personal
    
- Quest
    
- Party
    
- Resource
    
- Danger
    

---

# 229. Quest Markers

Quest markers should integrate directly with the Map.

Example:

```text
!
Quest Objective

!
Quest NPC

?
Available Quest

✓ Completed Quest
```

Selecting a quest marker opens quest information.

---

# 230. Party Members

Party members may appear on the Map.

Example:

```text
       ▲ You

       ● Mira
       ● Alex
       ● Rin
```

Clicking a party member may open their character mini-profile.

---

# 231. Other Players

Depending on multiplayer privacy settings, other players may be displayed.

Potential visibility modes:

```text
All
Party
Friends
Guild
Nearby
None
```

The player should not be overwhelmed by thousands of player markers.

---

# 232. Player Density

At high player density, the map should cluster markers.

Example:

```text
       [27]
```

Meaning:

> 27 players in this area.

Zooming in reveals individual players.

---

# 233. NPC Markers

NPC markers should be contextual.

Examples:

```text
Merchant     $
Quest NPC    !
Trainer      ✦
Blacksmith   ⚒
Inn          ⌂
Guild        ◆
```

Markers should not reveal information the player has not discovered.

---

# 234. Creature Markers

Creature visibility depends on:

- Player knowledge
    
- Distance
    
- Detection abilities
    
- Map settings
    

A player may see:

```text
Wolf
```

or:

```text
???
```

or nothing at all.

---

# 235. Resource Markers

Resources may appear on the map after discovery.

Examples:

```text
Herb
Ore
Tree
Crystal
Magical Resource
```

Resource markers may disappear after gathering.

---

# 236. Dynamic World Events

The Map should support temporary events.

Example:

```text
★ WORLD EVENT

Goblin Raid

Location:
Silverleaf Village

Time Remaining:
18:42
```

Selecting the marker opens event details.

---

# 237. World Event Visibility

Events may have visibility levels:

```text
Unknown
Rumored
Discovered
Active
Completed
Failed
```

The UI should reflect the player's knowledge.

---

# 238. Dungeon Interface

Dungeons should have specialized map behavior.

Example:

```text
World
 ↓
Region
 ↓
Dungeon Entrance
 ↓
Dungeon Map
```

Inside a dungeon:

```text
Floor 1
Floor 2
Floor 3
Boss Room
```

The same Map architecture should be reused.

---

# 239. Interior Maps

Buildings may also contain maps.

Example:

```text
Silverleaf Inn

Floor 1
├── Lobby
├── Dining Hall
├── Kitchen
└── Stairway

Floor 2
├── Room 201
├── Room 202
└── Balcony
```

This creates a consistent geographical hierarchy.

---

# 240. Vertical World

World Seed should eventually support vertical environments.

Examples:

```text
Surface
Underground
Sky
Astral Plane
Pocket Dimension
```

The Map architecture should therefore not assume the world is a simple 2D plane.

---

# 241. World Layers

Conceptually:

```text
WORLD
│
├── Material Plane
│
├── Underground
│
├── Sky
│
├── Spirit Realm
│
├── Divine Realm
│
└── Other Planes
```

The frontend should treat these as map layers/world spaces.

---

# 242. Map Coordinates

The Map should use normalized or world coordinates.

```typescript
interface MapPosition {
    x: number;
    y: number;
    layer?: string;
}
```

Rendering systems may transform these into screen coordinates.

---

# 243. Map Marker Model

```typescript
interface MapMarker {
    id: string;

    type: MapMarkerType;

    position: MapPosition;

    label?: string;

    icon?: string;

    visible: boolean;

    discovered: boolean;

    selectable: boolean;

    priority?: number;
}
```

---

# 244. Map Marker Types

```typescript
type MapMarkerType =
    | "player"
    | "party"
    | "player"
    | "npc"
    | "quest"
    | "location"
    | "dungeon"
    | "resource"
    | "event"
    | "merchant"
    | "fastTravel"
    | "waypoint"
    | "danger"
    | "unknown";
```

The exact type list can expand.

---

# 245. Map State

```typescript
interface MapState {
    worldId: string;

    center: MapPosition;

    zoom: number;

    selectedMarkerId?: string;

    activeLayers: string[];

    filters: MapFilters;

    discoveredRegions: string[];
}
```

---

# 246. World State

```typescript
interface WorldState {
    worldId: string;

    currentLocationId?: string;

    playerPosition: PlayerPosition;

    environment: EnvironmentState;

    entities: WorldEntity[];

    events: WorldEvent[];
}
```

---

# 247. Environment Model

```typescript
interface EnvironmentState {
    timeOfDay: string;

    weather?: string;

    season?: string;

    temperature?: number;

    visibility?: number;
}
```

The game system remains authoritative.

---

# 248. World Event Model

```typescript
interface WorldEvent {
    id: string;

    name: string;

    type: string;

    position: WorldCoordinates;

    state: "rumored" | "active" | "completed" | "failed";

    expiresAt?: string;
}
```

---

# 249. World + Map Component Tree

```text
<WorldPage>
│
├── <WorldHeader>
│   ├── <LocationBreadcrumb>
│   └── <EnvironmentSummary>
│
├── <WorldLayout>
│   │
│   ├── <WorldRenderer>
│   │   ├── <TerrainLayer>
│   │   ├── <EnvironmentLayer>
│   │   ├── <EntityLayer>
│   │   ├── <PlayerLayer>
│   │   └── <InteractionLayer>
│   │
│   └── <WorldHUD>
│
└── <InteractionPanel>
```

Map:

```text
<MapPage>
│
├── <MapHeader>
│   ├── <MapSearch>
│   ├── <MapFilters>
│   └── <MapLayers>
│
├── <MapViewport>
│   ├── <TerrainLayer>
│   ├── <RouteLayer>
│   ├── <FogLayer>
│   ├── <MarkerLayer>
│   └── <PlayerMarker>
│
└── <MapDetailPanel>
```

---

# 250. World Renderer API

The shell should communicate with the renderer through a defined interface.

Conceptually:

```typescript
interface WorldRendererAdapter {
    initialize(): void;

    setWorld(world: WorldState): void;

    setCamera(camera: CameraState): void;

    setEntities(entities: WorldEntity[]): void;

    setPlayer(position: PlayerPosition): void;

    focusEntity(entityId: string): void;

    destroy(): void;
}
```

This makes the renderer replaceable.

---

# 251. Map Renderer API

```typescript
interface MapRendererAdapter {
    initialize(): void;

    setMap(map: MapState): void;

    setMarkers(markers: MapMarker[]): void;

    setRoutes(routes: MapRoute[]): void;

    setFog(fog: FogState): void;

    focus(position: MapPosition): void;

    zoom(level: number): void;

    destroy(): void;
}
```

---

# 252. World Interaction Flow

Standard interaction:

```text
Player
  ↓
Approaches Entity
  ↓
Entity Becomes Interactable
  ↓
Interaction Prompt
  ↓
Player Selects
  ↓
Interaction Panel
  ↓
Game Action
  ↓
World State Updates
```

Example:

```text
Player → NPC
          ↓
       "Talk"
          ↓
       Dialogue
          ↓
       Quest
          ↓
      World Update
```

---

# 253. World-to-Character Flow

The World system should connect directly to Character.

```text
World
 ↓
Select Player
 ↓
Character Mini Profile
 ↓
Character Page
```

---

# 254. World-to-Inventory Flow

Example:

```text
World
 ↓
Resource
 ↓
Gather
 ↓
Item Acquired
 ↓
Inventory
```

Or:

```text
World
 ↓
Chest
 ↓
Loot
 ↓
Inventory
```

---

# 255. World-to-Quest Flow

```text
Map
 ↓
Quest Marker
 ↓
Quest Detail
 ↓
Destination
 ↓
World
 ↓
Objective
```

This connection should be seamless.

---

# 256. World-to-Combat Flow

Eventually:

```text
World
 ↓
Hostile Entity
 ↓
Encounter
 ↓
Combat Interface
 ↓
Combat Result
 ↓
World
```

Combat should be treated as another application state rather than a completely disconnected application.

---

# 257. World Loading

World transitions should display meaningful loading states.

Example:

```text
Entering Silverleaf Forest...

Generating environment...
Loading discovered locations...
Loading entities...
Synchronizing world state...
```

Avoid generic:

```text
Loading...
```

where possible.

---

# 258. World Transition

When moving between locations:

```text
Current Location
       ↓
Transition
       ↓
New Location
       ↓
Renderer Update
       ↓
World State Synchronization
```

The shell should remain persistent.

---

# 259. World Synchronization

The frontend should receive authoritative updates for:

- Player position
    
- Nearby entities
    
- Location state
    
- Weather
    
- Time
    
- Events
    
- NPC state
    
- Quest markers
    
- Map discovery
    

The frontend should render state rather than independently simulating authoritative world logic.

---

# 260. Performance

World and Map systems will potentially contain large numbers of entities.

The frontend should support:

- Spatial partitioning
    
- Marker clustering
    
- Viewport culling
    
- Level-of-detail rendering
    
- Lazy loading
    
- Entity virtualization where appropriate
    
- Efficient state subscriptions
    

Only visible/relevant entities should be rendered.

---

# 261. Map Performance

The Map should support large worlds through:

- Tile/chunk loading
    
- Region-based data loading
    
- Marker clustering
    
- Layer visibility
    
- Lazy marker rendering
    
- Cached geographical data
    

The entire world should never need to be loaded into the browser at once.

---

# 262. Accessibility

The visual Map cannot be the only way to understand location information.

Important information should also be available through:

- Location lists
    
- Search
    
- Text descriptions
    
- Accessible marker labels
    
- Keyboard navigation
    
- Screen-reader-friendly location details
    

Example:

```text
Map:
Silverleaf Forest

Nearby:
• Silverleaf Village — 4.2 km northeast
• Ancient Oak — 1.1 km west
• Unknown Shrine — 800 m south
```

---

# 263. Reduced Motion

World transitions and environmental animations should respect reduced-motion settings.

The system may replace:

```text
Animated transition
```

with:

```text
Instant transition / fade
```

---

# 264. World UI Design Principle

The map should provide **information without destroying mystery**.

If the player has never visited a region:

Do not automatically reveal:

```text
Dungeon of Eternal Night
Boss: Unknown Entity
Loot: Divine Sword
```

Instead:

```text
?
Unknown Location
```

Discovery is part of the game.

---

# 265. World UI Information Hierarchy

The World interface prioritizes:

```text
1. Where am I?
2. What is around me?
3. What can I interact with?
4. What is happening?
5. Where can I go?
6. What do I know about this place?
7. What do I not know?
```

The Map prioritizes:

```text
1. Where am I?
2. Where have I been?
3. Where can I go?
4. What destinations exist?
5. What is relevant to me?
6. What remains unknown?
```

---

# 266. World Design Requirements

World View is complete when:

- Current location is visible.
    
- Player position is represented.
    
- World entities can be rendered.
    
- Entities can be selected.
    
- Interaction prompts work.
    
- Camera controls work.
    
- Environment information is displayed.
    
- Dynamic events can be represented.
    
- Unknown entities are supported.
    
- World transitions are supported.
    
- Renderer abstraction exists.
    
- World state is authoritative.
    

---

# 267. Map Design Requirements

Map is complete when:

- Map can be opened globally.
    
- Player location is displayed.
    
- Locations can be selected.
    
- Map can zoom.
    
- Map can pan.
    
- Locations can be searched.
    
- Markers can be filtered.
    
- Layers can be toggled.
    
- Fog/discovery is supported.
    
- Destinations can be selected.
    
- Routes can be displayed.
    
- Fast travel can be represented.
    
- Quest markers can be displayed.
    
- Party markers can be displayed.
    
- Unknown locations are supported.
    

---

# 268. Reusable World Components

World + Map establishes:

```text
WorldRenderer
MapRenderer
WorldEntity
WorldMarker
MapMarker
LocationBreadcrumb
LocationCard
LocationDetailPanel
EnvironmentSummary
InteractionPrompt
InteractionPanel
MapSearch
MapFilter
MapLayerControl
RouteDisplay
DestinationPanel
WorldEventMarker
FogOfWar
PlayerMarker
PartyMarker
```

---

# 269. World Seed Frontend Architecture So Far

At this point the frontend has three major layers:

```text
┌─────────────────────────────────────────────────────────────┐
│                     APPLICATION SHELL                       │
│                                                             │
│ Navigation • Notifications • Settings • Character HUD      │
├─────────────────────────────────────────────────────────────┤
│                                                             │
│                    GAME SYSTEM UI                           │
│                                                             │
│ Character │ Inventory │ Equipment │ World │ Map             │
│                                                             │
├─────────────────────────────────────────────────────────────┤
│                                                             │
│                   WORLD / GAME RENDERER                     │
│                                                             │
│ Environment │ Characters │ NPCs │ Creatures │ Effects       │
│                                                             │
└─────────────────────────────────────────────────────────────┘
```

This separation is intentional.

The **application shell** should not know how the world is rendered.

The **world renderer** should not know how the navigation system works.

The **game systems** provide authoritative state.

The **frontend** presents that state to the player.

---

# 270. Next Design Target

The next major system should be:

# Quests + Objectives

This should define:

- Quest Journal
    
- Active quests
    
- Completed quests
    
- Failed quests
    
- Quest chains
    
- Objectives
    
- Hidden objectives
    
- Quest markers
    
- Quest tracking
    
- Quest rewards
    
- Dialogue integration
    
- Map integration
    
- World event integration
    
- Character progression integration
    

The intended flow becomes:

```text
WORLD
  │
  ├── NPC
  │    ↓
  │  QUEST
  │
  ├── LOCATION
  │    ↓
  │  OBJECTIVE
  │
  └── EVENT
       ↓
      QUEST
       │
       ▼
   QUEST JOURNAL
       │
       ▼
    OBJECTIVES
       │
       ▼
      WORLD
       │
       ▼
     REWARD
       │
       ├── Character
       ├── Inventory
       ├── Equipment
       └── World
```
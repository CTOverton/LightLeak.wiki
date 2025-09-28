# Multiplayer Forest Survival Design Document

<img width="1536" height="1024" alt="image" src="https://github.com/user-attachments/assets/4684ea3e-b07d-4f9f-ba63-7d2dfb2df5d0" />

<img width="1536" height="1024" alt="image" src="https://github.com/user-attachments/assets/b0851193-5639-49ad-afad-c5d07bdd1bd0" />


## Core Loop

* **Day:** Explore a perpetual-twilight forest for high-risk loot; encounter POIs (villages, dungeons, other players/bases). **Assistance Events** may trigger PvE raids on exposed bases, inviting co-op.
* **Night (Global Convergence):** At shard nightfall, purple fog intensifies for everyone, pushing players back toward their bases. Players defend **individually** (instanced) with optional allied assistance.
* **Cycle Reset:** After night resolves, shards soft-reset (new POIs/mobs from advanced seed); player bases remain private until re-exposed.

---

## Multiplayer Model

### Private Safe Area

* Each player starts in their own **private instance**.
* Safe area is for **base building** and limited resource gathering.
* No PvP here; safe for experimentation and planning.

### Public Shards

* Crossing the threshold from safe area into forest joins a **public shard**.
* Shards host multiple players (e.g., 8–12 max).
* Shards have a **seed** that defines biome, POIs, and layout.
* If no shard exists when joining, a new one is created.

### Base Exposure

* When a player crosses into a shard, their **base becomes exposed** in that shard.
* Other players can discover and interact with it (trade, co-op defense, PvP).
* **Persistence rule:**

  * Base stays **so long as at least one player is present** in or near it.
  * If no players are present, the base **fades** and the area reverts to generated forest.
  * If the player who own's the base dies, the base will **fade** causing players inside to be forced to leave

### PvP / Social Options

* Players can trade with other players
* Players can steal items from other players
* Players can kill other players, though causing their base to **fade**
* **Co-op:** Players can help defend at night; get assist rewards.

---

## Time & Cycle

* **Global shard cycle (server-synced):** All shards follow the same clock (e.g., 45m: 30m day / 15m night). Visuals and events synchronize across players.
* **Personal exploration timer ("creeping fog"):** When a player enters the forest, a personal timer starts. The longer they stay out, the thicker the fog becomes around *them*, gently pushing them back toward their base. This enables solo/party runs at any login time.
* **Global night convergence:** When global night begins, all personal timers collapse into a shard-wide **hard push**. Everyone is strongly encouraged/forced to return toward their bases.
* **Defense timing:** Players defend **individually** upon return; these defenses are instanced per player/party so helpers can choose whom to assist (see Assistance Events).
* **Shard lifecycle:**

  * Created when needed; persists across multiple cycles.
  * At **end of global night**, shards soft-reset POIs/mobs (seed step) and optionally retire when under-populated.
* **Base lifecycle in shard:**

  * Spawned when owner enters shard.
  * **Persists only while at least one player is in/near it**; otherwise **fades** and area reverts to generated forest.

---

## Base Placement

* **Base slots** generated per shard seed.
* Constraints:

  * Minimum spacing between bases.
  * Not inside POIs or enemy lanes.
* **Deterministic assignment:** Based on seed + entry vector.
* **Despawning:** Visual fade-out, slot becomes free again.

---

## Player Interaction

### Assistance Events (Daytime)

* **Triggered raids:** During the multiplayer **day**, the Director can schedule/trigger PvE raids targeting a specific exposed base.
* **Public call-to-arms:** Nearby players receive an event ping and waypoint to assist. Joining grants **ally rewards** and **reputation** with the base owner.
* **Scaling:** Enemy budget scales with number/power of defenders; diminishing returns to prevent zerg trivialization.
* **Ownership & Loot:** Owner receives core rewards; allies get assist chests (instanced) or tokens convertible with vendors.
* **Anti-grief:** If PvP is ON, raid areas remain **PvE-priority** (reduced PvP damage or temporary truce zone), configurable per shard playlist.

### Trading

* Vendor UI per base with instanced offers to avoid ninjaloot.
* Reputation system for better trade tiers and cosmetic unlocks.

### PvP (Opt-in Raid-lite)

* Day-only objectives near bases (capture banner, disable node, steal marked chest).
* **Shield HP vs. Core HP:** PvP can only damage **Shield HP** (auto-regenerates post-event). **Core HP** is affected only during the owner’s instanced night defense (PvE stakes).

### Co-op Defense (Night & Day)

* **Daytime:** Players can join **Assistance Events** when raids trigger.
* **Night:** When global night begins and players are pushed back, helpers can choose a friend/nearby call to defend *their* base instance. Ally cap 2–3.

---

## Technical Architecture

* **Shard servers** are authoritative.
* **Director service** assigns players to shards:

  * Region/latency.
  * Player power/skill bracket.
  * PvP preferences.
  * Population target.
* **Persistent data:**

  * Base layouts, unlocks, blueprints, currencies.
* **Shard data:**

  * Forest seed, POIs, events, mobs, base anchors.

---

## MVP Roadmap

1. Private base building + night defense.
2. Single shard with seed → procedural forest.
3. Base exposure/despawn rules.
4. Trading + co-op assist.
5. Server-synced day/night cycle.
6. Multiple shards + Director matchmaking.

---

## Configurable Knobs

* Cycle length.
* Max players per shard.
* Base spacing.
* Shield regen rate.
* Raid objective duration.
* Ally defender cap & reward scalar.
* PvP default (off).

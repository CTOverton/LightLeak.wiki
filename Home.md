# Multiplayer Forest Survival Design Document

## Core Loop
- **Day:** Explore the forest, gather resources, encounter POIs (villages, dungeons, other players).
- **Night:** Return to safe area (campfire) and defend against waves.
- **Cycle:** After each night, forest regenerates with a new seed.

---

## Multiplayer Model
### Private Safe Area
- Each player starts in their own **private instance**.
- Safe area is for **base building** and limited resource gathering.
- No PvP here; safe for experimentation and planning.

### Public Shards
- Crossing the threshold from safe area into forest joins a **public shard**.
- Shards host multiple players (e.g., 8–12 max).
- Shards have a **seed** that defines biome, POIs, and layout.
- If no shard exists when joining, a new one is created.

### Base Exposure
- When a player crosses into a shard, their **base becomes exposed** in that shard.
- Other players can discover and interact with it (trade, co-op defense, PvP if enabled).
- **Persistence rule:**
  - Base stays **so long as at least one player is present** in or near it.
  - If no players are present, the base despawns and the area reverts to generated forest.

### PvP / Social Options
- **Flags:** Players set permissions at their campfire.
  - Trade (default ON).
  - Co-op assist (default ON).
  - PvP/raids (default OFF, opt-in).
- **Raid-lite mechanics:**
  - Day-only raids with shield HP (auto-repair after).
  - Objectives over destruction (steal chest, capture banner).
- **Co-op:** Players can help defend at night; get assist rewards.

---

## Time & Cycle
- **Server-synced day/night cycle.**
  - Example: 45-minute cycle → 30 min day / 15 min night.
  - All players experience the same cycle globally.
- **Shard lifecycle:**
  - Created when needed.
  - Persists for multiple cycles.
  - Retired when empty or at cycle rollover.
- **Base lifecycle in shard:**
  - Spawned when owner enters shard.
  - Stays active while any players are present.
  - Despawns when empty or at end of night.

---

## Base Placement
- **Base slots** generated per shard seed.
- Constraints:
  - Minimum spacing between bases.
  - Not inside POIs or enemy lanes.
- **Deterministic assignment:** Based on seed + entry vector.
- **Despawning:** Visual fade-out, slot becomes free again.

---

## Player Interaction
### Trading
- Vendor UI per base.
- Instanced loot rolls to prevent ninjaloot.
- Reputation system for better trade options.

### PvP
- Optional via flag.
- Day-only raids with objectives.
- No permanent destruction (shields auto-repair).

### Co-op
- Up to 2–3 helpers per base defense.
- Rewards scale with difficulty.

---

## Anti-Griefing Rules
- PvP off by default.
- Auto-repair prevents permanent loss.
- No looting offline bases (ghost mode only allows trading/cosmetics).
- Safe bubble around campfire to prevent spawn camping.

---

## Technical Architecture
- **Shard servers** are authoritative.
- **Director service** assigns players to shards:
  - Region/latency.
  - Player power/skill bracket.
  - PvP preferences.
  - Population target.
- **Persistent data:**
  - Base layouts, unlocks, blueprints, currencies.
- **Shard data:**
  - Forest seed, POIs, events, mobs, base anchors.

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
- Cycle length.
- Max players per shard.
- Base spacing.
- Shield regen rate.
- Raid objective duration.
- Ally defender cap & reward scalar.
- PvP default (off).


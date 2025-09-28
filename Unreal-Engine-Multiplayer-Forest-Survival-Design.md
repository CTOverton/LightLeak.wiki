# Unreal Engine Multiplayer Forest Survival Design

## Engine Choice

* **Engine:** Unreal Engine 5 (5.3+ recommended)
* **Networking:** Built-in Replication + Replication Graph for interest management.
* **Dedicated Servers:** Linux headless builds per shard.
* **Frameworks:**

  * **GAS (Gameplay Ability System):** for abilities, stamina, fog effects, buffs/debuffs.
  * **Network Prediction Plugin:** responsive first-person movement with client prediction + server reconciliation.
* **Reference:** Lyra Starter Game for modular multiplayer setup.

---

## Multiplayer Architecture

* **Shard Servers:** Authoritative instances running forests + exposed bases.
* **Director Service:** Matchmaking and shard assignment.

  * Inputs: region/latency, partyId, player power, PvP preference.
  * Returns: shard address, seed, cycle info.
* **Persistence:**

  * Postgres: Player/base state (layouts, unlocks, stash).
  * Redis: Active session + shard registry.
  * Object storage (S3-compatible): Base snapshots, cosmetics.

---

## Player Lifecycle

1. **Private Base (solo/party only):** Build, craft, stock loot.
2. **Threshold Crossing:** Join shard; base exposed as **BaseAnchor**.
3. **Forest Exploration:** Perpetual twilight, personal fog timer ticks; loot gathering.
4. **Death in Forest:** Drop carried loot in **CorpseBag**; respawn at base, shard exit.
5. **Global Night:** Shard-wide fog push forces everyone back.
6. **Defense:** Instanced base defense, optional allied assistance.
7. **Cycle Reset:** Shard reseeds POIs/mobs; bases despawn unless re-exposed.

---

## Base Exposure

* **Spawn:** BaseAnchor actor with structures, HP, vendor, permissions.
* **Persistence Rule:** Remains only while at least one player is in/near it.
* **Despawns:** When empty or at end of night; slot becomes free.
* **Permissions:** Trade, co-op assist, PvP/raid (opt-in).

---

## Time & Fog

* **Global Cycle:** Server-synced (e.g., 30m day / 15m night).
* **Personal Timer:** Creeping fog thickens around each player the longer they stay out.
* **Convergence:** At global night, personal timers collapse; shard fog pushes all players back.
* **Defense Trigger:** Global nightfall prompts instanced defenses per base.

---

## Assistance Events (Daytime)

* **Triggered Raids:** PvE waves attack an exposed base.
* **Broadcast:** Event ping + waypoint to nearby players.
* **Scaling:** Enemy budget scales by defenders with diminishing returns.
* **Rewards:** Owner gets core loot; allies get instanced chests/tokens.
* **Anti-Grief:** PvP damage reduced/disabled during raid events unless shard mode allows.

---

## Combat & Abilities (GAS)

* **Attributes:** Health, stamina, fogExposure, carryWeight, shieldHP, coreHP.
* **Abilities:** Sprint, dodge, build/repair, deploy trap, turret fire, rally at campfire.
* **Effects:** Fog tick damage, shield regen, night enemy buffs.

---

## Inventory & Loot

* **Server-authoritative inventory component.**
* **PickupActors:** Replicated with one-time claim tokens.
* **CorpseBag:** On death, dropped bag actor persists until shard reset or timer expires.
* **Stash:** Persistent at base; safe from loss.

---

## Procedural Forest

* **Seeded per shard.**
* **World Partition:** Stream tiles dynamically.
* **NavMesh per tile.**
* **POIs:** Spawn from seed (villages, ruins, dungeons).
* **BaseSlots:** Precomputed clearings for BaseAnchors, respecting spacing and POI exclusion.

---

## Hosting & Ops

* **Servers:** Dockerized Linux dedicated servers for shards.
* **Scaling:** K8s or orchestrator to spawn shard pods on demand.
* **Observability:**

  * Unreal Insights server traces.
  * Prometheus/Grafana for shard health.
  * Sentry for crash/error tracking.
* **Tick Rate:** Start at 30–45Hz; cap AI per shard for budget.

---

## MVP Backlog

1. First-person pawn + Network Prediction.
2. Authoritative inventory + pickup system.
3. Procedural forest tiles + navmesh + one POI.
4. BaseAnchor spawn/despawn logic on shard join.
5. Personal fog timer + global night convergence.
6. Instanced night base defense.
7. Assistance Events (PvE raids on bases).
8. CorpseBag loot loss + respawn loop.

---

## Config Knobs

* Cycle length (day/night).
* Max players per shard.
* Base spacing.
* Shield regen rate.
* Raid objective duration.
* Ally defender cap + reward scalar.
* PvP default (off/on).

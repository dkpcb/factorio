# Factory Telemetry — MOD-0 observation specification

Status: **proposed, not implemented or runtime-tested**. Parent: #17. Builds on Phase 0 (#18) and experimental Phase 1 (#19). This document governs the expanded observation-only MOD, not the World Model's decision logic.

## Decision and field requirements

The MOD provides a reusable, bounded observation interface to the Factorio runtime without arbitrary Lua execution. Collector, storage, topology, planning, and AI analysis remain outside the game.

User use cases:
- UC-001: increase the inflow of a particular material to an existing factory.
- UC-002: design expandable production districts and evaluate expansion ceilings.
- UC-011: size efficient, adequate power supply.
- UC-012: diagnose and recover stopped factories.

The user-provided 2026-11-30 field report identified empty burner fuel inventories, untransported coal, unexplained output blockage, missing mod-adjusted speeds, unavailable research list, production/power statistics and decoded statuses. Its cited local files docs/factory-survey-2026-11-30.md and docs/mcp-gaps-2026-11-30.md returned 404 on the default GitHub branch during this review; the report text supplied by the user is the evidence, not an independently verified survey.

## Non-negotiable requirements

- Preserve **in-game modded achievements**; vanilla/Steam achievements are already separate in modded play. Never use /c, /command, /silent-command, /sc, execute_lua, or arbitrary remote script evaluation for observation. Test the registered command route and eligibility on a disposable Freeplay save before deployment. Do not promise achievements are preserved until verified.
- No gameplay mutation: no inventory insertion/removal, changing recipes, research, circuits, entities, surface generation, statistics reset or reveal/map modification. Own MOD bookkeeping and output only.
- Factorio 2.1.24 + AngelBob + Space Age compatibility. Read actual runtime prototypes, force and entity state; never substitute vanilla values. The online references consulted span 2.1.x (latest search result 2.1.25, some older cached versions). Version-specific 2.1.24 URLs were inaccessible; each signature/field below is a candidate requiring installed-runtime verification. Do not adopt newly introduced APIs merely because latest docs list them.
- Explicit surface/force and scope; preserve quality and item/fluid distinction. Unknown/unavailable/partial/stale are distinct from zero or absent.
- Bounded observation budgets, no automatic map expansion, no unbounded output retention.
- Observation requests and subscriptions can change during play without restarting Factorio, within the preimplemented allowlist. A new Lua capability still requires a MOD update/restart.

## Observation matrix

| Dataset | Candidate Runtime API | Scope and fields | Mode / initial cadence | Limits |
| --- | --- | --- | --- | --- |
| Session | game.tick, game.surfaces, game.forces, script.active_mods | version, surfaces, forces, tick, mod-set fingerprint | startup/resume + on demand | save/run identity assigned by external launcher handshake; not tick alone |
| Research | LuaForce.technologies, current_research, research_progress, research_queue; LuaTechnology | name, level, researched, enabled, prerequisites, progress, unlock effects | completion/start/cancel events when supported + every 600 ticks | all requested forces, repeated/infinite research, configuration reconciliation |
| Recipes | LuaForce.recipes, LuaRecipe, prototypes.recipe | name, enabled, category, energy, ingredients, products, probabilities/ranges, quality-sensitive conditions | initial/config change or requested names | use actual mod data, distinguish expected yield and exact output |
| Entities | LuaSurface.find_entities_filtered, LuaEntity | identity, name/type/quality, position, direction, force, surface, status raw and enum label, active, recipe | build/remove event + bounded reconciliation; selected machines every 600 ticks | type-specific getters only; status is not complete causal diagnosis |
| Effective performance | LuaEntity.crafting_speed, mining speed where supported; LuaEntityPrototype, actual bonuses, recipe | base/effective crafting/mining rate, productivity modifiers, belt speed, energy/fuel properties with units | initial/on demand + invalidation | do not confuse prototype maximum with actual output; inspect field availability and quality |
| Inventory | LuaEntity.get_inventory, LuaInventory.get_contents, burner fuel inventory, fluidbox | role, item/quality/count, fluid/temperature, capacity where available | selected entities every 600 ticks | no double count of shared inventories; distinguish unknown and empty |
| Production | LuaForce.get_item_production_statistics(surface), get_fluid_production_statistics(surface), LuaFlowStatistics | cumulative produced/consumed per item or fluid, quality when supported, force/surface/tick | every 3600 ticks | aggregate, not factory inflow; resets/negative deltas invalidate interval; confirm direction and units |
| Machine activity | LuaEntity.products_finished, status, crafting_progress where supported | lifetime counter, sample tick, recipe identity, state | selected machines every 600 ticks | counter is not exact per-product output for multi-output/productivity recipes; sample-based utilization estimate |
| Power | electric pole LuaEntity.electric_network_statistics; network identity/connection where supported; LuaFlowStatistics | network key, production/consumption samples, storage, generator capability, disconnected machines | per distinct network every 600 ticks | no duplicate network counts; delivered power differs from unconstrained demand; topology change invalidates baseline |
| Logistics | LuaEntity.get_transport_line, LuaTransportLine.get_contents, get_detailed_contents where supported; belt_neighbours, inserter pickup/drop targets, fluidbox neighbours | lane contents, links, endpoints, belt direction/speed, filters, fluid links | scoped query; selected boundary probes | snapshot occupancy is not throughput; underground links, splitters, quality, pipes, trains need explicit handling |
| Resource | LuaSurface.find_entities_filtered(type=resource), LuaEntity.amount and prototype | position, type, amount, infinite-resource semantics | requested region / slow scan | avoid unexplored/ungenerated regions by default; depletion projection is inference |
| Terrain | LuaSurface.get_tile / find_tiles_filtered / generated-chunk checks, observed collision/obstacles | tile names, observed bounds, obstacles | bounded on demand | free tiles do not prove constructibility; read-only collision check separately |
| Events | script.on_event, script.on_nth_tick, relevant defines.events | build/remove/research, surface/force/config changes | event-driven, bounded batching | player/robot/script/Space Age event coverage matrix and reconciliation required |

Cadences are initial design candidates in **game ticks** (600 = 10 simulation seconds at nominal 60 ticks/s). No full-map 10-second scan. Default subscriptions limited to known relevant player-owned entities/forces and observed surfaces. No assumption that every change raises an event. Reconcile periodically even when events exist.

## Direct observations versus derived answers

| Field question | MOD provides | Outside MOD computes |
| --- | --- | --- |
| Why are drills stopped? | status, fuel inventory, energy source, connectivity, raw samples | ranked likely cause + evidence; distinguish observed empty fuel from inferred root cause |
| How much iron enters gear factory? | scoped entities, links, lane contents, counters and configured probes | factory boundary and flow estimation; validated direct meter only if a reliable non-mutating method exists |
| How far can district expand? | observed land, obstacles, prototypes, recipes, connection capabilities | demand scenarios, logistics/land/energy constraints, capacity, expansion stages |
| How much power is enough? | observed supply, delivered demand, connectivity, actual prototypes and fuel inventory | full-load demand, storage/fuel requirements, expansion alternatives |

Do not label inventory changes, belt occupancy, or total force production as exact boundary flow. A boundary-flow experiment needs a known transport rate fixture, starvation/backpressure, splitter and underground cases, and error bounds against an independent reference. If no reliable passive measurement is possible, return unavailable or an explicit estimate. Do not create circuit entities or change belt settings for monitoring.

## Interfaces: automatic and on demand

1. Events: subscribed in MOD runtime; export normalized events in batches.
2. Sampling: named data subscriptions with explicit scope, cadence and per-tick work limits.
3. Query: predeclared handlers registered with commands.add_command. RCON invokes a fixed custom command, not arbitrary Lua. rcon.print returns a compact status/acknowledgement; large results go to bounded JSONL segments. Test actual RCON route and achievements on disposable save.
4. Configuration: validated commands change **only MOD observation settings**, not gameplay. Unknown commands/fields rejected; no eval/load, no unrestricted remote.call dispatch, no arbitrary file paths. In-game callers require admin; server/RCON origin must be tested, restricted to local trusted operators via host configuration. RCON itself has broader privileges, so keep its credentials out of AI-visible files and logs and use a fixed-command collector wrapper.

Proposed request envelope (illustrative; not implemented):
```json
{"request_id":"q-123","operation":"entities","surface_index":1,"force":"player","area":[[0,0],[32,32]],"fields":["identity","status","fuel"],"limit":200}
```
Allowlist: capabilities, health, session_start, research, recipes, entities, inventory, production, power, logistics, resources, terrain, subscribe, unsubscribe, snapshot, segment_ack. Commands must validate operation, scope, fields, bounds, and request size. Rate-limit queries; queue heavy requests for incremental execution. No user-supplied Lua. Return request_id, status, scope, tick_start/end, complete, truncation_reason, cursor/continuation if supported. A paginated multi-tick scan is not an atomic snapshot; report capture interval and reconcile intervening changes.

## Transport and retention

Use existing JSONL contract from docs/telemetry.md as starting point; extend through a versioned protocol with compatible migration or explicit incompatibility. Do not silently reinterpret Phase 1's unverified run IDs.

- Server-only script-output/factory-telemetry/ via helpers.write_file(..., true, 0); locate effective dedicated server user-data path on Mac. Current Phase 1 single append-only file must be replaced before production.
- External launcher/Collector generates unique run token for each actual server process/start or explicit save load. MOD stores accepted token only through fixed session_start command; no trusting save-persisted sequence after rollback. A restart/load without verified handshake marks previous projection stale and blocks authoritative query. Initial scoped snapshot plus buffered events reconcile. Need explicit reload detection even if tick does not decrease; test restart, same-tick different save and copied save.
- Numbered closed segments, size/record/tick bounded; Collector ingests complete lines, commits data and checkpoint in same transaction, then acknowledges closed segments. Keep current state via UPSERT; historical statistics downsample/expire outside MOD.
- Proposed initial transport budgets: 1 MiB segment target, 64 MiB spool ceiling, 256-event queue target, 100 entity records per tick for scans. These are design defaults, not measured safe limits; bound encoded bytes and work, handle oversized records and split responses. Retain unacknowledged segments up to ceiling; on overflow explicitly mark gap, stop/drop low-priority observations and require reconciliation rather than claim lossless stream. Test acknowledgements, file deletion via trusted Collector only after closure, partial writes, permission failures and restart. No unbounded logs or blind overwrite of unread data.
- Track observation provenance: schema version, active run ID, sequence, tick, force, surface, scope, request ID, quality, completeness, source API, units. Stale and unknown are explicit.
- Use game tick for rates; distinguish simulation time from real elapsed time. Polling file on Mac does not imply game running.

## Implementation sequence (replaces broad assumptions of experimental Phase 1)

MOD-1: common envelope, type-safe serializer, bounded scheduler and segment spool, capabilities/health, fixed custom query command, run handshake; test achievement eligibility first.
MOD-2: research, actual recipes/prototypes, entity identity/status/inventories; use field report's stopped drills as test fixture.
MOD-3: per-force/surface production and per-network power; validate known counts and units, dedup networks, compare actual vs theoretical demand.
MOD-4: bounded logistics/resources/terrain and boundary-flow feasibility experiment. Explicitly document unsupported paths.
MOD-5: regression, achievements, multiplayer/resume, compatibility, failure/recovery, performance and disk limits. Only then tag v1.0 candidate.
MOD-6: user-approved deployment to active server after backup and planned restart. Keep old save and tested rollback procedure; no live changes in this PR.

## Acceptance gates

- Disposable modded Freeplay save: check achievement eligibility before/after load, sampling, command invoked in-game and via RCON, save/reload; do not run any prohibited script command.
- Pin actual 2.1.24 executable and exact mod versions; smoke test every candidate API for supported entity types and return values; verify status enum decoding and actual AngelBob speed/recipe.
- Fuel-empty, output blocked, disconnected electricity, working machine fixtures; compare with GUI and known inputs.
- Known produced/consumed items, fluids, quality and separate surfaces/forces; check cumulative directions, delta units, counter resets.
- Multiple power poles on same network and network split/merge, solar/storage/fuel constraints; distinguish consumption from potential demand.
- Scope/completeness, invalid queries, missing fields, partial lines, lost/duplicate segments, oversized output, Collector restart, rollback/new save, active copied server identity.
- Compare same disposable save baseline vs telemetry enabled under small and representative large workloads; report script/update time, UPS, bytes/min and max spool. Provisional performance target <=5% additional update time under chosen representative workload; user must approve threshold after measurement.
- Verify no mutation to game state from observation paths; audit all calls, no commands that disable achievements.
- Demonstrate three outputs to external Collector (diagnosis inputs, production stats, power stats) plus one scoped logistics snapshot. Full blueprint generation and optimization are external and not MOD acceptance criteria.

## Official references

- https://lua-api.factorio.com/latest/classes/LuaForce.html
- https://lua-api.factorio.com/latest/classes/LuaEntity.html
- https://lua-api.factorio.com/latest/classes/LuaEntityPrototype.html
- https://lua-api.factorio.com/latest/classes/LuaRecipe.html
- https://lua-api.factorio.com/latest/classes/LuaFlowStatistics.html
- https://lua-api.factorio.com/latest/classes/LuaTransportLine.html
- https://lua-api.factorio.com/latest/classes/LuaInventory.html
- https://lua-api.factorio.com/latest/classes/LuaSurface.html
- https://lua-api.factorio.com/latest/events.html
- https://lua-api.factorio.com/latest/classes/LuaCommandProcessor.html
- https://lua-api.factorio.com/latest/classes/LuaRCON.html
- https://lua-api.factorio.com/latest/classes/LuaHelpers.html
- https://lua-api.factorio.com/latest/defines.html
- https://wiki.factorio.com/Achievements
- https://wiki.factorio.com/Console_commands

No runtime, local repository or live save was accessible for this review. API checks are documentation-level only. All proposed defaults, version checks, query transport, achievement tests and performance gates must be verified before production.

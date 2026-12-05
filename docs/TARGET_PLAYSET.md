# Target playset — Victoria 3 1.15.x

Decision (2026-12-05): replace the old Shattered World (2879990706) with [Shattered World – Every State a Country (1.15 Updated)](https://steamcommunity.com/sharedfiles/filedetails/?id=3844840157). User-supplied 3844840157.zip was inspected directly and passed ZIP integrity validation.

## Target
1. Victoria 3 1.15.x (upstream credits describe an update for 1.15.2).
2. Shattered World 1.15 Updated (required).
3. Kuromi's AI 8.0, Workshop 3227982912 (optional).
4. Total War v0.2.6.

Start a new campaign. Do not enable both Shattered World editions. No third-party code or assets are included in this repository.

## Archive findings
- 21 files; metadata id shattered_world_gorbachof_1152; version 1.15; supported_game_version 1.15.*.
- 676 state-country definitions, 676 starting country-history entries, 676 building history entries with 5 levels of building_barrack each; all 676 starting AI histories use industrial expansion, territorial expansion and nationalist agenda.
- 25 replace_paths: starting history directories (including buildings, AI, interests, treaties, military formations) and common/ai_regional_objectives. Total War does not override these directories.
- Five regional AI objectives are modified, with rank-dependent regional and state/country target filters. Minor powers are limited to their capital region; some lower ranks require land or sea adjacency. These govern normal regional objectives, not the Total War timer.
- Performance defines (upstream comments list vanilla defaults): CHANGE_STRATEGY_INCREASE_WEEKLY_CHANCE 15 (20); SECRET_GOAL_STICKINESS 2.5 (2); COUNTRY_GOAL_STRATEGIC_UPDATE_COUNT 4 (5); COUNTRY_GOAL_ADJUSTMENT_UPDATE_COUNT 40 (50); JOURNAL_ENTRY_UPDATE_ACTIVE 5 (4); JOURNAL_ENTRY_UPDATE_INACTIVE 21 (14).
- Workshop description states no required DLC/mods.

## Compatibility scope
The supplied Kuromi archive declares 1.15.* and modifies AI strategies, defines and other rules; no shared gameplay file paths with the new Shattered World archive and no collision in the six cadence define names above. This does not exclude semantic conflicts. Kuromi injects into territorial expansion, which the new base selects for every starting country. Total War preserves the new base's history and regional objectives. A barracks key mismatch was corrected in the Total War conscription condition to bt:building_barrack, matching the supplied base history. The trigger is still a proxy for no regular army, not an actual battalion count.

Starting building rebalance remains separate and not implemented here: the new archive does not include vanilla state-region resource data needed to check valid farms, ports, logging and arable capacity. Keep the 5 starting barracks until a resource-aware rebalance is generated and tested.

## Runtime validation
Not engine-tested. Test with base + Total War first, then add Kuromi. Confirm weekly chance display, diagnostic force-war decision, error.log, full annexation and emergency conscription. If automatic declarations still fail, obtain the game-generated script_docs and error.log rather than assuming a compatibility fix solved them.

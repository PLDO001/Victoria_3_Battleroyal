# Compatibility audit (v0.2.5)

Local archives supplied by the user: Kuromi's AI 8.0 (1.15.*) and Shattered World (1.13.*). The former has 32 files and changes AI strategy, defines, laws, mobilization, treaty rules and other systems. Its default aggression baseline is 0.5; its territorial expansion strategies tolerate more infamy. It adjusts military size by population, income and owned states. Shattered World replaces starting history including AI and military formations, country definitions and country formation. Kuromi does not supply on_actions or war_goal_types; Total War does not override its AI files. No third-party files are distributed. Version mismatch between the upstream mods remains.

Reference: https://github.com/Victoria-3-Modding-Co-op/Modding-Digests/tree/main/1.15.0/docs ; https://github.com/Victoria-3-Modding-Co-op/Modding-Digests/blob/main/documentation/types/on_actions.md

Observed in 1.15 triggers.log: any_neighbouring_state, army_power_projection, country_has_building_type_levels, is_diplomatic_play_committed_participant and has_truce_with are documented. army_size is absent. Barracks levels are a proxy, not a regular unit count. The previous play creation code reset the counter and installed a cooldown even if a play failed; 0.2.5 checks whether the country entered a conflict on the next day. This is diagnostic only; another conflict could yield a false confirmation.

Unverified: 1.15 direct play creation and enforcement, mirror goals, modifier display, conscript creation, mixed upstream version compatibility. Test new campaign with only three mods, then compare without Kuromi. No in-engine tests were run.

# BEO Supply Level Fix by Expand

Goal: patch for GAMMA Balanced Economy Overhaul (B.E.O.) v1.0 (`GAMMA_BALANCED_ECONOMY_v1.0`, enabled in profile
`Claude Test` at modlist line 204; **disabled** in profile `G.A.M.M.A`). User report (RU): Duty trader stuck on the
first supply level at reputation 1000+. Requires nothing; does nothing without B.E.O. (it is a patch for it).

## Cause (verified in code)
- B.E.O. renamed the supply sections of two traders: `trade_duty.ltx` -> `supplies_duty_1..5`,
  `trade_freedom_ashot.ltx` -> `supplies_freedom_1..5`. All other B.E.O. traders keep `supplies_1..5`.
  The goodwill conditions (500/1000/1500/2000) in `buy_supplies` and the tier content (simulated merge of base
  section + DLTX `![...]` override + parents: 70/121/181/240/287 active items) are fine.
- `trader_autoinject.supply_level(npc, true)` (identical in every shipped copy: GAMMA.Mags.Reloaded wins in
  profile `Claude Test`) does `tonumber(str_explode(section, "_")[2])`: `supplies_3` -> 3, `supplies_duty_3` -> nil.
  Callers do `or 1` (WPO, Hideout Furniture, Coffee, DAO, HD Glowsticks, Placeable Campfires) / `or 0` (AUG, Tommy
  Gun, ACE52) or skip (Ithaca, Axes) / look the section name up in their own `supplies_N` tables (VSSK, Axes, Ithaca).

## Files
- `src/gamedata/scripts/beo_supply_level_fix.script`: the whole fix (log tag `[BEO-fix]`). Wraps
  `trader_autoinject.supply_level` in `on_game_start`: number mode returns the trailing number when the original
  returned nil; string mode maps `supplies_<x>_N` -> `supplies_N`. Names that already work pass through unchanged.
- No MCM, no UI text (so no `configs\text` files), no save data, no per-frame work.

## Version
In `mod.json`, both readmes (title + history), the script header.

## Open items
- In-game autotest not written yet (`tools\autotest`, skill `gamma-autotest`): set Duty goodwill >= 1000, call
  `trader_autoinject.supply_level(<Voronin>, true)` -> 3, string mode -> `supplies_3`; same for Freedom (Ashot).
- Freedom tier files (checked 2026-12-04, resolved: probably no bug): B.E.O.'s `mod_trade_freedom_zzz_faction_tiers.ltx` and
  `mod_trade_freedom_zz_guns_outfits.ltx` patch `trade_freedom.ltx` (DLTX name rule, verified in `Xr_ini.cpp`), the plain
  `supplies_N` trader used by e.g. `mil_smart_terrain_7_10` (verified). Ashot uses `trade_freedom_ashot.ltx`
  (G.A.M.M.A. Economy's `jup_a6_freedom_trader_ashot.ltx`, verified), which B.E.O. ships whole with its own
  `supplies_freedom_N` sections (inference: stock inline, not through the tier files). Not checked in game.
- Black Market / PPP patch `supplies_1..5` of `trade_duty`; they never reach B.E.O.'s `supplies_duty_N` (probably
  intended by B.E.O.).

## Test plan (suite `beo`, `tools\autotest`, written 2026-12-04, not run yet)
Needs Expand: `tools\link-mod.ps1 -Mod beo-supply-level-fix -Apply`, enable `BEO Supply Level Fix (Claude live)` in
profile `Claude Test`; save `claude_test`. Launch: `run.ps1 -Suite beo -Scenarios all` (4 scenarios, one launch,
about 2 min start + load, then well under 1 min per scenario; needs Expand's OK each time).
- `basics`: wrapper from our script installed, B.E.O. names present, mapping on fixed names (stubbed original), nil.
- `duty_levels`: goodwill 0..2500 -> section `supplies_duty_N`, number N, string `supplies_N` (the reported bug).
- `freedom_levels`: same for Ashot + Clear Sky / Mercenary goodwill alternatives.
- `control`: Sidorovich unchanged. UNCLEAR if `heavy_pockets_functor()` is true.
- For Expand (not automated): after install, Duty restock at 1000+ goodwill shows items of the stock mods at level 3
  (e.g. Weapon Parts Overhaul's level-scaled parts); items appear at the next restock.

## Test results
- 2026-12-04, run 20261204-031020, profile `Claude Test`, save `claude_test`, executable Anomaly QUARK (modded exes
  2026.11.21), live link of 1.0.0: basics 12, duty_levels 11, freedom_levels 13, control 11 checks = all PASS, 0 UNCLEAR,
  0 FAIL, 0 Lua errors, 0 FATAL, `[BEO-fix] supply_level patched` once per script engine (verified in the xray log).
  Not run: profile `G.A.M.M.A` (B.E.O. is disabled there, nothing to fix); a real caller adding items (for Expand);
  the unpatched baseline was not recorded in the same run (the bug itself is verified from code, not from a failing run).

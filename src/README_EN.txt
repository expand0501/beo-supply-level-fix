BEO Supply Level Fix 1.0.0 by Expand
====================================

Patch for "GAMMA Balanced Economy Overhaul" (B.E.O.) v1.0.

The bug
-------
With B.E.O. the Duty trader and the Freedom trader (Ashot) never moved past the first supply level, however high
your reputation was. B.E.O. gives their supply sections the names supplies_duty_1..5 and supplies_freedom_1..5.
Mods that add their own items to trader stock by supply level (Weapon Parts Overhaul, Hideout Furniture, Coffee in the
Zone, Dynamic Anomalies Overhaul, AUGmented Weapon Pack, Tommy Gun, ACE52, VSSK, Axes Remodel, Ithaca M37 and
others) ask the game for the level through trader_autoinject and could not read it from such names: they treated
these traders as level 1 or added nothing.

The fix
-------
The patch teaches that one lookup to read the number at the end of the section name. The trader stock from B.E.O.
itself is not touched, and neither are traders of other factions.

Requirements: GAMMA Balanced Economy Overhaul v1.0 (without it the patch does nothing). Needs no MCM, no
configuration, no extra work per frame.

Install / remove: safe mid-playthrough. The patch saves no data. Items are added when the trader restocks, so
the higher level shows after the next restock.

History
- 1.0.0: first release.

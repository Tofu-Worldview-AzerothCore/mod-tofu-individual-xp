# mod-individual-xp

Fork of [mod-individual-xp](https://github.com/azerothcore/mod-individual-xp) by the AzerothCore team, which lets each player set their own experience rate with `.xp set`. This fork locks the rate during challenge runs and cleans up after deleted characters.

<!-- screenshot: The .xp view reply for a character locked by a challenge (docs/mod-individual-xp.png) -->

- During The Long Road challenge from mod-challenge-modes, the rate is held at 1x and `.xp set`, `.xp default`, and `.xp disable` are refused.
- A deleted character's saved rate is removed with it.
- Set `IndividualXp.Tofu.LockSettingSource = ""` to turn the lock off.

## Install

Clone into your AzerothCore source: `git clone https://github.com/Tofu-Worldview-AzerothCore/mod-tofu-individual-xp modules/mod-individual-xp`, re-run CMake, and rebuild. Copy `conf/individual_xp.conf.dist` to `individual_xp.conf`.

The challenge lock reads player settings written by mod-challenge-modes and needs `EnablePlayerSettings = 1` in worldserver.conf.

License: AGPL-3.0. Maintained for [Tofu Worldview](https://github.com/Tofu-Worldview-AzerothCore).

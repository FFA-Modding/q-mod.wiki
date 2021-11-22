# RATCHET & CLANK: FFA / LUA QFORCE-FFA DOCUMENTATION
This is a documentation based on what is what and what do what in the lua files of the game.

## 3.1 > General Game Script

What are the general game scripts?  
The general game scripts are the `global.lua`, `universal_global.lua`, `herosetup.lua` and `zone_whitebox_gameplay.lua`.  
These files are hyperlinked (handled or connected) and can communicate. Their functions are reusable and their methods too.  

### GLOBAL.LUA

What is the Global.Lua ? You can find this file into the levels scripts (`\assets\levels\{LEVEL}_pvp\scripts\global.lua`)  
This file contains mainly the weapons priority on this planet. Basically these are all the same on all the levels.  
The weapon priority is the order in which you'll find in the modules.
```lua
---------------------
-- Weapon Pool 
---------------------

set_unlockable_weapon_priority(WPN_DECOY, 1)
set_unlockable_weapon_priority(WPN_ICE_BEAM, 1)
set_unlockable_weapon_priority(WPN_FLAMETHROWER, 1)
set_unlockable_weapon_priority(WPN_THUNDERSTRIKE, 1)
set_unlockable_weapon_priority(WPN_ZURKON, 1)
set_unlockable_weapon_priority(WPN_SUBWOOFER, 1)
set_unlockable_weapon_priority(WPN_TIMEFIELD, 1) -- Set the Time-bomb to unlocked.
--set_unlockable_weapon_priority(WPN_BUZZ_BLADES, 1)
--set_unlockable_weapon_priority(WPN_GROOVITRON, 1)
--set_unlockable_weapon_priority(WPN_CRITTER_STRIKE, 1)

set_defense_available(WPN_PLASMA_BARRICADE, get_defense_allowed(WPN_PLASMA_BARRICADE))
```
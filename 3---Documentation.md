# RATCHET & CLANK: FFA / LUA QFORCE-FFA DOCUMENTATION
This is a documentation based on what is what and what do what in the lua files of the game.

## 3.1 > General Game Scripts

What are the general game scripts?  
The general game scripts are the `universal_global.lua` files.  
These files are hyperlinked (handled or connected) and can communicate. Their functions are reusable and their methods too.  

# 3.2 > Locale Level Scripts

What are the locale level scripts?  
The locale level scripts are the `global.lua`, `zone_whitebox_gameplay.lua` and `herosetup.lua`

### 3.2.1 > GLOBAL.LUA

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
``` In this file there are run scripts commands that runs the other scripts in the same file. you can modify them like this:
- Add a new file in the level\scripts directory, for example create "new_script.lua".
- Add a run_script("new_script.lua") like this: ```lua
run_script("vo_global")
run_script("invasion_database")
run_script("herosetup")
run_script("zone_whitebox_gameplay")
run_script("music")

-- ADDED RUN SCRIPTS

run_script("new_script.lua")
```  
If your code work, you'll see maybe the in-game difference by, for example, adding some items unlockability or even by giving it at the start of the game.
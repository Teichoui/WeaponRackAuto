# WeaponRackAuto

FoF Weapon Rack Auto-Solver - Savior of Averness, Plane of Guile: Affirmation of Zek

Scans the weapon racks, solves the puzzle, and makes every move for you. If you would rather make the moves yourself, use [WeaponRack](https://github.com/Teichoui/WeaponRack).

## Features

- Reads the rack layout straight from the game and finds the shortest solution
- Runs to each rack, picks up the weapon, equips it and places it
- Puts your own weapon in a bag for the run and re-equips it when the run ends
- Checks the racks before it starts and after every move, and stops if they don't match the plan
- **Stop** puts the weapon you are carrying back on a rack and re-equips your own
- "Auto restart on failure" (off by default) rescans, solves and runs again, up to 3 tries in total
- "Pause my automation during Run" (off by default) uses MQ2Boxr to pause CWTN plugins, RGMercs, KissAssist and similar, and resumes them when the run ends
- Can be run from another toon, with the results sent back over DanNet
- Warns you if your automation is still running, or if a mob attacks you during a run

## Requirements

- MacroQuest with Lua support
- MQ2Nav, with a mesh for Plane of Guile (`poguile.navmesh`)
- MQ2Boxr, only if you use "Pause my automation during Run" (loaded for the session if it isn't already)
- MQ2DanNet, only if you want to run it from another toon
- A free bag slot big enough for your main hand weapon
- Must be run from inside the Affirmation of Zek mission instance; the script exits if you are in another zone

## Install

Extract the zip into your `MQ/lua/` directory:

```
MQ/lua/WeaponRackAuto/init.lua
```

## Usage

1. Start the event and stand near the racks with nothing on your cursor.
2. `/lua run WeaponRackAuto`
3. Click **Scan**, then **Solve**, then **Run**.

You have to scan again after every run. Closing the window with X only hides it; the script keeps running.

### Commands

| Command | Description |
|---|---|
| `/weaponrackauto` | Toggle the window open/closed |
| `/weaponrackauto scan` | Scan the racks |
| `/weaponrackauto solve` | Solve the scanned layout |
| `/weaponrackauto run` | Run the solved moves |
| `/weaponrackauto stop` | Stop the run, put the held weapon back and re-equip your own |
| `/weaponrackauto equip` | Re-equip your own weapon if a run could not |
| `/weaponrackauto debug` | Toggle detailed debug messages (off by default, saved) |
| `/weaponrackauto end` | Stop any run and exit the script |

### Running it from another toon

Start the script on the toon at the racks, then send the commands from any toon:

```
/dex Toonname /weaponrackauto scan
/dex Toonname /weaponrackauto solve
/dex Toonname /weaponrackauto run
```

Results of `scan`, `solve`, `run` and `equip` go to all of your DanNet peers when they are started by command. Runs started with the window buttons only print on that toon.

## If something goes wrong

- If a run fails, the script tries to put the carried weapon back on a rack. If it can't, it bags it and tells you which bag and slot.
- If your own weapon could not be re-equipped, the message says why. Click the **Re-equip** button or use `/weaponrackauto equip`.
- Use **Stop** or `/weaponrackauto end` to end a run. `/lua stop WeaponRackAuto` skips the cleanup, so your weapon can stay in a bag and your automation can stay paused.
- "Could not reach rack" messages include the reason, such as no mesh, no path, nav paused or stuck.

## Notes

- RGMercs Lua doesn't report whether it is paused, so if you paused it yourself before a run, it gets resumed too
- The run keeps going if a mob attacks you; it only warns you
- If you can't move (rooted or stunned), the script keeps trying for up to 45 seconds before that move fails
- If you die, the run ends and does not auto-restart
- Checkbox choices are saved per character to `WeaponRackAuto_<server>_<name>.lua` in your MQ `config` folder

## Credits

- [Neclub/FoF-WeaponRack-Solver](https://github.com/Neclub/FoF-WeaponRack-Solver) - the original out-of-game solver this was inspired by

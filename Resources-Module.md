The Resources submodule provides access to the game's localization and asset settings.

## Functions
| | |
| --- | --- |
| [Game.Resources.reloadLocale](Resources-Module#gameresourcesreloadlocale) | Forces Minecraft to reload its localization strings |
| [Game.Resources.getLocale](Resources-Module#gameresourcesgetlocale) | Returns the identifier of the currently selected game language |

## Game.Resources.reloadLocale
Forces Minecraft: 3DS Edition to reload language files from disk.
```lua
Game.Resources.reloadLocale()
```

## Game.Resources.getLocale
Returns the code/name of the currently selected language locale (e.g. `"en_US"`, `"es_ES"`), or `nil` if not loaded.
```lua
Game.Resources.getLocale() -> string?
```
### Example
```lua
local locale = Game.Resources.getLocale()
if locale then
    Core.Debug.log("Current game language: " .. locale)
end
```

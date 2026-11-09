The Core module contains functions that interact directly with the console, memory, filesystem, or with LunaCore internals.

## Submodules
| | |
| --- | --- |
| [Debug](Debug-Module) | Logging, error handling, and notifications |
| [Filesystem](Filesystem-Module) | SD card and extdata file/directory operations |
| [Keyboard](Keyboard-Module) | Software keyboard dialogs for strings, numbers, hex, and lists |
| [Memory](Memory-Module) | Process memory reading, writing, dynamic allocation, and native calling |
| [Menu](Menu-Module) | CTRPluginFramework in-game menu folders and entries integration |
| [System](System-Module) | System hardware state, 3D slider position, and Unix time |

## Constants
| | |
| --- | --- |
| [Core._VERSION](Core-Module#core_version) | LunaCore runtime version string |

## Functions
| | |
| --- | --- |
| [Core.getModpath](Core-Module#coregetmodpath) | Returns the root directory path of a registered mod |
| [Core.getCurrentModname](Core-Module#coregetcurrentmodname) | Returns the name of the mod currently being loaded |
| [Core.getTitleId](Core-Module#coregettitleid) | Returns the active 3DS Title ID as a hexadecimal string |

## Core._VERSION
Returns the current LunaCore version string.
```lua
Core._VERSION: string
```

## Core.getModpath
Returns the absolute path corresponding to a registered mod name, or `nil` if not registered.
```lua
Core.getModpath(modname: string) -> string?
```
### Example
```lua
local modPath = Core.getModpath("my_mod")
if modPath then
    Core.Debug.log("Mod located at: " .. modPath)
end
```

## Core.getCurrentModname
Returns the name of the mod that is currently executing its load script.
```lua
Core.getCurrentModname() -> string
```

## Core.getTitleId
Returns the title ID of the currently running application formatted as a hexadecimal string.
```lua
Core.getTitleId() -> string
```

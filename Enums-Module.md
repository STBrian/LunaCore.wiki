The Enums module provides standardized enumeration constants used across LunaCore APIs to identify entity state flags, weather conditions, and other fixed game options.

## Types
| | |
| --- | --- |
| [EnumItem](EnumItem) | Base type for all enum item instances |
| [EntityState](EntityState) | Entity synchronization state flags |
| [WeatherType](WeatherType) | World weather condition types |

## Enumerations
| | |
| --- | --- |
| [Enums.EntityState](EntityState#enumvalues) | Table of all entity state flags |
| [Enums.WeatherType](WeatherType#enumvalues) | Table of all weather state options |

### Example
```lua
-- Check if player is gliding with Elytra
if Game.LocalPlayer.getState(Enums.EntityState.ElytraFly) then
    Core.Debug.message("Player is gliding!")
end

-- Set world weather to Thunderstorm
Game.World.Weather = Enums.WeatherType.Thunder
```

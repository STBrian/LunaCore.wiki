EntityState represents an entity synchronization flag, used with [Game.LocalPlayer.getState](LocalPlayer-Module#gamelocalplayergetstate) to check specific conditions on an entity or player.

Inherits from [EnumItem](EnumItem).

<a id="enumvalues"></a>
## Enum Values (`Enums.EntityState`)
| Name | Description |
| --- | --- |
| `Enums.EntityState.Burning` | Entity is currently on fire |
| `Enums.EntityState.Sneaking` | Entity is crouching / sneaking |
| `Enums.EntityState.Sprinting` | Entity is actively sprinting |
| `Enums.EntityState.Eating` | Entity is consuming an item or food |
| `Enums.EntityState.Invisible` | Entity has invisibility effect active |
| `Enums.EntityState.Tempted` | Passive mob is tempted by held food |
| `Enums.EntityState.InLove` | Animal is in breeding mode |
| `Enums.EntityState.HasSaddle` | Mob has a saddle equipped |
| `Enums.EntityState.IsAdult` | Animal is a fully grown adult |
| `Enums.EntityState.Named` | Entity has a custom name tag |
| `Enums.EntityState.Tamed` | Mob has been tamed |
| `Enums.EntityState.Leaded` | Mob is attached to a lead |
| `Enums.EntityState.Sheared` | Sheep has been sheared |
| `Enums.EntityState.Gliding` | Entity is gliding |
| `Enums.EntityState.ElytraFly` | Entity is flying with Elytra |
| `Enums.EntityState.Chested` | Donkey or mule has a chest equipped |
| `Enums.EntityState.Sitting` | Tamed pet is in sitting state |
| `Enums.EntityState.Angry` | Mob is aggravated / hostile |
| `Enums.EntityState.ShowBottom` | Special display state flag |

### Example
```lua
if Game.LocalPlayer.getState(Enums.EntityState.Sneaking) then
    Core.Debug.message("Player is crouching")
end
```

## See also
- [Enums](Enums-Module)
- [Game.LocalPlayer.getState](LocalPlayer-Module#gamelocalplayergetstate)

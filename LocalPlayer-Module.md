The LocalPlayer submodule provides full control and access to the local player entity: coordinates, velocity, camera angles, physical status, health, hunger, gamemode, dimension, and inventory.

## Submodules
| | |
| --- | --- |
| [Position](LocalPlayer-Module#position) | Manages player 3D coordinates and placement |
| [Velocity](LocalPlayer-Module#velocity) | Manages player physics velocity and momentum |
| [Camera](LocalPlayer-Module#camera) | Manages camera viewing angles and field-of-view |
| [Inventory](LocalPlayer-Module#inventory) | Manages player inventory slots and equipment |

## Types
| | |
| --- | --- |
| [InventorySlot](InventorySlot) | Represents an inventory or armor equipment slot |

## Properties
| | | |
| --- | --- | --- |
| `Loaded` | `boolean` | Read-only. Returns `true` if the local player is currently loaded in the world |
| `Dimension` | `integer` | Read-only. The current dimension ID (0 = Overworld, 1 = Nether, 2 = The End) |
| `OnGround` | `boolean` | Whether the player is currently grounded on a solid surface |
| `Sneaking` | `boolean` | Whether the player is crouching/sneaking |
| `Jumping` | `boolean` | Whether the player is jumping |
| `Sprinting` | `boolean` | Whether the player is currently sprinting |
| `Flying` | `boolean` | Whether the player is currently in flying mode |
| `CanFly` | `boolean` | Whether flight is enabled for the player |
| `UnderWater` | `boolean` | Whether the player is currently submerged in water |
| `TouchingWall` | `boolean` | Whether the player is in contact with a wall |
| `Invincible` | `boolean` | God mode / invulnerability flag |
| `CanConsumeItems` | `boolean` | Whether the player is permitted to consume items |
| `BaseMoveSpeed` | `number` | Player base movement speed |
| `MoveSpeed` | `number` | Active movement speed modifier |
| `SwimSpeed` | `number` | Swimming speed in water |
| `FlySpeed` | `number` | Flight speed modifier |
| `CurrentHP` | `number` | Current health points (typically 0.0 - 20.0) |
| `MaxHP` | `number` | Maximum health points |
| `CurrentHunger` | `number` | Current hunger bar value (0.0 - 20.0) |
| `MaxHunger` | `number` | Maximum hunger bar capacity |
| `CurrentLevel` | `number` | Experience level number |
| `LevelProgress` | `number` | Experience bar progress (0.0 to 1.0) |
| `Gamemode` | `integer` | Current gamemode (0 = Survival, 1 = Creative, 2 = Adventure) |
| `ReachDistance` | `number` | Block reaching distance for placing and breaking |
| `SprintDelay` | `number` | Delay timer between sprints |

## Functions
| | |
| --- | --- |
| [Game.LocalPlayer.getState](LocalPlayer-Module#gamelocalplayergetstate) | Checks if a synched entity state flag is active on the player |

## Game.LocalPlayer.getState
Checks if the local player currently has an [EntityState](EntityState) flag active (e.g. `Enums.EntityState.Burning`, `Enums.EntityState.Gliding`, etc.).
```lua
Game.LocalPlayer.getState(stateId: EntityState) -> boolean
```
### Example
```lua
if Game.LocalPlayer.getState(Enums.EntityState.Burning) then
    Core.Debug.message("Player is on fire!")
end
```

---

<a id="position"></a>
## Position Submodule (`Game.LocalPlayer.Position`)
Manages player 3D world coordinates.

| | |
| --- | --- |
| `Game.LocalPlayer.Position.get()` | Returns `x, y, z` coordinates |
| `Game.LocalPlayer.Position.set(x, y, z)` | Sets player position to `x, y, z` |
| `Game.LocalPlayer.Position.add(x, y, z)` | Offsets player position by `x, y, z` |

### Example
```lua
local x, y, z = Game.LocalPlayer.Position.get()
-- Teleport 5 blocks upwards
Game.LocalPlayer.Position.set(x, y + 5, z)
```

---

<a id="velocity"></a>
## Velocity Submodule (`Game.LocalPlayer.Velocity`)
Manages player physics velocity vectors.

| | |
| --- | --- |
| `Game.LocalPlayer.Velocity.get()` | Returns velocity `vx, vy, vz` |
| `Game.LocalPlayer.Velocity.set(vx, vy, vz)` | Sets player velocity vector |
| `Game.LocalPlayer.Velocity.add(vx, vy, vz)` | Adds acceleration vector to current velocity |

### Example
```lua
-- Super jump forward
Game.LocalPlayer.Velocity.set(0.0, 1.2, 0.5)
```

---

<a id="camera"></a>
## Camera Submodule (`Game.LocalPlayer.Camera`)
Manages player viewing angles and field of view.

| | | |
| --- | --- | --- |
| `FOV` | `number` | Current camera field-of-view |
| `Yaw` | `number` | Camera horizontal rotation angle |
| `Pitch` | `number` | Camera vertical angle (look up / down) |

### Example
```lua
-- Zoom in
Game.LocalPlayer.Camera.FOV = 30.0
```

---

<a id="inventory"></a>
## Inventory Submodule (`Game.LocalPlayer.Inventory`)
Provides access to player hotbar, main inventory slots, and equipped armor slots.

| | | |
| --- | --- | --- |
| `Slots` | table<integer\|string, [InventorySlot](InventorySlot)> | Main inventory slots, indexed by `"hand"` or slot index `0` to `36` |
| `ArmorSlots` | table<integer\|string, [InventorySlot](InventorySlot)> | Equipped armor slots, indexed by `"helmet"`, `"chestplate"`, `"leggings"`, `"boots"`, or index `1` to `4` |

### Example
```lua
-- Inspect item held in hand
local handSlot = Game.LocalPlayer.Inventory.Slots["hand"]
if not handSlot:isEmpty() then
    Core.Debug.message("Holding item ID: " .. tostring(handSlot.Item.ID))
    Core.Debug.message("Count: " .. tostring(handSlot.ItemCount))
end
```

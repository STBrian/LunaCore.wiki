InventorySlot represents a specific slot within the player's inventory or equipped armor. It provides properties to inspect the item, stack count, and metadata, as well as methods to clear or populate the slot.

Obtained via `Game.LocalPlayer.Inventory.Slots` or `Game.LocalPlayer.Inventory.ArmorSlots`.

## Properties
| | | |
| --- | --- | --- |
| `Item` | [MCItem](MCItem)`?` | The item definition currently in this slot, or `nil` if empty |
| `ItemCount` | `integer` | The quantity of items in the slot stack |
| `ItemData` | `integer` | The item metadata or damage value |

## Methods
| | |
| --- | --- |
| [InventorySlot:isEmpty](InventorySlot#inventoryslotisempty) | Checks whether the slot contains an item |
| [InventorySlot:setItem](InventorySlot#inventoryslotsetitem) | Assigns an item and optional metadata to the slot |

## InventorySlot:isEmpty
Returns `true` if the slot has no item or its item count is `0`.
```lua
InventorySlot:isEmpty() -> boolean
```

## InventorySlot:setItem
Initializes the slot with the given [MCItem](MCItem) definition and an optional metadata/damage value.
```lua
InventorySlot:setItem(item: MCItem, value: integer?)
```
### Example
```lua
local diamond = Game.Items.findItemByName("diamond")
if diamond then
    local handSlot = Game.LocalPlayer.Inventory.Slots["hand"]
    handSlot:setItem(diamond, 0)
    Core.Debug.message("Placed diamond in player's hand!")
end
```

## See also
- [Game.LocalPlayer](LocalPlayer-Module)
- [MCItem](MCItem)

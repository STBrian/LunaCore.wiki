MCToolTier represents the material properties of tools (pickaxes, swords, axes, shovels, and hoes), such as its mining level, durability, speed efficiency, and attack damage bonus.

Created using [Game.Items.newToolTier](Items-Module#gameitemsnewtooltier) or accessed via built-in tiers in `Game.Items.ToolTiers`.

## Properties
| | | |
| --- | --- | --- |
| `MiningLevel` | `integer` | Harvest tier level (0 = Wood/Gold, 1 = Stone, 2 = Iron, 3 = Diamond) |
| `Durability` | `integer` | Total durability uses before breaking |
| `MiningEfficiency` | `number` | Mining speed multiplier on suitable blocks |
| `DamageBonus` | `number` | Attack damage bonus added to the tool base damage |
| `Enchantability` | `integer` | Enchantability value for the enchantment table |

## Built-in Tiers
- `Game.Items.ToolTiers.WOOD`
- `Game.Items.ToolTiers.STONE`
- `Game.Items.ToolTiers.IRON`
- `Game.Items.ToolTiers.GOLD`
- `Game.Items.ToolTiers.DIAMOND`

### Example
```lua
local tier = Game.Items.newToolTier()
tier.MiningLevel = 3
tier.Durability = 1800
tier.MiningEfficiency = 9.0
tier.DamageBonus = 3.5
tier.Enchantability = 12

local myPick = Game.Items.registerPickaxeItem("super_pickaxe", 500, tier)
```

## See also
- [Game.Items](Items-Module)
- [MCItem](MCItem)

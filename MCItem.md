MCItem represents a registered Minecraft item definition in the game's registry.

## Properties
| | | |
| --- | --- | --- |
| `StackSize` | `integer` | The maximum stack size for this item (e.g. 64 or 16) |
| `ID` | `integer` | Read-only numeric item identifier |
| `NameID` | `string` | Read-only internal item name |
| `DescriptionID` | `string` | Read-only localization description key |

## Methods
| | |
| --- | --- |
| [MCItem:setTexture](MCItem#mcitemsettexture) | Assigns an icon sprite/texture to the item |

## MCItem:setTexture
Assigns an icon texture to the item definition.
```lua
MCItem:setTexture(textureName: string, textureIndex: integer)
```
### Example
```lua
Game.Items.OnRegisterItemsTextures:Connect(function()
    local myItem = Game.Items.findItemByName("my_ruby")
    if myItem then
        myItem:setTexture("ruby", 0)
    end
end)
```

## See also
- [Game.Items](Items-Module)
- [MCItemInstance](MCItemInstance)

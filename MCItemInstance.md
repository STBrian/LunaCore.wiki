MCItemInstance represents a concrete instance of an item (an [MCItem](MCItem) paired with a stack count and data/damage value). It is used in crafting recipe components, result items, and inventory management.

Created using [Game.Items.getItemInstance](Items-Module#gameitemsgetiteminstance).

### Example
```lua
local ironIngot = Game.Items.findItemByName("iron_ingot")
if ironIngot then
    -- Create an instance with 1 count and 0 metadata
    local itemInstance = Game.Items.getItemInstance(ironIngot, 1, 0)
end
```

## See also
- [Game.Items](Items-Module)
- [MCItem](MCItem)
- [Game.Recipes.registerShapedRecipe](Recipes-Module#gamerecipesregistershapedrecipe)

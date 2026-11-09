RecipesTable represents an internal handle to the game's recipes list, historically passed to the [Game.Recipes.OnRegisterRecipes](Recipes-Module#gamerecipesonregisterrecipes) event.

> **Note**: In current versions of LunaCore, [Game.Recipes.registerShapedRecipe](Recipes-Module#gamerecipesregistershapedrecipe) accesses the game's recipe registry automatically; passing a [RecipesTable](RecipesTable) is no longer required and can safely be omitted or passed as `nil`.

## See also
- [Game.Recipes](Recipes-Module)
- [Game.Recipes.registerShapedRecipe](Recipes-Module#gamerecipesregistershapedrecipe)
- [MCItemInstance](MCItemInstance)

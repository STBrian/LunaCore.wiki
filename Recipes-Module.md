As the name says, here you'll find functions related to the crafting system of the game. Have you ever wanted to add a crafting recipe to the game? This is the module you need to use. For now you can only register crafting recipes, but, hopefully, in the future, other types of recipes will be added

## Events
| | |
| --- | --- |
| [Game.Recipes.OnRegisterRecipes](Recipes-Module#gamerecipesonregisterrecipes) | Triggered when the game is adding recipes |

## Types
| | |
| --- | --- |
| [RecipesTable](RecipesTable) | Represents an access to game recipes list |

## Functions
| | |
| --- | --- |
| [Game.Recipes.registerShapedRecipe](Recipes-Module#gamerecipesregistershapedrecipe) | Allows to register a shaped crafting recipe |

## Game.Recipes.OnRegisterRecipes
This event will be triggered when the game is registering recipes. It also passes one argument to the listener
```lua
Game.Recipes.OnRegisterRecipes:Connect(function (arg1)
end)
```
[RecipesTable](RecipesTable) `arg1`: Allows access to the game recipes list

## Game.Recipes.registerShapedRecipe
This functions allows to add to the game a shaped crafting recipe, the size of the recipe will determine if it will be a 2x2 or a 3x3 recipe, this impacts whether the recipe needs a crafting table or not
```lua
Game.Recipes.registerShapedRecipe(recipesTable, resultItem, categoryId, position, line1, line2, line3, components)
```
[RecipesTable](RecipesTable) `recipesTable`: Provided by [Game.Recipes.OnRegisterRecipes](Recipes-Module#gamerecipesonregisterrecipes) event
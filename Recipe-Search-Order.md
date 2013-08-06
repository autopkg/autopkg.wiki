# Recipe search order in automunkiimport
### How automunkiimport's search order works.

`automunkiimport` supports a search order system for recipes, so that full paths to recipe plists don't need to be entered with every command. It's an example of an autopkg implementation that is aware of different "kinds" of recipes.

## Search directories

These are set in three possible ways:

1. Set the `RECIPE_SEARCH_DIRS` [[Preferences|preference]]
1. Use the `-d/--search-dir` command-line option
1. Do neither and let it use the defaults: the current directory, followed by `~/Library/AutoPkg/Recipes`, followed by `/Library/AutoPkg/Recipes`

## Finding the actual recipe

See the [[Recipe File Structures|recipe file structures]] details page.
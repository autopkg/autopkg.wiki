#### How autopkg's recipe search order works

`autopkg` supports a search order system for recipes, so that full paths to recipe files don't need to be entered with every command. 

## Search directories

These are set in four possible ways:

1. Set the `RECIPE_SEARCH_DIRS` [[Preferences|preference]]
1. Use the `-d/--search-dir` command-line option
1. Do neither and let it use the defaults: the current directory, followed by `~/Library/AutoPkg/Recipes`, followed by `/Library/AutoPkg/Recipes`
1. Any recipe repos added via the `repo-add` verb are automatically appended to the `RECIPE_SEARCH_DIRS` preference, which is created if needed.

## Finding the actual recipe

See the [[Recipe naming conventions|recipe naming conventions]] details page.
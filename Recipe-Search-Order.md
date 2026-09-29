### How AutoPkg's recipe search order works

`autopkg` supports a search order system for recipes, so that full paths to recipe files don't need to be entered with every command.

`autopkg` searches any recipe override directories, followed by recipes in the recipe search directories, described below. A match on a recipe's identifier anywhere in these directories wins over a match on its name. If you give a path to a recipe file instead of a name, no searching happens.

### Recipe override directories

1. The default recipe override directory is `~/Library/AutoPkg/RecipeOverrides`
1. You may set the RECIPE_OVERRIDE_DIRS [[preference|Preferences]] to an array of directories instead.
1. Use the `--override-dir` command-line option (repeatable), which replaces the preference for that command.

### Search directories

The recipe search directories are set in four possible ways:

1. Set the `RECIPE_SEARCH_DIRS` [[preference|Preferences]].
1. Use the `-d/--search-dir` command-line option (repeatable), which replaces the preference for that command.
1. Do neither and let it use the defaults: the current directory, followed by `~/Library/AutoPkg/Recipes`, followed by `/Library/AutoPkg/Recipes`
1. Any recipe repos added via the `repo-add` verb are automatically appended to the `RECIPE_SEARCH_DIRS` preference, which is created (starting from the defaults above) if needed. These repos are searched in order of addition, therefore in the event of a recipe name collision, the recipe from the repo highest in the `RECIPE_SEARCH_DIRS` preference is used.

### Finding the actual recipe

See the [[Recipe naming conventions]] details page.

### Recipe map cache

AutoPkg 3.0.0 introduced a recipe map: an on-disk JSON cache (`~/Library/AutoPkg/recipe_map.json` by default) of every recipe and override on the local setup, indexed by identifier and shortname. Recipe resolution reads this cache instead of scanning the filesystem on every run, which makes `run`, `info`, and trust-info operations meaningfully faster on systems with many recipe repos.

AutoPkg builds the map automatically the first time it's needed, or whenever the file is missing or invalid, and keeps it in sync through `repo-add`, `repo-delete`, `repo-update`, `make-override`, and `new-recipe`. The map reflects your preferences: directories passed with `-d/--search-dir` or `--override-dir` bypass it and are scanned on disk, and the current directory (`.`) is checked on disk rather than stored in the map. If a recipe isn't in the map, AutoPkg falls back to scanning the directories on disk.

If you change the `Identifier` of an existing override (common when copying an override for [[multiple architectures|Recipe-Overrides#suggestions-for-managing-munki-override-recipes-with-non-universal-arm64-and-x86_64-architectures]]), running it by its old identifier fails with an error saying the map is stale. To force a clean rebuild at any time:

```bash
autopkg generate-recipe-map
```

This is also useful in CI pipelines that want to pay the scan cost up front rather than on the first recipe run. `generate-recipe-map` doesn't accept `-d` or `--override-dir`; it always uses your preferences.

**Redirecting or disabling the map:**

| Mechanism | Effect |
| --- | --- |
| `RECIPE_MAP_PATH` preference | Redirects the cache file to a custom path |
| `AUTOPKG_RECIPE_MAP_PATH` env var | Same, and takes precedence over the preference, but ignored when running as root |
| `DISABLE_RECIPE_MAP` preference | Bypasses the cache; falls back to legacy on-disk scanning |
| `AUTOPKG_DISABLE_RECIPE_MAP=1` env var | Same as `DISABLE_RECIPE_MAP` |

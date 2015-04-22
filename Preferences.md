#### Preferences supported by autopkg

The following preferences can be set to customize behavior of autopkg. All use the domain `com.github.autopkg`, so to set, for example, the cache directory to an alternate location:

`defaults write com.github.autopkg CACHE_DIR /path/to/cache/dir`

## Supported preferences

<table>
  <tr><th>Preference key</th><th>Type</th><th>Default</th><th>Description</th></tr>
  <tr><td>CACHE_DIR</td><td>String</td><td>~/Library/AutoPkg/Cache</td><td>Location for cached data such as downloads and unarchiving/packaging operations. Must be a volume that supports setting ownerships and permissions.</td></tr>
  <tr><td>MUNKI_REPO</td><td>String</td><td>(none)</td><td>Location where a Munki repository is mounted. `autopkg` does not handle mounting/unmounting this location for you.</td></tr>
  <tr><td>RECIPE_SEARCH_DIRS</td><td>String or array of strings</td><td>`[ '.', '~/Library/AutoPkg/Recipes', '/Library/AutoPkg/Recipes' ]`</td><td>Location(s) that are searched for recipes. If an array, they will be searched in order and the first recipe found will be used.</td></tr>
  <tr><td>RECIPE_OVERRIDE_DIRS</td><td>String or array of strings</td><td>`[ '~/Library/AutoPkg/RecipeOverrides' ]`</td><td>Same as `RECIPE_SEARCH_DIRS` but for override files.</td></tr>
<tr><td>RECIPE_REPO_DIR</td><td>String</td><td>~/Library/AutoPkg/RecipeRepos</td><td>Parent directory in which to store recipe repos added with `autopkg repo-add`.</td></tr>
<tr><td>GIT_PATH</td><td>String</td><td>(None)</td><td>Absolute path to a git binary to use for the various 'repo' subcommands using Git. This overrides the default behavior of using the first 'git' executable found in the PATH environment variable, falling back to `/usr/bin/git`.</td></tr>
</table>

This is not a complete list. Processor input variables can be set as preferences this way. However keep in mind that if recipes or recipe overrides also set the same variable that those values will be what autopkg respects. You might want to read up on [recipe overrides](https://github.com/autopkg/autopkg/wiki/Recipe-Overrides) and [input variables](https://github.com/autopkg/autopkg/wiki/Input-Variables) to gain context about the interaction of variables, recipes and overrides.
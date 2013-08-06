# Preferences
### Preferences supported by autopkg/automunkiimport tools.

The following preferences can be set to customize behavior of autopkg and automunkiimport. All use the domain `com.googlecode.autopkg`, so to set, for example, the cache directory to an alternate location:

`defaults write com.googlecode.autopkg CACHE_DIR /path/to/cache/dir`

## Supported preferences

<table>
  <tr><td>**Preference key**</td><td>**Type**</td><td>**Default**</td><td>**Description**</td></tr>
  <tr><td>CACHE_DIR</td><td>String</td><td>~/Library/AutoPkg/Cache</td><td>Location for cached data such as downloads and unarchiving/packaging operations.</td></tr>
  <tr><td>MUNKI_REPO</td><td>String</td><td>(none)</td><td>Location where a Munki repository is mounted. `automunkiimport` does not handle mounting/unmounting this location for you.</td></tr>
  <tr><td>RECIPE_SEARCH_DIRS</td><td>String or array of strings</td><td>`[ '.', '~/Library/AutoPkg/Recipes', '/Library/AutoPkg/Recipes' ]`</td><td>Location(s) that are searched for recipes. If an array, they will be searched in order and the first recipe found will be used. This is used only by `automunkiimport`.</td></tr>
  <tr><td>RECIPE_OVERRIDE_DIRS</td><td>String or array of strings</td><td>`[ '~/Library/AutoPkg/RecipeOverrides' ]`</td><td>Same as `RECIPE_SEARCH_DIRS` but for override files.</td></tr>
</table>
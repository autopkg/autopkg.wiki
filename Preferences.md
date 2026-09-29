#### Preferences Supported By AutoPkg

The following preferences can be set to customize behavior of AutoPkg. All use the domain `com.github.autopkg`, so to set, for example, the cache directory to an alternate location:

```bash
defaults write com.github.autopkg CACHE_DIR /path/to/cache/dir
```

On Windows and Linux there is no preference domain; AutoPkg reads a `config.plist` or `config.json` file instead (see [[Getting Started On Windows|Getting-Started-On-Windows]] and [[Getting Started On Linux|Getting-Started-On-Linux]]).

## Supported Preferences

| Preference key | Type | Default | Description |
| --- | --- | --- | --- |
| `CACHE_DIR` | String | `~/Library/AutoPkg/Cache` | Location for cached data such as downloads and unarchiving/packaging operations. Must be a volume that supports setting ownerships and permissions. As of AutoPkg 3.0, `~` and relative paths are expanded to an absolute path. |
| `MUNKI_REPO` | String | (none) | Location where a Munki repository is mounted. `autopkg` does not handle mounting/unmounting this location for you. |
| `RECIPE_SEARCH_DIRS` | String or array of strings | `[ '.', '~/Library/AutoPkg/Recipes', '/Library/AutoPkg/Recipes' ]` | Location(s) that are searched for recipes. If an array, they will be searched in order and the first recipe found will be used. |
| `RECIPE_OVERRIDE_DIRS` | String or array of strings | `[ '~/Library/AutoPkg/RecipeOverrides' ]` | Same as `RECIPE_SEARCH_DIRS` but for override files. |
| `RECIPE_REPO_DIR` | String | `~/Library/AutoPkg/RecipeRepos` | Parent directory in which to store recipe repos added with `autopkg repo-add`. |
| `GIT_PATH` | String | (None) | Absolute path to a git binary to use for the various 'repo' subcommands using Git. This overrides the default behavior of using the first 'git' executable found in the PATH environment variable, falling back to `/usr/bin/git`. |
| `GITHUB_TOKEN` | String | (None) | GitHub personal access token (actual token, not a path to a file) for making GitHub requests without the usual rate limitation. [Learn more](https://github.com/autopkg/autopkg/wiki/FAQ#how-do-i-provide-a-github-personal-access-token-to-autopkg). |
| `GITHUB_TOKEN_PATH` | String | `~/.autopkg_gh_token` | Path to a file containing a GitHub personal access token, used by the [[GitHubReleasesInfoProvider|Processor-GitHubReleasesInfoProvider]] processor. `GITHUB_TOKEN` takes precedence if set. Other GitHub requests, such as `autopkg search`, always read `~/.autopkg_gh_token`. [Learn more](https://github.com/autopkg/autopkg/wiki/FAQ#how-do-i-provide-a-github-personal-access-token-to-autopkg). |
| `FAIL_RECIPES_WITHOUT_TRUST_INFO` | Boolean | (None) | Determines whether recipes without trust information are prevented from running (`true`) or whether the recipe runs with a warning (`false` or not set). [Learn more](https://github.com/autopkg/autopkg/wiki/AutoPkg-and-recipe-parent-trust-info). |
| `RECIPE_MAP_PATH` | String | `~/Library/AutoPkg/recipe_map.json` | Path to the recipe map cache file. Set this to redirect the cache to a writable location (e.g. in CI environments that don't use `~/Library/AutoPkg`). The environment variable `AUTOPKG_RECIPE_MAP_PATH` serves the same purpose and takes precedence, but is ignored when AutoPkg runs as root. See [[Recipe Search Order|Recipe-Search-Order#recipe-map-cache]]. |
| `DISABLE_RECIPE_MAP` | Boolean | (None) | Set to `true` to bypass the recipe map cache entirely and fall back to the legacy on-disk recipe scanner. Useful for troubleshooting map issues. Setting the environment variable `AUTOPKG_DISABLE_RECIPE_MAP` to any non-empty value (e.g. `1`) has the same effect. |
| `RECIPE_OVERRIDE_FORMAT` | String | (None) | Default output format for `autopkg make-override`. Set to `yaml` to produce YAML overrides by default, or `plist` to produce plist overrides. Equivalent to passing `--format` on every `make-override` invocation. |

This is not a complete list. Processor input variables can be set as preferences this way. However, keep in mind that if recipes or recipe overrides also set the same variable, those values will be what AutoPkg respects. You might want to read up on [recipe overrides](https://github.com/autopkg/autopkg/wiki/Recipe-Overrides) and [input variables](https://github.com/autopkg/autopkg/wiki/Input-Variables) to gain context about the interaction of variables, recipes and overrides.

# Using External Preferences Files

As of [AutoPkg 1.2](https://github.com/autopkg/autopkg/releases/tag/v1.2), it's possible to use an external Plist or JSON file for passing in preferences to AutoPkg, using the `--prefs` argument to each verb.

The external file must be a simple plist or JSON dictionary containing key/value pairs. They are treated identically to the macOS preference keys. AutoPkg will treat malformed preferences the same way it already does, which is to say that you may experience very unexpected results. AutoPkg expects this file to be writable, just like the macOS preferences. Operations that change the preferences, such as `autopkg repo-add` or `autopkg repo-delete` will attempt to write changes to this file, and failing to do so may result in unexpected behavior.

On macOS, keys in the file are layered on top of any existing `com.github.autopkg` preferences rather than replacing them, and when AutoPkg writes the file it writes the combined set. To use only the file, remove the macOS preferences first, as shown below.

You may also pass in arbitrary keys just as if you had used `defaults write`, but they'll be ignored unless you have something that consumes them.

This does not replace or extend the behavior of overrides or passing in input variables using `-k`. It is only intended to allow AutoPkg to consume its preferences from a source other than the macOS preferences system.

## Converting Existing Preferences Into an External File

The easiest way to test this is to simply copy your existing AutoPkg preferences plist somewhere else:

```bash
cp ~/Library/Preferences/com.github.autopkg.plist ~/autopkg_prefs.plist
defaults delete com.github.autopkg
autopkg repo-list --prefs ~/autopkg_prefs.plist
```

You may also use JSON to pass in the same data, if that format is easier to set up in your automation environment.

### Every time I run a .munki recipe it keeps importing the item into my repo. Why?

AutoPkg doesn't automatically rebuild your Munki catalogs for you, so the new items copied to the repo don't actually exist in any catalogs.

There is however, a special recipe, `MakeCatalogs.munki`, that's part of the [autopkg/recipes](https://github.com/autopkg/recipes) repo. It must be run as part of the _same AutoPkg run_ as other Munki recipes, for example:

`autopkg run GoogleChrome.munki MakeCatalogs.munki`

If it detects that any new items were imported into the Munki repo during this run, it rebuilds catalogs. If no new items were imported, it does not.

### Every time I run a .pkg recipe it keeps building the same package. Why?

AutoPkg doesn't currently have an mechanism to determine in an idempotent way that a built package is identical to one that may already exist in the cache. While a newly-built package version may match that of a cached version, its contents may not, especially if you have just updated a modified recipe or are testing your own.

If the repeated package builds are troublesome or annoying, consider implementing [a mechanism](More-resources) that will only trigger a full run if a new item was first downloaded.
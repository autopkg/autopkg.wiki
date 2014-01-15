### Every time I run a Munki recipe it keeps importing the item into my repo. Why?

AutoPkg doesn't automatically rebuild your Munki catalogs for you, so the new items copied to the repo don't actually exist in any catalogs.

There is however, a special recipe, `MakeCatalogs.munki`, that's part of the [autopkg/recipes](https://github.com/autopkg/recipes) repo. It must be run as part of the _same AutoPkg run_ as other Munki recipes, for example:

`autopkg run GoogleChrome.munki MakeCatalogs.munki`

If it detects that any new items were imported into the Munki repo during this run, it rebuilds catalogs. If no new items were imported, it does not.
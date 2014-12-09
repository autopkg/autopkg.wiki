Pre and post processor option are advanced options allowing you to customize recipes without by adding processor at the beginning and the end of each recipes.

This can allow you to change a recipe behavior without any overwrite.

For example, you can edit the current recipe with a preprocessor specially crafted to change a non editable variable. That what is done by the new processor MunkiSetDefaultCatalog. If you add it as a pre processor, it will look at your recipe before the run and try to update the catalog key of pkginfo.

```
autopkg run --pre MunkiSetDefaultCatalog  AdobeFlashPlayer.munki
```

By starting this command, autopkg will run MunkiSetDefaultCatalog as the first processor of AdobeFlashPlayer.munki. The pre processor here will look at the com.googlecode.munki.munkiimport/default_catalog key of the current user and use it to edit the current catalogs target set in AdobeFlashPlayer.munki (testing).

This allow you to update the recipe who can't be customized via variable and without overwriting.

This pre and post processor can be used for many other things like pre and post virus analysis or what ever you want.
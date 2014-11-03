This feature allow the system administrator to add custom processor and the beginning or the end of each recipes in a run.

The pre processor can be used to fix recipes without having to subclass them. In this way, you are still linked to the official recipe without any local overwrite, but you still have a chance to update some settings, like munki catalog name for example.

For this purpose, a new processor is added to the standard catalog: MunkiSetDefaultCatalog. This processor replace the pkginfo's catalogs key by the value readed in munkiimport settings (com.googlecode.munki.munkiimport, default_catalog key).

For example, OracleJava8.munki.recipe use a non-customizable catalogue set to testing. If you want to register the package directly in production, you can overwrite the recipe or simply do:
`autopkg run --pre MunkiSetDefaultCatalog OracleJava8.munki`

The post processor option can be used is the same way to add custom processor at the end of the recipe.

The patch for this feature is available here: <https://github.com/ygini/autopkg/compare/feature/PreAndPostProcessorSupport.patch>
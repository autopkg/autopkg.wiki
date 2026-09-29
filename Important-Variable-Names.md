#### Variables That Are Important To Know About If Writing Recipes

Most AutoPkg recipes to date follow roughly this pattern:

1. Check some URL to determine what to download
1. Download it if not already cached
1. Optionally process the downloaded file
1. At some point by now, mark as being the end of the "check" phase
1. Import the result into a repository or build a package

The processors used to perform some of these tasks use several common variable names, listed below:

| Name | Description |
| --- | --- |
| `url` | The URLDownloader processor will use this for the URL to download. Any custom processor that provides a download URL should use this. |
| `download_changed` | URLDownloader sets this boolean to True if it determines that we do not have a previously-cached file of this download. The Installer and InstallFromDMG processors use it to skip installing when nothing new was downloaded. |
| `pathname` | URLDownloader sets this to the location of the downloaded file. You can refer to this for any post-processing steps in the recipe. The file name comes from the tail of the URL unless you set URLDownloader's `filename` argument, and the file is saved in `%RECIPE_CACHE_DIR%/downloads` unless you set `download_dir`. |
| `pkginfo` | This is a "base" pkginfo dict that is used by MunkiImporter and MunkiPkginfoMerger. MunkiImporter will use it to copy any keys after running makepkginfo, and MunkiPkginfoMerger will use it as a base to merge two pkginfo dicts. |
| `additional_pkginfo` | This is what will be merged on top of the contents of `pkginfo` by MunkiPkginfoMerger. MunkiInstallsItemsCreator and SparkleUpdateInfoProvider will set this, for example, as will some other application-specific processors to provide additional pkginfo keys such as `installs`, `minimum_os_version`, etc. Note that MunkiPkginfoMerger is the only core processor that performs something useful with this as input. |

#### Variables Set by AutoPkg

AutoPkg sets these for every recipe run, so you can use them in processor arguments:

| Name | Description |
| --- | --- |
| `RECIPE_CACHE_DIR` | The recipe's own cache folder, named after its `Identifier` inside `CACHE_DIR`. Not available in the `Input` section (see [[Variables]]). |
| `CACHE_DIR` | AutoPkg's cache folder (default `~/Library/AutoPkg/Cache`), always expanded to an absolute path. |
| `RECIPE_DIR`, `RECIPE_PATH` | The folder containing the recipe being run, and the path to the recipe file itself. |
| `PARENT_RECIPES` | Paths of the recipe's parent recipes. |
| `AUTOPKG_VERSION` | The running AutoPkg version. |
| `GITHUB_TOKEN` | Your GitHub token, if one is set in the `GITHUB_TOKEN` preference or `~/.autopkg_gh_token`. As of AutoPkg 3.0.0 this is available for substitution from either source, and it is left out of the recipe input saved to receipts and `autopkg_results.plist`. |

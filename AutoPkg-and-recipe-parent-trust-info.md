### TL;DR

* You are expected to verify and trust the recipes you run.
* Make overrides for _every_ recipe you run.
* Trust information is stored in the override upon creation, establishing that you trust that version of the recipe.
* When a recipe (or a custom processor or PkgCreator script used by the recipe) changes, the override fails trust verification and you need to re-establish trust by auditing the changes.
* Once you have confirmed that you trust the updated recipe, run `autopkg update-trust-info override_name` to update the trust info in the override.
* Best practice is to enable strict trust verification (e.g., `defaults write com.github.autopkg FAIL_RECIPES_WITHOUT_TRUST_INFO -bool YES`) so that recipes without trust info also fail, rather than running with a warning.

### Introduction

AutoPkg encourages the use of recipes created and shared by others. You can leverage the hard work done by other admins without having to re-invent the wheel yourself. You can add "repos" of other people's recipes using the `autopkg repo-add` command.

But there is an element of risk in using other people's recipes — a bad actor could create a malicious recipe, or a well-meaning admin could introduce an error into a recipe that causes unexpected issues.

You should audit any third-party recipes you use, especially if you do not know the recipe creator/maintainer. This means becoming familiar enough with AutoPkg recipes to be able to read and understand them. The `audit` verb can assist with this, as any text you see displayed (when running it with a recipe path) is at least cause for researching why the recipe is constructed that way, and either following up with the vendor or the recipe maintainer, if appropriate. Contents of a recipe that are flagged by `audit` are ones that:

* Are missing a CodeSignatureVerifier step
* Use non-HTTPS URLs for downloads
* Supply their own or leverage [shared](https://github.com/autopkg/autopkg/wiki/Processor-Locations#shared-recipe-processors) processors and therefore would run code not provided by AutoPkg itself
* Use processors that may potentially be modifying the original software downloaded from the vendor
    * Processors which move, copy, modify/edit, delete, or symlink the contents fall under this definition, and their paths are included in the output
* Contain path-sensitive values that deserve closer inspection
* Have `Input` keys that look like hard-coded credentials (such as passwords, tokens, or API keys)
* Use weak checksum algorithms (`md5` or `sha1`) for Chocolatey installers

Vendors are known to make changes to their software format, its packaging, and download sites for distribution over time. Any of these can cause recipes to require updates to keep in sync. AutoPkg is designed to make it easy to "pull" updated shared recipes using the `autopkg repo-update` command. Some admins run `autopkg repo-update all` to easily update all of the recipes they may have added, which could be risky.

A bad actor could initially share an innocuous recipe that behaves exactly as expected, and then later update the recipe to do something malicious, hoping you won't notice the changes. Ideally, AutoPkg admins should re-audit any changed recipes they use, but when doing `autopkg repo-update all` they may be overwhelmed by the huge number of potentially-irrelevant changes to sift through.

### Auditing recipes

Run `autopkg audit Foo.pkg` (or `autopkg audit -l recipe_list.txt`) to review a recipe before you create an override for it. Each finding has a check name and a severity (`error`, `warning`, or `info`); `autopkg audit --list-checks` lists them.

In AutoPkg 3.0 and later, `audit` can gate a CI pipeline:

* `--fail-on warning` exits with code 1 if any finding is at or above the given severity (`info`, `warning`, or `error`), and 0 otherwise. Without `--fail-on`, the exit code doesn't reflect findings.
* `--only-check` and `--skip-check` take comma-separated check names to limit what's reported.
* `--json` or `--plist` prints machine-readable results to standard output, with log messages sent to standard error.

### Parent Trust Info

AutoPkg 1.0 introduced a new mechanism and some new tools to help with these issues. When creating a recipe override, certain information about the parent recipe(s) and the processors they use is stored in the recipe override. If a parent recipe or the non-core processors used by the parent recipes change after the override is created, running the recipe override will fail with an error. This is your cue to audit the changes for that recipe to make sure nothing unexpected has been introduced.

#### Storing Trust Info

Parent recipe trust info is stored when creating a new recipe override with `autopkg make-override some_recipe_name`. You can add or update parent recipe trust info for an existing recipe override with `autopkg update-trust-info some_recipe_name`.

#### Verifying Trust Info

If there is trust information stored for a recipe, it is automatically verified every time you run the recipe. You can also manually verify trust information with `autopkg verify-trust-info some_recipe_name`. The default output is very brief and simply indicates success or failure to verify. Add one or more `-v` flags to the command to get additional detail about why verification fails. If you wish to verify a list of recipes that you have stored in a text file (e.g., [AutoPkgr](https://github.com/lindegroup/autopkgr) users), use the `--recipe-list` option with the path to the text file.

#### Making trust verification more strict

By default, if a recipe override does not have any trust info stored (or you attempt to run a shared recipe without an override), it will run after printing a brief warning.

```bash
autopkg run MakeCatalogs.munki
Processing MakeCatalogs.munki...
WARNING: MakeCatalogs.munki is missing trust info and FAIL_RECIPES_WITHOUT_TRUST_INFO is not set. Proceeding...
```

You can make AutoPkg refuse to run recipes that do not have any trust info by setting FAIL_RECIPES_WITHOUT_TRUST_INFO. You can do that in AutoPkg's preferences:

```bash
defaults write com.github.autopkg FAIL_RECIPES_WITHOUT_TRUST_INFO -bool YES
```

or at the command-line using the `-k`flag:

```bash
autopkg run OracleJava10.munki -k FAIL_RECIPES_WITHOUT_TRUST_INFO=yes
```

This is considered best practice. Note that an override that _does_ have trust info always fails when its parent recipes, processors, or scripts have changed, whether or not this setting is enabled.

Note: Values passed with `-k` are strings, and any non-empty value (including `no`) turns this setting on, so you cannot turn it off with `-k FAIL_RECIPES_WITHOUT_TRUST_INFO=no`. If you wish to turn off strict trust verification for a short while (e.g., while testing new or changed recipes), you may either disable the appropriate AutoPkg preference for the duration required:

```bash
defaults write com.github.autopkg FAIL_RECIPES_WITHOUT_TRUST_INFO -bool NO
```

or use the `--ignore-parent-trust-verification-errors` option from the command line on each run:

```bash
autopkg run --ignore-parent-trust-verification-errors Foo.download
```

### Workflow At a Glance

Here's an example 'big picture' expected workflow:

1. Admin adds a new recipe repo to be able to fetch a product named Foo, specifically to produce a package, which we'll refer to as Foo.pkg.recipe. They examine (e.g. with the `audit` verb mentioned in the [Introduction section](https://github.com/autopkg/autopkg/wiki/AutoPkg-and-recipe-parent-trust-info#introduction) above) and test the recipe to confirm it behaves as expected
1. Admin creates an override for the recipe with `autopkg make-override Foo.pkg` (`.recipe` is optional with many AutoPkg verbs). This indicates that, since the admin trusts the results of running the recipe currently, they want to 'fingerprint'/produce a hash of the recipe and any parent recipes used as part of Foo.pkg.recipe (if any), and any custom processors used. (They may also optionally take this opportunity to override values (also referred to as variables) in the INPUT dictionary section of the recipe by customizing them in the override)
1. AutoPkg automatically uses the override on subsequent Foo.pkg recipe runs (either individually, or as part of a recipe list)
1. The admin periodically checks or otherwise later learns of an update having been committed/pushed to GitHub by the maintainer, and runs `autopkg repo-update foorepo-recipes` to retrieve the change, which will update their local copy
1. On the next run of Foo.pkg.recipe, it would be stopped with an error because the parent recipe (or any associated changed custom processor) no longer matches the stored fingerprint(s) in the override
1. The admin can then use `autopkg verify-trust-info -vv Foo.pkg` to get additional detail. They are encouraged to use this information to inspect the changes, perhaps looking at the git commit message and asking for help with interpreting what the changes mean (if desired) in the [#autopkg channel](https://macadmins.slack.com/archives/C056155B4) in MacAdmins Slack
1. The admin can then confirm that the new recipe still meets their needs, and would therefore update the stored trust information for the recipe with `autopkg update-trust-info Foo.pkg`

### PkgCreator scripts directories (AutoPkg 3.0.0+)

As of AutoPkg 3.0.0, files inside a PkgCreator `scripts` directory referenced by a recipe are hashed and included in recipe override trust information, under a `scripts` key in `ParentRecipeTrustInfo`. Changes to preinstall/postinstall scripts or any other files in that directory will now trigger trust verification failures, just like changes to the recipe itself.

Only git-tracked files are hashed when the scripts directory is inside a git repo, so untracked files like `.DS_Store` do not cause spurious trust failures.

> [!WARNING]
> If you use overrides of recipes that reference a PkgCreator `scripts` directory, run `autopkg update-trust-info <override>` to add script trust info. In AutoPkg 3.0.0, missing script trust info produces a warning and the recipe still runs. Starting in AutoPkg 3.1.0, missing script trust info will be a trust verification error.

### Limitations

The following items are not checked by this trust verification process:

* Any changes to the AutoPkg code, including the core processors (technically, anything stored in `/Library/AutoPkg` is trusted),
* Any processor run as a preprocessor or postprocessor,
* Any processor added to an override Process dictionary (normally, an override does not have a Process dict, but it is still allowed),
* Any Python shared library loaded by a processor in a recipe run (this could be a custom library written by a processor author, as is common with tools that integrate AutoPkg into an MDM product).

### Summary

Parent trust info provides a mechanism by which the AutoPkg admin can be alerted to changes in the shared recipes they use. AutoPkg will alert the admin upon any changes to the parent recipes, custom processors, and/or PkgCreator scripts used by the recipe.

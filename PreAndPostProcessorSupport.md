The preprocessor and postprocessor options (`--pre/--preprocessor` and `--post/--postprocessor`) are advanced options for `autopkg run` allowing you to customize recipe runs without manually adding processor steps to recipe files. Instead, processors are dynamically added to the beginning (`--pre`) or end (`--post`) of each recipe in the run list. This allows you to modify the behavior of a recipe ad-hoc, without duplicating entire recipes or heavily customizing overrides with additional `Process` steps.

These options take the name of a processor and can be specified multiple times to prepend or append processor steps in the order that the options are given. The name is resolved the same way as a `Processor` value in the recipe itself (see [[Processor Locations|Processor-Locations]]), so a core processor can be given by name, while a third-party shared processor needs the `RECIPE_ID/Processor` form, e.g. `--post io.github.hjuutilainen.VirusTotalAnalyzer/VirusTotalAnalyzer`, and the repo containing it must be added.

There is no way to pass additional arguments to processors run in this context. If such a processor expects some input variable to be defined, it must be defined some other way, for example with `--key` options in the same command invocation, in a plist recipe list, or as a preference in `com.github.autopkg`.

Processors run in this context function the same as regular processors. They have full read/write access to the environment available in `self.env`.

Pre/postprocessors can't be defined in a recipe override. They can be given as options to `autopkg run`, or listed under `preprocessors` and `postprocessors` keys in a plist recipe list passed with `-l` (see [[Running Multiple Recipes|Running-Multiple-Recipes]]). If both are used, the command-line options replace the recipe list's values rather than adding to them.

When running with `--check` (`-c`), AutoPkg drops every step after `EndOfCheckPhase`, so postprocessors don't run in check-only mode; preprocessors still do.

## Example

For example, you can run a recipe with a preprocessor specially crafted to change a variable that would not be possible to set in an override. This is what the core processor [[MunkiSetDefaultCatalog|Processor-MunkiSetDefaultCatalog]] does. Adding it as a preprocessor will attempt to modify the `catalogs` array in your recipe's `pkginfo` input variable if you have defined an alternate default catalog using `munkiimport --configure`.

```bash
autopkg run --pre MunkiSetDefaultCatalog Firefox.munki
```

Running the above command, AutoPkg will add `MunkiSetDefaultCatalog` to the start of the `Firefox.munki` recipe run.

Normally there is no way to override certain keys of a `pkginfo` input variable, as AutoPkg doesn't support dictionary or array merging of input variables in child recipes. This processor gets around this by modifying the contents of `pkginfo` at the beginning of the run, without any modifications to recipe/override files.

## Use cases

Some other possible use cases for pre/postprocessors:

* performing automated analysis of output files
* signing built packages from `.pkg` recipes
* copying recipe results to other customized locations
* sending recipe result summaries to online services using webhooks (e.g. Slack, Jira, Teams, Email)

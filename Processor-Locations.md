# Processor Locations

AutoPkg processors may be located in several places for use by recipes.

## AutoPkg Core Processors

These ship with AutoPkg and are available to every recipe. They can be listed using the `list-processors` verb:

```bash
➜ autopkg list-processors

AppDmgVersioner
AppPkgCreator
ChocolateyPackager
CodeSignatureVerifier
Copier
...
```

In discussion, people commonly refer to these as the "core processors."

## Recipe Processors

Anyone may write their own processor code and place it in a `ProcessorName.py` file, where `ProcessorName` is the name of the processor class, in a directory alongside one or more recipes. Recipes can refer to this processor in a Process step's `Processor` key just as they do with core processors. AutoPkg looks for `ProcessorName.py` in the directory of the recipe being run and in the directories of its parent recipes, so a child recipe in another repo can use its parent's processor by name. Any processors loaded here will take precedence over core processors.

Both core and recipe processors are defined in a recipe's Process item simply by name:

```xml
<key>Process</key>
<array>
    <dict>
        <key>Processor</key>
        <string>MunkiImporter</string>
    </dict>
</array>
```

In discussion, people commonly call these "custom processors."

## Shared Recipe Processors

As of AutoPkg 0.4.0, it is possible to refer to a recipe processor from any other recipe, as long as that recipe is also in the search path. This is done by defining the processor in a way that includes the recipe identifier that will be used to "find" the processor:

```xml
<key>Process</key>
<array>
    <dict>
        <key>Processor</key>
        <string>com.github.user.SpecialMunkiImporter/SpecialMunkiImporter</string>
    </dict>
</array>
```

As long as a recipe with the identifier `com.github.user.SpecialMunkiImporter` exists in the search path for an `autopkg run`, the `SpecialMunkiImporter` processor will be found and loaded from that recipe's directory.

As of AutoPkg 3.0, a reference in this `RECIPE_ID/Processor` form always loads the processor from the recipe it names. If that recipe, or the `Processor.py` file next to it, can't be found in the [[recipe search directories|Recipe-Search-Order]], the recipe fails with an "Unknown processor" error; AutoPkg does not fall back to a core or previously loaded processor with the same name. Symlinks that point outside the search directories are ignored when locating the recipe. The usual fix for an "Unknown processor" error is to add the repo that contains the processor with `autopkg repo-add`. Recipe authors can help with this by adding a `SharedProcessorRepoURL` key (the URL of the repo that contains the processor) to the Process step alongside `Processor`; AutoPkg includes that URL in the error message.

This functionality makes it possible for an author to write a general-purpose processor that can be used by other recipe authors, without them needing to maintain their own copy of the processor along with all their recipes.

It may be desirable for such a processor to have a "stub" recipe written alongside it, so that this can be used as a generic namespace with which to find the recipe. A "stub" recipe is not required, however -- you can use the identifier of any recipe that is in the same directory as the processor you wish to use.

See the [SampleSharedProcessor](https://github.com/autopkg/recipes/tree/master/SampleSharedProcessor) for an example of such a processor and stub recipe. Some noteworthy processors outside of the ones provided with the core autopkg tools are listed in [Noteworthy Processors](https://github.com/autopkg/autopkg/wiki/Noteworthy-Processors).

In discussion, such general-purpose custom processors are commonly referred to as "shared processors."

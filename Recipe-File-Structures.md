# Recipe file structures
### The file structure of recipes.

A recipe can be a simple plist, but it can also be a folder, similar to bundles in OS X, a logical unit that can contain multiple variants of the recipe, custom processors, or additional required resources.

Going through each search directory in order, `automunkiimport` will try several different file patterns starting from the root of the directory, and return the first one it finds.

1. `NAME.plist`
1. `NAME/NAME.plist`
1. `NAME/_KIND.plist`
1. `NAME/_default.plist`
1. `**/NAME.plist` (where `**` is equivalent to basic shell globbing, returning any directory at this level in the tree)


With this set of rules, you could mix different recipes that serve particular uses. Here's an example for each of the patterns above:

1. `GoogleChrome.plist`  –  a simple standalone recipe
1. `Firefox/Firefox.plist`  –  a Firefox recipe in its own folder, possibly with additional resources
1. `AdobeAIR/_munki.plist`  –  a Munki recipe for Adobe AIR, which builds a package and also imports it into Munki
1. `AdobeAIR/_default.plist`  –  the above recipe without the Munki-specific parts
1. `AdobeAcrobatPro/AdobeAcrobatProXUpdate.plist`  –  an Acrobat Pro recipe that makes use of a processor (also located in this directory) that can parse Adobe's ARM update feed, which can be shared by multiple recipes for Acrobat
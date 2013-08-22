#### Quickstart instructions for the AutoPkg preview release

AutoPkg is a system for automatically preparing software for distribution to
managed clients. Recipes allow you to specify a series of simple actions which
combined together can perform complex tasks, similar to Automator workflows or
Unix pipes.

### Installation

To install AutoPkg, unpack the distribution, cd into its root and run

`sudo ./Scripts/install.sh`

This will set up a packaging server and a launchd job so regular users can create packages.


### Configuration

Set MUNKI_REPO in ~/Library/Preferences/com.googlecode.autopkg.plist if you want recipes to populate your munki repository. 

`defaults write com.github.autopkg.plist MUNKI_REPO /path/to/your/munki/repo`


### Usage

`/Library/AutoPkg/autopkg run [/path/to/recipe.plist|recipe_name]`

### Getting Recipes

No recipes are included with the base autopkg tools.

There are many useful recipes at (http://github.com/autopkg/recipes).

You can grab a copy of these recipes to use like so:

`/Library/AutoPkg/autopkg repo-add http://github.com/autopkg/recipes.git`

Consider reading the [Getting Started](wiki/Getting-Started) page next!
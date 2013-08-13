### Quickstart instructions for the AutoPkg preview release

AutoPkg is a system for automatically preparing software for distribution to
managed clients. Recipes allow you to specify a series of simple actions which
combined together can perform complex tasks, similar to Automator workflows or
Unix pipes.

# Installation

To install AutoPkg, unpack the distribution, cd into its root and run

`sudo ./Scripts/install.sh`

This will set up a packaging server and a launchd job so regular users can create packages.


# Configuration

Set MUNKI_REPO in ~/Library/Preferences/com.googlecode.autopkg.plist if you want recipes to populate your munki repository. 

`defaults write com.github.autopkg.plist MUNKI_REPO /path/to/your/munki/repo`


# Usage

`/Library/AutoPkg/autopkg /path/to/recipe.plist`
`/Library/AutoPkg/automunkiimport [/path/to/recipe.plist|recipe_name]`

# Getting Recipes

No recipes are included with the base autopkg tools.

There are many useful recipes at (http://github.com/autopkg/recipes).

Current recommendation (using Git):

    mkdir ~/Library/AutoPkg
    cd ~/Library/AutoPkg
    git clone http://github.com/autopkg/recipes Recipes

This clones the recipes repo into ~/Library/AutoPkg/Recipes, where automunkiimport will find them automatically.

If you don't want to use Git, download the zip file at (https://github.com/autopkg/recipes/archive/master.zip) expand it, and move or copy the contents into ~/Library/AutoPkg/Recipes.
### A brief "getting started" tutorial.

**Note:** This tutorial and much of this wiki's documentation makes use of the `automunkiimport` command-line tool rather than another tool, simply `autopkg`. Both tools rely on the same core engine, but `automunkiimport` has several more powerful options and features, some of which are designed for working with a Munki repository.

This short tutorial assumes you have a working Munki repo configured that you can mount from your admin machine. Munki isn't strictly required to use !AutoPkg - for example, it can simply build packages - but Munki is so far the only supported system that can be "imported into."

## Installation and configuration

Ensure you have Git installed on your system. One way to do this is to install the Xcode Command Line tools. Another way is using the [official Git installer package](http://git-scm.com/download/mac).

Now, git clone the repo (or one of its clones):

`git clone https://github.com/autopkg/autopkg`

Let's also clone a set of recipes into the default recipes directory:

    mkdir -p ~/Library/AutoPkg/Recipes
    git clone https://github.com/autopkg/recipes ~/Library/AutoPkg/Recipes

*note:* There will soon be a simplified method for adding additional recipes and managing their search order, but this will suffice for this guide.

If we're using Munki, we must also define the `MUNKI_REPO` preference as the path where the Munki repository is mounted:

`defaults write com.github.autopkg MUNKI_REPO /path/to/munki_repo`

## First run

**Note:** The directory structure of the recipes is currently in flux. [[Recipe File Structures|here]].

Change to the newly-cloned project directory:

`cd autopkg`

In the first example we'll run `automunkiimport` with a full path to a recipe plist. Note the `-v` verbosity flag, which will print out some useful progress information:

    Code/automunkiimport -v ~/Library/AutoPkg/Recipes/GoogleChrome/GoogleChrome.plist
    
    Processing /Users/timothy/Library/AutoPkg/Recipes/GoogleChrome/GoogleChrome.plist...
    URLDownloader
    URLDownloader: Storing new Last-Modified header: Tue, 21 May 2013 16:00:00 GMT
    URLDownloader: Storing new ETag header: "38699"
    URLDownloader: Downloaded /Users/timothy/Library/AutoPkg/Cache/com.github.autopkg.munki.google-chrome/downloads/GoogleChrome.dmg
    EndOfCheckPhase
    MunkiImporter
    MunkiImporter: Copied pkginfo to /Users/timothy/Sites/pkgsinfo/apps/GoogleChrome-27.0.1453.93.plist
    MunkiImporter: Copied pkg to /Users/timothy/Sites/pkgs/apps/GoogleChrome-27.0.1453.93__1.dmg
    
    The following new items were downloaded:
        /Users/timothy/Library/AutoPkg/Cache/com.github.autopkg.munki.google-chrome/downloads/GoogleChrome.dmg
    
    The following new items were imported:
        Name                     Version          Catalogs                         Pkginfo Path
        ----                     -------          --------                         ------------
        GoogleChrome             27.0.1453.93     ['testing']                      apps/GoogleChrome-27.0.1453.93.plist
    
    
    Munki catalogs rebuilt!

Each line of status above is prefixed with a "processor", which are a list of tasks to perform in the recipe. The Google Chrome recipe is a short and simple one:

1. `URLDownloader` downloads a file at a given URL, and also records available header information given by the web server.
1. `EndOfCheckPhase` is used only to mark the place in the recipe that constitutes a "check" without doing any further processing. This is used when the `--check` option is given to `automunkiimport`.
1. `MunkiImporter` is used to run Munki's `makepkginfo` utility to generate a pkginfo file and copy it to the server.

The verbosity level can be increased to expose more internal data.

## Repeated runs and idempotence

Now, run the same command again:

    Code/automunkiimport -v ~/Library/AutoPkg/Recipes/GoogleChrome/GoogleChrome.plist
    
    Processing /Users/timothy/Library/AutoPkg/Recipes/GoogleChrome/GoogleChrome.plist...
    URLDownloader
    URLDownloader: Item at URL is unchanged.
    URLDownloader: Using existing /Users/timothy/Library/AutoPkg/Cache/com.github.autopkg.munki.google-chrome/downloads/GoogleChrome.dmg
    EndOfCheckPhase
    MunkiImporter
    MunkiImporter: Item GoogleChrome.dmg already exists in the munki repo as pkgs/apps/GoogleChrome-27.0.1453.93__1.dmg.
    
    No changes found.

Both the `URLDownloader` and `MunkiImporter` processors contain internal logic to be able to determine whether their task has already been completed, and that they don't need to re-download or re-import the items. To verify that this is the case, try the following:

1. Delete the newly-imported !GoogleChrome pkginfo plist (and if you'd like, the dmg), run makecatalogs, and re-run the above command. It should verify that cached item is unchanged, but that it is missing from the Munki repo, and import it.
1. Delete the cached item found in the `~/Library/AutoPkg/Cache` directory, and re-run the command. It should re-cache the file, and as long as the version in the Munki repo maches, it should not re-import.
1. Repeat 2., but give the `--check` option to `automunkiimport`. This will cause it to re-cache the file and report the download, but not proceed past the `EndOfCheckPhase` processor.

**Note:** The `MunkiImporter` processor also supports an input variable called `force_munkiimport`, that forces an import if it's set (to anything). This might be useful in testing modifications to recipes. This can be set temporarily using the `-k/--key` option, as in the example below. For info on this override method [here](Overrides#Command-line:_the_-k/--key_option).

`automunkiimport -k force_munkiimport=yes Recipe`
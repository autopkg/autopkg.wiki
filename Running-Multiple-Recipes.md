#### Options for running multiple recipes with autopkg

`autopkg` has a couple mechanisms for running multiple recipes in a single command invocation.

Multiple recipe names can be given as separate arguments:

`autopkg run Firefox.munki TextWrangler.munki VLC.munki`

And it can also take a `--recipe-list` option (or simply `-l`) pointing to a plain text file, with one recipe name per line. Lines in the text file beginning with a `#` will be treated as comments and ignored.

`autopkg run --recipe-list /path/to/recipe_list.txt`

In both cases, all downloads and imports will be performed in one operation and the summary will include all recipes:

    autopkg run Firefox.munki TextWrangler.munki VLC.munki
    Processing Firefox.munki...
    Processing TextWrangler.munki...
    Processing VLC.munki...

    
    The following new items were downloaded:
        /Users/timothy/Library/AutoPkg/Cache/com.googlecode.autopkg.munki.firefox/downloads/Firefox_ESR_EN.dmg
        /Users/timothy/Library/AutoPkg/Cache/com.googlecode.autopkg.munki.textwrangler/downloads/TextWrangler_4.5.1.dmg
        /Users/timothy/Library/AutoPkg/Cache/com.googlecode.autopkg.munki.VLC/downloads/vlc-2.0.6.dmg
    
    The following new items were imported:
        Name                     Version          Catalogs                         Pkginfo Path
        ----                     -------          --------                         ------------
        Firefox_ESR_EN           21.0             ['testing']                      apps/firefox/Firefox_ESR_EN-21.0.plist
        TextWrangler             4.5.1            ['testing']                      apps/TextWrangler/TextWrangler-4.5.1.plist
        VLC                      2.0.6            ['testing']                      apps/VLC/VLC-2.0.6.plist

You can also use the `list-recipes` verb to output a list of all recipes that were found:

`autopkg list-recipes > /path/to/list_of_all_recipes.txt`
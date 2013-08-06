# Recipe Overrides
### Overrides and how they work.

## Introduction

Overrides are how you configure certain exposed "Input variables" for a recipe, where you can customize the configuration for your environment. The goal is that when a recipe is updated later by its maintainer(s), you can update your own copy with these changes without overwriting your local changes. You can think of them somewhat like the ".local" config file pattern found throughout UNIX programs that are configured via text files.

For example, if the recipe is Firefox, perhaps you want to fetch a different language version. If the recipe is designed for use with Munki, you will likely want to specify a specific location in your repo's file hierachy, or modify certain pkginfo keys.

## Getting info

Run `automunkiimport --info [name](recipe)` to print out some useful info about the recipe:

    automunkiimport --info "Firefox"
    
    Description:         Downloads Firefox disk image and imports into Munki.
                         This variation downloads the en_US localization of the Release Channel ("latest") version. You can customize this
                         in a RecipeOverride.
                         
                         RELEASE corresponds to directories here: 
                         http://download-origin.cdn.mozilla.net/pub/mozilla.org/firefox/releases/
                         Some useful values are: 'latest', 'latest-10.0esr', 'latest-esr', 'latest-3.6',
                         'latest-beta'
                         
                         LOCALE corresponds to directories at 
                         http://download-origin.cdn.mozilla.net/pub/mozilla.org/firefox/releases/$FIREFOX_BUILD/mac/
                         Examples include 'en-US', 'de', 'ja-JP-mac', 'sv-SE', and 'zh-TW'
                         
                         No idea if all Firefox builds are available in all the same localizations, so
                         you may need to verify that any particular combination of RELEASE and LOCALE
                         is offered.
    Munki import recipe: True
    Has check phase:     True
    Builds package:      False
    Recipe file path:    /Users/tsutton/git/macautopkg/Recipes/Munki/Firefox/Firefox.plist
    Input values: 
        'FIREFOX_BUILD': 'latest',
        'IDENTIFIER': 'com.googlecode.autopkg.munki.firefox',
        'LOCALE': 'en_US',
        'MUNKI_REPO_SUBDIR': 'apps/Firefox',
        'NAME': 'Firefox',
        'RELEASE': 'latest',
        'pkginfo': {   'catalogs': ['testing'],
                       'description': 'Mozilla Firefox is a free and open source web browser.',
                       'display_name': 'Mozilla Firefox',
                       'name': '%NAME%',
                       'unattended_install': True}

Besides info about what the recipe knows how to do, we get a list of its Input values, in this case `FIREFOX_BUILD`, `RELEASE`, etc.

## Command-line: the -k/--key option

We can override these (multiple times) at the command line using the `--key` option:

    automunkiimport \
      --key MUNKI_REPO_SUBDIR=some/custom/location \
      --key RELEASE=latest-10.0esr \
      Firefox


## Override file

More likely you'd want to store your local changes in a file so that you only need to specify the recipe, and it will automatically use your set of defined Input variables. Use the `--make-override` to generate a template override file, which will be saved to the currently-configured override search location:

    automunkiimport --make-override Firefox
    
    Override file saved to /Users/tsutton/Library/AutoPkg/RecipeOverrides/Firefox.plist.

Let's examine its contents:

    <?xml version="1.0" encoding="UTF-8"?>
    <!DOCTYPE plist PUBLIC "-//Apple//DTD PLIST 1.0//EN" "http://www.apple.com/DTDs/PropertyList-1.0.dtd">
    <plist version="1.0">
    <dict>
    	<key>Input</key>
    	<dict>
    		<key>IDENTIFIER</key>
    		<string>com.googlecode.autopkg.munki.firefox-rc-en_US</string>
    		<key>LOCALE</key>
    		<string>en_US</string>
    		<key>MUNKI_REPO_SUBDIR</key>
    		<string>apps/firefox</string>
    		<key>NAME</key>
    		<string>Firefox</string>
    		<key>RELEASE</key>
    		<string>latest</string>
    		<key>pkginfo</key>
    		<dict>
    			<key>catalogs</key>
    			<array>
    				<string>testing</string>
    			</array>
    			<key>description</key>
    			<string>Mozilla Firefox is a free and open source web browser.</string>
    			<key>display_name</key>
    			<string>Mozilla Firefox</string>
    			<key>name</key>
    			<string>%NAME%</string>
    			<key>unattended_install</key>
    			<true/>
    		</dict>
    	</dict>
    	<key>Recipe</key>
    	<dict>
    		<key>kind</key>
    		<string>munki</string>
    		<key>name</key>
    		<string>Firefox</string>
    	</dict>
    </dict>
    </plist>

The `Input` key is a complete copy of that of the source recipe's. You may modify these to suit your needs.

You may also wish to remove keys altogether. For example, for recipes with a stable, known download URL, this URL may be present as an Input variable so that it is easily customizable. All URLs will eventually break and need to be fixed, however, and you may wish to leave it out of your override file entirely if you expect it to be fixed quickly by the recipe maintainer.

The `Recipe` key is metadata to help `automunkiimport` locate the recipe for which this is an override. `name` causes it to search using the same [[Recipe Search Order|recipe search order rules]] used, and `kind` means it will first attempt to locate `_munki.plist` variants for recipes using the [[Recipe File Structures|bundle format]].

Note that any overrides given at the command line will always take precedence over those present in an override file.
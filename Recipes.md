### Details of the recipe format.

## Overview

A recipe is an XML plist that contains several sections describing a sequence of tasks that can be used to automate tasks involving retrieval, patching, building, packaging, and/or importing some piece of software.

### Sections

It should have three sections:

<table>
  <tr><th>Key</th><th>Type</th><th>Description</th></tr>
  <tr><td>Description</td><td>String</td><td>A helpful description of what the recipe does, and any application-specific values the admin may with to override.</td></tr>
<tr><td>Input</td><td>Array of anything</td><td>A set of variables that the admin can override without needing to directly modify any parameters or logic of the recipe itself.</td></tr>
<tr><td>Process</td><td>Array of dicts</td><td>A sequence of processors used to perform the recipe, along with their parameters.</td></tr>
</table>

### Variables

The recipe processing chain maintains an "environment" of variables and their values, which can be thought of similar to shell environment variables, and which are present for the duration of that recipe's execution. Certain variables are present before the processing starts, for example all values in the `Input` section, and application preferences read from AutoPkg's defaults domain.

Each processor has read/write access to the entire environment, and may require certain input variables to perform its task. Often it will set at least one output variable on completion, and these are saved back to the environment and made available to the next processor in the chain. A list of conventional `Input` variables is available on the [Input Variables](Input-Variables) page.

### String substitution

Any text enclosed in percent-signs (ie. `%RELEASE%`) will be substituted with the data present for that key name in the `Input` section. This is how processor-specific variables can be controlled, for example:

- a specific version number to fetch for an application's own "update feed info" provider
- certain values substituted directly into URLs (for example, an application with multiple sparkle feeds for beta and normal releases: `http://some.app/sparkle/%RELEASE%/feed.xml`

## Example: Firefox

Here's the recipe plist for the Firefox recipe:

    <?xml version="1.0" encoding="UTF-8"?>
    <!DOCTYPE plist PUBLIC "-//Apple//DTD PLIST 1.0//EN" "http://www.apple.com/DTDs/PropertyList-1.0.dtd">
    <plist version="1.0">
    <dict>
        <key>Description</key>
        <string>Downloads Firefox disk image and imports into Munki.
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
    is offered.</string>
        <key>Input</key>
        <dict>
            <key>IDENTIFIER</key>
            <string>com.googlecode.autopkg.munki.firefox-rc-en_US</string>
            <key>RELEASE</key>
            <string>latest</string>
            <key>LOCALE</key>
            <string>en_US</string>
            <key>MUNKI_REPO_SUBDIR</key>
            <string>apps/firefox</string>
            <key>NAME</key>
            <string>Firefox</string>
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
        <key>Process</key>
        <array>
            <dict>
                <key>Arguments</key>
                <dict>
                    <key>product_name</key>
                    <string>firefox</string>
                    <key>release</key>
                    <string>%RELEASE%</string>
                    <key>locale</key>
                    <string>%LOCALE%</string>
                </dict>
                <key>Processor</key>
                <string>MozillaURLProvider</string>
            </dict>
            <dict>
                <key>Arguments</key>
                <dict>
                    <key>filename</key>
                    <string>%NAME%.dmg</string>
                </dict>
                <key>Processor</key>
                <string>URLDownloader</string>
            </dict>
            <dict>
                <key>Processor</key>
                <string>EndOfCheckPhase</string>
                <key>Arguments</key>
                <dict/>
            </dict>
            <dict>
                <key>Arguments</key>
                <dict>
                    <key>pkg_path</key>
                    <string>%pathname%</string>
                    <key>repo_subdirectory</key>
                    <string>%MUNKI_REPO_SUBDIR%</string>
                </dict>
                <key>Processor</key>
                <string>MunkiImporter</string>
            </dict>
        </array>
    </dict>
    </plist>

Under `Input`, there are certain conventional variables present in all recipes, such as `IDENTIFIER`, `NAME`, `MUNKI_REPO_SUBDIR` (more on these in a separate page). Others are recipe-specific (or in this case, Mozilla-specific): `RELEASE` and `LOCALE`. The latter two correspond to the release branch and language version, respectively. The purpose of and possible values for these parameters should be described in the `Description` key for the recipe.

Let's examine the `Process` section. Each item in the array should contain two keys: `Processor`, the name of a processor, and `Arguments`, values for any arguments supported by the processor.

The list of processors available can be found in `Code/autopkglib`, each a separate file ending in `.py`, or when a processor is only useful for a specific recipe, it should instead be located in the same directory as the recipe.

There currently is no command-line option to print out supported input/output variables, but this is clearly visible in the processor's `.py` file, in the `input_variables` and `output_variables` attributes set directly after the processor's class definition. We'll look at an example below:

### MozillaURLProvider

This processor's task is to provide a URL for a Mozilla product. From the `MozillaURLPRovider.py` source file:

    class MozillaURLProvider(Processor):
        description = "Provides URL to the latest Firefox release."
        input_variables = {
            "product_name": {
                "required": True,
                "description": 
                    "Product to fetch URL for. One of 'firefox', 'thunderbird'.",
            },
            "release": {
                "required": False,
                "description": ("Which release to download. Examples: 'latest', "
                    "'latest-10.0esr', 'latest-esr', 'latest-beta'."),
            },
            "locale": {
                "required": False,
                "description": 
                        "Which localization to download, default is 'en_US'.",
            },
            "base_url": {
                "required": False,
                "description": "Default is '%s." % MOZ_BASE_URL,
            },
        }
        output_variables = {
            "url": {
                "description": "URL to the latest Mozilla product release.",
            },
        }

Here, `product_name` is the only input variable that's required, and the rest are optional. `url` is the variable that's expected to be set by a processor that provides a download URL, which the `URLDownloader` processor will look to use by default.

### URLDownloader

This processor downloads a url to the recipe's cache folder and also saves some metadata given by the webserver's response header: `Content-Length` and `ETag`, if either are available. If the recipe is run a second time, these are used to compare our cached copy with what's currently available at the download URL. This means it's possible to run the recipe many times and know that it will not re-download the file every time, but it will check every time.

### EndOfCheckPhase

This is a dummy processor that is used only by `automunkiimport` for the purposes of stopping the recipe processing if the `--check` option was given. This is to allow `automunkiimport` to be run on a schedule and have it not do a full processing run every time, if it deems it not necessary. The assumption here is that if we've cached it, we've already processed the rest of the recipe, which is typically any final post-processing steps and importing it into a repository.

### MunkiImporter

This processor imports the item into a Munki repository, similar to the `munkiimport` utility of the Munki admin tools. Besides a path to the item to import and a target repo subdirectory, this processor can take certain flags to makepkginfo, as well as a set of pkginfo keys to copy into the final built pkginfo. There are also other processors that will handle pkginfo dicts that this processor will take advantage of, which can be found in other more complex recipes such as `MSOffice2011Updates` and the Acrobat Pro Updates recipes.
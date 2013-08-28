# SparkleUpdateInfoProvider

## Description
Provides URL to the highest version number or latest update.

## Input Variables
- **alternate\_xmlns\_url:**
    - **required:** False
    - **description:** Alternate URL for the XML namespace, if the appcast is using an alternate one. Defaults to that used for 'vanilla' Sparkle appcasts.
- **pkginfo\_keys\_to\_copy\_from\_sparkle\_feed:**
    - **required:** False
    - **description:** Array of pkginfo keys that will be derived from any available metadata from the Sparkle feed and copied to 'additional\_pkginfo'. The usefulness of these keys will depend on the admin's environment and the nature of the metadata provided by the application vendor. Note that the 'description' is usually equivalent to 'release notes' for that specific version. Defaults to ['minimum\_os\_version']. Currently supported keys: description, minimum\_os\_version.
- **appcast\_query\_pairs:**
    - **required:** False
    - **description:** Dictionary of additional query pairs to include in request. Manual url-encoding isn't necessary.
- **appcast\_url:**
    - **required:** True
    - **description:** URL for a Sparkle Appcast feed xml.
- **appcast\_request\_headers:**
    - **required:** False
    - **description:** Dictionary of additional HTTP headers to include in request.

## Output Variables
- **url:**
    - **description:** URL for a download.
- **additional\_pkginfo:**
    - **description:** A pkginfo containing additional keys extracted from the appcast feed. Currently this is 'description' and 'minimum\_os\_version' if it was defined in the feed.



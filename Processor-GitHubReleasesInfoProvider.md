# GitHubReleasesInfoProvider

## Description
Get metadata from the latest release from a GitHub project using the GitHub Releases API.
Requires version 0.5.0.

## Input Variables
- **include\_prereleases:**
    - **required:** False
    - **description:** If set to True or a non-empty value, include prereleases.
- **asset\_regex:**
    - **required:** False
    - **description:** If set, return only a release asset that matches this regex.
- **sort\_by\_highest\_tag\_names:**
    - **required:** False
    - **description:** Set this to have releases sorted by highest to lowest tag version. By default, releases are sorted descending by date posted. This changes this behavior for cases where an 'older' release may be posted later.
- **github\_repo:**
    - **required:** True
    - **description:** Name of a GitHub user and repo, ie. 'MagerValp/AutoDMG'
- **curl\_opts:** (Added in 1.4)
    - **required:** False
    - **description:** Optional array of options to include with the download request.
- **CURL\_PATH:**  (Added in 1.4)
    - **default:** /usr/bin/curl
    - **required:** False
    - **description:** Path to curl binary. Defaults to /usr/bin/curl.

## Output Variables
- **url:**
    - **description:** URL for the first asset found for the project's latest release.
- **version:**
    - **description:** Version info parsed, naively derived from the release's tag.
- **release\_notes:**
    - **description:** Full release notes body text from the chosen release.



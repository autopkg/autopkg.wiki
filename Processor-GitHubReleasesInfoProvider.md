# GitHubReleasesInfoProvider

## Description
Get metadata from the latest release from a GitHub project using the GitHub Releases API.
Requires version 0.5.0.

## Input Variables
- **asset\_regex:**
    - **required:** False
    - **description:** If set, return only a release asset that matches this regex.
- **github\_repo:**
    - **required:** True
    - **description:** Name of a GitHub user and repo, ie. 'MagerValp/AutoDMG'
- **include\_prereleases:**
    - **required:** False
    - **description:** If set to True or a non-empty value, include prereleases.
- **sort\_by\_highest\_tag\_names:**
    - **required:** False
    - **description:** Set this to have releases sorted by highest to lowest tag version. By default, releases are sorted descending by date posted. This changes this behavior for cases where an 'older' release may be posted later.
- **curl\_opts:**
    - **required:** False
    - **description:** Optional array of curl options to include with the download request.
- **CURL\_PATH:**
    - **required:** False
    - **default:** /usr/bin/curl
    - **description:** Path to curl binary. Defaults to /usr/bin/curl.
- **GITHUB\_URL:**
    - **required:** False
    - **default:** https://api.github.com
    - **description:** If your organization has an internal GitHub instance set this value to your internal GitHub URL ie. 'https://git.internal.corp.com/api/v3'
- **GITHUB\_TOKEN\_PATH:**
    - **required:** False
    - **default:** ~/.autopkg\_gh\_token
    - **description:** Path to a file containing your GitHub token. Can be a relative path or absolute path. ie. '~/.custom\_gh\_token' or '/path/to/token' NOTE: the AutoPkg preference 'GITHUB\_TOKEN' takes precedence over this value.

## Output Variables
- **release\_notes:**
    - **description:** Full release notes body text from the chosen release.
- **url:**
    - **description:** URL for the first asset found for the project's latest release.
- **asset\_url:**
    - **description:** The asset URL for the project's latest release. This is an API-only URL distinct from the browser\_download\_url, and is required for programmatically downloading assets from private repositories.
- **version:**
    - **description:** Version info parsed, naively derived from the release's tag.



# CURLTextSearcher

## Description
Downloads a URL using curl and performs a regular expression match
    on the text.

    Requires version 0.2.9.

## Input Variables
- **CURL\_PATH:**
    - **default:** /usr/bin/curl
    - **required:** False
    - **description:** Path to curl binary. Defaults to /usr/bin/curl.
- **re\_flags:**
    - **required:** False
    - **description:** Optional array of strings of Python regular expression flags. E.g. IGNORECASE.
- **url:**
    - **required:** True
    - **description:** URL to download
- **result\_output\_var\_name:**
    - **default:** match
    - **required:** False
    - **description:** The name of the output variable that is returned by the match. If not specified then a default of "match" will be used.
- **request\_headers:**
    - **required:** False
    - **description:** Optional dictionary of headers to include with the download request.
- **re\_pattern:**
    - **required:** True
    - **description:** Regular expression (Python) to match against page.
- **curl\_opts:**
    - **required:** False
    - **description:** Optional array of curl options to include with the download request.

## Output Variables
- **result\_output\_var\_name:**
    - **description:** First matched sub-pattern from input found on the fetched URL. Note the actual name of variable depends on the input variable "result\_output\_var\_name" or is assigned a default of "match."



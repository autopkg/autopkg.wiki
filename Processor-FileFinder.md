# FileFinder

## Description
Finds a filename for use in other Processors.

Currently only supports glob filename patterns.


## Input Variables
- **pattern:**
    - **required:** True
    - **description:** Shell glob pattern to match files by
- **find\_method:**
    - **default:** glob
    - **required:** False
    - **description:** Type of pattern to match. Currently only supported type is "glob" (also the default)

## Output Variables
- **found\_filename:**
    - **description:** Full path of found filename



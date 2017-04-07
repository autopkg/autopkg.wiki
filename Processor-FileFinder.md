# FileFinder

## Description
Finds a filename for use in other Processors.

    Currently only supports glob filename patterns.

    Requires version 0.2.3.
    

## Input Variables
- **pattern:**
    - **required:** True
    - **description:** Shell glob pattern to match files by
- **find\_method:**
    - **default:** glob
    - **required:** False
    - **description:** Type of pattern to match. Currently only supported type is "glob" (also the default)

## Output Variables
- **dmg\_found\_filename:**
    - **description:** DMG-relative path of found filename
- **found\_filename:**
    - **description:** Full path of found filename



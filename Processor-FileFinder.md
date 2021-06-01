# FileFinder

## Description
Finds a filename for use in other Processors.

    Currently only supports glob filename patterns.

    Requires version 0.2.3.
    

## Input Variables
- **pattern:**
    - **description:** Shell glob pattern to match files by, ** can be used for recursive pattern matching
    - **required:** True
- **find\_method:**
    - **description:** Type of pattern to match. Currently only supported type is "glob" (also the default)
    - **default:** glob
    - **required:** False

## Output Variables
- **found\_filename:**
    - **description:** Full path of found filename
- **dmg\_found\_filename:**
    - **description:** DMG-relative path of found filename



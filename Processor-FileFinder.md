# FileFinder

## Description
Finds a filename for use in other Processors. If `pattern` is glob inside a DMG then `dmg_found_filename` will return the found filename relative to the inside path of the DMG.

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
- **found\_filename:**
    - **description:** Full path of found filename
- **dmg\_found\_filename:**
    - **description:** DMG-relative path of found filename


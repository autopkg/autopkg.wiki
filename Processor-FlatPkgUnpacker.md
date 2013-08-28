# FlatPkgUnpacker

## Description
Expands a flat package using xar, optionally skipping the payload.

## Input Variables
- **purge\_destination:**
    - **required:** False
    - **description:** Whether the contents of the destination directory will be removed before unpacking.
- **destination\_path:**
    - **required:** True
    - **description:** Directory where archive will be unpacked, created if necessary.
- **flat\_pkg\_path:**
    - **required:** True
    - **description:** Path to a flat package. Can point to a globbed path inside a .dmg which will be mounted.
- **skip\_payload:**
    - **required:** False
    - **description:** If true, 'Payload' files will be skipped. Defaults to False.

## Output Variables



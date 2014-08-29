# Versioner

## Description
Returns version information from a plist

## Input Variables
- **input\_plist\_path:**
    - **required:** True
    - **description:** File path to a plist. Can point to a path inside a .dmg which will be mounted.
- **plist\_version\_key:**
    - **default:** CFBundleShortVersionString
    - **required:** False
    - **description:** Which plist key to use; defaults to CFBundleShortVersionString

## Output Variables
- **version:**
    - **description:** Version of the item.



# PlistEditor

## Description
Merges data with an input plist (which can be empty) and writes a new
    plist.

## Input Variables
- **input\_plist\_path:**
    - **required:** False
    - **description:** File path to a plist; empty or undefined to start with an empty plist.
- **output\_plist\_path:**
    - **required:** True
    - **description:** File path to a plist. Can be the same path as input\_plist.
- **plist\_data:**
    - **required:** True
    - **description:** A dictionary of data to be merged with the data from the input plist.

## Output Variables



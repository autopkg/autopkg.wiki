# Copier

## Description
Copies source\_path to destination\_path.

## Input Variables
- **source\_path:**
    - **required:** True
    - **description:** Path to a file or directory to copy. Can point to a path inside a .dmg which will be mounted. This path may also contain globbing patterns such as the wildcard '\*', or '\*\*' that matches optional subdirectories but only the first result will be returned.
- **destination\_path:**
    - **required:** True
    - **description:** Path to destination.
- **overwrite:**
    - **required:** False
    - **description:** Whether the destination will be overwritten if necessary. Uses a boolean value.

## Output Variables



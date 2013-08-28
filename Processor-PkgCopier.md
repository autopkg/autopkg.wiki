# PkgCopier

## Description
Copies source\_pkg to pkg\_path.

## Input Variables
- **pkg\_path:**
    - **required:** False
    - **description:** Path to destination. Defaults to RECIPE\_CACHE\_DIR/os.path.basename(source\_pkg)
- **source\_pkg:**
    - **required:** True
    - **description:** Path to a pkg to copy. Can point to a path inside a .dmg which will be mounted.

## Output Variables
- **pkg\_path:**
    - **description:** Path to copied pkg.



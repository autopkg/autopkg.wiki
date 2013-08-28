# AppDmgPkgCreator

## Description
Repackages an application distributed on a drag-n-drop disk image into a flat package.

## Input Variables
- **app\_path:**
    - **required:** False
    - **description:** Relative path to the app from the root of the mounted disk image. If this is not defined, the first app at the root of the mounted dmg will be used.
- **pkgname:**
    - **required:** False
    - **description:** Name for generated package; if not defined, defaults to simple name of the app plus version.
- **dmg\_path:**
    - **required:** True
    - **description:** Disk image file containing the app to be packaged.

## Output Variables
- **pkg\_path:**
    - **description:** The created package.



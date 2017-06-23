# PkgCreator

## Description
Calls autopkgserver to create a package.

## Input Variables
- **pkg\_request:**
    - **required:** True
    - **description:** A package request dictionary. See [Code/autopkgserver/autopkgserver](https://github.com/autopkg/autopkg/blob/master/Code/autopkgserver/autopkgserver) for more details.
- **force\_pkg\_build:**
    - **required:** False
    - **description:** When set, this forces building a new package even if a package already exists in the output directory with the same identifier and version number. Defaults to False

## Output Variables
- **pkg\_path:**
    - **description:** The created package.
- **pkg\_creator\_summary\_result:**
    - **description:** Description of interesting results.
- **new\_package\_request:**
    - **description:** True if a new package was actually requested to be built. False if a package with the same filename, identifier and version already exists and thus no package was built (see 'force\_pkg\_build' input variable.



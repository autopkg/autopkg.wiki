# AppPkgCreator

## Description
Calls autopkgserver to create a package from an application.

    Requires version 1.0.0.

## Input Variables
- **pkg\_path:**
    - **required:** False
    - **description:** The pathname for the pkg to be created. If not set, defaults to %RECIPE\_CACHE\_DIR%/%app\_name%-%version%.pkg
- **app\_path:**
    - **required:** False
    - **description:** Path to an application to be packaged. Can be on a disk image and globbed. If not set, defaults to %pathname%/\*.app. Typically %pathname% points to a disk image downloaded in a prior recipe step.
- **version:**
    - **required:** False
    - **description:** Version of the app. If not set, will be extracted from theCFBundleShortVersionString in the app's Info.plist.
- **force\_pkg\_build:**
    - **required:** False
    - **description:** When set, this forces building a new package even if a package already exists in the output directory with the same identifier and version number. Defaults to False
- **bundleid:**
    - **required:** False
    - **description:** Bundle identifier of the app. If not set, will be extracted from the CFBundleIdentifier in the app's Info.plist.

## Output Variables
- **app\_pkg\_creator\_summary\_result:**
    - **description:** Description of interesting results.
- **version:**
    - **description:** Version of the app.
- **new\_package\_request:**
    - **description:** True if a new package was actually requested to be built. False if a package with the same filename, identifier and version already exists and thus no package was built (see 'force\_pkg\_build' input variable.)



# Installer

## Description
Calls autopkginstalld to install a package.

## Input Variables
- **pkg\_path:**
    - **required:** True
    - **description:** Path to the package to be installed. Can be inside a disk image.
- **new\_package\_request:**
    - **required:** False
    - **description:** new\_package\_request is set by the PkgCreator processor to indicate that a new package was built. If this key is set in the environment and is False or empty the installation will be skipped.
- **download\_changed:**
    - **required:** False
    - **description:** download\_changed is set by the URLDownloader processor to indicate that a new file was downloaded. If this key is set in the environment and is False or empty the installation will be skipped, unless new\_package\_request is non-False.

## Output Variables
- **install\_result:**
    - **description:** Result of install request.
- **installer\_summary\_result:**
    - **description:** Description of interesting results.



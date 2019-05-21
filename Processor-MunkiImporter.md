# MunkiImporter

## Description
Imports a pkg or dmg to the Munki repo.

## Input Variables
- **version\_comparison\_key:**
    - **required:** False
    - **description:** String to set 'version\_comparison\_key' for any generated installs items.
- **uninstaller\_pkg\_path:**
    - **required:** False
    - **description:** Path to an uninstaller pkg, supported for Adobe installer\_type items.
- **additional\_makepkginfo\_options:**
    - **required:** False
    - **description:** Array of additional command-line options that will be inserted when calling 'makepkginfo'.
- **munkiimport\_pkgname:**
    - **required:** False
    - **description:** Corresponds to --pkgname option to munkiimport.
- **munkiimport\_appname:**
    - **required:** False
    - **description:** Corresponds to --appname option to munkiimport.
- **MUNKI\_PKGINFO\_FILE\_EXTENSION:**
    - **required:** False
    - **description:** Extension for output pkginfo files. Default is 'plist'.
- **pkginfo:**
    - **required:** False
    - **description:** Dictionary of pkginfo keys to copy to generated pkginfo.
- **repo\_subdirectory:**
    - **required:** False
    - **description:** The subdirectory under pkgs to which the item will be copied, and under pkgsinfo where the pkginfo will be created.
- **metadata\_additions:**
    - **required:** False
    - **description:** A dictionary that will be merged with the pkginfo \_metadata.  Unique keys will be added, but overlapping keys will replace existing values.
- **force\_munkiimport:**
    - **required:** False
    - **description:** If not False or Null, causes the pkg/dmg to be imported even if there is a matching pkg already in the repo.
- **pkg\_path:**
    - **required:** True
    - **description:** Path to a pkg or dmg to import.
- **MUNKI\_REPO:**
    - **required:** True
    - **description:** Path to a mounted Munki repo.

## Output Variables
- **pkg\_repo\_path:**
    - **description:** The repo path where the pkg was written. Empty if item not imported.
- **munki\_repo\_changed:**
    - **description:** True if item was imported.
- **pkginfo\_repo\_path:**
    - **description:** The repo path where the pkginfo was written. Empty if item not imported.
- **munki\_info:**
    - **description:** The pkginfo property list. Empty if item not imported.
- **munki\_importer\_summary\_result:**
    - **description:** Description of interesting results.



# MunkiSetDefaultCatalog

## Description
Edit current munki pkginfo to set the 'catalog' key to the default
    catalog preference for munkiimport (com.googlecode.munki.munkiimport),
    if one has been set. Typically this would be run as a preprocessor.

## Input Variables
- **pkginfo:**
    - **required:** False
    - **description:** Dictionary of Munki pkginfo.

## Output Variables
- **pkginfo:**
    - **description:** Updated pkginfo.



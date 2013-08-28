# MunkiInfoCreator

## Description
Creates a pkginfo file for a munki package.

## Input Variables
- **pkg\_path:**
    - **required:** True
    - **description:** Path to a pkg or dmg in the munki repository.
- **version:**
    - **required:** False
    - **description:** Version to override makepkginfo.
- **name:**
    - **required:** False
    - **description:** Name to override makepkginfo.
- **info\_path:**
    - **required:** False
    - **description:** Path to the pkgsinfo file.

## Output Variables
- **munki\_info:**
    - **description:** The pkginfo property list.



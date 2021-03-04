# AppDmgVersioner

## Description
Extracts bundle ID and version of app inside dmg.

## Input Variables
- **dmg\_path:**
    - **required:** True
    - **description:** Path to a dmg containing an app.

## Output Variables
- **app\_name:**
    - **description:** Name of app found at the root of the disk image. This does not search recursively for a matching app. If you need to specify a path, use Versioner instead.
- **bundleid:**
    - **description:** Bundle identifier of the app.
- **version:**
    - **description:** Version of the app.



# DmgCreator

## Description
Creates a disk image from a directory.

## Input Variables
- **dmg\_root:**
    - **required:** True
    - **description:** Directory that will be copied to a disk image.
- **dmg\_path:**
    - **required:** True
    - **description:** The dmg to be created.
- **dmg\_format:**
    - **required:** False
    - **description:** The dmg format. Defaults to UDZO.
- **dmg\_filesystem:**
    - **required:** False
    - **description:** The dmg filesystem. Defaults to HFS+.
- **dmg\_zlib\_level:**
    - **required:** False
    - **description:** Compression level between '1' and '9' to use when using UDZO. Defaults to '5', a point beyond which very little space savings is gained.
- **dmg\_megabytes:**
    - **required:** False
    - **description:** Value to set for the '-megabytes' option, useful as a workaround when hdiutil cannot accurately estimate the required size for the dmg before compression. Not normally required, and the option will not be used if this variable is not defined.

## Output Variables



# Unarchiver

## Description
Archive decompressor for zip and common tar-compressed formats.

## Input Variables
- **archive\_path:**
    - **required:** False
    - **description:** Path to an archive. Defaults to contents of the 'pathname' variable, for example as is set by URLDownloader.
- **purge\_destination:**
    - **required:** False
    - **description:** Whether the contents of the destination directory will be removed before unpacking.
- **destination\_path:**
    - **required:** False
    - **description:** Directory where archive will be unpacked, created if necessary. Defaults to RECIPE\_CACHE\_DIR/NAME.
- **archive\_format:**
    - **required:** False
    - **description:** The archive format. Currently supported: 'zip', 'tar\_gzip', 'tar\_bzip2'. If omitted, the format will try to be guessed by the file extension.

## Output Variables
- **destination\_path:**
    - **description:** Directory where archive was unpacked.



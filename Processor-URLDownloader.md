# URLDownloader

## Description
Downloads a URL to the specified download\_dir using curl.

## Input Variables
- **CHECK\_FILESIZE\_ONLY:**
    - **default:** False
    - **required:** False
    - **description:** If True, a server's ETag and Last-Modified headers will not be checked to verify whether a download is newer than a cached item, and only Content-Length (filesize) will be used. This is useful for cases where a download always redirects to different mirrors, which could cause items to be needlessly re-downloaded. Defaults to False.
- **download\_dir:**
    - **required:** False
    - **description:** The directory where the file will be downloaded to. Defaults to RECIPE\_CACHE\_DIR/downloads.
- **PKG:**
    - **required:** False
    - **description:** Local path to the pkg/dmg we'd otherwise download. If provided, the download is skipped and we just use this package or disk image.
- **curl\_opts:**
    - **required:** False
    - **description:** Optional array of options to include with the download request.
- **CURL\_PATH:**
    - **default:** /usr/bin/curl
    - **required:** False
    - **description:** Path to curl binary. Defaults to /usr/bin/curl.
- **url:**
    - **required:** True
    - **description:** The URL to download.
- **filename:**
    - **required:** False
    - **description:** Filename to override the URL's tail.
- **prefetch_filename:** (Added in 1.4)
    - **default:** False
    - **required:** False
    - **description:** If True, `URLDownloader` attempts to determine filename from HTTP headers downloaded before the file itself (using HTTP HEAD method). Beware `prefetch_filename` overrides `filename` option. Filename is determnied from the first available source of information in the following way: 
        1. Content-Disposition header
        2. Location header
        3. `filename` option (if set)
        4. last part of `url` (default behavior). 

    `prefetch_filename` is usefull for URLs with redirects.
- **request\_headers:**
    - **required:** False
    - **description:** Optional dictionary of headers to include with the download request.

## Output Variables
- **download\_changed:**
    - **description:** Boolean indicating if the download has changed since the last time it was downloaded.
- **last\_modified:**
    - **description:** last-modified header for the downloaded item.
- **pathname:**
    - **description:** Path to the downloaded file.
- **etag:**
    - **description:** etag header for the downloaded item.
- **url\_downloader\_summary\_result:**
    - **description:** Description of interesting results.



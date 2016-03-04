# URLDownloader

## Description
Downloads a URL to the specified download\_dir.

## Input Variables
- **url:**
    - **required:** True
    - **description:** The URL to download.
- **download\_dir:**
    - **required:** False
    - **description:** The directory where the file will be downloaded to. Defaults to RECIPE\_CACHE\_DIR/downloads.
- **filename:**
    - **required:** False
    - **description:** Filename to override the URL's tail.
- **PKG:**
    - **required:** False
    - **description:** Local path to the pkg/dmg we'd otherwise download. If provided, the download is skipped and we just use this package or disk image.
- **request\_headers:**
    - **required:** False
    - **description:** Optional dictionary of headers to include with the download request.
- **DISABLE\_LAST\_MODIFIED\_ETAG\_CHECKS**
    - **required:** False
    - **description:** If True, a server's ETag and Last-Modified headers will not be checked to verify whether a download is newer than a cached item, and only Content-Length (filesize) will be used. This is useful for cases where a download always redirects to different mirrors, which could cause items to be needlessly re-downloaded. Defaults to False.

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



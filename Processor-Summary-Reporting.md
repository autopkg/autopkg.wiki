As of AutoPkg 0.5.0, processors can define their own "summary results" that will be printed in a human-friendly summary at the end of `autopkg run`. Previous to 0.5.0, several core processors like PkgCreator and MunkiImporter did this, but it was not possible for processors to define this themselves (it was hardcoded in AutoPkg itself).

Sample summary output at the end of `autopkg run Firefox.munki OracleJava8.munki`:

```
The following packages were built:
    Identifier               Version  Pkg Path                                                                             
    ----------               -------  --------                                                                             
    org.mozilla.firefox.pkg  39.0     /Users/tim/Library/AutoPkg/Cache/com.github.autopkg.pkg.Firefox_EN/Firefox-39.0.pkg  

The following packages were copied:
    Pkg Path                                                                                       
    --------                                                                                       
    /Users/tim/Library/AutoPkg/Cache/com.github.autopkg.pkg.OracleJava8/OracleJava8-1.8.51.16.pkg  

The following new items were downloaded:
    Download Path                                                                                  
    -------------                                                                                  
    /Users/tim/Library/AutoPkg/Cache/com.github.autopkg.pkg.Firefox_EN/downloads/Firefox.dmg       
    /Users/tim/Library/AutoPkg/Cache/com.github.autopkg.pkg.OracleJava8/downloads/OracleJava8.dmg  
```

The first summary section ("The following packages were built") was printed using data made available in the PkgCreator processor. This is possible because PkgCreator sets a dictionary output variable whose name ends in `_summary_result`, with a specific structure:

```python
self.env["pkg_creator_summary_result"] = {
    "summary_text": "The following packages were built:",
    "report_fields": ["identifier", "version", "pkg_path"],
    "data": {
        "identifier": request["id"],
        "version": request["version"],
        "pkg_path": pkg_path,
    },
}
```

There are three keys within this dict:

* `summary_text`: String with the header text.
* `report_fields`: A list of the fields in the order that they should appear as columns. Optional: if omitted, the keys of `data` are used as the columns.
* `data`: A dictionary containing each of the fields (from `report_fields`) as keys, with strings as their values. This key is required; without it, AutoPkg prints a warning instead of the summary.

AutoPkg adds one row per processor run, grouping rows from all recipes in the run under the same `_summary_result` name. Column headers are derived from the field names, so `pkg_path` becomes "Pkg Path". The summary data is also saved in the report written by `autopkg run --report-plist`.

If you have only a single field to report, you can omit `report_fields`, as URLDownloader does:

```python
self.env["url_downloader_summary_result"] = {
    "summary_text": "The following new items were downloaded:",
    "data": {"download_path": self.env["pathname"]},
}
```

It's also recommended for a processor to first clear an already-existing `_summary_result` key (that which is used by _this_ processor) from `env` that might exist already from another instance of this processor that may have run earlier in a recipe. Again from PkgCreator:

```python
if "pkg_creator_summary_result" in self.env:
    del self.env["pkg_creator_summary_result"]
```

In order for this summary result to show up, you will need to declare it as an output variable in your processor:

```python
    output_variables = {
        "example_summary_result": {
            "description": "Summary of useful results."
        }
    }
```

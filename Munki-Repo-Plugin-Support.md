## Why Repo Plugins?

Munki [repo plugins](https://github.com/munki/munki/wiki/Repo-Plugins) allow Munki to interact with a variety of different Munki repository types. For instance, there is a `FileRepo` plugin, which is used in most instances and allows Munki to work with a local (or locally mounted) file-folder repository. There are other plugins, such as `GitFileRepo` that allow Munki to interact with a Git-based Munki repo. Others exist as well, included with the Munki project and also available on a [third-party "community plugin" basis](https://github.com/munki/munki/wiki/Repo-Plugins#community-plugins). As a Munki administrator, you can configure the Munki admin tools to use any one of these plugins, depending on your needs.

Some AutoPkg recipes utilize the `MunkiImporter` processor step, instructing AutoPkg to deliver recipe output to a Munki repository. By default, `MunkiImporter` expects this to be a `FileRepo` type repository; however, `MunkiImporter` may be customized to use other repository types, too.

As of AutoPkg 3.0, `MunkiOptionalReceiptEditor` also writes its pkginfo changes through the repo plugin, and accepts the same `MUNKI_REPO`, `MUNKI_REPO_PLUGIN`, `MUNKILIB_DIR`, `force_munki_repo_lib`, and `repo_subdirectory` input variables as `MunkiImporter`. Previously it wrote directly to the file system, which silently lost changes on `GitFileRepo` and other non-filesystem repos.

## Requirements

- If using a plugin other than `FileRepo` (or `force_munki_repo_lib` or `extract_icon`), Munki's Python library, `munkilib`, must be installed on the machine running AutoPkg. AutoPkg looks for it in `MUNKILIB_DIR` (default `/usr/local/munki`) and requires munkilib 3.2.0.3462 or later (including the munkilib that Munki 7 still ships).
- `munkilib` is installed by the `munkitools_pythonlibs` package. Munki 7's Swift tools don't need it, and a future Munki release may stop including it ([#1032](https://github.com/autopkg/autopkg/issues/1032)). If it's missing, `MunkiImporter` fails with an error saying munkilib wasn't found in `MUNKILIB_DIR`.

## Usage

Below is an example of specifying a plugin for usage. In this example, we're using the `MWA2APIRepo` plugin and we're setting the `MUNKI_REPO` value per the directions of the plugin. The plugin also requires authentication information (for the MWA web api, in this case) so we're providing that in advance so that AutoPkg can run without user interaction.

```bash
MUNKIREPO_AUTHTOKEN="Basic XXXXXXXYYYYYYYZZZZZZZZ=="
export MUNKIREPO_AUTHTOKEN

autopkg run -v GoogleChrome.munki -k MUNKI_REPO="https://example.org/api" \
                                  -k MUNKI_REPO_PLUGIN="MWA2APIRepo"
```

## Under The Hood

### Two Different Libraries

`MunkiImporter` and `MunkiOptionalReceiptEditor` use one of two different libraries (in `autopkglib.munkirepolibs`) when interacting with a Munki repository:

1. **AutoPkgLib**: By default, when the repo type is `FileRepo`, AutoPkg's built-in library is used. While this library only supports `FileRepo` repositories, it has the benefit of being available in all AutoPkg installs.
2. **MunkiLib**: This library, which wraps Munki's own `munkilib`, is used whenever the repo plugin is not `FileRepo`, or when `force_munki_repo_lib` is set to true.

The logic in these two libraries (when looking for existing pkgs/dmgs, for instance) does vary. Test your workflow before switching from one library to the other (likely `AutoPkgLib` to `MunkiLib`). Run with `-v` to see which library is in use (`Using repo lib: ...`).

### Icon Extraction

AutoPkg supports extracting and uploading pkg/dmg icons when `MunkiImporter`'s `extract_icon` input variable is set. This functionality is _only_ available with the `MunkiLib` library.

When `MunkiImporter` gets to the icon extraction stage, it will check to see which library is in use. If `MunkiLib` is being used, it will continue. If `AutoPkgLib` is in use, it will create a separate instance of `MunkiLib` for use only with the icon aspect of work, so `munkilib` must be installed even for a `FileRepo` repository.

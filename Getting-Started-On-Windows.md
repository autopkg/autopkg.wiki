> [!WARNING]
> AutoPkg on Windows is NOT officially supported. Not all functionality will work. See [[Platform Compatibility]] for what works where.

## Prerequisites

There are a few prerequisites required to run AutoPkg on Windows

- [Python 3.10 or later and pip](https://www.python.org/downloads/windows/)
- [Git for Windows](https://gitforwindows.org/index.html)
- [Visual Studio Build Tools](https://visualstudio.microsoft.com/visual-cpp-build-tools/)
    - depends on which version of Python you are using and if wheels are available for all dependencies

Recommended:

- Windows Terminal
- Visual Studio Code
    - Python Extension

## AutoPkg Prefs

AutoPkg loads Preferences from a file on Windows (and Linux) but does not create the file if it does not exist. Until you create one, preference changes (such as those `repo-add` makes) are not saved.

For Windows, Generally:

- `C:\Users\_YOUR_USER_NAME_\AppData\Local\Autopkg\config.json`
- Directory Given by `appdirs.user_config_dir("Autopkg", appauthor=False)`
- AutoPkg looks for `config.plist` first, then `config.json`.

## References

### Examples

- AutoPkg Dev Setup and Check: <https://github.com/jgstew/jgstew-recipes/blob/main/check_setup_win.bat>
- GitHub Action that works on Windows: <https://github.com/jgstew/jgstew-recipes/blob/main/.github/workflows/VersionGetMajorMinor.yaml>

### Conference Sessions

- [From Mac to Windows: Expanding AutoPkg’s Reach](https://youtu.be/7tBAcXXuLRU) – Shoolin Saini, Albert Koch - PSU Mac Admins Conference 2025
- [Using AutoPkg for Windows Software 2.0](https://youtu.be/BDdcXtjv6y4) - James Stewart - PSU Mac Admins Conference, 2023 July 20
- [Using AutoPkg for Windows Software](https://youtu.be/w4WM6M89hmg) - James Stewart and Matt Hansen - PSU Mac Admins Conference 2015

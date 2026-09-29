AutoPkg is built for **macOS** and that is where it is fully supported. It also runs on Linux and Windows for a subset of tasks. This page summarizes what works where, and why some things are macOS-only.

> [!NOTE]
> Linux and Windows support is partial and not officially supported. See [[Getting-Started-On-Linux]] and [[Getting-Started-On-Windows]] for setup. macOS users can ignore this page.

## The rule of thumb

- **Cross-platform:** anything that is pure Python or plain network/file I/O — downloading, searching, version extraction from text, file manipulation, trust info, audits, overrides, the recipe map, and repo management.
- **macOS-only:** anything that relies on a macOS-native tool or API — disk images (`hdiutil`), code signatures (`codesign`/`pkgutil`), and package building and installing (`pkgbuild` and the privileged `autopkgserver`/`autopkginstalld` helpers). These have no portable equivalent and fail off macOS.

## Capability matrix

| Capability                                                                                 | macOS | Linux | Windows |
| ------------------------------------------------------------------------------------------ | :---: | :---: | :-----: |
| Core CLI (`version`, `list-*`, `info`, `search`)                                           |   ✅   |   ✅   |    ✅    |
| Recipe map, `make-override`, `new-recipe`, `audit`                                         |   ✅   |   ✅   |    ✅    |
| `update-trust-info` / `verify-trust-info`                                                  |   ✅   |   ✅   |    ✅    |
| `repo-add` / `repo-update` (git)                                                           |   ✅   |   ✅   |    ✅    |
| Downloading (`URLDownloader`, `GitHubReleasesInfoProvider`, …)                             |   ✅   |   ✅   |    ✅    |
| Pure-Python processors (`Copier`, `FileCreator`, `FindAndReplace`, `PlistReader`, …)       |   ✅   |  ⚠️²  |   ⚠️²   |
| `StopProcessingIf` (NSPredicate)                                                           |   ✅   |  ❌¹  |   ❌¹   |
| `CodeSignatureVerifier` (codesign/pkgutil)                                                 |   ✅   |   ❌   |    ❌    |
| `SignToolVerifier` (Windows signtool)                                                      |   ❌   |   ❌   |    ✅    |
| Disk images — `DmgMounter`, `DmgCreator`, `AppDmgVersioner`, `InstallFromDMG`              |   ✅   |   ❌   |    ❌    |
| Packages — `PkgCreator`, `AppPkgCreator`, `FlatPkg*`, `PkgPayloadUnpacker`, `Installer`    |   ✅   |   ❌   |    ❌    |

✅ works · ⚠️ partial · ❌ not supported on that platform

¹ `StopProcessingIf` evaluates predicates through macOS's `NSPredicate` (from `Foundation`). On Linux and Windows `Foundation` is not installed, so the import fails and **any** predicate raises an error rather than guessing.

² `Copier`, `FileFinder`, `PlistReader`, `Versioner`, and other processors that accept paths inside a `.dmg` work on Linux and Windows only for ordinary paths. A path inside a disk image needs `hdiutil`, so it fails off macOS.

## Why these are macOS-only

- **Disk images** use Apple's UDIF format with HFS+/APFS volumes; creating and reliably mounting them depends on `hdiutil`. There is no portable tool that creates UDIF images.
- **Code signature verification** validates Apple code signatures (Mach-O / flat-pkg), which only `codesign`/`pkgutil` implement. Faking this would defeat its security purpose, so it fails closed off macOS.
- **Package building** produces a macOS flat package and preserves payload ownership/permissions through AutoPkg's privileged `autopkgserver` helper (a launchd daemon). That architecture is macOS-specific.

## See also

- [[Getting-Started-On-Linux]]
- [[Getting-Started-On-Windows]]

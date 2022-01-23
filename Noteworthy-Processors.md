There are tasks that recipe writers have found helpful when handling management systems and specific workflows or products. As described in [Processor Locations](https://github.com/autopkg/autopkg/wiki/Processor-Locations), anyone can make their own helper processors and use them across multiple recipes as needed. You therefore sometimes will not need to solve the same problem others already have to process a particular product or perform a function. This page, which is community-modifiable by anyone with a GitHub account, encourages writers of processors that would be of use to folks outside of the core autopkg recipes to list them here.
## Client Management Tool Related

| Client Management Tool | Processor |
|----|----|
| Jamf Pro | [JSSImporter](https://github.com/jssimporter/JSSImporter), [JamfUploader](https://github.com/autopkg/grahampugh-recipes/tree/master/JamfUploaderProcessors), [NotifyPatchServer](https://github.com/autopkg/lrz-recipes) |
| FileWave | [FileWaveImporter](https://github.com/autopkg/filewave/blob/master/FWTool/FileWaveImporter.py) |
| LANRev   | [LANRevImporter](https://github.com/jbaker10/LANrevImporter/blob/master/LANrevImporter.py) |
| BigFix   | [AutoPkgBESEngine](https://github.com/CLCMacTeam/AutoPkgBESEngine)|
| SCCM     | [CmmacCreator](https://github.com/autopkg/cgerke-recipes/blob/master/SharedProcessors/CmmacCreator.py) |

## Generic Utilities

[@homebysix](https://github.com/homebysix)

|Processor|Description|
|---|---|
|[FindAndReplace](https://github.com/autopkg/homebysix-recipes/blob/master/FindAndReplace/FindAndReplace.py)|Searches the input variable specified and replaces instances of the "find" string with the "replace" string.|
|[OptionSelector](https://github.com/autopkg/homebysix-recipes/blob/master/Eclipse/OptionSelector.py)|Processor can select options used by subsequent processing steps.|
|[VersionSplitter](https://github.com/autopkg/homebysix-recipes/blob/master/VersionSplitter/VersionSplitter.py)|Splits version numbers and returns the specified index.|

#### [@thenikola](https://github.com/thenikola)

|Processor|Description|
|---|---|
[GoToMeetingURLProvider](https://github.com/autopkg/homebysix-recipes/blob/ffb0c7f044e2f36b917c6b5d33b0ee7434124068/GoToMeeting/GoToMeetingURLProvider.py)|Provides a download URL for the latest GoToMeeting release.|

#### [@keeleysam](https://github.com/keeleysam)

|Processor|Description|
|---|---|
[MunkiPkginfoReceiptsEditor](https://github.com/autopkg/keeleysam-recipes/blob/master/GoogleTalkPlugin/MunkiPkginfoReceiptsEditor.py)|Modifies the "optional" state of receipts in a Munki pkginfo.|

#### [@jessepeterson](https://github.com/jessepeterson)

|Processor|Description|
|---|---|
|[SourceForgeURLProvider](https://github.com/autopkg/jessepeterson-recipes/blob/master/GrandPerspective/SourceForgeURLProvider.py)||
|[ModeChanger](https://github.com/autopkg/jessepeterson-recipes/blob/master/Extensis/ModeChanger.py)| `chmod` the downloaded item - remember that munki can handle that in a [pkginfo if it's a drag-drop type item](https://github.com/munki/munki/wiki/Supported-Pkginfo-Keys#items_to_copy).|

#### [@n8felton](https://github.com/n8felton)

|Processor|Description|
|---|---|
|[AppleSupportDownloadInfoProvider](https://github.com/autopkg/n8felton-recipes/blob/master/SharedProcessors/AppleSupportDownloadInfoProvider.py)|  Primarily helps with fetching the Apple-provided printer drivers for various vendors, but can be used for some other Apple downloads (e.g., Pro Video Formats)|
|[MD5Checksum](https://github.com/autopkg/n8felton-recipes/blob/master/SharedProcessors/MD5Checksum.py)|Calculate a message-digest fingerprint (checksum) for a file|
|[SHA1Checksum](https://github.com/autopkg/n8felton-recipes/blob/master/SharedProcessors/SHA1Checksum.py)|Calculate a message-digest fingerprint (checksum) for a file|
|[SHA256Checksum](https://github.com/autopkg/n8felton-recipes/blob/master/SharedProcessors/SHA256Checksum.py)|Calculate a message-digest fingerprint (checksum) for a file|
|[PkgInfoVersioner](https://github.com/autopkg/n8felton-recipes/blob/master/SharedProcessors/PkgInfoVersioner.py)|Finds a package given it's package ID and modifies the PackageInfo version, resulting in the receipt database containing the modified version information.|
|[SourceForgeBestReleaseURLProvider](https://github.com/autopkg/n8felton-recipes/blob/master/SharedProcessors/SourceForgeBestReleaseURLProvider.py)|Provides URLs to the "Best Release" of a project on SourceForge. The "Best Release" is set by the project maintainer, and while one would think that should always be the "latest stable" release, that is not always the case. Always verify output.|
|[YAML](https://github.com/autopkg/n8felton-recipes/blob/master/SharedProcessors/YAML.py)|Parse YAML into usable autopkg variables|

#### [@gerardkok](https://github.com/gerardkok)

|Processor|Description|
|---|---|
|[GPGSignatureVerifier](https://github.com/autopkg/gerardkok-recipes/blob/master/SharedProcessors/GPGSignatureVerifier.py)|Verifies GPG signatures|

#### [@hjuutilainen](https://github.com/hjuutilainen)

|Processor|Description|
|---|---|
[VirusTotalAnalyzer](https://github.com/hjuutilainen/autopkg-virustotalanalyzer)|Query downloaded files from the VirusTotal database.|


#### [Facebook's IT Client Platform Engineering](https://github.com/facebook/IT-CPE)

|Processor|Description|
|---|---|
[FileAppender](https://github.com/facebook/Recipes-for-AutoPkg/blob/master/Shared_Processors/FileAppender.py)|This processor will simply append a string on to the end of a file. This is useful if an AutoPkg recipe needs to add more variables or other data into a file that already exists (as part of a download, or something created from a previous FileCreator processor).|
[PackageInfoVersioner](https://github.com/facebook/Recipes-for-AutoPkg/blob/master/Shared_Processors/PackageInfoVersioner.py)| This processor provides a way to get a version number from the PackageInfo file inside a distribution/bundle style package. This processor specifically looks for the "pkg-info" XML tag inside the PackageInfo file and uses that as the version. This is helpful for bundle packages that provide multiple components with unique / differing version numbers, and there's no single item you can reliably use for versioning. The simplest usage is to use something like FileFinder to locate the PackageInfo file inside the bundle package you've downloaded or unarchived and then call this processor. |
[Rsync](https://github.com/facebook/Recipes-for-AutoPkg/blob/master/Shared_Processors/Rsync.py)|This processor calls out to a locally installed rsync (defaults to /usr/bin/rsync) to rsync between a source and destination. You can specify a path to a specific rsync binary if needed. Arguments can be passed in, and the string provided to the "rsync_arguments" processor input variable will be passed directly into the subprocess call to rsync. See the rsync man page for acceptable arguments. NOTE: The leading hyphens before your arguments are required! Please note that we have so far only used this for local source -> destination copying, and have not tested a very wide a variety of rsync arguments - so there may be some things that get passed in that don't behave properly in this context. If you do find some arguments that cause problems, please let us know!|
[SHAChecksum](https://github.com/facebook/Recipes-for-AutoPkg/blob/master/Shared_Processors/SHAChecksum.py)|This processors calls out to `/usr/bin/shasum` to calculate a checksum on a file. You can specify the SHA type (to be passed to the -a argument) as an input variable.|
[SubDirectoryList](https://github.com/facebook/Recipes-for-AutoPkg/blob/master/Shared_Processors/SubDirectoryList.py)|This is a more complex processor with more specific usage. For a given root path, this processor will walk through and create two lists: one for all files found relative to the root path, and one for all directories found relative to the root path.  Both of these lists are stored as strings, with each item separated by the contents of the "suffix_string" input variable (which defaults to ", " comma).  This doesn't have too much use in most AutoPkg recipes, but is the foundational key for translating packages into other management suites that require the pre-creation of subdirectories before placing files on the disk.|

#### [@paulsuh](https://github.com/paulsuh) 

While these were part of an early PR that has not seen activity in some time, there are many interesting processors [here](https://github.com/autopkg/autopkg/compare/master...paulsuh:master) like the PkgSigner and (munki-specific) PkgInfoTemplateCreator processors

#### [@apizz](https://github.com/apizz)

|Processor|Description|
|---|---|
[ExecutableFileVersioner](https://github.com/autopkg/apizz-recipes/blob/master/SharedProcessors/ExecutableFileVersioner.py)|For when the only way to reliably collect a version is to call the executable directly - ex. `autopkg version`.|

#### [@triti](https://github.com/triti)

|Processor|Description|
|---|---|
[XMLReader](https://github.com/autopkg/triti-recipes/blob/master/SharedProcessors/XMLReader.py)|Read and return values from XML files.|

#### [@grahampugh](https://github.com/grahampugh)

A bunch of (not exclusively) Jamf-centric Processors. See also [JSSImporter](https://github.com/jssimporter/JSSImporter) and [JamfUploader](https://github.com/autopkg/grahampugh-recipes/tree/master/JamfUploaderProcessors)

|Processor|Description|
|---|---|
|[VersionRegexGenerator](https://github.com/autopkg/grahampugh-recipes/blob/master/CommonProcessors/VersionRegexGenerator.py)|Generates a regex which encompasses the supplied version plus any realistic newer version. Useful in scoping computer groups in Jamf Pro for Munki-like patch version control.|
|[ChoicesXMLGenerator](https://github.com/autopkg/grahampugh-recipes/blob/master/CommonProcessors/ChoicesXMLGenerator.py)|Generates a choices.xml file for use with an installer. A postinstall script is required to run the installer with the choices.xml.|
|[SubDirectoryList](https://github.com/eth-its/autopkg-mac-recipes/blob/main/Shared_Processors/SubDirectoryList.py)|This processor is used to generate a list of all files in folders in a path. That list is then processed by other processors such as LocalRepoUpdateChecker. It's an adaptation of the one Facebook listed above with some additional filter options.|
|[LocalRepoUpdateChecker](https://github.com/eth-its/autopkg-mac-recipes/blob/main/Shared_Processors/LocalRepoUpdateChecker.py)|This processor assumes that a given folder contains sub-folders which are named after the version of their contents. The idea is that there is a single package, DMG or other installer inside the folder. The list of full paths to files in folders is generated using the `SubDirectoryList` processor, so this processor won't work unless `SubDirectoryList` is earlier in a recipe's list of processes.|
|[SMBMounter](https://github.com/autopkg/grahampugh-recipes/blob/master/CommonProcessors/SMBMounter.py) and [SMBUnmounter](https://github.com/autopkg/grahampugh-recipes/blob/master/CommonProcessors/SMBUnmounter.py)|Processors for mounting and unmounting SMB shares.|
|[StringReplacer](https://github.com/autopkg/grahampugh-recipes/blob/master/CommonProcessors/StringReplacer.py)|This processor replaces a string within a variable with another string, rather like using `sed`. An example would be to remove a file suffix from a string.|
|[LastRecipeRunResult](https://github.com/autopkg/grahampugh-recipes/blob/master/PostProcessors/LastRecipeRunResult.py)|A post-processor which writes certain information from the recipe run into a JSON file in the Cache folder, which can be then read in a future autopkg run using the `LastRecipeRunChecker` pre-processor. This allows you pass package and version information on to another recipe so that the recipe does not have to download and recreate the package again.|
|[LastRecipeRunChecker](https://github.com/autopkg/grahampugh-recipes/blob/master/PreProcessors/LastRecipeRunChecker.py)|Reads values from the JSON file generated by the `LastRecipeRunResult` processor, allowing re-use of existing packages and version information.|

#### [@scriptingosx](https://github.com/scriptingosx)

Recipe Processor
|Processor|Description|
|---|---|
[FileTemplate](https://github.com/autopkg/scriptingosx-recipes/tree/master/SharedProcessors#filetemplate)|This processor can be used to read a file with placeholder variables and write the result to a new file (presumably in the package being built). I use the FileTemplate processor in the FirefoxPrefs.pkg recipe to insert a javascript settings file with the proper values.|

Post Processors
|Processor|Description|
|---|---|
[Notification](https://github.com/autopkg/scriptingosx-recipes/tree/master/SharedProcessors#notification)|This will show a user notification when the processor detects a new download or that a new package was built. May act strangely when run with no user logged in.|
[RevealInFinder](https://github.com/autopkg/scriptingosx-recipes/tree/master/SharedProcessors#revealinfinder)| This processor will open a new Finder window and select the new file. It will either use a newly archived file, a newly built package or a new download (in that order). May not work when no user is logged in.|
[Archive](https://github.com/autopkg/scriptingosx-recipes/tree/master/SharedProcessors#archive)| When this processor detects a new download or that a new package was built it will copy it to a the directory given in archive_directory. archive_directory can be on a file server, but it is your responsibility that the share is mounted and available at that path. |
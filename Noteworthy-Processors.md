There are tasks that recipe writers have found helpful when handling management systems and specific workflows or products. As described in [Processor Locations](https://github.com/autopkg/autopkg/wiki/Processor-Locations), anyone can make their own helper processors and use them across multiple recipes as needed. You therefore sometimes will not need to solve the same problem others already have to process a particular product or perform a function. This page, which is community-modifiable by anyone with a GitHub account, encourages writers of processors that would be of use to folks outside of the core autopkg recipes to list them here.

### Management-System Related

JAMF Casper Suite-Specific [JSSImporter](https://github.com/sheagcraig/JSSImporter)

FileWave-specific [FileWaveImporter](https://github.com/autopkg/filewave/blob/master/FWTool/FileWaveImporter.py) and related tools(https://github.com/autopkg/filewave/tree/master/FWTool)

LanRev (Formerly AbsoluteManage)-Specific [LANRevImporter](https://github.com/jbaker10/LANrevImporter/blob/master/LANrevImporter.py)

Microsoft SCCM (System Center Configuration Manager 2012)-Specific [CmmacCreator](https://github.com/autopkg/cgerke-recipes/blob/master/SharedProcessors/CmmacCreator.py) via [Technet](https://technet.microsoft.com/en-au/library/jj687950.aspx)

BigFix-Specific [AutoPkgBESEngine](https://github.com/CLCMacTeam/AutoPkgBESEngine) and related [tools]( https://github.com/autopkg/hansen-m-recipes/tree/master/SharedProcessors )

Among other Munki-specific processor's, [@keeleysam](https://github.com/keeleysam)'s [MunkiPkginfoReceiptsEditor](https://github.com/autopkg/keeleysam-recipes/blob/master/GoogleTalkPlugin/MunkiPkginfoReceiptsEditor.py) allows the modification of receipts key in a Munki pkginfo

_While not a processor itself, [this](https://github.com/autopkg/jazzace-recipes/blob/master/Template.ds.recipe) recipe by [@jazzace](https://github.com/jazzace) is an example of one workflow you could use to seed your DeployStudio repo with packages_

### Generic Utilities

[@homebysix](https://github.com/homebysix)'s [FindAndReplace](https://github.com/autopkg/homebysix-recipes/blob/master/FindAndReplace/FindAndReplace.py), and [VersionSplitter](https://github.com/autopkg/homebysix-recipes/blob/master/VersionSplitter/VersionSplitter.py).

[@thenikola](https://github.com/thenikola)'s [GoToMeetingURLProvider](https://github.com/autopkg/homebysix-recipes/blob/ffb0c7f044e2f36b917c6b5d33b0ee7434124068/GoToMeeting/GoToMeetingURLProvider.py).

[@jessepeterson](https://github.com/jessepeterson)'s [SourceForgeURLProvider](https://github.com/autopkg/jessepeterson-recipes/blob/master/GrandPerspective/SourceForgeURLProvider.py) and [ModeChanger](https://github.com/autopkg/jessepeterson-recipes/blob/master/Extensis/ModeChanger.py) (to `chmod` the downloaded item - remember that munki can handle that in a [pkginfo if it's a drag-drop type item](https://github.com/munki/munki/wiki/Supported-Pkginfo-Keys#items_to_copy)).

[@cgerke](https://github.com/cgerke)'s [PkgDistributionCreator](https://github.com/autopkg/cgerke-recipes/blob/master/SharedProcessors/PkgDistributionCreator.py)

While these were part of an early PR that has not seen activity in some time, [@paulsuh](https://github.com/paulsuh) has many interesting processors [here](https://github.com/autopkg/autopkg/compare/master...paulsuh:master) like the PkgSigner and (munki-specific) PkgInfoTemplateCreator processors

[@keeleysam](https://github.com/keeleysam)'s [MunkiPkginfoReceiptsEditor](https://github.com/autopkg/keeleysam-recipes/blob/master/GoogleTalkPlugin/MunkiPkginfoReceiptsEditor.py)

[@n8felton](https://github.com/n8felton)'s [AppleSupportDownloadInfoProvider](https://github.com/autopkg/n8felton-recipes/blob/master/SharedProcessors/AppleSupportDownloadInfoProvider.py) primarily helps with fetching the Apple-provided printer drivers for various vendors, but can be used for some other Apple downloads (e.g., Pro Video Formats)

It's a bit meta, but [@sheagcraig](https://github.com/sheagcraig)'s [OptionSelector](https://github.com/autopkg/sheagcraig-recipes/blob/master/Eclipse/OptionSelector.py) processor can select options used by subsequent processing steps

[Facebook's IT Client Platform Engineering](https://github.com/facebook/IT-CPE) has many different utility functions that they've collected [here](https://github.com/facebook/Recipes-for-AutoPkg/tree/master/Shared_Processors), including wrappers for `rsync`, generating SHA checksums, appending files to payloads, etcetera 

[@gerardkok](https://github.com/gerardkok)'s [GPGSignatureVerifier](https://github.com/autopkg/gerardkok-recipes/blob/master/SharedProcessors/GPGSignatureVerifier.py) verifies GPG signatures

[@hjuutilainen](https://github.com/hjuutilainen)'s [VirusTotalAnalyzer](https://github.com/hjuutilainen/autopkg-virustotalanalyzer) to query downloaded files from the VirusTotal database.
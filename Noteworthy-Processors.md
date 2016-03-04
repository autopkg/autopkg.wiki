There are tasks that recipe writers have found helpful when handling management systems and specific workflows or products. As described in [Processor Locations](https://github.com/autopkg/autopkg/wiki/Processor-Locations), anyone can make their own helper processors and use them across multiple recipes as needed. You therefore sometimes will not need to solve the same problem others already have to process a particular product or perform a function. This page, which is community-modifiable by anyone with a GitHub account, encourages writers of processors that would be of use to folks outside of the core autopkg recipes to list them here.

### Management-System Specific

JAMF Casper Suite-Specific [JSSImporter](https://github.com/sheagcraig/JSSImporter)

FileWave-specific [FileWaveImporter](https://github.com/autopkg/filewave/blob/master/FWTool/FileWaveImporter.py) and related tools(https://github.com/autopkg/filewave/tree/master/FWTool)

LanRev (Formerly AbsoluteManage)-Specific [LANRevImporter](https://github.com/jbaker10/LANrevImporter/blob/master/LANrevImporter.py)

Microsoft SCCM (System Center Configuration Manager 2012)-Specific [CmmacCreator](https://github.com/autopkg/cgerke-recipes/blob/master/SharedProcessors/CmmacCreator.py) via [Technet](https://technet.microsoft.com/en-au/library/jj687950.aspx)

_While not a processor itself, [this](https://github.com/autopkg/jazzace-recipes/blob/master/Template.ds.recipe) recipe by [@jazzace](https://github.com/jazzace) is an example of one workflow you could use to seed your DeployStudio repo with packages_

### Generic Utilities

[@homebysix's](https://github.com/homebysix) [VersionSplitter](https://github.com/autopkg/homebysix-recipes/blob/master/VersionSplitter/VersionSplitter.py) and [SourceForgeURLProvider](https://github.com/autopkg/homebysix-recipes/blob/master/SourceForgeURLProvider/SourceForgeURLProvider.py)

[@cgerke's](https://github.com/cgerke) [PkgDistributionCreator](https://github.com/autopkg/cgerke-recipes/blob/master/SharedProcessors/PkgDistributionCreator.py)

While these were part of an early PR that has not seen activity in some time, [@paulsuh](https://github.com/paulsuh) has many interesting processors [here](https://github.com/autopkg/autopkg/compare/master...paulsuh:master) like the PkgSigner and (munki-specific) PkgInfoTemplateCreator processors

[@n8felton's](https://github.com/n8felton) [AppleSupportDownloadInfoProvider](https://github.com/autopkg/n8felton-recipes/blob/master/SharedProcessors/AppleSupportDownloadInfoProvider.py)

[@keeleysam's](https://github.com/keeleysam) [MunkiPkginfoReceiptsEditor](https://github.com/autopkg/keeleysam-recipes/blob/master/GoogleTalkPlugin/MunkiPkginfoReceiptsEditor.py)

[Facebook's IT Client Platform Engineering](https://github.com/facebook/IT-CPE) has many different utility functions that they've collected [here](https://github.com/facebook/Recipes-for-AutoPkg/tree/master/Shared_Processors), including wrappers for rsync, generating sha checksum's, appending files to payloads, etcetera 
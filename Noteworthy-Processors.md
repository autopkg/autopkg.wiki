As this is community-modifiable, we encourage writers of processors that would be of use to folks outside of the core autopkg recipes to list them here. Some will be very specific to a management system, others are utilities that are widely applicable to the tasks needed to process one or more vendors products. The two are broken down below:

### Management-System Specific

JAMF Casper Suite-Specific [JSSImporter](https://github.com/sheagcraig/JSSImporter)

FileWave-specific [FileWaveImporter](https://github.com/autopkg/filewave/blob/master/FWTool/FileWaveImporter.py) and related tools(https://github.com/autopkg/filewave/tree/master/FWTool)

LanRev (Formerly AbsoluteManage)-Specific [LANRevImporter](https://github.com/jbaker10/LANrevImporter/blob/master/LANrevImporter.py)

Microsoft SCCM (System Center Configuration Manager 2012)-Specific [CmmacCreator](https://github.com/autopkg/cgerke-recipes/blob/master/SharedProcessors/CmmacCreator.py) via [Technet](https://technet.microsoft.com/en-au/library/jj687950.aspx)

### Generic Utilities

[@homebysix's](https://github.com/homebysix) [VersionSplitter](https://github.com/autopkg/homebysix-recipes/blob/master/VersionSplitter/VersionSplitter.py) and [SourceForgeURLProvider](https://github.com/autopkg/homebysix-recipes/blob/master/SourceForgeURLProvider/SourceForgeURLProvider.py)

[@cgerke's](https://github.com/cgerke) [PkgDistributionCreator](https://github.com/autopkg/cgerke-recipes/blob/master/SharedProcessors/PkgDistributionCreator.py)

While these were part of an early PR that has not seen activity in some time, [@paulsuh](https://github.com/paulsuh) has many interesting processors [here](https://github.com/autopkg/autopkg/compare/master...paulsuh:master) like the PkgSigner and (munki-specific) PkgInfoTemplateCreator processors

[@n8felton's](https://github.com/n8felton) [AppleSupportDownloadInfoProvider](https://github.com/autopkg/n8felton-recipes/blob/master/SharedProcessors/AppleSupportDownloadInfoProvider.py)

[@keeleysam's](https://github.com/keeleysam) [MunkiPkginfoReceiptsEditor](https://github.com/autopkg/keeleysam-recipes/blob/master/GoogleTalkPlugin/MunkiPkginfoReceiptsEditor.py)
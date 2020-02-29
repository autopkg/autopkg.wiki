## Running a Custom Processor standalone
The Processor class comes with the convenience function `execute_shell()`. This function allows you to run a processor as a standalone script via the command line, which is helpful when developing, testing, or debugging a custom processor.

##### Sample Usage - Plist input
```zsh
# Set processor required variables in the plist
defaults write /tmp/processor.plist ARTICLE_NUMBER '1888'
# Enable SSJ3 verbose
defaults write /tmp/processor.plist verbose -int 3
# Ensure the plist is in XML format (as of writing this, the code only expects XML format, not binary [or json])
plutil -convert xml1 /tmp/processor.plist

# Ensure your PYHTONPATH includes the AutoPkg libraries
export PYTHONPATH=/Library/AutoPkg

# Run your customer processor
/Library/AutoPkg/Python3/Python.framework/Versions/Current/bin/python3 ${HOME}/src/autopkg/n8felton-recipes/SharedProcessors/AppleSupportDownloadInfoProvider.py < /tmp/processor.plist
```

##### Sample Usage - Command line arguments/variables
```zsh
# Ensure your PYHTONPATH includes the AutoPkg libraries
export PYTHONPATH=/Library/AutoPkg

# Run your customer processor
/Library/AutoPkg/Python3/Python.framework/Versions/Current/bin/python3 ${HOME}/src/autopkg/n8felton-recipes/SharedProcessors/AppleSupportDownloadInfoProvider.py ARTICLE_NUMBER=1888 verbose=3

# Press CTRL-D to send EOF to Python waiting for stdin input. (Improvement for later).
```

##### Sample Output
```
AppleSupportDownloadInfoProvider: Article URL: https://support.apple.com/kb/DL1888
AppleSupportDownloadInfoProvider: Download URL: https://support.apple.com/downloads/DL1888/en_US/&
AppleSupportDownloadInfoProvider: Full URL: https://updates.cdn-apple.com/2019/cert/041-88763-20191011-6e70f498-9d39-420c-b11b-b252b17233e2/HewlettPackardPrinterDrivers.dmg
AppleSupportDownloadInfoProvider: Article title: HP Printer Drivers v5.1 for OS X
AppleSupportDownloadInfoProvider: Version: 5.1
<?xml version="1.0" encoding="UTF-8"?>
<!DOCTYPE plist PUBLIC "-//Apple//DTD PLIST 1.0//EN" "http://www.apple.com/DTDs/PropertyList-1.0.dtd">
<plist version="1.0">
<dict>
	<key>ARTICLE_NUMBER</key>
	<string>1888</string>
	<key>article_url</key>
	<string>https://support.apple.com/kb/DL1888</string>
	<key>url</key>
	<string>https://updates.cdn-apple.com/2019/cert/041-88763-20191011-6e70f498-9d39-420c-b11b-b252b17233e2/HewlettPackardPrinterDrivers.dmg</string>
	<key>verbose</key>
	<integer>3</integer>
	<key>version</key>
	<string>5.1</string>
</dict>
</plist>
```


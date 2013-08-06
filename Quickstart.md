# AutoPkg preview: Quickstart
### Quickstart instructions for the AutoPkg preview release

AutoPkg is a system for automatically preparing software for distribution to
managed clients. Recipes allow you to specify a series of simple actions which
combined together can perform complex tasks, similar to Automator workflows or
Unix pipes.


# Installation

To install AutoPkg, unpack the distribution and run

    `sudo ./install.sh`

This will set up a packaging server and a launchd job so regular users can create packages.


# Configuration

Set MUNKI_REPO in ~/Library/Preferences/com.googlecode.autopkg.plist if you want recipes to populate your munki repository. Has to be XML format for now as it's read with plistlib, and there's a sample file under Test/com.googlecode.autopkg.plist.


# Usage

    `/Library/AutoPkg/autopkg recipe.plist`


# Sample Recipes

A few recipes are included for your experimentation. The Munki directory contains recipes that import apps into a Munki repository. The Pkg directory contains recipes that create installer packages.

### Munki

- Adium.plist.
   Downloads the latest Adium binary and adds it to your munki repository.
- Firefox_SV.plist
   Downloads the latest sv_SE Firefox and adds it to your munki repository.
- Spotify.plist
   Downloads the latest Spotify binary and adds it to your munki repository.
- TextMate.plist
   Downloads the latest TextMate binary and adds it to your munki repository.
- VLC.plist
   Downloads the latest VLC binary and adds it to your munki repository.
### Pkg

- AdobeFlashPlayer.plist
   Downloads the latest Flash Player plugin, unpacks it and extracts the lzma'd plugin by patching the postinstall binary, and creates a vanilla installer pkg.
- Firefox_SV.plist/Firefox_EN.plist
   Downloads the latest Firefox and creates an installer package.
- VLC.plist
   Downloads the latest VLC binary and creates an installer package.
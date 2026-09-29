1. Unload and remove the AutoPkg Launch Daemons:

    ```bash
    sudo launchctl unload /Library/LaunchDaemons/com.github.autopkg.autopkginstalld.plist
    sudo launchctl unload /Library/LaunchDaemons/com.github.autopkg.autopkgserver.plist
    sudo rm /Library/LaunchDaemons/com.github.autopkg.autopkg*
    ```

2. Remove symlinks in /usr/local

    ```bash
    sudo rm -r /usr/local/autopkg
    sudo rm /usr/local/bin/autopkg
    ```

3. Remove the /Library/AutoPkg folder

    ```bash
    sudo rm -r /Library/AutoPkg
    ```

4. Forget the AutoPkg installation receipt:

    ```bash
    sudo pkgutil --forget com.github.autopkg.autopkg
    ```

5. (Optional) remove all recipe repos, overrides, the cache, and the recipe map:

    ```bash
    rm -r ~/Library/AutoPkg
    ```

6. (Optional) remove your AutoPkg preferences and GitHub token file (if any):

    ```bash
    defaults delete com.github.autopkg
    rm -f ~/.autopkg_gh_token
    ```

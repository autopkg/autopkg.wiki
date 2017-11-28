Notes on work-in-progress

I am working on adding support for Munki 3's repo plugins to autopkg's MunkiImporter and MakeCatalogs processors.

To play with what I have so far, you'll also need the Munki3dev branch of the Munki code, or a prebuilt version from here: https://munkibuilds.org/_branches/Munki3dev/

(You don't actually have to install the new Munki code; you can run it from any directory.)

New autopkg code is in the newmunkiimporter branch. Currently autopkglib/MunkiImporter.py is the only changed processor.  To test it, you may need to set some new preferences in com.github.autopkg:

Set MUNKILIB_DIR to the path containing the Munki3dev branch code. You do not need to set this if you have _installed_ the new code in /usr/local/munki. Otherwise, set it to something like /Users/Shared/munki.git/code/client, assuming your local git clone is at /Users/Shared/munki.git.

If you are testing anything other than the default FileRepo, set MUNKI_REPO_PLUGIN to the name of the Munki repo plugin you wish to use.

Set MUNKI_REPO to the repo URL; for example: http://munki.example.com:8080/api or file:///Users/Shared/munki_repo

These values are normally set in ~/Library/Preferences/com.github.autopkg, but you can also specify them at the command-line:

```
./autopkg run GoogleChrome.munki -k MUNKI_REPO=http://munki.example.com:8080/api \
                                 -k MUNKI_REPO_PLUGIN=MWA2APIRepo \
                                 -k MUNKILIB_DIR=/Users/Shared/munki.git/code/client
```

I've tested the FileRepo plugin and the MWA2APIRepo plugin. Not exhaustively; but basic functionality was tested.

I have not yet decided how to handle authentication. There's really no authentication standard for repo plugins; both FileRepo and MWA2APIRepo will prompt for credentials, but that's not going to be good for autopkg, especially when running a list of recipes or doing any other automation.

MWA2APIRepo will look for an environment variable holding an authorization token, but that's really just a base64-encoded HTTP Basic Authentication header:

```
bash-3.2$ MUNKIREPO_AUTHTOKEN="Basic XXXXXXXYYYYYYYZZZZZZZZ=="
bash-3.2$ export MUNKIREPO_AUTHTOKEN
bash-3.2$ ./autopkg run GoogleChrome.munki -vv -k extract_icon=YES
```

And yes, there's a new feature in the new MunkiImporter processor to extract and upload an icon to the repo.

Have fun, send feedback to the autopkg-discuss list, and let's see what we can build here.
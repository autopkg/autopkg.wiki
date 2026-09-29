### Using CodeSignatureVerifier In Your Recipe

The [CodeSignatureVerifier](https://github.com/autopkg/autopkg/wiki/Processor-CodeSignatureVerifier) processor was added to allow signature verification for both:

1. Installer packages (.pkg or .mpkg; .xip archives are checked the same way).

2. Application bundles (.app). This option is necessary since not all software is supplied as packages. Instead, software is commonly released for download 'bare' at the root of a zip archive. CodeSignatureVerifier can look inside a DMG mount, but zips must use the [Unarchiver](https://github.com/autopkg/autopkg/wiki/Processor-Unarchiver) processor first.

CodeSignatureVerifier runs only on macOS. As of AutoPkg 3.0.0 it fails with an error on other platforms instead of skipping verification.

Take into account the fact that both the computer running AutoPkg and the one that generates the required configuration settings should have the default `spctl` settings, meaning Gatekeeper allows apps from the App Store and those signed with an Apple-recognized Developer ID.

> [!NOTE]
> **AutoPkg 3.0.0 made several CodeSignatureVerifier arguments mandatory that were previously optional.** See the sections below for details. Recipes that omit `requirement` for app bundles or `expected_authority_names` for installer packages will now error rather than pass with weakened verification. The misspelled keys `requirements` and `expected_authorities`, which used to produce a warning, are now errors too.

#### Adding Application Bundle (.app) Verification To Your Recipe

For drag-drop apps downloaded as zip archives, you'd run `codesign --display -r- /path/to/App.app` and paste the entire output of the `designated` key into [the format below](https://github.com/autopkg/hjuutilainen-recipes/blob/9a064b9e84771bfa2cea3e47411d3191ac39774e/SmileOnMyMac/TextExpander.download.recipe#L33-L60) (with the precursor step of adding the Unarchiver processor as necessary).

Also notice the processors placement after an `EndOfCheckPhase` step below, so that folks who run AutoPkg in 'check-only' mode won't needlessly unarchive the app and verify its contents every time the recipe runs.

```xml
<dict>
    <key>Processor</key>
    <string>EndOfCheckPhase</string>
</dict>
<dict>
    <key>Processor</key>
    <string>Unarchiver</string>
    <key>Arguments</key>
    <dict>
        <key>archive_path</key>
        <string>%pathname%</string>
        <key>destination_path</key>
        <string>%RECIPE_CACHE_DIR%/%NAME%</string>
        <key>purge_destination</key>
        <true/>
    </dict>
</dict>
<dict>
    <key>Processor</key>
    <string>CodeSignatureVerifier</string>
    <key>Arguments</key>
    <dict>
        <key>input_path</key>
        <string>%RECIPE_CACHE_DIR%/%NAME%/TextExpander.app</string>
        <key>requirement</key>
        <string>anchor apple generic and identifier "com.smileonmymac.textexpander" and (certificate leaf[field.1.2.840.113635.100.6.1.9] /* exists */ or certificate 1[field.1.2.840.113635.100.6.2.6] /* exists */ and certificate leaf[field.1.2.840.113635.100.6.1.13] /* exists */ and certificate leaf[subject.OU] = "7PKJ6G4DXL")</string>
    </dict>
</dict>
```

Please note that even getting valid output from one part of an application does not guarantee all resources that are part of it will pass verification.

When `input_path` points inside a disk image (for example `%pathname%/Firefox*.app`), the part after the `.dmg` must be relative to the image. As of AutoPkg 3.0.0, a path inside a disk image that starts with `/` or contains `..`, or a glob or symlink that resolves outside the mounted image, is rejected.

> [!NOTE]
> `expected_authority_names` does not apply to app bundles. Supplying it as the only check for an app is an error; supplying it alongside `requirement` produces a warning that it is ignored.

#### Adding Package Installer (.pkg) Verification To Your Recipe

To check for a valid signature from a _package_, run this command: `pkgutil --check-signature /path/to/pkg` and fit it into [this format](https://github.com/autopkg/recipes/blob/1ee7e469866f172ef5d16f147724cb4434f8b001/GoogleChrome/GoogleChromePkg.download.recipe#L35-L49) (assuming, as in the example, it's pulled down from the vendor in a DMG, and therefore the `pathname` can essentially point to its mount):

```xml
<dict>   
    <key>Processor</key>   
    <string>CodeSignatureVerifier</string>   
    <key>Arguments</key>   
    <dict>   
        <key>input_path</key>   
        <string>%pathname%/Office*.*pkg</string>
        <key>expected_authority_names</key>
        <array>
            <string>Developer ID Installer: Microsoft Corporation (UBF8T346G9)</string>
            <string>Developer ID Certification Authority</string>
            <string>Apple Root CA</string>
        </array>
    </dict>
</dict>
```

> [!NOTE]
> `requirement` does not apply to installer packages. Supplying it as the only check for a `.pkg` is now an error; supplying it alongside `expected_authority_names` produces a warning that it is ignored. An empty `expected_authority_names` array is also an error.

### How Application bundle (.app) verification works

**CodeSignatureVerifier key:** `requirement` *(required as of AutoPkg 3.0.0)*

**Apple binary utility used:** `codesign`

**What AutoPkg does:**

1. Verifies the developer ID cert was issued by Apple.

2. Verifies a specific developer ID by checking the value in the OU field (or another designating expression in the requirement string). This prevents an attacker from tricking the user into trusting software signed by a different developer's cert.

Code signature verification for .app bundles uses the `codesign` tool, which first uses 'deep' verification to ensure all resources that make up the app are signed with [version 2 signatures](https://indiestack.com/2014/10/gatekeepers-opaque-whitelist/). This does not guarantee that trust will be evaluated, as no system policies are run within the tool itself to consult a chain of trust. (The requirement itself could be bypassed along with Gatekeeper, although it should cause failures instead of false-positives.)

**As of AutoPkg 3.0.0, a `requirement` string is mandatory for app bundle verification.** Previously, omitting it caused CodeSignatureVerifier to verify the bundle against its own designated requirement, which confirmed only that the code was signed by *someone* with a valid Developer ID — including a potential attacker. Recipes that omit `requirement` now fail with an error rather than passing with weakened verification. (A requirement passed via `-R` or `--test-requirement` in `codesign_additional_arguments` also counts.)

The requirement string should be copied from the app's designated requirement by running:

```bash
codesign --display -r- /path/to/App.app
```

Let's break down one of these requirement strings:

`anchor apple generic and identifier "com.hjuutilainen.MunkiAdmin" and (certificate leaf[field.1.2.840.113635.100.6.1.9] /* exists */ or certificate 1[field.1.2.840.113635.100.6.2.6] /* exists */ and certificate leaf[ field.1.2.840.113635.100.6.1.13] /* exists */ and certificate leaf[subject.OU] = "8XXWJ76X9Y")`

- `anchor apple generic` means that the code must be signed by Apple, including code signed using a signing certificate issued by Apple to other developers.
- `identifier "com.hjuutilainen.MunkiAdmin"` means that the unique identifier string embedded in the code signature is exactly equal to "com.hjuutilainen.MunkiAdmin".
- `certificate leaf[field.1.2.840.113635.100.6.1.9]` means that the leaf (the private Developer ID certificate) must have a particular field present.
- `certificate leaf[subject.OU] = "8XXWJ76X9Y"` means that the leaf must have a specific subject value of "8XXWJ76X9Y" in the Organizational Unit field.

### How installer package (.pkg) verification works

**CodeSignatureVerifier key:** `expected_authority_names` *(required as of AutoPkg 3.0.0)*

**Apple binary utility used:** `pkgutil` with the `--check-signature` flag

**What AutoPkg does:**

1. Checks that the package is signed by a root cert which is trusted by the System root store.

2. Checks the `expected_authority_names` array to make sure that the specific issuers we expect were used.

Installer package verification uses the `pkgutil` tool, which verifies that the item hasn't been tampered with and that it is trusted by the system as correctly signed with Apple at the root of trust. This check is done first and it must pass. Only if the package is valid and trusted with Apple as the root is the `expected_authority_names` array used and matched against the strings we'd get back after running `pkgutil`.

**As of AutoPkg 3.0.0, `expected_authority_names` is mandatory for installer package verification.** Previously, omitting it confirmed only that the package was signed by *any* Apple-trusted installer certificate — including a potential attacker's. Recipes that omit `expected_authority_names` now fail with an error.

### Strict verification

**As of AutoPkg 3.0.0, `strict_verification` defaults to `True`** (passes `--strict` to `codesign`). Previously the default was unset, which used codesign's own defaults. Setting it to `False` passes `--no-strict`.

Stricter checking may cause a small number of recipes to fail verification where they previously passed. If you encounter this, set `strict_verification` to `False` in the affected recipe or override as a targeted workaround:

```xml
<key>strict_verification</key>
<false/>
```

### Disabling CodeSignatureVerification In an Existing Recipe

It is possible to disable Code Signature Verification in an override or with the command line [`-k/--key`](https://github.com/autopkg/autopkg/wiki/Recipe-Overrides#command-line-the--k--key-option) option. If you want to do this on every run, create an override for the recipe in question and add the following key pair in the `Input` stanza:

```xml
        <key>DISABLE_CODE_SIGNATURE_VERIFICATION</key>
        <string>True</string>
```

The value listed as "True" in this example can be any non-empty value.

If you only want to disable the CodeSignatureVerification processor part for a single run, you can specify that option like this:

```bash
autopkg run -k DISABLE_CODE_SIGNATURE_VERIFICATION=1 [recipename]
```

> [!NOTE]
> As of AutoPkg 3.0.0, disabling verification always produces a warning at default verbosity (it was previously silent). `autopkg run` also warns up front when `DISABLE_CODE_SIGNATURE_VERIFICATION` is set globally via environment variable, recipe list, or `-k`/`--key`.

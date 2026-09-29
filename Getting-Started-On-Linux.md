> [!WARNING]
> AutoPkg on Linux is NOT officially supported. Not all functionality will work. See [[Platform Compatibility]] for what works where.

## Use Cases

Linux is often used to run AutoPkg in CI and in headless automation for non-packaging tasks that don't depend on macOS-native tools:

- Downloading cross-platform software (`URLDownloader`, `GitHubReleasesInfoProvider`, and similar)
- Recipe handling: `audit`, `make-override`, `new-recipe`
- Trust information: `update-trust-info` and `verify-trust-info`
- Building/refreshing the recipe map and adding/updating recipe repos (`repo-add`, `repo-update`, `generate-recipe-map`)

It is NOT suited to building or verifying macOS packages: anything that mounts a disk image, verifies a code signature, or builds a `.pkg` requires macOS, so recipes that use those processors (including recipes with a `CodeSignatureVerifier` step) fail on Linux.

## Prerequisites

- Python 3.10 or later and `pip`
- `git` (for `repo-add`/`repo-update`)
- A C toolchain and `libxml2`/`libxslt` development headers ONLY if you build dependencies from source (see install note below)

## Install

AutoPkg is not distributed as a Linux package; run it from a clone of the repository inside a virtual environment.

```bash
git clone https://github.com/autopkg/autopkg.git
cd autopkg
python3 -m venv .venv
source .venv/bin/activate
pip install --requirement requirements.in
```

> [!IMPORTANT]
> Install from **`requirements.in`** (or `.github/workflows/requirements.txt`, the pinned list AutoPkg's CI uses), not the top-level `requirements.txt`. The top-level file ends with `--no-binary :all:`, which forces every dependency (including `lxml`) to compile from source; that flag exists for building the macOS installer's bundled Python. `requirements.in` has the right platform markers (PyObjC is macOS-only) and installs from prebuilt wheels.

Run AutoPkg with the interpreter from your virtual environment:

```bash
python Code/autopkg version
```

## Configure preferences

On Linux, AutoPkg reads preferences from a JSON (or plist) file. **This file is not created automatically — you must create it.**

- Default location: `~/.config/Autopkg/config.json` (more precisely, the directory returned by `appdirs.user_config_dir("Autopkg", appauthor=False)`, which honors `XDG_CONFIG_HOME`). AutoPkg looks for `config.plist` first, then `config.json`.
- Until the file exists, preference changes (such as those `repo-add` makes) are not saved.

A minimal `config.json`:

```json
{
  "CACHE_DIR": "/home/youruser/.cache/autopkg",
  "RECIPE_SEARCH_DIRS": ["/home/youruser/autopkg-recipes"]
}
```

Path preferences you don't set fall back to the macOS defaults under `~/Library/AutoPkg` (for example `~/Library/AutoPkg/RecipeRepos` and `~/Library/AutoPkg/recipe_map.json`). Set `RECIPE_REPO_DIR`, `RECIPE_OVERRIDE_DIRS`, and `RECIPE_MAP_PATH` too if you want other locations. See [[Preferences]].

## Quick start

```bash
python Code/autopkg repo-add recipes
# A download recipe for cross-platform software completes on Linux:
python Code/autopkg run -v AutoPkg-Release.download
```

You may see warnings about `Foundation` imports failing — these are expected on Linux and affect only the macOS-specific processors.

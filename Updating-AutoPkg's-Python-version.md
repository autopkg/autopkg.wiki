The AutoPkg installer includes its own Python framework, built by the [AutoPkgGitMaster.pkg recipe](https://github.com/autopkg/recipes/blob/master/AutoPkg/AutoPkgGitMaster.pkg.recipe) using [relocatable-python](https://github.com/gregneagle/relocatable-python). The bundled version is the `PYTHON_VERSION` that `Scripts/make_new_release.py` passes to that recipe. In the commands below, replace `X.Y` and `X.Y.Z` with the target Python version.

# Where the Python version is set

Change these together when moving to a new Python version:

- The `PYTHON_VERSION` input of `AutoPkg/AutoPkgGitMaster.pkg.recipe` in the [recipes](https://github.com/autopkg/recipes) repo.
- The `PYTHON_VERSION=` value that `Scripts/make_new_release.py` passes to that recipe, which overrides the recipe's own value.
- The `--python-version` passed to `uv pip compile` in `Scripts/make_new_release.py` and `.github/workflows/update_requirements.yml`.
- The default version in `Scripts/python_universal_tester.sh`.
- The `python-version` matrix in `.github/workflows/tests.yaml`.
- The relocatable-python example in `CONTRIBUTING.md`.

# Updating requirements

`requirements.in` is the hand-maintained list of AutoPkg's direct dependencies, with comments explaining why each PyObjC framework is included. `requirements.txt` is a lockfile compiled from it; don't edit it by hand. After changing `requirements.in`, regenerate the lockfile from the repo root with [uv](https://docs.astral.sh/uv/):

```bash
uv pip compile requirements.in --universal --python-version X.Y --output-file requirements.txt
echo "--no-binary :all:" >> requirements.txt
```

The `--no-binary :all:` line makes pip build every package from source, so the bundled framework is universal (arm64 and x86_64).

Commit both files in the same pull request. The "Update requirements.txt" workflow fails a pull request whose `requirements.txt` doesn't match its `requirements.in`, and regenerates and commits the lockfile on pushes to `master`. `make_new_release.py` also recompiles the lockfile and prints a note if the result differs from the committed file.

# Building and testing a new framework

1. Clone <https://github.com/gregneagle/relocatable-python>
2. You will need some version of Python 3 already installed to use this. Either use the one from CLI Tools, or use Munki's Python. This example will use Munki's Python.
3. Call `make_relocatable_python_framework.py`, passing in AutoPkg's `requirements.txt` file:

    ```bash
    /usr/local/munki/munki-python make_relocatable_python_framework.py --pip-requirements=autopkg/requirements.txt --upgrade-pip --os-version=11 --python-version=X.Y.Z
    ```

4. Confirm that every library and executable in the framework is universal:

    ```bash
    autopkg/Scripts/python_universal_tester.sh X.Y Python.framework
    ```

5. Replace AutoPkg's framework with the new one:

    ```bash
    sudo rm -rf /Library/AutoPkg/Python3/Python.framework
    sudo cp -R Python.framework /Library/AutoPkg/Python3/
    ```

6. Run the [[unit tests|Running Unit Tests]].

7. Test some other AutoPkg functions:

    ```bash
    autopkg run Firefox.download
    ```

8. Test a package build using `AutoPkgGitMaster.pkg`. The recipe downloads AutoPkg from GitHub, so your changes must be pushed to a branch of the autopkg/autopkg repo:

    ```bash
    autopkg run AutoPkgGitMaster.pkg -vvvv -k BRANCH=your-branch -k PYTHON_VERSION=X.Y.Z
    ```

Unit testing helps us ensure that newly added features and major changes to the AutoPkg codebase do not introduce errors or unwanted behavior.

GitHub Actions runs the unit tests (the "Test AutoPkg" workflow in __.github/workflows/tests.yaml__) on macOS, Windows, and Linux with each Python version in its matrix, for pushes to `master` and `dev` and for pull requests targeting `dev` branches. Running them locally first catches failures before you open a pull request.

## Setup

1. Install AutoPkg and `git` if you haven't already.

2. Clone the AutoPkg repo to your local computer.

    ```bash
    git clone https://github.com/autopkg/autopkg.git
    ```

## Testing

1. Change to the __Scripts__ subdirectory within the repo.

    ```bash
    cd autopkg/Scripts
    ```

2. Run the test script.

    ```bash
    /usr/local/autopkg/python run_tests.py
    ```

    You should see output that displays the result of each test:

    ```text
    test_example (test_module.TestClass.test_example)
    Description of the test. ... ok
    ...etc...
    ```

## Code coverage

If the `coverage` module is installed in your AutoPkg Python environment, `run_tests.py` also records test coverage and writes `.coverage`, `htmlcov/`, and `coverage.xml` to the current directory. Install it with:

```bash
/usr/local/autopkg/python -m pip install -U coverage
```

To print a coverage summary after a test run, from the same directory:

```bash
/usr/local/autopkg/python -m coverage report
```

## Release script tests

`run_tests.py` only discovers tests in __Code/tests__. Tests for the release script's packaging checks live in __Scripts/test_release_packaging.py__; run them from the repo root after changing `make_new_release.py`:

```bash
/usr/local/autopkg/python Scripts/test_release_packaging.py
```

## End-to-end tests

The unit tests exercise functions in isolation. __Code/tests/e2e_tests.sh__ instead runs each AutoPkg verb as a real command against a real recipe repo clone, in an isolated temporary directory that it creates and removes itself. It is macOS only.

1. Change to the __Code/tests__ subdirectory within the repo.

    ```bash
    cd autopkg/Code/tests
    ```

1. Run the script.

    ```bash
    ./e2e_tests.sh
    ```

The script writes its own preferences file under `$TMPDIR`, so it will not read or modify your real AutoPkg preferences, cache, or recipe repos.

Continuous integration does not call this script, because it is macOS only and some of its verbs need root or network access. The "Run e2e tests" step in __.github/workflows/tests.yaml__ runs a cross-platform subset of the same verbs inline instead. Adding a verb to the script does not add it to CI.

## Comparing exit codes across branches

__Code/tests/e2e_compare_branch_exitcodes.py__ helps confirm that a feature or bugfix branch has not changed how recipes behave. It selects recipes at random from a path you provide, runs each one twice on a control branch (once without cache, once with) and twice again on an experimental branch, then reports any recipe whose exit codes differ between the two.

```bash
/usr/local/autopkg/python Code/tests/e2e_compare_branch_exitcodes.py --help
```

## Shared test helpers

Helpers used by more than one test module live in __Code/tests/\_\_init\_\_.py__:

* `get_processor_module()` imports a processor's module so that module-scoped functions can be patched.
* `load_autopkg_module()` loads the `autopkg` script as a module. The script has no `.py` extension, so it cannot be imported normally. The result is cached so that every test module shares one module object.
* `RecipeMapIsolation` is a mixin that points the recipe map at a temporary directory and resets the map and its module-level latches between tests.
* `DaemonHandlerContractTests` and `DaemonServerContractTests` hold the behavior shared by the `autopkgserver` and `autopkginstalld` daemons, which are near-copies of one another.

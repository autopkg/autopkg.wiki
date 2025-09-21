Unit testing helps us ensure that newly added features and major changes to the AutoPkg codebase do not introduce errors or unwanted behavior.

If you're contributing relatively minor changes to AutoPkg, you probably do not need to run unit tests. The steps below are for major contributions and/or future use in continuous integration pipelines.

## Setup

1. Install AutoPkg's (with embedded Python 3) and `git` if you haven't already.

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
    test_get_identifier_from_recipe_file_returns_identifier (tests.test_autopkglib.TestAutoPkg)
    get_identifier_from_recipe-file should return identifier. ... ok
    test_get_identifier_from_recipe_file_returns_none (tests.test_autopkglib.TestAutoPkg)
    get_identifier_from_recipe-file should return None if no identifier. ... ok
    ...etc...
    ```

## Code coverage

An alternate method to run unit tests while capturing test coverage information is as follows:

1. `cd` to the root level of the repo.

1. Run unit tests:

    ```bash
    /usr/local/autopkg/python -m coverage run -m unittest discover -vs Code
    ```

1. Generate code coverage reports:

    ```bash
    /usr/local/autopkg/python -m coverage report
    /usr/local/autopkg/python -m coverage html
    /usr/local/autopkg/python -m coverage xml
    ```

This requires the `coverage` module to be installed in your AutoPkg Python environment, which you can do with:

```bash
/usr/local/autopkg/python -m pip install -U coverage
```

# Developing Custom Processors

Custom processors are Python files with some specific boilerplate templates. You can run any Python code inside a custom processor, which means you can do just about anything in one.

## Basic Processor Structure

All processors are structured the same basic way:

* A custom processor class that inherits from `Processor` or `URLGetter`, with the same name as the `.py` file it lives in
* The class defines `description` (commonly `description = __doc__`), plus `input_variables` and `output_variables`, which determine what input is expected/required and what output is provided
* Every entry in `input_variables` must include a `required` key (`True` or `False`), and may include a `default`
* Only variables declared in `output_variables` are recorded in the run's results and receipts
* The class must have a `main()` method, which reads its inputs from and writes its outputs to `self.env`
* If you want to be able to execute a processor standalone (and not just within the context of running a recipe), you need to run `execute_shell()` at the bottom of the file

Look at the [Sample Custom Processor](https://github.com/autopkg/recipes/blob/master/SampleSharedProcessor/SampleSharedProcessor.py), which is a good example of the boilerplate:

```python
from autopkglib import Processor, ProcessorError

__all__ = ["SampleSharedProcessor"]


class SampleSharedProcessor(Processor):
    """This processor doesn't do anything useful. It is a demonstration of using
    a shared processor via a recipe repo."""

    description = __doc__
    input_variables = {
        "shared_processor_input_var": {
            "required": True,
            "description": "Test the use of an input variable in a shared processor.",
        }
    }
    output_variables = {
        "module_file_path": {"description": "Outputs this module's file path."}
    }

    def main(self):
        # do stuff here
        print("My custom processor!")


if __name__ == "__main__":
    PROCESSOR = SampleSharedProcessor()
    PROCESSOR.execute_shell()
```

You could copy and paste this boilerplate and just put your code into `main()`, and replace the input/output variables, and run it.

### Should I Inherit From Processor, or URLGetter?

If your custom processor needs to [download anything from the internet](https://github.com/autopkg/autopkg/wiki/Downloading-from-the-Internet-in-Custom-Processors), use `URLGetter` as your base class. Otherwise, use `Processor`.

## Where Do Custom Processors Go?

All processors must be within AutoPkg's search paths to be found.
Generally speaking, any custom processor needs to be in one of two places:

* Within the same folder as the recipes that use it, or one of their parent recipes (**most common**)
* In a shared folder with a stub recipe so it can be located by identifier (see [Shared Processors](https://github.com/autopkg/autopkg/wiki/Processor-Locations#shared-recipe-processors)). As of AutoPkg 3.0, a `RECIPE_ID/Processor` reference only loads from the named recipe's folder and fails with "Unknown processor" if it isn't found.

## How Do I Use It In a Recipe?

If the custom processor is in the same folder as the recipe, you can just use the class name directly in your recipe. Note that the `.py` source file name must match the class name exactly.

Example: recipes/Mozilla
[Firefox.download](https://github.com/autopkg/recipes/blob/master/Mozilla/Firefox.download.recipe) uses a custom processor [MozillaURLProvider](https://github.com/autopkg/recipes/blob/master/Mozilla/MozillaURLProvider.py). The processor invocation within the recipe [looks like this](https://github.com/autopkg/recipes/blob/master/Mozilla/Firefox.download.recipe#L29-L41):

```xml
        <dict>
            <key>Arguments</key>
            <dict>
                <key>product_name</key>
                <string>firefox</string>
                <key>release</key>
                <string>%RELEASE%</string>
                <key>locale</key>
                <string>%LOCALE%</string>
            </dict>
            <key>Processor</key>
            <string>MozillaURLProvider</string>
        </dict>
```

The `Processor` key simply calls `MozillaURLProvider`, which is also the [name of the custom processor class](https://github.com/autopkg/recipes/blob/master/Mozilla/MozillaURLProvider.py#L74).

See [Processor Locations](https://github.com/autopkg/autopkg/wiki/Processor-Locations) for more details.

## Compatibility Notes

### distutils removal (Python 3.12 / AutoPkg 3.1.0)

AutoPkg 3.1.0 plans to include Python 3.12, in which `distutils` has been removed from the standard library. A processor that imports anything from `distutils` (most commonly `distutils.version.LooseVersion`) will then fail to load with an `ImportError`.

For most version comparisons, use `APLooseVersion`. See [Migrating Custom Processors to Python 3](https://github.com/autopkg/autopkg/wiki/Migrating-Custom-Processors-to-Python-3#comparing-versions-use-aplooseversion) for the drop-in replacement.

## Running a Custom Processor Standalone

The Processor class comes with the convenience function `execute_shell()`. This function allows you to run a processor as a standalone script via the command line, which is helpful when developing, testing, or debugging a custom processor. (This is an advanced technique.)

The examples below use the core FindAndReplace processor from a clone of the AutoPkg source. To run your own processor against an installed copy of AutoPkg instead, point `PYTHONPATH` at `/Library/AutoPkg`:

```bash
PYTHONPATH=/Library/AutoPkg /usr/local/autopkg/python /path/to/MyProcessor.py --help
```

When run standalone, `self.env` contains only the variables you pass in. Variables that a recipe run would normally provide, such as `RECIPE_CACHE_DIR`, aren't set, so pass any your processor needs. Add `verbose=1` (or higher, for more detail) to see messages from `self.output()`.

### Getting help from a processor

The simplest way is to use the `processor-info` verb. Core processors can be given by name: `autopkg processor-info FindAndReplace`. For a custom processor, also name a recipe that uses it, so AutoPkg knows where to find it: `autopkg processor-info MozillaURLProvider --recipe Firefox.download`

As of AutoPkg 3.0, running a processor standalone with `-h` or `--help` (or with no arguments in an interactive terminal) prints its description and input and output variables.

```bash
# From within the AutoPkg repo root
PYTHONPATH=./Code /usr/local/autopkg/python Code/autopkglib/FindAndReplace.py --help
```

### Sample Usage - Command line arguments/variables

```bash
# From within the AutoPkg repo root
PYTHONPATH=./Code /usr/local/autopkg/python Code/autopkglib/FindAndReplace.py \
    input_string="Hello World" find="World" replace="AutoPkg"
```

### Sample Usage - Plist (Text)

The plist must be redirected or piped into the processor — running with no arguments in an interactive terminal prints help instead (see [Getting help from a processor](#getting-help-from-a-processor) above).

```bash
# From within the AutoPkg repo root
PYTHONPATH=./Code /usr/local/autopkg/python Code/autopkglib/FindAndReplace.py << 'EOF'
<?xml version="1.0" encoding="UTF-8"?>
<!DOCTYPE plist PUBLIC "-//Apple//DTD PLIST 1.0//EN" "http://www.apple.com/DTDs/PropertyList-1.0.dtd">
<plist version="1.0">
<dict>
    <key>input_string</key>
    <string>Hello World</string>
    <key>find</key>
    <string>World</string>
    <key>replace</key>
    <string>AutoPkg</string>
</dict>
</plist>
EOF
```

### Sample Usage - Plist (Generated)

```bash
# From within the AutoPkg repo root
PYTHONPATH=./Code /usr/local/autopkg/python -c "
import plistlib, sys
plistlib.dump({ 'input_string': 'Hello World', 'find': 'World', 'replace': 'AutoPkg', },
sys.stdout.buffer)" | PYTHONPATH=./Code /usr/local/autopkg/python Code/autopkglib/FindAndReplace.py
```

### Sample Output

Same for all three input methods above.

```xml
<?xml version="1.0" encoding="UTF-8"?>
<!DOCTYPE plist PUBLIC "-//Apple//DTD PLIST 1.0//EN" "http://www.apple.com/DTDs/PropertyList-1.0.dtd">
<plist version="1.0">
<dict>
	<key>find</key>
	<string>World</string>
	<key>input_string</key>
	<string>Hello World</string>
	<key>output_string</key>
	<string>Hello AutoPkg</string>
	<key>replace</key>
	<string>AutoPkg</string>
	<key>result_output_var_name</key>
	<string>output_string</string>
</dict>
</plist>
```

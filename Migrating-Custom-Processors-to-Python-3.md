> This page is a work in progress.

# Introduction
As AutoPkg migrates to Python 3, custom processors in recipe repos will also need to become compatible with Python  3. This document will attempt to explain some of the tasks you might need to do.

# Considerations
Since people out there in the real world might upgrade to AutoPkg 2 quickly or slowly, your custom processors should probably run on both Python 2 and 3.  
AutoPkg 2 is in beta as of the time of this writing, so moving to Python 3-only code at this time would probably be unwise. Waiting for the official AutoPkg 2 release to update your processors might also be unwise; other people might upgrade to AutoPkg 2 before your code is ready. Maintaining two versions of your processors (one for Python 2 and one for Python 3) could be painful, but more importantly, it would be difficult to use `autopkg repo-add` or `autopkg repo-update` to get the "right" version of a recipe repo compatible with whatever version of AutoPkg is in use.  
So the best approach currently is to update your processors with code compatible with Python 2 and 3.

# Tools

[python-modernize](https://python-modernize.readthedocs.io/en/latest/) is an excellent tool for adding Python 3 compatibility to existing Python 2 code, while maintaining Python 2 compatibility.

[pylint](https://pylint.readthedocs.io/en/latest/) is another tool to help you ensure your code is compatible with Python 3.

You can use `pip` to install these tools under your current Apple Python 2.7 install:
```
pip install modernize
pip install pylint
```

There is also an Apple installer package built by Greg Neagle for an event at Penn State MacAdmins 2019 that makes these two tools available: https://www.dropbox.com/s/nxk5uq8b1vg2xij/psumacpytools-1.0.pkg

# Guides

Here are a few guides outlining some strategies and techniques for making your code compatible with both Python 2 and 3:

* [The Conservative Python 3 Porting Guide](https://portingguide.readthedocs.io/en/latest/index.html)
* [Cheat Sheet: Writing Python 2-3 Compatible Code](https://python-future.org/compatible_idioms.html)

# Process

## Automatically generate Python 3 fixes
Run `python-modernize /path/to/SomeProcessor.py`  
`python-modernize`, when run without flags, generates a lot of output, including a UNIX diff-style output showing its suggested changes.

Here's an example, using an AutoPkg processor that I never published (and which is no longer useful):

```
$ python-modernize AamporterProcessor.py
 Loading the following fixers:
    lib2to3.fixes.fix_apply  (apply)
    <many lines of detail removed for clarity>
    libmodernize.fixes.fix_zip  (zip)
 Applying the following explicit transformations:
    (None)

RefactoringTool: Skipping optional fixer: idioms
RefactoringTool: Skipping optional fixer: set_literal
RefactoringTool: Skipping optional fixer: ws_comma
RefactoringTool: Refactored AamporterProcessor.py
--- AamporterProcessor.py	(original)
+++ AamporterProcessor.py	(refactored)
@@ -15,6 +15,8 @@
 # limitations under the License.
 """See docstring for AamporterProcessor class"""
 
+from __future__ import absolute_import
+from __future__ import print_function
 import os
 import subprocess
 import sys
@@ -57,9 +59,9 @@
                                 stdout=subprocess.PIPE,
                                 stderr=subprocess.PIPE)
         while proc.poll() == None:
-            print proc.stdout.readline().rstrip()
+            print(proc.stdout.readline().rstrip())
         if proc.poll() != 0:
-            print >> sys.stderr, proc.stderr
+            print(proc.stderr, file=sys.stderr)
         if 0:
             self.env['aamporter_processor_summary_result'] = {
                 'summary_text': 'The following new items were downloaded:',
RefactoringTool: Files that need to be modified:
RefactoringTool: AamporterProcessor.py
```

`python-modernize` would add

```
from __future__ import absolute_import
from __future__ import print_function
```

to the imports -- these imports make other Python imports behave as they do in Python 3, and make the `print` function from Python 3 replace the `print` statement from Python 2. `python-modernize` would also fix the `print` statements in the code to make them Python 3 compatible:

```
            print proc.stdout.readline().rstrip()
```
becomes
```
            print(proc.stdout.readline().rstrip())
```
and
```
            print >> sys.stderr, proc.stderr
```
becomes
```
            print(proc.stderr, file=sys.stderr)
```
That's the entire set of changes `python-modernize` would perform.

## Apply the automatically-generated Python fixes
If you accept the changes proposed by `python-modernize` (and until you get more experienced at this, you might as well), you can call the tool again with the `-w` flag to cause it to actually write its changes back to the original file:

```
python-modernize -w /path/to/SomeProcessor.py
```

`python-modernize` will create a backup of the unchanged file at `/path/to/SomeProcessor.py.bak`. If you have your Processors in a git repo (and you should), you may decide having these backups is unnecessary and just causes additional cleanup work. If so, you can tell `python-modernize` to skip creating backups using the `-n` flag:

```
python-modernize -w -n /path/to/SomeProcessor.py
```

## Double-check with PyLint
Run `pylint --py3k /path/to/SomeProcessor.py` to check the updated file for syntax that is not Python 3-compatible.

We'll use the `python-modernize`-updated AamporterProcessor as an example:

```
$ pylint --py3k AamporterProcessor.py
No config file found, using default configuration

------------------------------------
Your code has been rated at 10.00/10
```

`pylint` found nothing to complain about. If it had, you might need to do some additional work to make your code Python 3 compatible. 

## Testing

Now the hard part. You should test your updated processor with both AutoPkg 1.3.1 and AutoPkg 2. Just because the code _syntax_ is now compatible with both Python 2 and 3 does not guarantee it will _behave_ correctly/as desired under both Python 2 and 3.

> more documentation to come.

## Common issues

> more documentation to come.

# Additional info and Resources

* [Six documentation](https://six.readthedocs.io)
* [One porting case study](https://medium.com/@boxed/moving-a-large-and-old-codebase-to-python3-33a5a13f8c99)
* More to be added.
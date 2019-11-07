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

Yet to be written.

# Additional info and Resources

* [Six documentation](https://six.readthedocs.io)
* [One porting case study](https://medium.com/@boxed/moving-a-large-and-old-codebase-to-python3-33a5a13f8c99)
* More to be added.
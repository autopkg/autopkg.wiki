> This page is a work in progress.

# Introduction
As AutoPkg migrates to Python 3, custom processors in recipe repos will also need to become compatible with Python  3. This document will attempt to explain some of the tasks you might need to do.

# Considerations
Since people out there in the real world might upgrade to AutoPkg 2 quickly or slowly, your custom processors should probably run on both Python 2 and 3.  
AutoPkg 2 is in beta as of the time of this writing, so moving to Python 3-only code at this time would probably be unwise. Waiting for the official AutoPkg 2 release to update your processors might also be unwise; other people might upgrade to AutoPkg 2 before your code is ready. Maintaining two versions of your processors (one for Python 2 and one for Python 3) could be painful, but more importantly, it would be difficult to use `autopkg repo-add` or `autopkg repo-update` to get the "right" version of a recipe repo compatible with whatever version of AutoPkg is in use.  
So the best approach currently is to update your processors with code compatible with Python 2 and 3.

# Tools

# Process

# Additional info and Resources
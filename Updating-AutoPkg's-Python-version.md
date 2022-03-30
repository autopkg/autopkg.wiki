# Automatic build (if the requirements.txt file works correctly):
1. Clone https://github.com/gregneagle/relocatable-python
2. You will need some version of Python 3 already installed to use this. Either use the one from CLI Tools, or use Munki's Python. This example will use Munki's python.
3. Call "make_relocatable_python.py" using Python 3, passing in AutoPkg's requirements.txt file:
```
% /usr/local/munki/munki-python make_relocatable_python_framework.py --pip-requirements=autopkg/requirements.txt --upgrade-pip --os-version=11 --python-version=3.10.4 --cache
```

# Manual build:
1. Clone https://github.com/gregneagle/relocatable-python
2. You will need some version of Python 3 already installed to use this. Either use the one from CLI Tools, or use Munki's Python. This example will use Munki's python.
3. Call "make_relocatable_python.py" using Python 3 with no requirements file file:
```
% /usr/local/munki/munki-python make_relocatable_python_framework.py --upgrade-pip --os-version=11 --python-version=3.10.4 --cache
```
4. Open up the local Python framework:
```
cd Python.framework/Versions/current/bin
```
5. Install the listed requirements in the requirements.txt file with pip:
```
./pip3 install pyobjc xattrs X Y Z...
```
6. Freeze the pip requirements into a new file:
```
./pip3 freeze > new_requirements.txt
```
7. Manually edit the new requirements file to reflect system requirements:
```
#
# *nix Requirements
#
xattr==0.9.6; sys_platform == 'darwin' or sys_platform == 'linux'
#
# MacOS Requirements
#
pyobjc-core==8.4.1; sys_platform == 'darwin'
pyobjc-framework-Accounts==8.4.1; sys_platform == 'darwin'
...
#
# Windows Requirements
#
generateDS==2.35.24; sys_platform == 'win32'
```
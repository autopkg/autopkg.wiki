# CodeSignatureVerifier

## Description
Verifies application bundle or installer package signature

## Input Variables
- **DISABLE\_CODE\_SIGNATURE\_VERIFICATION:**
    - **required:** False
    - **description:** Skip this Processor step altogether. Typically this would be invoked using AutoPkg's defaults or via '--key' CLI options at the time of the run, rather than being defined explicitly within a recipe.
- **requirement:**
    - **required:** False
    - **description:** A requirement string to pass to codesign. This should always be set to the original designated requirement of the application and can be determined by running:
	$ codesign --display -r- <path\_to\_app>
- **expected\_authority\_names:**
    - **required:** False
    - **description:** An array of strings defining a list of expected certificate authority names. Complete list of the certificate name chain is required and it needs to be in the correct order. These can be determined by running: 
	$ codesign --display -vvvv <path\_to\_app>
	or
	$ pkgutil --check-signature <path\_to\_pkg>
- **input\_path:**
    - **required:** True
    - **description:** File path to an application bundle (.app) or installer package (.pkg or .mpkg). Can point to a globbed path inside a .dmg which will be mounted.

## Output Variables



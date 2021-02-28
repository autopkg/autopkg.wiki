# StopProcessingIf

## Description
Sets a variable to tell AutoPackager to stop processing a recipe if a
       predicate comparison evaluates to true.

## Input Variables
- **predicate:**
    - **required:** True
    - **description:** NSPredicate-style comparison against an environment key. See https://developer.apple.com/library/archive/documentation/Cocoa/Conceptual/Predicates/Articles/pSyntax.html

## Output Variables
- **stop\_processing\_recipe:**
    - **description:** Boolean. Should we stop processing the recipe?

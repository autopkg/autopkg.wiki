These are not prescriptive, but are offered as guidelines on how to make good development changes to any repo, not just AutoPkg.

### 1. Summary
Add enough context that anyone could look at that Pull Request in isolation and understand both what it is doing as well as how it fits into the broader work it is part of.

### 2. Test plan
- Include screenshots or output from the tool (AutoPkg) showing how it actually solves the problem/addresses the issue identified in the summary.
- Test every edge case you can think of (try listing them all out before testing)
- Ensure all tests, new and old, are passing
- Run tests locally first (see [[Running Unit Tests]])
- For AutoPkg itself, open pull requests against the `dev` branch. CI runs the unit tests on pull requests that target `dev` branches.

### 3. Size
Keep your PRs small (< 150 lines is a good benchmark). Maximum recommended size is < 300 lines. The smaller the PR, the easier it is to review which means the faster it can be merged.

PRs don’t have to be entire features. They can be small, incremental changes.
Try using interactive rebase (`git rebase -i`, with its `edit` and `pick` actions) to break down large commits into smaller ones.
Alternatively, try making local commits throughout the development process to make this step easier. It's generally better to submit more PRs with fewer commits at once than to try to stuff many changes all at once.

If the title of your PR (or summary) uses the word “and”, you can likely split it into multiple PRs.
E.g., a PR titled “Fix X and add Y” could be split into “Fix X” as one PR and “Add Y” as a second PR.

### 4. Push safety.

PRs must be organized in a way that ensures push safety. Each PR should be stable and able to run on its own. It should never be assumed that a PR can break the build in a way that is later fixed in a future PR. 

In addition, keep related test code in the same PR.

* A PR should be comfortably reviewable by a single person. 

### 5. Refactoring

The code quality without constant refactoring degrades over time. Therefore refactoring is a vital part of the development process. However, mixing significant refactoring with new development may cause problems during troubleshooting or while exploring git history.

Therefore, significant refactoring should go into a separate PR. 

However, minor refactoring (few lines worth, let's say roughly 1-7 lines of code worth) may be piggy-backed into a PR devoted to the new development.

### 6. Don’t introduce unused code.

If your PR introduces a new function, method, or component, include the code that uses it. 

If a diff gets too large (see the "Size" section), it's okay to introduce new code in one PR of a stack and use in another, as long as it's not going to sit unused indefinitely.

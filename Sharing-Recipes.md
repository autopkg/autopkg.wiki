So you've written your own recipes and want to share them? AutoPkg uses the [Boxen](https://github.com/boxen/our-boxen#sharing-boxen-modules) model to make it easy for people to add their repos to a common location. The AutoPkg GitHub organization will duplicate your repo and give you full access to the repo, and this means everyone's shared recipe repos will be listed under the AutoPkg org's [GitHub page](https://github.com/autopkg). The repo is still yours, you own the issues and pull requests, and are free to document the recipes as you wish. Note that this repo is a full standalone repo rather than a fork, because of differences with how [GitHub code search](https://help.github.com/en/github/searching-for-information-on-github/searching-code#considerations-for-code-search) works using forks.

Please first check the following in your own repo:

- That your recipes all have unique identifiers that follow the [identifier naming convention](Recipe-Writing-Guidelines#identifiers).
- That your repo doesn't contain any duplicate copies of recipes/processors from another repo. Your repo should contain your own recipes/processors only, not be a fork or copy of an existing repo like [autopkg/recipes](https://github.com/autopkg/recipes).

To migrate your repo to the AutoPkg org:

1. [Submit an issue](https://github.com/autopkg/autopkg/issues/new) requesting that we add/fork your repo. Please include the URL of the repo you wish us to fork!
1. We'll duplicate the repo, give it a name like "username-recipes," and give you full write access to the repo. Indicate whether you'd like a different name for the recipes (for example, if your repo has a specific collection or "category" of software).
1. Leave your original repo around, but update its README to give the new repo location and a warning that the recipes in the old repo will either go away or no longer be updated at their original location. There's no reason to keep the recipes around at the old location, and people using your old recipe repos will need to update their repos in AutoPkg with the new location.
1. If your old repo was added to AutoPkg using `repo-add`, then the simplest way to switch to using the new location is to `repo-delete` it and `repo-add` the new one:

```
autopkg repo-delete mygithubuser/my-old-recipes-repo
autopkg repo-add autopkg/my-new-recipes-repo
```
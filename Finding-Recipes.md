## Search verb

> [!TIP]
> **TIP: For more reliable search, upgrade to AutoPkg 2.9.0+.**
> This version includes a redesigned search feature that works quicker and more reliably than previous versions.

We encourage users who wish to share recipes they've written to [set up their own repo](Sharing-Recipes) within the [AutoPkg GitHub org](https://github.com/autopkg).

One can browse the website for recipes, but a much easier way to discover recipes is to use AutoPkg's `search` verb:

```bash
% autopkg search TeamViewerQS

Name                                          Repo                    Path
----                                          ----                    ----
TeamViewerQS.intune.recipe                    almenscorner-recipes    TeamViewer/TeamViewerQS.intune.recipe
TeamViewerQuickSupport.munki.recipe           hjuutilainen-recipes    TeamViewer/TeamViewerQuickSupport.munki.recipe
TeamViewerQuickSupport.pkg.recipe             hjuutilainen-recipes    TeamViewer/TeamViewerQuickSupport.pkg.recipe
TeamViewerQuickSupport.download.recipe        hjuutilainen-recipes    TeamViewer/TeamViewerQuickSupport.download.recipe
TeamViewerQSCustomMultiple.download.recipe    jannheider-recipes      TeamViewer/TeamViewerQSCustomMultiple.download.recipe
TeamViewerQSCustomMultiple.munki.recipe       jannheider-recipes      TeamViewer/TeamViewerQSCustomMultiple.munki.recipe
TeamViewerQS.pkg.recipe                       justinrummel-recipes    TeamViewer/TeamViewerQS.pkg.recipe
TeamViewerQSCustom.download.recipe            moofit-recipes          TeamViewer/TeamViewerQSCustom.download.recipe
TeamViewerQSCustom.pkg.recipe                 moofit-recipes          TeamViewer/TeamViewerQSCustom.pkg.recipe
TeamViewerQuickSupport.filewave.recipe        peshay-recipes          TeamViewer/TeamViewerQuickSupport.filewave.recipe
```

Refer to `autopkg search -h` for more specific help and additional options.

### How search works

This command is downloading and searching within a structured [search index](https://github.com/autopkg/index) of all recipes in the AutoPkg GitHub org. This index is [updated](https://github.com/autopkg/index/blob/main/.github/workflows/build.yml) on GitHub every 4 hours. The full index is redownloaded only when changes are available.

Note that this search is case- and punctuation-insensitive, and does not include results from repositories hosted outside of github.com/autopkg.

### Filtering search results

As with most shell commands, you can pipe the results into `grep` to further refine them. For example:

```bash
% autopkg search TeamViewerQS | grep munki
TeamViewerQuickSupport.munki.recipe           hjuutilainen-recipes    TeamViewer/TeamViewerQuickSupport.munki.recipe           
TeamViewerQSCustomMultiple.munki.recipe       jannheider-recipes      TeamViewer/TeamViewerQSCustomMultiple.munki.recipe
```

## AutoPkgWeb.com

If `autopkg search` does not find what you are looking for, consider using [autopkgweb.com](https://autopkgweb.com).

This website is maintained by a member of the community and is not affiliated with or under the control of the AutoPkg project maintainers, but might be a useful resource for people searching for recipes.

## GitHub code search

Alternatively, you can search for recipes directly on GitHub. Go to <https://github.com/autopkg>, and use the search field at the top, specifying you want to search the autopkg organization. You then may want to examine the "code" results of that search.

Here's an example search result URL: `https://github.com/search?q=org%3Aautopkg%20ThinLinc&type=code`

## I found a recipe, now what?

After locating one or more recipes you're interested in using, the typical next steps would be to:
1. If there are multiple results, compare the recipes to understand which best suits your organization's needs.
1. Use `autopkg repo-add <repo>` to [add the repository](https://github.com/autopkg/autopkg/wiki/Overview-of-Using-AutoPkg#add-recipe-repos) hosting the recipe to your local setup (if not already added).
1. Use `autopkg make-override <recipe>` to [create an override](https://github.com/autopkg/autopkg/wiki/Overview-of-Using-AutoPkg#create-overrides) of the recipe which you can customize and run as needed.

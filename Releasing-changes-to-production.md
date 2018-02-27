We aim to release changes to the live site (https://revenuedata.doi.gov/) regularly. This generally follows a pretty simple process:

## Decide to release

We often decide to release at the end of a sprint, when a new feature is ready to go live, or when a bug has been fixed. Before starting the release process, make sure any pull requests that should be part of the release are merged.

## Release to staging

1. Change the version number in `_config.yml`
1. Open a PR from `dev` to `staging`
2. Review changes, commits, and the preview to make sure everything looks as expected
3. Fill in the PR description with a list of changes (with links to each of the issues the changes address)
4. Once all looks well, merge!

## Review the site on staging

_Sometimes this review happens concurrently with the prior and/or following steps._

Use the [Federalist preview link for the staging branch](https://federalist-proxy.app.cloud.gov/preview/18f/doi-extractives-data/staging/) to carefully review the site and make sure only the expected things have changed.

- It can be helpful to have the live site open in another window for visual regression testing.
- Check different layouts and interactions, including the homepage, [explore data pages](https://federalist-proxy.app.cloud.gov/preview/18f/doi-extractives-data/staging/explore/), and a [range](https://federalist-proxy.app.cloud.gov/preview/18f/doi-extractives-data/staging/how-it-works/offshore-oil-gas/) of [other](https://federalist-proxy.app.cloud.gov/preview/18f/doi-extractives-data/staging/how-it-works/federal-revenue-by-company/2016/) [templates](https://federalist-proxy.app.cloud.gov/preview/18f/doi-extractives-data/staging/case-studies/).
- Make sure data is still present and unchanged (or changed only in expected ways).

## Release to the live site

1. Open a pull request from `staging` to `master`
2. Copy your list of changes and issues from the PR to `staging`
3. Do a final review of changes, commits, and the Federalist preview to make sure everything still looks as expected
4. Draft [a release](https://github.com/18F/doi-extractives-data/releases), drawing heavily from your list of changes/issues
5. Merge to `master`
6. Publish your release
7. Make sure Federalist successfully built the site and verify that the changes are live as expected (can take 5-10 minutes)

## Celebrate!

## Appendix: things to check while reviewing changes

**For all of the things below, compare against the live site, looking for NEW issues or bugs introduced with the in-review PR.** If you notice additional bugs that are shared between the live site and new PR, those don't need to be resolved before merging — open a new issue to describe the issue, and prioritize it for future sprints.

- Check that spacing and linebreaks haven't changed (this is an easy way to spot unexpected CSS ramifications).
- Check that maps are appearing, shaded the same, and have hover behavior.
- Check several types of location profile pages to ensure data and liquid templates are working as expected. This often includes:
    + An offshore area
    + An opt-in state (AK, WY, MT, CO)
    + Non-opt-in state with lots of extractives (e.g. TX, ND, CA, UT, AZ)
    + State with some but minimal extractives (anything where extractives account for <1% of GDP)
    + State with no data in areas (ME, MA, DC)
- Check bar graphs: is there data? is the data the same? is hover behavior working?
- Check county/offshore area maps: does hover behavior work? do detail tables open?
- Open and close glossary links in a few places and test glossary search.
- Use links, maps, and dropdowns to navigate between pages and validate they all still work.
- View both tabs of the megachart on state profile pages.
- Review some content or custom layout pages:
    + About
    + How it works
    + Diving graphics
    + Case studies overview
    + Individual case study
    + Downloads
- Outlier layouts
    + Federal revenue by company
    + Reconciliation
- Search

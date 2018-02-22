We aim to release changes to the live site (https://revenuedata.doi.gov/) regularly. This generally follows a pretty simple process:

## Decide to release

We often decide to release at the end of a sprint, when a new feature is ready to go live, or when a bug has been fixed. Before starting the release process, make sure any pull requests that should be part of the release are merged.

## Release to staging

1. Open a PR from `dev` to `staging`
2. Review changes, commits, and the preview to make sure everything looks as expected
3. Fill in the PR description with a list of changes (with links to each of the issues the changes address)
4. Once all looks well, merge!

## Review the site on staging

_Sometimes this review happens concurrently with the prior and/or following steps._

Use the [Federalist preview link for the staging branch](https://federalist-proxy.app.cloud.gov/preview/18f/doi-extractives-data/staging/) to carefully review the site and make sure only the expected things have changed.

- It can be helpful to have the live site open in another window for visual regression testing (which is particularly handy for spotting data changes in the data pages).
- Check different templates and interactions, including the homepage, [explore data pages](https://federalist-proxy.app.cloud.gov/preview/18f/doi-extractives-data/staging/explore/), and a range of other templates.
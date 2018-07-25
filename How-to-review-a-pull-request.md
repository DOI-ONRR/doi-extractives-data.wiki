[Pull requests](https://github.com/18F/doi-extractives-data/pulls) (PRs) happen when we want to merge a working branch into another branch. Many of our pull requests merge new features or fixes into `dev`. We also use pull requests to release changes by merging to `staging` (for final checks), then `master` (the live site).

We use PRs to review, validate, and discuss work. We sometimes use work-in-progress PRs, denoted by `WIP`, to share and collaborate on ongoing work before we're ready to merge.

For PRs that are potentially ready for merging, there are some steps we generally follow to make sure all goes well.

## Reviewing a PR

### Basic steps

- Did CircleCI tests pass? Did the site build in Federalist? (These can take 2-10 minutes, so don't panic if they're not immediate.) If either failed, proceed with extra caution and pull in a technical reviewer.
- Click on the preview link (either in the PR summary or by clicking "details" next to the Federalist build tracker below). (If there’s no preview link, use the format `https://federalist-proxy.app.cloud.gov/preview/18f/doi-extractives-data/BRANCH-NAME/` to find the preview.) Does everything look as you expect? If you expect widespread changes (or are worried there may be unintentionally widespread changes), [here's a list of what to check](https://github.com/18F/doi-extractives-data/wiki/Releasing-changes-to-production#appendix-things-to-check-while-reviewing-changes).
- Navigate to any pages in the preview you expect to be different because of the changes, and verify that the changes look right. Also check any pages that might be incidentally affected, and make sure they look as you expect (especially for style or template changes).
- Look at the "Files changed" tab in the pull request. Are these the files you expect to have changed? Do the changes make sense and seem intentional? If there is an unexpectedly long list of files changed (for instance, 259 files changed for a typo fix), pull in a technical reviewer and check with the person who opened the PR. If the change includes a data update, make sure the appropriate yml files have changed.

### Additional checks for refactoring, data changes, or anything that might have wider-reaching effects

- If any data has changed, check both national and state-level pages. If templates have changed, check several pages that rely on the templates. For instance, if data or explore-data templates have changed, check states with very different data (i.e. KS, ME, TX, and AK) to make sure they all look right.
- Sometimes, I find it helpful to open up _both_ the current site (either the live version or on dev), and compare the preview side-by-side. This is especially useful for style changes, to ensure the styles cascade appropriately.

## After reviewing

**If you're comfortable the changes are ready to merge:**

- click "Add your review" and approve the changes
- or comment to say it looks good
- and/or merge the PR (should be done by product manager or acting product manager)
- After the PR is merged, delete the temporary/working branch (unless it’s `dev` or `staging`, which don’t get deleted)

**If you see something that needs work, or you think it needs additional review, you might:**

- use "Add your review" to request changes
- add a reviewer
- comment with a note about what should change
- comment to tag an additional reviewer
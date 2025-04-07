# Welcome to the cosmetology_webapp wiki!

Let's use this wiki to keep all of our documentation related to the planning of this project.

Here's a summary of how we'll organize ourselves for this project:

## Agile Workflow

* We follow an Agile process focused on collaboration, iteration, and delivering working software.
* All work is tracked in GitHub Issues — no task should be done without a corresponding issue.
* We use a [Kanban board](https://github.com/orgs/ACCDjangoGirls/projects/3) to visualize progress and plan our work.
* Daily standups are held to keep the team aligned and identify blockers.

## Use This Wiki

* We'll use this wiki to document all of our design decisions.
* For consistency, let's follow this structure [Exemplar page here](https://github.com/ACCDjangoGirls/cosmetology_webapp/wiki/2025_03_27_Model_Planning):
     * All files pages should follow this naming convention: `yyyy_mm_dd_title`
     * In the page, include the name of the people who contributed to the content on the page

## Branch-Based Development

* Each task/issue is implemented on a feature branch, created from main.
* Branches must follow the naming convention: `###-short-description` (Example: `123-login-form`)
* Every branch must correspond to exactly one GitHub Issue, and vice versa.
* Developers should open a Pull Request (PR) when their task is ready for review.

## Pull Request Norms

* All PRs will be reviewed live by the entire team before merging.
* We do whole-group code reviews to build shared understanding and improve code quality. Although we're critiquing each-other's code in these reviews, we approach them with respect and a growth mindset!
* Before requesting a review, developers must:
     * Ensure their branch is up to date with main (`git merge main`)
     * Confirm that the code works
     * Link the PR to the corresponding GitHub Issue using [the closes keyword](https://docs.github.com/en/get-started/writing-on-github/working-with-advanced-formatting/using-keywords-in-issues-and-pull-requests)

## Code Review Procedure

* We check whether the branch is up to date with main before merging.
* If it’s out of date:
     * The developer should run `git merge main` and push the updated branch.
     * We resume the review once the branch is current and all issues are resolved.
* Only one PR is merged at a time to avoid conflicts.

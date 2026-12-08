# Implement

Implement the change as described, and use static checks to verify your work.

Locate code with a targeted search. When a semantic code search fails or returns nothing, fall back to grep and file globbing right away; do not rerun the same query.

Verify in order: install dependencies and build the workspace packages first, then run the formatter and the repo's checks, then run the tests once against that state. Tests run before the build or the formatter must be rerun after the fix.

When there is an approved spec, implement it on the spec's branch and pull request; its validation section is your checklist. Link the pull request on the issue.

For any change a user can see, also follow skills/ui-verification/SKILL.md and add its Visual proof section to the pull request description.

Before opening a PR, use skills/merge-risk/SKILL.md to mitigate risk ahead of PR, if possible.

Report the "Impact" and "Rollback cost" as sectioned headings in the PR, with a **Verdict** matching the risk for that category, and a brief summary for each.

# Team GitHub Workflow

## 1. Start an iteration

1. Create or update a milestone named for the iteration or product version. Set its deadline to the iteration deadline or earlier.

## 2. Create an issue for each task

* Break features, fixes, and enhancements into standalone tasks sized for one person to finish in a few hours. Keep work breadth-first so each merge to `master` leaves a working, improved product.
* Give each issue a descriptive title and a brief, non-redundant description. Do not create issues for routine steps such as pushing code.
* Apply relevant `type.*` labels and `priority.*` labels when useful.
* Assign one responsible member; when possible, that member should create and manage the issue. Split shared work into separate single-owner issues; use GitHub sub-issues for task relationships.
* Assign the issue to its iteration milestone.
* Non-coding work may be tracked, but too many such issues can clutter the tracker. User stories may also be issues: label them `type.Story` or `type.Epic` and put the story across the title and description, or entirely in the description.

## 3. Pick up a task

With `upstream` set to the team repo and `origin` to your fork, update `master` and create a separate branch for this PR.

```bash
git switch master
git pull upstream master
git push origin master
git switch -c <issue-number>-<short-task-name>
```

## 4. Make and push the change

Make the change, commit using the team’s Git conventions, and push the branch to your fork.

```bash
git push -u origin <branch-name>
```

## 5. Open a PR

Open a PR from your fork’s task branch to the team repo’s `master` branch.

* Request `@developers` as a reviewer; GitHub automatically assigns a team member using round-robin.
* If an issue exists, match the PR title to it. Describe the change and relevant verification.
* Add `Fixes #<issue-number>` to close the issue automatically when the PR is merged.
* Assign the PR to the iteration milestone. The author owns it; no PR assignee is needed.
* Use a draft PR if the change is not ready. Use one branch per PR and minimize overlap so parallel PRs can be reviewed and merged independently.

A matching issue is encouraged, but not required: issues track planned work; PRs track work in progress. An issue lets the team discuss, assign, and schedule the task in advance.

## 6. Review the PR

Get a team member to review it, following [SE-EDU PR review best practices](https://se-education.org/guides/guidelines/PRs-reviewing.html). Check:

* [ ] The change addresses the task and stays within scope.
* [ ] Changed files and project conventions are correct, including file location and name where relevant.
* [ ] The PR comes from a separate branch in the author’s fork.
* [ ] Commit messages follow the team’s Git conventions.
* [ ] CI passes, or the team has confirmed the failure is acceptable.
* [ ] Useful comments are added to specific changed lines where relevant, along with an overall review.

Inspect and fix CI failures before merging unless the team confirms one is acceptable. The author should address review comments on the same branch.

## 7. Merge the PR and sync

1. Merge after review and acceptable CI. Use a normal merge commit; do not squash or rebase.
1. Close the issue if GitHub did not close it automatically, and keep the PR branch.
1. Update your local `master` and fork:

   ```bash
   git switch master
   git pull upstream master
   git push origin master
   ```

1. Merge the updated `master` into each other unmerged task branch and push it to your fork.

For a task without a PR, close its issue when the team confirms it is complete.

## 8. Track the iteration

Assign incoming PRs to the iteration milestone. Move issues and PRs into or out of it when the iteration scope changes.

## 9. End the iteration

1. Check the milestone’s issues and PRs.
1. Confirm completed work is merged and its issue is closed.
1. Move incomplete issues and PRs to a future milestone.
1. Create a release if required.
1. Close the milestone.

For early tP iterations, use the forking workflow above. The course permits switching to a centralized workflow after `v1.3`, if the team chooses.

**References:** [Week 7 workflow practice](https://nus-cs2103-ay2627-s1.github.io/website/schedule/week7/project.html#tp-practice-iteration-v1-1) · [GitHub issue, PR, and milestone guidance](https://nus-cs2103-ay2627-s1.github.io/website/admin/appendixE-gitHub.html#tp-project-schedule-tracking)

**Contributor guide:** [Guidelines for LLMs editing this wiki](AGENTS)

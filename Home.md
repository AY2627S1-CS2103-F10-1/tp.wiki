# Team GitHub Workflow

## 1. Start an iteration

1. Create or update a milestone named for the iteration or product version. Set its deadline to the course deadline or earlier.
2. Break the work into small, standalone tasks that one person can own.
3. Create an issue for each task. Give it a descriptive title, add a brief description if needed, apply relevant type and priority labels, assign an owner, and assign the iteration milestone.

## 2. Pick up a task

`upstream` should point to the team repo; `origin` should point to your fork. Update your local `master` and fork, then create a separate branch for this task’s PR.

```bash
git switch master
git pull upstream master
git push origin master
git switch -c <issue-number>-<short-task-name>
```

## 3. Make and push the change

Make the change, commit it using the team’s Git conventions, and push the branch to your fork.

```bash
git push -u origin <branch-name>
```

## 4. Open a PR

Open a PR from your fork’s task branch to the team repo’s `master` branch.

- Match the PR title to the issue title.
- Describe the change and relevant verification.
- Add `Fixes #<issue-number>` to close the issue automatically when the PR is merged.
- Assign the PR to the iteration milestone. The author is its owner; no PR assignee is needed.
- Use a draft PR if the change is not ready to merge. Use a separate branch for each PR.

## 5. Review the PR

Get a team member to review it. The reviewer checks:

- [ ] The change addresses the task and stays within its scope.
- [ ] Changed files and project conventions are correct (for example, file location and name).
- [ ] The PR comes from a separate branch in the author’s fork.
- [ ] Commit messages follow the team’s Git conventions.
- [ ] CI passes, or the team has confirmed the failure is acceptable.
- [ ] Useful comments are added to specific changed lines where relevant, along with an overall review.

If CI fails, inspect the failure and fix it before merging, unless the team confirms the failure is acceptable. The author should push requested fixes to the same branch.

## 6. Merge the PR and sync

1. Merge only after review and acceptable CI. Use a normal merge commit; do not squash or rebase.
2. Close the issue if GitHub did not close it automatically.
3. Keep the branch used by the PR.
4. Update your local `master` and fork:

   ```bash
   git switch master
   git pull upstream master
   git push origin master
   ```

5. For each other unmerged task branch, merge the updated `master` into it and push it to your fork.

For a task that does not need a PR, close its issue when the task is complete and confirmed by the team.

## 7. Track the iteration

Assign incoming PRs to the iteration milestone. If the plan changes, move issues and PRs into or out of the milestone to match the current iteration scope.

## 8. End the iteration

1. Check the milestone’s issues and PRs.
2. Confirm completed work is merged and its issue is closed.
3. Move incomplete issues and PRs to a future milestone.
4. Create a release if the iteration requires one.
5. Close the milestone.

For early tP iterations, use the forking workflow above. The course permits switching to a centralized workflow after `v1.3`, if the team chooses.

**References:** [Week 7 workflow practice](https://nus-cs2103-ay2627-s1.github.io/website/schedule/week7/project.html#tp-practice-iteration-v1-1) · [GitHub issue, PR, and milestone guidance](https://nus-cs2103-ay2627-s1.github.io/website/admin/appendixE-gitHub.html#tp-project-schedule-tracking)

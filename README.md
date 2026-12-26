# mike-bronner/.github

This repository holds the board settings in `.workbench-board.yml` and the workflows that keep the board current.

## Board workflows

- `.github/workflows/board-chores.yml` runs all board chores on a schedule: Flare errors, new issues and stale claims. GitHub can start a scheduled run late or skip it.
- `.github/workflows/board-issues.yml` is a shared workflow that runs only the `board` chore. Each served repository holds a short caller, `.github/workflows/board-issues.yml`, that calls it when an issue is opened, reopened or transferred, or when a person starts it by hand. That way a new issue reaches the board within minutes.

Who starts a run:

- Any person who opens, reopens or transfers an issue in a served repository, or who starts the workflow by hand there.
- When a person transfers an issue, GitHub sends an opened event to the destination repository. The run there adds the transferred issue.
- A bot's action also gives a "Board issues" run, but its job is skipped and the run reads nothing. The scheduled `flare` chore opens issues as the build App, so each Flare issue gives such a skipped run. That is normal. A person's action on a bot's issue gives a run that works.

What one run reads:

- A run reads only the open issues of the repository that called it, up to the newest 500. It adds those that are not on the board yet, at most 50 in one run. Its log names no other repository.
- One run at a time works in each repository, and one more waits. A newer waiting run replaces an older one. The waiting run reads the repository after the working run ends, so it also adds the issues of the runs it replaced.

When a missed issue is added:

- An issue that the agents open through `create_issue`, or that the `flare` chore opens, goes onto the board when it is created.
- An issue from another bot, an issue reopened or transferred by a bot, and an issue that a failed run left out wait for the next run in the same repository. At the latest, the next scheduled run of `board-chores.yml` adds it, because that run reads every served repository.

Each served repository needs the secret `BUILD_APP_KEY`.

## Turn the new-issue workflow off

Each caller reads the Actions variable `BOARD_ISSUES`. The value `off` stops it. Any other value, or no variable, leaves it on. The scheduled `board-chores.yml` does not read the variable, so it keeps running.

- **One repository:** set the variable on that repository.

  ```sh
  gh variable set BOARD_ISSUES --body off --repo mike-bronner/<repo>
  ```

  To turn it on again, run `gh variable delete BOARD_ISSUES --repo mike-bronner/<repo>`.

- **All served repositories:** set the variable on the organization, for all repositories.

  ```sh
  gh variable set BOARD_ISSUES --body off --org mike-bronner --visibility all
  ```

  To turn them on again, run `gh variable delete BOARD_ISSUES --org mike-bronner`. A repository variable takes precedence over the organization variable of the same name. So a repository that sets `BOARD_ISSUES` to another value keeps running. Delete its variable first.

- **All served repositories, with one commit:** in `.github/workflows/board-issues.yml` of this repository, set the job's `if:` to `false` and merge the change. Every caller calls this file from the default branch, so the change takes effect at once. Revert the commit to turn them on again.

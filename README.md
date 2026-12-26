# mike-bronner/.github

This repository holds the board settings in `.workbench-board.yml` and the workflows that keep the board current.

## Board workflows

- `.github/workflows/board-chores.yml` runs all board chores on a schedule: Flare errors, new issues and stale claims. GitHub can start a scheduled run late or skip it.
- `.github/workflows/board-issues.yml` is a shared workflow that runs only the `board` chore. Each served repository holds a short caller, `.github/workflows/board-issues.yml`, that calls it when an issue is opened, reopened or transferred, or when a person starts it by hand. That way a new issue reaches the board within minutes.

The shared workflow runs the chore only in these cases:

- A person starts it by hand.
- The issue's author is an owner, member or collaborator of the repository.

Other issues reach the board in other ways:

- An issue that the agents open through `create_issue`, or that the `flare` chore opens, goes onto the board when it is created.
- An issue from any other account, or from another bot, waits for the next run of the `board` chore. Each run reads all served repositories, so a run that another issue starts in any of them adds it too. At the latest, the next scheduled run adds it.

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

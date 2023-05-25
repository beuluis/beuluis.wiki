The following will describe how I configure repositories to work with my workflows. This documentation aims to document the GitHub specific parts like actions, secrets etc.

## Public NPM packages

### GitHub actions

Using GitHub actions to run and enable my npm workflow. It is using [reusable-workflows](https://github.com/beuluis/reusable-workflows) a good usage example is [nestjs-chatter-patrol](https://github.com/beuluis/nestjs-chatter-patrol/tree/main/.github/workflows).

#### Secrets

| Name        | Description                                       |
| ----------- | ------------------------------------------------- |
| `NPM_TOKEN` | NPM token with access rights to publish packages. |

#### Environments

| Name     | Description                                                                   | Configuration     |
| -------- | ----------------------------------------------------------------------------- | ----------------- |
| `latest` | Released build.                                                               | GitHub's defaults |
| `next`   | Maybe unstable builds. Builded when a commit is pushed to the default branch. | GitHub's defaults |

### General

| Name                                  | Value  |
| ------------------------------------- | ------ |
| `Automatically delete head branches ` | `true` |

### Branch protection rules

#### `main`

Not specified rules means I use the default.

| Name                                                               | Value  |
| ------------------------------------------------------------------ | ------ |
| `Require a pull request before merging`                            | `true` |
| `Dismiss stale pull request approvals when new commits are pushed` | `true` |
| `Require status checks to pass before merging`                     | `true` |
| `Require branches to be up to date before merging`                 | `true` |
| `Require conversation resolution before merging`                   | `true` |
| `Require linear history`                                           | `true` |
| `Do not allow bypassing the above settings`                        | `true` |

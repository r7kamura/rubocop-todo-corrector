# rubocop-todo-corrector

[Custom action](https://docs.github.com/en//actions/creating-actions/about-custom-actions) to create a pull request that autocorrects offenses in .rubocop_todo.yml per cop.

## Usage

Add the following workflow file to manually run the action:

```yaml
# .github/workflows/rubocop-todo-corrector.yml
name: rubocop-todo-corrector

on:
  workflow_dispatch:

jobs:
  run:
    runs-on: ubuntu-latest
    steps:
      - uses: r7kamura/rubocop-todo-corrector@v1
```

Now you can run it via actions page:

![](images/workflow.png)

After the action is complete, a pull request is created as follows:

![](images/pull-request.png)

## Automatic running

By adding `on.pull_request` event to the workflow, you can automatically run it when all other labeled pull requests are merged or closed.

```diff
 name: rubocop-todo-corrector

 on:
+  pull_request:
+     types:
+       - closed
   workflow_dispatch:
     inputs:
       cop_name:
         description: Pass cop name if you want to pick a specific cop.
         required: false
         type: string
       ignore:
         description: Check this with cop_name if you want to ignore a specific cop.
         required: false
         type: boolean
 jobs:
   run:
     runs-on: ubuntu-latest
     steps:
       - uses: r7kamura/rubocop-todo-corrector@v0
         with:
           ignore: ${{ inputs.ignore }}
+          label: rubocop-todo-corrector
```

Note that the `label` input is required to use this feature.

**Don't forget to create the label** on your repository before you run the action.

![label](images/label.png)

## Inputs

- `auto_merge`: Optional. Pass `"true"` if you want it to run `gh pr merge --auto --merge` after creating a pull request.
- `cop_name`: Optional. Pass cop name if you want to pick a specific cop (e.g. `"Style/NegatedIf"`). Required if `ignore` is `"true"`.
- `gh_pr_create_options`: Optional. Additional options for `gh pr create` command (e.g. `"--reviewer r7kamura --draft"`).
- `github_token`: Optional. GitHub access token for GitHub API calls.

  It uses the default GitHub access token, so it usually works well as is without any additional configuration. However, there is a known issue that the default access token does not have `workflow` scope, so the pull request created by this action cannot run other GitHub Actions workflows. In that case, pass a custom access token with this option.

  If a personal access token is used, the permission would look like this:

  - repo
  - workflow

  If you use GitHub App to generate access tokens, the permission would look like this:

  - Actions: Read/Write
  - Contents: Read/Write
  - Issues: Read (necessary for [GitHub API permission bug](https://github.com/cli/cli/issues/5986))
  - Members: Read (optional for reviewer assignment)
  - Pull Requests: Read/Write

- `ignore`: Optional. Pass `"true"` if you want to create a pull request to ignore a specific cop instead, by appending the specified `cop_name` to `.rubocop_todo_corrector_ignore`. You can also ignore specific cops by adding a file named `.rubocop_todo_corrector_ignore` to your repository (see [rubocop_todo_corrector](https://github.com/r7kamura/rubocop_todo_corrector#rubocop_todo_corrector_ignore)).
- `label`: Optional. Pull request label name (e.g. `"rubocop-todo-corrector"`).
- `mode`: Default: `"random"`. Mode to select autocorrected cop. Choose from `"first"`, `"last"`, `"least_occurred"`, `"most_occurred"`, and `"random"`.
- `only_safe`: Optional. Pass `"false"` if you want it to include unsafe autocorrection.
- `working_directory`: Optional. Specify working directory. Default: `"."`.

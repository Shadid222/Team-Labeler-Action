# Team Labeler Action

Label your pull requests based on the author name.

## Overview

This repository provides a **GitHub action** that automatically applies a **team label** to a **pull request** based on the author's team. This is useful if multiple teams are working on the same project.

![example](./assets/example.png)

## Usage

### Create `.github/teams.yml`

You need to provide a yml file that contains the members of your teams:

```yaml
LightSide:
  - '@Yoda'
  - '@Luke'

DarkSide:
  - '@DarkVador'
  - '@Palpatine'
```

### GitHub team support

You can also use GitHub team names to apply labels based on team membership. Include team names in your configuration using the format `@organization/team-slug`:

```yaml
FrontendTeam:
  - '@YourOrg/frontend'
  
BackendTeam:
  - '@YourOrg/backend'
```

### Create `.github/workflows/team-labeler.yml`

Create a workflow (eg: `.github/workflows/team-labeler.yml`, see [Creating a Workflow file](https://help.github.com/en/articles/configuring-a-workflow#creating-a-workflow-file)) to use the labeler action.
This action only needs the GITHUB_TOKEN secret, as it interacts with the GitHub API to modify labels. It works for pull requests and issues. The action can be used as such:

```yaml
on:
  pull_request:
  issues:
name: team-label
permissions:
  contents: read
  pull-requests: write
  issues: write # Necessary to create the labels if they do not exist yet.
jobs:
  team-labeler:
    runs-on: ubuntu-latest
    steps:
    - uses: JulienKode/team-labeler-action@v3.0.0
      with:
        repo-token: "${{ secrets.GITHUB_TOKEN }}"
        # Optional: Add if you want to use GitHub team-based labeling
        org-token: "${{ secrets.ORG_TOKEN }}"
```

### Required permissions

1. **For basic functionality**, the workflow needs:
   - `contents: read`
   - `pull-requests: write` (to apply labels to pull requests)
   - `issues: write` (to apply labels to issues and create labels if they do not exist yet)

2. **For GitHub team integration**, you need to:
   - Create a Personal Access Token with `read:org` permission
   - Add this token as a repository secret (e.g., `ORG_TOKEN`)
   - Pass this token to the action using the `org-token` parameter

> Note: The `issues: write` permission allows creating labels through GitHub's API.

## License

This project is licensed under the Apache-2.0 license. See [LICENSE](./LICENSE) for details.

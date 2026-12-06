# Repo Sync

Push a GitHub repository to Codeberg or GitLab with a reusable GitHub Actions workflow.

## Setup

1. Create a repository on each destination you want to sync to.
2. In the source GitHub repository, add an Actions secret for each destination.
   - For `CODEBERG_TOKEN`, use a personal access token from a Codeberg account with push access. [Codeberg token setup](https://docs.codeberg.org/security/2fa/#personal-access-token)
   - For `GITLAB_TOKEN`, use a GitLab personal or project access token with the `write_repository` scope and permission to push. [GitLab token scopes](https://docs.gitlab.com/security/tokens/access_token_scopes/)
3. Add `.github/workflows/mirror.yml` to the source repository and keep the jobs for the destinations you use.

```yaml
name: Sync repository

on:
  push:
    branches: [master]
  workflow_dispatch:

permissions:
  contents: read

jobs:
  codeberg:
    if: github.ref == 'refs/heads/master'
    uses: boolivar/repo-sync/.github/workflows/codeberg.yml@v1
    with:
      repository: your-codeberg-owner/your-repo
      username: your-codeberg-username
      mirror: false
    secrets:
      token: ${{ secrets.CODEBERG_TOKEN }}

  gitlab:
    if: github.ref == 'refs/heads/master'
    uses: boolivar/repo-sync/.github/workflows/gitlab.yml@v1
    with:
      repository: your-gitlab-group/your-project
      username: your-gitlab-username
      mirror: false
    secrets:
      token: ${{ secrets.GITLAB_TOKEN }}
```

The example syncs on pushes to `master` and on manual runs targeting `master`. Tags are included in each sync.

## Options

The `repository` input defaults to the calling GitHub repository's `owner/repo`, and `username` defaults to its owner. For Codeberg, set `with.username` to the token owner's Codeberg username when it differs from the GitHub owner.

- The default force-pushes the default branch and tags and preserves destination-only refs.
- Set `with.mirror` to `true` to run `git push --mirror`. It pushes all local refs, including remote-tracking refs, and deletes destination refs absent from the checkout.

For self-managed GitLab, call `sync.yml` directly with `destination-url` and `username` under `with`, and pass the same `token` secret.

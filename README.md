# approve-pr

[![GitHub Release](https://img.shields.io/github/v/release/remarkablemark/approve-pr)](https://github.com/remarkablemark/approve-pr/releases)
[![test](https://github.com/remarkablemark/approve-pr/actions/workflows/test.yml/badge.svg)](https://github.com/remarkablemark/approve-pr/actions/workflows/test.yml)
[![lint](https://github.com/remarkablemark/approve-pr/actions/workflows/lint.yml/badge.svg)](https://github.com/remarkablemark/approve-pr/actions/workflows/lint.yml)

✅ GitHub Action that approves a pull request.

> [!NOTE]
>
> If you see the error:
>
> ```
> GraphQL: GitHub Actions is not permitted to approve pull requests.
> ```
>
> Enable **Settings** → **Actions** → **General** → **Workflow permissions** → **Allow GitHub Actions to create and approve pull requests**

## Quick Start

```yaml
on: pull_request
jobs:
  approve-pr:
    runs-on: ubuntu-latest
    permissions:
      pull-requests: write
    steps:
      - name: Approve PR
        uses: remarkablemark/approve-pr@v1
```

## Usage

Approve PR in current repository:

```yaml
- uses: remarkablemark/approve-pr@v1
```

Approve PR in another repository:

```yaml
- uses: remarkablemark/approve-pr@v1
  with:
    token: ${{ secrets.PAT }}
    repository: owner/repo
```

Skip approval when the workflow runs under the PR author's account (since users can't approve their own pull requests):

```yaml
- uses: remarkablemark/approve-pr@v1
  continue-on-error: true
```

See [action.yml](action.yml)

## Permissions

This workflow requires the permissions:

```yaml
permissions:
  pull-requests: write
```

## Inputs

### `pull-request`

**Optional**: The pull request number. Defaults to `${{ github.event.pull_request.number }}`:

```yaml
- uses: remarkablemark/approve-pr@v1
  with:
    pull-request: 42
```

### `token`

**Optional**: GitHub token. Defaults to `${{ github.token }}`:

```yaml
- uses: remarkablemark/approve-pr@v1
  with:
    token: ${{ secrets.MY_TOKEN }}
```

### `repository`

**Optional**: GitHub repository. Defaults to `${{ github.repository }}`:

```yaml
- uses: remarkablemark/approve-pr@v1
  with:
    repository: owner/repo
```

## License

[MIT](LICENSE)

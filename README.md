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
> GraphQL: Resource not accessible by integration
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

See [action.yml](action.yml)

## Inputs

### `version`

**Optional**: The version. Defaults to `1.2.3`:

```yaml
- uses: remarkablemark/approve-pr@v1
  with:
    version: 1.2.3
```

## License

[MIT](LICENSE)

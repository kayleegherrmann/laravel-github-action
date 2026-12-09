# Laravel GitHub Action

A reusable GitHub Actions workflow for Laravel apps. One caller file gives an app tests, PHPStan, Pint, an optional Claude review, and webhook deploys.

What runs depends on the event that triggered the caller:

| Event | Jobs |
| --- | --- |
| `pull_request` | Tests, PHPStan, Pint (auto-fix when `AUTOFIX_TOKEN` is set, otherwise check), Claude review |
| `push` | Tests with the coverage gate, PHPStan, Pint check, deploy |

## Usage

Add `.github/workflows/ci.yml` to the app:

```yaml
name: CI

on:
  pull_request:
    branches: [main, develop]
  push:
    branches: [main, develop]

concurrency:
  group: ci-${{ github.ref }}
  cancel-in-progress: ${{ github.event_name == 'pull_request' }}

jobs:
  laravel:
    uses: kayleegherrmann/laravel-github-action/.github/workflows/laravel.yml@v1
    permissions:
      contents: read
      pull-requests: write
      id-token: write
    secrets: inherit
    with:
      php-version: '8.4'
      setup-commands: php artisan mailbox:install --no-interaction
      coverage-min: ${{ fromJSON(vars.CODE_COVERAGE || '50') }}
      claude-review: true
      # A push to main deploys production (production-branch defaults to main).
      # Listing main here deploys staging from main as well.
      staging-branches: main,develop
```

## Inputs

| Input | Default | Notes |
| --- | --- | --- |
| `php-version` | `8.4` | |
| `php-extensions` | | Comma separated. |
| `node-version` | `lts/*` | |
| `runs-on` | `ubuntu-latest` | |
| `composer-options` | `--no-scripts` | |
| `setup-commands` | | Shell commands run after `key:generate`. |
| `build-assets` | `true` | Runs `npm ci` and `npm run build` when `package-lock.json` exists. |
| `tests` | `true` | |
| `database` | `sqlite` | `sqlite` (in memory) or `mysql` (MySQL 8.4 service). |
| `test-command` | | Empty detects Pest or PHPUnit. |
| `test-args-pr` | `--parallel` | |
| `test-args-push` | `--parallel` | |
| `coverage-min` | `0` | Minimum coverage % on push. `0` turns coverage off. |
| `test-timeout` | `20` | Minutes. |
| `phpstan` | `true` | Runs only when `phpstan.neon` or `phpstan.neon.dist` exists. |
| `pint` | `true` | |
| `pint-autofix` | `true` | Needs `AUTOFIX_TOKEN`. |
| `claude-review` | `false` | |
| `claude-review-prompt` | Laravel review prompt | |
| `deploy` | `true` | |
| `production-branch` | `main` | |
| `staging-branches` | `develop` | Comma separated. |

Avoid Pest's `--tia` flag in the test arguments. It needs a coverage driver, which PR runs do not install, and Pest recommends running the full suite on CI.

## Secrets

All are optional. With `secrets: inherit` the app's repo and org secrets pass through by name.

| Secret | Used for |
| --- | --- |
| `COMPOSER_AUTH` | Private Composer packages such as Flux, Nova or Spark. |
| `AUTOFIX_TOKEN` | Pushing Pint fixes to the PR branch. Use a fine-grained token or GitHub App token with contents write access. Commits pushed with the default `GITHUB_TOKEN` do not start CI, so without this token Pint only checks. |
| `CLAUDE_CODE_OAUTH_TOKEN` | Claude review. |
| `DEPLOY_WEBHOOK_URL` | Production deploy. Skipped when unset. |
| `DEPLOY_WEBHOOK_URL_STAGING` | Staging deploy. Skipped when unset. |

## Versioning

Callers pin `@v1`, and the workflow loads `actions/setup-laravel@v1`. After a release, move the `v1` tag:

```bash
git tag -f v1 && git push -f origin v1
```

A change to `actions/setup-laravel` only takes effect once `v1` points at it, even when testing the workflow from a branch.

# Faultline GitHub Action

Faultline reviews every pull request for regressions: changes that could break existing behavior elsewhere in your codebase. This Action runs that review inside your own GitHub Actions runner and posts the result as one comment and one check on the pull request.

Using this Action requires a Faultline account. The [quickstart](docs/quickstart.md) walks through setup, your first review, plans, and troubleshooting.

## How it works

1. On each pull request, the Action proves your repository's identity to Faultline with a GitHub-issued OIDC token and your license token, and receives a short-lived authorization.
2. It downloads the Faultline analysis engine, then verifies its signature and checksum against the public keys pinned in your workflow before anything runs. A bundle that fails verification never runs.
3. The engine analyzes the change on your runner. If you supply an Anthropic API key, AI analysis calls go directly from your runner to Anthropic under your own account. Without a key, the run completes with deterministic analysis only and says so.
4. The Action posts the comment and check to your pull request, and uploads a record of the findings to Faultline for your hosted report and portal.

This repository contains only the Action's client code. The analysis engine is delivered separately at run time and is not part of this repository.

## What leaves your runner

By default (`redaction: paths-only`), no source code is uploaded. Findings identify code by file path, symbol name and line number, and every field that could quote code is removed on your runner before upload. As a second check, Faultline's servers refuse an upload whose findings include cited code or AI explanations, or whose report includes suggested fix or test code. Your pull request comment is rendered on your runner and always shows full code citations. After a later push, the Action also uploads, for each finding it showed earlier on the pull request, whether the lines that finding pointed at have changed since: a finding ID and a fixed outcome value, never file paths, line numbers or code. The file locations it compares against are kept in a hidden note inside its own pull request comment and are not uploaded.

Setting `redaction: full` includes cited code snippets in your hosted report. Your organization's policy on our side must also allow `full`. If it does not, the upload is refused and the run has no hosted report; ask us to enable it.

Your Anthropic API key is passed only to the engine process on your runner. It is never uploaded.

## Usage

The Faultline GitHub App opens a pull request that adds this workflow for you. To set it up by hand:

```yaml
name: Faultline
on: pull_request
permissions:
  contents: read         # check out the repository
  id-token: write        # prove repository identity to Faultline
  pull-requests: write   # post the review comment
  checks: write          # publish the check
jobs:
  faultline:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
        with:
          fetch-depth: 0   # full history, so Faultline can find the merge base
      - uses: faultline-ai/faultline-action@v0
        env:
          FAULTLINE_TOKEN: ${{ secrets.FAULTLINE_TOKEN }}
          ANTHROPIC_API_KEY: ${{ secrets.ANTHROPIC_API_KEY }}   # optional
          FAULTLINE_LICENSE_URL: https://license.tryfaultline.com
          FAULTLINE_RESULTS_URL: https://api.tryfaultline.com
          FAULTLINE_PINNED_KEYRING: '{"keys":[...]}'   # Faultline's public signing keys, see below
```

- `FAULTLINE_TOKEN` (secret): your organization's license token, from the Faultline portal.
- `ANTHROPIC_API_KEY` (secret, optional): enables AI analysis under your own Anthropic account.
- `FAULTLINE_PINNED_KEYRING`: Faultline's public signing keys, written into the workflow file as a literal value. The engine download and Faultline's authorization are both checked against them. The App's setup pull request fills in the current value. If you set up by hand, copy the workflow from the "Add the workflow" step in the Faultline portal, which includes it. The same keys are published at `https://license.tryfaultline.com/.well-known/jwks.json`. When Faultline rotates its keys, the GitHub App opens a pull request that updates this line in `.github/workflows/faultline.yml`, and in `.github/workflows/faultline-backtest.yml` if you have one.

Pin to a release tag (`@v0.1.9`) or a commit SHA instead of `@v0` if you prefer exact versions.

## Inputs

| Input | Default | Description |
| --- | --- | --- |
| `mode` | `analyze` | `analyze` reviews the pull request. `index` records package and symbol names for cross-repository analysis. `qa-verify` also runs your tests and checks a preview deployment. `backtest` replays past fixes from your history; see [Backtesting past changes](#backtesting-past-changes). Availability depends on your plan. |
| `redaction` | `paths-only` | `paths-only` uploads no code. `full` includes cited snippets in your hosted report, if your organization's policy allows it. |
| `fail-on` | unset | Unset or `never`: findings never fail the check. `execution`: the check also fails when a regression was confirmed by actually running tests (requires `differential-testing` or `repro-synthesis`). At every setting, the check fails if the run itself fails; see [How results are reported](#how-results-are-reported). |
| `inline-comments` | `true` | Also post verified findings as inline review comments: one comment per verified finding (findings on the same line share one), in one batched review. A line that already has a Faultline comment never gets a second one. Test gaps and suggested next steps that name one changed piece of code are posted in the same review, labelled as such; they are not findings and are not counted. The summary comment then opens with a list linking to each one. |
| `intent-context` | `true` | Give the engine the pull request's title and description as context. The text is sent to Anthropic as part of the AI analysis, which runs when you supply an Anthropic API key. It is never uploaded to Faultline. |
| `org-index` | `true` | Take part in cross-repository analysis within your organization. Uploads package names, exported symbol names and import locations; never code. Set `'false'` to opt out. |
| `differential-testing` | `false` | Run your existing tests against the base and head of the change to confirm regressions. Requires the capability on your plan, and your dependencies installed first; see [Code execution](#code-execution). |
| `repro-synthesis` | `false` | Have the AI write and run a small reproduction test for a finding. Requires the capability on your plan and an Anthropic API key; see [Code execution](#code-execution). |
| `browser-qa` | `false` | In `qa-verify` mode, check the change's affected flows in a real browser against `preview-url`. |
| `qa-test-command` | unset | The command used to run a test file, for example `pnpm vitest run`. |
| `qa-build-command` | unset | `qa-verify` mode: an optional build or typecheck command. |
| `preview-url` | unset | `qa-verify` mode: a preview deployment to probe. |
| `qa-probe-paths` | `/` | `qa-verify` mode: comma-separated paths to probe on `preview-url`. |
| `backtest-since` | `3mo` | `backtest` mode: where the replayed window starts, as months back (`3mo`) or a date (`2026-01-31`). |
| `backtest-budget-usd` | `20` | `backtest` mode: the most the whole backtest may spend on AI analysis, in US dollars. Must be a positive number. The cap always applies. If your plan provides the AI credentials, it is at most `20`. |
| `channel` | `stable` | Engine release channel: `stable` or `canary`. |
| `github-token` | `${{ github.token }}` | Token used to post the comment and check. In `backtest` mode, also used to look up pull requests. |

Your organization can set defaults and limits for some of these in the Faultline portal. Any setting that changes a run is stated on the check and the comment.

## Repository configuration file

A repository can also add an optional `.faultline.yml` at its root. It has three settings and no others:

```yaml
# Paths left out of analysis. Nothing is reported on these files.
ignore:
  - "vendor/"
  - "src/generated/**"
  - "*.snap"

# Plain-language context for the AI review. At most 2,000 characters.
instructions: |
  Removing v1 serializer fields under src/billing/legacy is intended.

# Lowest severity posted on the pull request: low, medium, or high.
min_severity: medium
```

- `ignore` takes path patterns relative to the repository root. `*` matches within one path segment, `**` matches any number of directories, a pattern with no slash matches at any depth, and a directory pattern covers everything inside it. Negation (`!pattern`) is not supported.
- `instructions` is given to the AI review as context, next to the pull request's title and description, and is sent to Anthropic with the rest of the analysis. It can help the review recognize an intended change. It cannot create a finding, raise a finding's severity, or make a finding able to fail the check.
- `min_severity` filters what is posted on the pull request. The default, `low`, posts everything. A regression confirmed by running tests is always posted.

The file can only narrow what the inputs above allow; it cannot turn anything on, and the inputs and your organization's settings keep precedence. It is read from the pull request being reviewed. A mistake in it never fails the check: an unknown key is ignored with a warning in the check summary, and a file that is not valid is not applied at all, which the comment and the check summary both state. Without the file, nothing changes.

If the check summary says the engine version in use does not read `.faultline.yml` yet, the file was not applied on that run; a later engine release will read it.

The full reference, with the pattern rules, limits, and how the file relates to your other settings, is [docs/repo-config.md](docs/repo-config.md).

## Backtesting past changes

`backtest` mode tests Faultline against changes you have already made. It finds the merged fix and revert commits in a window of your history, works out which earlier pull request introduced each problem, and replays the analysis on the change that pull request merged. The report lists every fix it looked at and whether the replay flagged the change, and whether a finding pointed inside the lines that pull request changed.

- You start it by hand, from the Actions tab (`on: workflow_dispatch`). It does not run on pull requests: a run started by any other event stops without replaying anything.
- It needs your full git history: set `fetch-depth: 0` on `actions/checkout`. On a shallow checkout the run stops and says so, without replaying anything.
- AI analysis uses your own Anthropic API key, and `backtest-budget-usd` caps what the whole backtest can spend. If your plan provides the AI credentials instead, the cap is at most $20 per backtest, and the report says so when your setting was lowered. When the cap is reached, the remaining fixes are still replayed with deterministic analysis only, and those entries are marked. Without a key, every entry runs deterministic-only and the run still completes.
- The report appears in the job summary and in a check named `Faultline backtest` on the commit you ran it from. Nothing from the report is uploaded to Faultline. During the run, the engine reads pull request details from the GitHub API with `github-token`, and AI analysis calls go from your runner to Anthropic, as in a pull request review.
- The check is neutral when any entry could not be replayed, when the budget cap was reached, or when the run had no AI analysis at all, and green otherwise. Findings never fail it, and `fail-on` does not apply. The check fails only when the run itself fails.
- It uses the GitHub CLI (`gh`), which GitHub-hosted runners include. Self-hosted runners need it installed.
- Availability depends on your plan. On a plan without it, Faultline refuses the run and the check fails with the reason.

```yaml
# .github/workflows/faultline-backtest.yml
name: Faultline backtest
on:
  workflow_dispatch:
    inputs:
      since:
        description: 'Window start: months back (3mo) or a date (2026-01-31)'
        default: '3mo'
      budget:
        description: 'Most the backtest may spend on AI analysis, in US dollars'
        default: '20'
permissions:
  contents: read        # read the repository and its history
  id-token: write       # prove repository identity to Faultline
  checks: write         # publish the Faultline backtest check
  pull-requests: read   # find the pull request that introduced each fix
  issues: read          # follow issue links from those pull requests
jobs:
  backtest:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
        with:
          fetch-depth: 0   # full history is required
      - uses: faultline-ai/faultline-action@v0
        with:
          mode: backtest
          backtest-since: ${{ inputs.since }}
          backtest-budget-usd: ${{ inputs.budget }}
        env:
          FAULTLINE_TOKEN: ${{ secrets.FAULTLINE_TOKEN }}
          ANTHROPIC_API_KEY: ${{ secrets.ANTHROPIC_API_KEY }}   # optional
          FAULTLINE_LICENSE_URL: https://license.tryfaultline.com
          FAULTLINE_RESULTS_URL: https://api.tryfaultline.com
          FAULTLINE_PINNED_KEYRING: '{"keys":[...]}'   # the same value as in .github/workflows/faultline.yml
```

Save it at exactly `.github/workflows/faultline-backtest.yml`, and copy `FAULTLINE_PINNED_KEYRING` from your pull request workflow. When Faultline rotates its keys, the GitHub App's update pull request changes the keyring line in this file too, as long as it is at that path.

## Code execution

`differential-testing` and `repro-synthesis` run code on your runner. Both are off by default and need two switches: the input in your workflow, and the capability enabled on your plan. Faultline can never turn either on by itself, and can always turn them off.

### Install your dependencies first

Install your dependencies in a step before the Faultline step. Faultline runs your tests in two separate checkouts of the repository, one at the base of the change and one at its head, and reuses the dependencies installed in the workspace for both:

```yaml
    steps:
      - uses: actions/checkout@v4
        with:
          fetch-depth: 0
      - uses: actions/setup-node@v4
        with:
          node-version: 22
      - run: npm ci
      - uses: faultline-ai/faultline-action@v0
        with:
          differential-testing: 'true'
```

Use your own package manager's install command (`pnpm install --frozen-lockfile`, `yarn install --immutable`). For Python, install into the runner's Python (`pip install -r requirements.txt`) before the Faultline step.

What to expect:

- The install is reused only when the lockfile in the workspace is identical to the one at the head of the pull request. The base checkout reuses it when its lockfile is identical too.
- Only `node_modules` folders are reused. Files your tests need that a build step produces (a compiled `dist` folder, generated code) are not carried into the two checkouts.
- If a test file cannot be loaded, for example because a package it imports is not installed, it is not counted as a failing test. The review lists it as "not compared" with the first line of the error, it is never used as evidence for or against a finding, and the check summary says how many tests could not run.

### Generated test code

Test code written by the AI is scanned before it runs and refused if it uses anything on a known list of network, process-starting, code-loading, or destructive file operations. It then runs with network proxy settings removed from its environment and a time limit on each run. The scan is a deny list, not a sandbox, so it cannot catch everything, and there is no operating-system sandbox. The main risk is prompt injection: content in your repository can influence the code the AI writes. Enable these features only where you are comfortable running test code from your repository and from the AI.

## How results are reported

- Findings are advisory. By default, findings never fail the check.
- The check fails when the run itself fails: an analysis step hit an error, or Faultline refused to run (for example, because the license token or the configuration is invalid). With `fail-on: execution`, it also fails on a regression confirmed by running tests.
- Whether a failed check blocks merging is decided by your repository's branch protection rules.
- A run that cannot certify its result shows a neutral check, never a green one.
- If uploading results to Faultline fails, your build is not failed. The check says what happened.
- The check summary ends with the versions that produced it, as `Versions: Faultline Action <version> · engine <version>`. The same two versions are the first Faultline lines in the job log.
- If Faultline's licensing service is briefly unavailable, runs continue for a limited time using the authorization from your last successful run.
- A missing Anthropic key never fails a run. The run completes with deterministic analysis and says what adding the key unlocks.

## Network access

The runner needs outbound access to:

- `license.tryfaultline.com` and `api.tryfaultline.com` (Faultline, including the engine download)
- `api.anthropic.com` (only if you supply an API key)
- `*.actions.githubusercontent.com` (GitHub's OIDC tokens), `api.github.com`, `github.com`
- GitHub's Actions cache service (`results-receiver.actions.githubusercontent.com` and `*.blob.core.windows.net`), which GitHub-hosted runners reach by default. The Action caches the engine download and its last authorization there. If it is unreachable, runs still work, but cannot fall back on a cached authorization while Faultline's licensing service is unavailable; the run summary says so in one line. GitHub keeps each pull request's cache separate, so that fallback covers a pull request for a few hours after its own last successful run. It covers new pull requests too only if the Action also runs on your default branch.
- `huggingface.co` and its download CDN (`*.hf.co`), to download a small public model used for code-similarity analysis when it is not already on the runner. Nothing about your code is sent. If the download is blocked, a pull request review continues without that analysis; an `index` run fails. Air-gapped runners can provide the model files through `FAULTLINE_EMBEDDER_DIR` instead.

## Open-source software

This Action includes open-source software. Its licenses and notices are in [`dist/THIRD_PARTY_NOTICES.txt`](dist/THIRD_PARTY_NOTICES.txt).

## Security

Report security issues to security@tryfaultline.com.

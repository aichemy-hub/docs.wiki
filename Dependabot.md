# Dependabot

Dependabot is a bot built into GitHub that watches your dependencies and opens a pull request whenever one of them releases a new version. Configured well, it keeps a project current with no ongoing effort. Configured badly, it produces a stream of noise everyone learns to ignore!

This page covers what it does, how tp configure it, and how to have its pull requests approved and merged automatically without that being irresponsible.

## The problem it solves

Say a package depends on `numpy`, `pandas`, `requests`, `opentrons`, `pymodbus` and others. Each releases new versions regularly: bug fixes, performance work, and periodically a security patch.

Left alone, a project drifts. Months pass, then you need one new feature from a library, discover you are eleven versions behind, and find that upgrading means absorbing every breaking change at once.

Dependabot converts that occasional large migration into a continuous trickle of small ones. Upgrading `pandas` by one minor version is usually nothing whereas upgrading it by fifteen is a pain.

There's also the security consideration. When a vulnerability is disclosed in a package you depend on, the useful question is "are we affected and how quickly can we patch?". Dependabot answers the first automatically and does most of the second.

## Two different things called Dependabot

**Dependabot alerts and security updates** are switched on in the repository settings. GitHub compares your dependency tree against its advisory database and warns you (and optionally opens a pull request) when a package you use has a known vulnerability. These fire whenever an advisory is published, regardless of schedule.

**Dependabot version updates** are configured by the `.github/dependabot.yml` file in your repository. These are routine upgrades to the newest release, on a schedule you choose, with no security implication.

You want both working but the rest of this page is mostly about the second.

## Enabling alerts

1. Go to **Settings**.
2. Select **Code security** in the left sidebar. (In some views this is **Code security and analysis**, or lives under an **Advanced Security** heading.)
3. Enable **Dependency graph** if it is not already on. Nothing else works without it, since it is what tells GitHub what you depend on.
4. Enable **Dependabot alerts**.
5. Enable **Dependabot security updates**, which makes it open a fix pull request rather than only warning you.

On public repositories the dependency graph is usually on by default. On private repositories you generally have to enable it explicitly.

## Configuring version updates

Config lives in `.github/dependabot.yml`. For example:

```yaml
version: 2
updates:
  - package-ecosystem: pip
    directory: /
    schedule:
      interval: weekly
  - package-ecosystem: github-actions
    directory: /
    schedule:
      interval: weekly
```

Three fields per entry:

- **`package-ecosystem`**: which package manager to monitor. `pip` covers Python dependencies, including `pyproject.toml`, `requirements.txt` and Poetry projects. `github-actions` covers the versions pinned in your workflow files.
- **`directory`**: where the manifest lives, relative to the repository root. `/` means the root.
- **`schedule`**: how often to check. `weekly` is a sensible default. `daily` generates more pull requests than a research group will read while `monthly` lets things drift far enough that updates start arriving in big clumps.

### Monitoring your workflows too

The second entry, `github-actions`, is worth having. Your workflows pin actions by version (`actions/checkout@v7`, `pre-commit/action@v3.0.1`), and those pins go stale exactly like package versions do. GitHub also periodically retires the runtime versions that older actions are built on, so a workflow that has worked for a year can start failing with a deprecation error you did not cause. Letting Dependabot maintain those pins avoids all this.

### Options worth knowing about

There are some standard remedies when Dependabot becomes noisy.

**Limiting open pull requests**, so a backlog cannot build up:

```yaml
    open-pull-requests-limit: 5
```

**Grouping** related updates into a single pull request rather than one each:

```yaml
    groups:
      dev-dependencies:
        patterns:
          - "pytest*"
          - "mypy"
          - "ruff"
```

**Ignoring** a package or a class of update:

```yaml
    ignore:
      - dependency-name: "opentrons"
        update-types: ["version-update:semver-major"]
```

That example lets patch and minor updates of `opentrons` through automatically while requiring a human decision on major versions.

## What a Dependabot pull request looks like

Each one is small and self contained: a change to `pyproject.toml` and the lock file, moving one package from one version to another. The description includes the upstream release notes, the changelog entry and the commit range, so you can see what actually changed without leaving GitHub.

Then CI runs on it exactly as on a human's pull request. The pull request is not a claim that the update is safe; it is a **proposal**, and your test suite is what evaluates it. A green tick means your code still works against the new version. A red cross means you have discovered a breaking change in a pull request you can simply close, rather than in the middle of an experiment.

## Automatic approval and merging

Reviewing "bump ruff from 0.4.4 to 0.4.5" adds nothing. A human reads the same green tick the machine did and clicks merge. After a few weeks of that, people stop looking, and the pull requests pile up, which defeats the purpose.

You can automate it with `.github/workflows/auto-merge.yml`:

```yaml
name: Dependabot and Pre-commit auto-merge

on:
  pull_request:

permissions:
  contents: write
  pull-requests: write # Needed if in a private repository

jobs:
  auto-merge:
    runs-on: ubuntu-latest
    if: ${{ github.event.pull_request.user.login == 'dependabot[bot]' || github.event.pull_request.user.login == 'pre-commit-ci[bot]' }}
    steps:
      - name: Enable auto-merge for Dependabot PRs
        run: |
          gh pr review --approve "$PR_URL"
          gh pr merge --auto --merge "$PR_URL"
        env:
          PR_URL: ${{ github.event.pull_request.html_url }}
          # GitHub provides this variable in the CI env. You don't
          # need to add anything to the secrets vault.
          GITHUB_TOKEN: ${{ secrets.GITHUB_TOKEN }}
```

### The condition

```yaml
    if: ${{ github.event.pull_request.user.login == 'dependabot[bot]' || github.event.pull_request.user.login == 'pre-commit-ci[bot]' }}
```

The workflow triggers on every pull request but this condition stops it immediately unless the author is one of two named bots. Nothing a human opens is ever touched.

Note that it covers `pre-commit-ci[bot]` as well, so the weekly hook update pull requests described in [Pre-commit Hooks](#) flow through the same path.

`github.event.pull_request.user.login` reads from the event payload: the JSON describing what triggered the run. Most workflow conditions are built by reading this object.

### The permissions block

```yaml
permissions:
  contents: write
  pull-requests: write
```

This is not boilerplate and the workflow does not function without it.

Workflow runs triggered by Dependabot are treated as untrusted, in the same way as a pull request from a fork, because the code being tested was proposed by an external process. Such runs receive a **read only** `GITHUB_TOKEN` by default and cannot see repository secrets. That default exists for a good reason: a malicious dependency update could otherwise arrive with a workflow change that leaks your credentials.

Declaring `permissions` explicitly is how you grant back exactly what this workflow needs: `contents: write` to merge, `pull-requests: write` to approve. If you omit the block, the run succeeds but the `gh` commands fail with a permissions error, which is confusing because the workflow itself looks fine.

### The two commands

```bash
gh pr review --approve "$PR_URL"
gh pr merge --auto --merge "$PR_URL"
```

`gh` is the GitHub command line tool, preinstalled on GitHub runners. The first supplies the approving review that branch protection requires. The second does not merge immediately; `--auto` means "merge when all requirements are satisfied", so the pull request waits for CI and merges itself when the checks go green.

`$GITHUB_TOKEN` is created automatically for every run. As the comment in the file notes, there is no secret to configure.

## Why this is not reckless

Auto approving a machine's pull requests sounds like a red flag. It is safe, but only because of the combination described in [Protecting the Main Branch](#), and it is worth thinking about why:

1. `main` is protected, so nothing merges except through a pull request.
2. Required status checks mean the pull request cannot merge until the full test suite passes on every platform in the matrix, plus the pre-commit job covering formatting, linting and type checking.
3. `--auto` merges only when those requirements are satisfied. The bot approval removes the *human review* requirement, nothing else.
4. An update that breaks anything produces a red cross, and the pull request sits open until somebody looks at it.

So the real question is not "should a bot approve pull requests" but "is my test suite good enough to decide this on its own". If your tests are inadequate, auto-merge will let a breaking change through. That is an argument for better tests rather than against automation, but it should inform how aggressive you are. E.g., on a young project with little coverage, start with `ignore` rules for major versions of your critical dependencies and widen as coverage grows.

> [!WARNING]
> If you enable **Require review from Code Owners** in your branch ruleset, the bot's approval will not satisfy it, because the bot is not a code owner. Auto-merge will then appear to work (the approval and the `--auto` request both succeed) while nothing ever actually merges. If pull requests are queuing up with a green tick and an approval, this is the something to check.

### Restricting auto-merge to safer updates

To auto-merge only patch and minor updates while requiring a human to look at majors, use `dependabot/fetch-metadata`, which exposes the semantic version bump type:

```yaml
      - name: Fetch Dependabot metadata
        id: metadata
        uses: dependabot/fetch-metadata@v2
        with:
          github-token: ${{ secrets.GITHUB_TOKEN }}

      - name: Enable auto-merge
        if: steps.metadata.outputs.update-type != 'version-update:semver-major'
        run: gh pr merge --auto --merge "$PR_URL"
```

A reasonable middle position for a project whose test suite you do not fully trust.

## Required GitHub settings

The workflow file alone is not sufficient. Two settings must be enabled:

**Allow auto-merge**:

1. **Settings > General**.
2. Scroll to **Pull Requests**.
3. Tick **Allow auto-merge**.

Without this, `gh pr merge --auto` fails.

**Allow Actions to approve pull requests**:

1. **Settings > Actions > General**.
2. Scroll to **Workflow permissions**.
3. Tick **Allow GitHub Actions to create and approve pull requests**.

Without this, `gh pr review --approve` fails. This setting is off by default and can also be enforced at organisation level, in which case an organisation owner has to change it. If you are working under a GitHub org and the checkbox is greyed out, that is why.

While on that screen, note the **Workflow permissions** radio buttons above. The safer choice is **Read repository contents and packages permissions**, with individual workflows requesting more via their own `permissions` blocks, as both example repositories do. The permissive alternative grants write access to every workflow whether it needs it or not.

Also worth enabling, in **Settings > General > Pull Requests**: **Automatically delete head branches**. Dependabot creates a branch per update, and without this they accumulate quickly.

## When something is not working

**No pull requests are appearing.** Check **Insights > Dependency graph > Dependabot**, which shows the last check for each ecosystem and any errors parsing your config. A malformed `dependabot.yml` fails silently otherwise.

**Pull requests appear but never merge.** Look at the pull request itself. A red check means a genuine failure and require investigating. A green check with no merge points at one of: **Allow auto-merge** disabled, the Actions approval setting disabled, a required status check that never runs, or a Code Owners requirement.

**The auto-merge workflow fails on the `gh` commands.** Probably the `permissions` block or the repository level Actions setting.

**Dependabot cannot resolve a private dependency.** It needs its own credentials, configured separately under **Settings > Secrets and variables > Dependabot**. Secrets stored for Actions are not visible to it.

## Next

[Issue and PR Templates](#) covers the human side of the same workflow: making sure the pull requests people open contain the information reviewers need.

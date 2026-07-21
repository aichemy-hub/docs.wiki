# Continuous Integration

Continuous integration (CI) means that every change to the code is automatically built and tested on a fresh virtual machine as soon as it is pushed. The result appears as a green tick or a red cross on the commit and on the pull request.

The value here is that tests run **on a machine that is not yours**, **every time**, **before anyone reviews the change**.

## Vocabulary

GitHub's CI service is called **GitHub Actions**.

- **Workflow**: one YAML file in `.github/workflows/`. It says when to run and what to do.
- **Job**: a unit of work within a workflow, running on its own fresh machine. Jobs run in parallel by default.
- **Step**: one command or one prepackaged action within a job. Steps run in order on the same machine.
- **Runner**: the virtual machine a job executes on. GitHub provides Ubuntu, Windows and macOS runners; you pick with `runs-on`.

A step is either a shell command (`run:`) or a reusable published action (`uses:`). Actions are versioned by tag, which is why you see `actions/checkout@v7`: repository `actions/checkout`, version `v7`.

Two actions appear in essentially every Python workflow:

- `actions/checkout`: clones your repository onto the runner. Without it the runner has no code, since it starts completely empty.
- `actions/setup-python`: installs a specific Python version.

## Example CI workflow

`.github/workflows/ci.yml`, in full:

```yaml
name: Test and build

on:
  push:
  pull_request:
  workflow_dispatch:
  workflow_call:

jobs:
  pre-commit:
    runs-on: [ubuntu-latest]
    steps:
      - uses: actions/checkout@v7
      - uses: pre-commit/action@v3.0.1
      - uses: pre-commit-ci/lite-action@v1.1.0
        if: always()
  test:
    runs-on: ${{matrix.os}}
    strategy:
      fail-fast: false
      matrix:
        os:
          - ubuntu-latest
          - windows-latest
          - macos-latest
        python-version: ['3.12']
    steps:
      - uses: actions/checkout@v7
      - name: Install poetry
        run: pipx install poetry

      - uses: actions/setup-python@v6
        with:
          python-version: ${{matrix.python-version}}

      - name: Install Poetry
        run: python -m pip install --upgrade pip poetry

      - name: Install dependencies
        run: poetry install --all-groups

      - name: Run tests
        run: poetry run pytest

      - name: Check that documentation builds cleanly with MkDocs
        if: matrix.os == 'ubuntu-latest'
        run: poetry run mkdocs build --strict
```

### Triggers

```yaml
on:
  push:
  pull_request:
  workflow_dispatch:
  workflow_call:
```

Four ways this workflow can start:

- `push`: any push to any branch. Catches problems on feature branches before a pull request exists.
- `pull_request`: when a pull request is opened or updated. This is the run that gates merging.
- `workflow_dispatch`: adds a **Run workflow** button in the Actions tab, so you can trigger a run by hand. Useful for confirming that a fix to the workflow itself works, or for re running after an external service outage.
- `workflow_call`: allows *another workflow* to invoke this one as a reusable component. A deployment workflow could use this so that documentation only publishes after tests pass. See [Deployment](#).

An example of narrowing the push trigger:

```yaml
on:
  push:
    branches: [main]
  pull_request:
```

The trade off: In the first example we get feedback on every feature branch push, at the cost of runner minutes and occasional duplicate runs (a push to a branch with an open pull request triggers both events). In the second example we use fewer minutes but only see results once a pull request exists. For a private repository on a metered plan, the narrower version is the safer default.

### Pre-commit as the first QA gate

```yaml
  pre-commit:
    runs-on: [ubuntu-latest]
    steps:
      - uses: actions/checkout@v7
      - uses: pre-commit/action@v3.0.1
      - uses: pre-commit-ci/lite-action@v1.1.0
        if: always()
```

This job re runs every hook from [Pre-commit Hooks](#) on GitHub's servers. The whole thing is under ten lines because `pre-commit/action` handles installing pre-commit, caching the hook environments and running `pre-commit run --all-files` for you.

It's worth running these in CI because local hooks are opt in and skippable:

- A contributor who never ran `pre-commit install` has no hooks at all.
- `git commit --no-verify` bypasses them.
- Someone editing a file through the GitHub web interface never touches a local hook.
- Hook versions can drift if a collaborator has an old checkout.

Combined with branch protection (see [Protecting the Main Branch](#)), it becomes impossible for unformatted or untyped code to reach `main`, regardless of how it was written.

Note also **what** this job checks. Because the hooks include `mypy`, this job is your type checking gate as well as your formatting gate; there is no separate mypy step in the workflow. It also runs `check-github-workflows`, so the CI pipeline validates its own configuration.

The `pre-commit-ci/lite-action` step is a convenience: when a hook auto fixes something, it pushes the fix back to the pull request branch as a commit, so you do not have to. `if: always()` makes it run even when the preceding step failed, which is exactly the case where there is a fix to push.

Alternatively you can take the more explicit route and run mypy as its own step:

```yaml
      - name: Run mypy
        run: mypy .
```

Both approaches work. A dedicated step gives a separately named status check, which is slightly easier to read on a busy pull request. Including it in pre-commit keeps one source of truth for what "quality" means. The latter approach means you cannot have a pull request where local hooks pass but CI reports a type error, because they are the same invocation.

### The test job and matrix builds

```yaml
  test:
    runs-on: ${{matrix.os}}
    strategy:
      fail-fast: false
      matrix:
        os:
          - ubuntu-latest
          - windows-latest
          - macos-latest
        python-version: ['3.12']
```

A **matrix** runs the same job repeatedly across combinations of values. Here: three operating systems by one Python version, so three parallel jobs. Add a second Python version and you get six, automatically.

`${{matrix.os}}` substitutes the current combination's value. The `${{ }}` syntax is GitHub Actions' expression language. You will also see `${{ secrets.GITHUB_TOKEN }}` and `${{ github.event.pull_request.html_url }}` elsewhere in these workflows.

By default, if one matrix job fails, GitHub cancels the rest immediately. That is efficient but unhelpful: you learn that Windows failed but not whether macOS also failed, so you fix Windows, push, wait, and *then* discover the macOS failure. Setting `fail-fast: false` lets every combination finish so you see the whole picture at once.

You could, by contrast, test only on `ubuntu-latest` with Python 3.13. That is the right call in many cases, because the code is deployed to Linux only. Match your matrix to where the code actually runs; every extra combination costs runner minutes and adds a way for CI to go red for no good reason.

### Installing and testing

```yaml
      - name: Install poetry
        run: pipx install poetry

      - uses: actions/setup-python@v6
        with:
          python-version: ${{matrix.python-version}}

      - name: Install Poetry
        run: python -m pip install --upgrade pip poetry

      - name: Install dependencies
        run: poetry install --all-groups

      - name: Run tests
        run: poetry run pytest
```

`poetry install --all-groups` installs the main dependencies plus the optional `dev` and `docs` groups, reading exact versions from the committed `poetry.lock`. That lock file is what makes a CI run reproducible: the runner gets the same versions you have locally.

`poetry run pytest` picks up its arguments from `pyproject.toml`, so the workflow does not repeat them:

```toml
[tool.pytest.ini_options]
addopts = "-v -p no:warnings --cov=korobka --cov-report=html --doctest-modules --ignore=docs/ ..."
asyncio_mode = "auto"
```

Two of those are worth knowing about. `--cov=korobka` measures **coverage**: which lines of your package (korobka in this case) were executed by the tests. `--doctest-modules` collects and runs the examples inside your docstrings as tests, which means your documentation examples cannot silently become wrong.

You could also use pip and the pinned requirements file instead:

```yaml
      - uses: actions/setup-python@v7
        with:
          python-version: ${{matrix.python-version}}
          cache: pip
      - name: Install dependencies
        run: |
          pip install --upgrade pip
          pip install -r dev-requirements.txt
          # Install both packages so imports (and mypy) resolve across the
          # monorepo. The root pyproject is dev-tooling only and ships no code.
          pip install -e ./drivers -e ./control
```

Note `cache: pip`, which tells `setup-python` to cache downloaded packages between runs. Installing dependencies is usually the slowest part of a CI job, and caching can cut it substantially. The `|` introduces a multi line shell script; each line runs in sequence.

### A build check inside the test job

```yaml
      - name: Check that documentation builds cleanly with MkDocs
        if: matrix.os == 'ubuntu-latest'
        run: poetry run mkdocs build --strict
```

This verifies the documentation site compiles. `--strict` promotes warnings (a broken internal link, a docstring that cannot be imported) into errors, so the job fails rather than quietly publishing a broken page.

`if: matrix.os == 'ubuntu-latest'` runs it on one platform only. The docs build is platform independent, so doing it three times would waste time. This conditional pattern is worth remembering generally: use it for any step that only needs to happen once across a matrix.

The reason this step exists here rather than only in the deployment workflow is so that if documentation fails to build it is discovered at review time, on the pull request, rather than after merge when the deployment breaks.

## Reading the results

Every push gets a status indicator: a yellow dot (running), green tick (passed) or red cross (failed). On a pull request you get a checks panel listing each job.

When something fails:

1. Click **Details** next to the failed check, or open the **Actions** tab and select the run.
2. Pick the failed job from the sidebar. In a matrix, only some combinations may be red, which is itself a clue: one platform failing points at a path or encoding issue, all platforms failing points at your code.
3. Expand the failed step. The log is the same output you would see in your terminal.
4. Read from the *first* error, not the last. Later errors are frequently consequences of the first one.

Before assuming CI is broken, run the same command locally. `poetry run pytest` and `pre-commit run --all-files` reproduce most CI failures on your own machine, where iterating is much faster than pushing and waiting.

### When it fails only in CI

Occasionally something passes locally and fails on the runner. Usual causes, in rough order of likelihood:

- **An undeclared dependency.** It is installed in your environment from some earlier project but is absent from `pyproject.toml`. The clean runner exposes this.
- **A path or file the runner does not have.** Tests that read a file from your Desktop, or that expect a serial device, cannot pass on a machine that has neither. Mock the hardware; `pytest-mock` is useful in this case.
- **Test ordering or shared state.** Tests that pass individually but fail together are usually leaving state behind. This surfaces in CI because a clean environment removes the leftovers your machine has accumulated.
- **A genuine platform difference.** Path separators, line endings, timezone handling, case sensitive filesystems.

## Making checks required

CI that merely reports failure is advisory. To make it more useful, mark the checks as required in a branch ruleset, so a pull request cannot merge while they are red. That is covered in [Protecting the Main Branch](#), and it is the step that turns this workflow from a suggestion into a guarantee.

## Other useful workflows

Run a link checker:

```yaml
name: Check links in Markdown files
on:
  schedule:
    - cron: 0 0 * * 1   # midnight every Monday
  push:
    branches: [main]
  pull_request:
  workflow_dispatch:

jobs:
  check-links:
    name: Linkspector
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v7
      - name: Run linkspector
        uses: umbrelladocs/action-linkspector@v1
        with:
          github_token: ${{ secrets.github_token }}
          reporter: github-pr-review
```

Links rot without anyone touching the repository: a supplier moves their documentation, a paper's DOI changes host. A weekly scheduled run catches that, where a pull request triggered run never would. The `schedule` trigger is a good fit.

`reporter: github-pr-review` makes the action post its findings as review comments on the pull request, inline at the offending line, rather than burying them in a log.

## Next

CI proves the code is good. [Deployment](#) covers the other half of CI/CD: automatically publishing the result once it is.

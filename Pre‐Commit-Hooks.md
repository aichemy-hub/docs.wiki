# Pre-commit Hooks

Pre-commit hooks are checks that run automatically on your machine when you type `git commit`. If a check fails, the commit is refused until you fix the problem. Many of the checks fix the problem for you automatically.

This is the fastest feedback loop in the whole quality pipeline. A formatting error caught by a hook costs you three seconds and stops that same error being a waste of time for a reviewer, who can spend their time reviewing the important stuff. If the same error is instead caught by CI, that's fine but it does mean a failed pipeline and a follow up commit to fix it.

## What "hook" means

`git` has always supported hooks: scripts it runs at defined moments in its lifecycle, stored in `.git/hooks/`. The one we care about is the `pre-commit` hook, which runs after you type `git commit` but before the commit is actually created.

We don't have to write the script by hand and `.git/hooks/` is not tracked by git anyway, so you cannot share them with collaborators. The [pre-commit](https://pre-commit.com/) framework is the way forward. You declare the checks you want in a tracked YAML file then the framework installs the git hook, downloads each tool into its own isolated environment, and runs them for you.

Two consequences worth noting:

- Every collaborator gets exactly the same checks at exactly the same versions, because the versions are pinned in the tracked config.
- You do not need to install `ruff`, `mypy`, `codespell` etc. into your project environment for the hooks to work. pre-commit manages its own copies.

## Setting it up

Install the framework. Hopefully you've added it to the dev dependencies of your repository:

```bash
# poetry
poetry install --with dev

# pip
pip install -r dev-requirements.txt
```

Then install the git hook itself:

```bash
pre-commit install
```

This writes a small script into `.git/hooks/pre-commit`. It is a per clone operation: it runs once per machine, and every new person who clones the repository must run it too. This is why it belongs in `CONTRIBUTING.md`, and it is the single most common thing new contributors forget! If someone's pull request arrives with formatting errors that the hooks should have caught, this is almost always the reason.

## The configuration file

`.pre-commit-config.yaml` at the repository root lists the hooks. Here is an example:

```yaml
repos:
  - repo: https://github.com/pre-commit/pre-commit-hooks
    rev: v4.6.0
    hooks:
      - id: check-merge-conflict
      - id: debug-statements
      - id: trailing-whitespace
      - id: end-of-file-fixer
      - id: pretty-format-json
        args: [--autofix, --indent, '4', --no-sort]
```

The structure is: a list of **repos**, each pinned to a **rev** (a git tag), each providing one or more **hooks** selected by `id`. Extra `args` are passed to the underlying tool.

That first block is a fairly standard set:

- `check-merge-conflict`: refuses commits containing unresolved conflict markers (`<<<<<<<`).
- `debug-statements`: catches stray `breakpoint()` and `import pdb` calls.
- `trailing-whitespace` and `end-of-file-fixer`: cosmetic, but they eliminate a category of noisy diff where a file appears changed only because of invisible characters.
- `pretty-format-json`: normalises JSON formatting so that generated or hand edited config files stop producing spurious diffs.

### Linting and formatting

```yaml
  - repo: https://github.com/astral-sh/ruff-pre-commit
    rev: v0.4.4
    hooks:
      - id: ruff
        args: [--fix, --exit-non-zero-on-fix]
      - id: ruff-format
```

[Ruff](https://docs.astral.sh/ruff/) is doing two distinct jobs here.

`ruff` (the linter) checks for problems: unused imports, undefined names, missing docstrings, imports in the wrong order. Which rules apply is set in `pyproject.toml`, not here:

```toml
[tool.ruff.lint]
select = [
    "D",   # pydocstyle: docstring conventions
    "E",   # pycodestyle: style errors
    "F",   # Pyflakes: likely bugs
    "I",   # isort: import ordering
    "UP",  # pyupgrade: modernise old syntax
    "RUF", # ruff's own rules
]
pydocstyle.convention = "google"
```

The `args` are worth understanding. `--fix` tells ruff to repair what it can automatically. `--exit-non-zero-on-fix` tells it to fail *anyway* even after fixing. That combination is deliberate: pre-commit hooks operate on files staged for commit, and a hook that silently modified those files would produce a commit whose contents differ from what you staged. Failing forces you to look at the fix and stage the file again yourself.

`ruff-format` is a separate hook that reformats your code to a consistent style (line length, quote style, indentation, line breaking). It is opinionated and not configurable beyond a few options.

> [!NOTE]
> The linter hook id changed in later ruff versions: Some repos use `id: ruff`, while some on a newer `rev`, use `id: ruff-check`. If you copy a config between projects and pre-commit reports an unknown hook id, this mismatch is the likely cause.

### Type checking

```yaml
  - repo: https://github.com/pre-commit/mirrors-mypy
    rev: v1.10.0
    hooks:
      - id: mypy
        exclude: ^korobka/opentrons/agents/
        args: [--install-types, --non-interactive]
        additional_dependencies:
          - types-requests==2.32.*
          - requests==2.*
        language_version: python3.12
```

`mypy` reads your type annotations and checks that they are consistent: that you are not passing a `str` where an `int` is expected, not calling a method that does not exist, not forgetting that a function can return `None`. This is more valuable than it sounds, because a whole class of bug (a method returning bytes where the caller expects a parsed float) becomes a static error rather than a mystery.

Two fields here need explanation:

- `additional_dependencies`: mypy runs in its own isolated environment, so it cannot see your project's installed packages. To type check code that imports `requests`, the stub package must be installed *into mypy's environment*. That is what this list does. If mypy passes in CI but fails locally (or the reverse), a missing entry here is a common cause.
- `exclude`: a regular expression matching paths to skip. Temporary exclusions are fine; undocumented ones are not.

### Documentation and prose

```yaml
  - repo: https://github.com/igorshubovych/markdownlint-cli
    rev: v0.40.0
    hooks:
      - id: markdownlint-fix
  - repo: https://github.com/codespell-project/codespell
    rev: v2.3.0
    hooks:
      - id: codespell
        args: [-I, .codespell_ignore.txt, -S, '*.md']
```

`markdownlint-fix` normalises Markdown formatting. `codespell` catches misspellings in code and comments. Scientific codebases are full of terms a general purpose spell checker mistakes for typos, which is what `.codespell_ignore.txt` is for: add the false positives there rather than disabling the hook. The `-S '*.md'` argument skips Markdown files entirely.

### Checking your own configuration

```yaml
  - repo: https://github.com/python-jsonschema/check-jsonschema
    rev: 0.28.3
    hooks:
      - id: check-github-workflows
```

This validates your GitHub Actions workflow files against GitHub's published schema. It is helpful because without it, a typo in a workflow file is only discovered after you push, wait for the run, and read the error. With it, you find out before the commit exists.

## The commit loop

The first few times you commit with hooks installed, this happens:

```console
$ git commit -m "Add Sartorius balance driver"
check merge conflicts.....................................................Passed
debug statements..........................................................Passed
trim trailing whitespace..................................................Failed
- hook id: trailing-whitespace
- exit code: 1
- files were modified by this hook

Fixing korobka/balance/sartorius.py

ruff......................................................................Failed
- hook id: ruff
- files were modified by this hook

ruff-format...............................................................Passed
```

The commit did not happen. The hooks modified your files on disk. The fix is to stage those modifications and commit again:

```bash
git add -u
git commit
```

The second attempt passes, because the problems are already fixed. This feels like friction at first and becomes automatic quickly.

When a hook *cannot* auto fix something (mypy in particular, which reports errors but does not rewrite your code) there is nothing to stage. Read the message, fix it yourself, then stage and commit.

## Running the hooks manually

```bash
# Run every hook against every file in the repository
pre-commit run --all-files

# Run one specific hook
pre-commit run mypy --all-files
```

`--all-files` makes the git hook check everything not just *staged* files. When you add a new hook, or change a rule in `pyproject.toml`, the existing code has never been checked against it so running across everything shows you the true state of the repository.

Do this the first time you add pre-commit to an existing project. You'll likely get a large diff, which you can commit on its own, separately from any behavioural change, so that reviewers can skip past it rather than hunting for real changes inside a thousand line reformat.

## Bypassing the hooks

```bash
git commit --no-verify
```

This skips all hooks. There are legitimate uses (committing work in progress to a scratch branch to move it between machines) and one illegitimate one, which is getting a broken commit onto a shared branch because you are in a hurry.

The illegitimate use is largely prevented by re running the same hooks in CI, covered on the [Continuous Integration](#) page. `--no-verify` gets past your laptop but it does not get past a required status check.

## Keeping hooks up to date

The `rev` fields pin every hook to a specific version. That pinning is what makes the checks reproducible, but it also means they go stale.

```bash
pre-commit autoupdate
```

This rewrites every `rev` to the latest release. You can automat this with a workflow that runs weekly and opens a pull request with the result:

```yaml
name: Pre-commit auto-update

on:
  schedule:
    - cron: 0 0 * * 1   # midnight every Monday

jobs:
  auto-update:
    runs-on: ubuntu-20.04
    steps:
      - uses: actions/checkout@v7
      - uses: actions/setup-python@v6
      - uses: browniebroke/pre-commit-autoupdate-action@main
      - uses: peter-evans/create-pull-request@v8
        with:
          token: ${{ secrets.GITHUB_TOKEN }}
          branch: update/pre-commit-hooks
          title: Update pre-commit hooks
          commit-message: 'chore: update pre-commit hooks'
          body: Update versions of pre-commit hooks to latest version.
```

The `cron` expression `0 0 * * 1` means minute 0, hour 0, any day of month, any month, day of week 1 (Monday). The five fields are minute, hour, day of month, month, day of week; [crontab.guru](https://crontab.guru/) is useful for decoding them.

Because the result is a pull request rather than a direct push, CI runs against the updated hooks before anything merges. If a new `ruff` release introduces a rule your code violates, you find out in a pull request you can close, not in a broken `main`.

That pull request can also be merged automatically. See [Dependabot](#), which covers the shared auto-merge workflow handling both bots.

## Next

The same hooks that run on your laptop should also run on GitHub's servers, so that a `--no-verify` commit or an uninstalled hook cannot slip past. That, plus the test suite, is [Continuous Integration](#).

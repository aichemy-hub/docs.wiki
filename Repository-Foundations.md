# Repository Foundations

Everything else in this guide (CI, Dependabot, branch protection, templates) assumes a repository laid out in a particular way. This page covers that layout, so start here.

## Creating the repository

On GitHub, click **New** from the repositories page, or go to `github.com/new`.

A few choices matter here:

- **Owner**: for group projects, create the repository under the organisation account (for example `aichemy-hub` or `greenawaylab`), not your personal account. Repositories under a personal account leave with you when you finish your PhD. Moving a repository later is possible but disruptive: forks, clones, issue references and CI secrets all need attention.
- **Visibility**: private is a reasonable default for unpublished work. Note that some GitHub features (Pages on free plans, certain security features) behave differently on private repositories. You can flip to public later.
- **Add a README / .gitignore / licence**: tick all three. Choose the `Python` `.gitignore` template. For the licence, think carefully before choosing; it is a decision with real consequences and it is much easier to set at the start than to change once other people have contributed. Take a look at https://choosealicense.com/ and talk to your group/supervisor. 

Then clone it:

```bash
git clone https://github.com/greenawaylab/korobka.git
cd korobka
```

## The files at the root

A mature Python repository accumulates a set of dotfiles at the root that configure the tools around your code. Here are some examples and what each one is for. (you don't necessarily need all of them):

```text
korobka/
├── .github/                  # Everything GitHub reads: workflows, templates, bot config
├── .pre-commit-config.yaml   # Which quality hooks run before each commit
├── .gitignore                # Files git should never track
├── .editorconfig             # Basic whitespace rules, respected by most editors
├── .markdownlint.yaml        # Style rules for Markdown files
├── .codespell_ignore.txt     # Words the spell checker should not flag
├── .vscode/                  # Shared editor settings (optional but convenient)
├── pyproject.toml            # Package metadata, dependencies, and tool configuration
├── poetry.lock               # Exact resolved dependency versions
├── mkdocs.yml                # Documentation site configuration
├── README.md                 # What this project is and the first thing anyone reads
├── CONTRIBUTING.md           # How to set up and contribute; read by new group members
├── CODE_OF_CONDUCT.md        # Behavioural expectations for contributors
├── LICENSE                   # Terms under which others may use the code
├── package-name/             # The actual Python package
└── tests/                    # The test suite
```

You do not need all of these on day one. The ones that matter from the start are `pyproject.toml`, `.gitignore`, `README.md` and the `.github/` directory.

## Inside `.github/`

This directory is special because GitHub reads it and changes its own behaviour based on what it finds. Nothing here affects your Python code - it's purely configuration for GitHub's services.

It could look like this:

```text
.github/
├── workflows/                     # GitHub Actions: automation that runs on GitHub's servers
│   ├── ci.yml                     # Tests and quality checks on every push and PR
│   ├── docs.yml                   # Builds and publishes the docs site
│   ├── auto-merge.yml             # Approves and merges bot pull requests
│   ├── check-links.yml            # Finds broken links in Markdown
│   └── pre-commit_autoupdate.yml  # Weekly PR bumping pre-commit hook versions
├── ISSUE_TEMPLATE/                # Forms shown when someone opens an issue
│   ├── bug.yml
│   └── feature.yml
├── PULL_REQUEST_TEMPLATE.md       # Prefilled description when someone opens a PR
└── dependabot.yml                 # Which dependencies to monitor for updates
```

Each of those files has its own page in this wiki. The important thing for now is to note that **a file in a specific place with a specific name switches on a specific GitHub behaviour.** There is no registration step and no dashboard where you enable workflows. You just commit `ci.yml` into `.github/workflows/`, push it, and GitHub starts running it.

This also means typos are silent. A workflow at `.github/workflow/ci.yml` (missing the `s`) simply never runs, and GitHub will not warn you. If automation you have just added appears to do nothing, check the path and the filename first. **A common error is missing the `.` in `.github/`!**

## `pyproject.toml`

This single file describes your package and configures most of your tooling. It replaced the older scattering of `setup.py`, `setup.cfg`, `requirements.txt` and per tool config files.

It has two kinds of content.

**Package metadata**, under `[project]`: the name, version, description, authors and runtime dependencies. For example:

```toml
[project]
name = "korobka"
version = "0.1.0"
description = "Unified collection of lab equipment software"
authors = [
    { name = "Aleksandr Ostudin", email = "ao1423@ic.ac.uk" },
    { name = "Daniel Davies", email = "d.w.davies@imperial.ac.uk" },
    { name = "Sean Gurung", email = "s.gurung23@imperial.ac.uk" },
]

dependencies = [
    "numpy >=1.2.0",
    "opentrons >=9.1.1",
    "pymodbus >=3.13.1",
    ...
]
```

**Tool configuration**, under `[tool.*]` sections: one section per tool. The package configures `mypy`, `pytest` and `ruff` here:

```toml
[tool.ruff]
target-version = "py312"
line-length = 120

[tool.ruff.lint]
select = [
    "D",   # pydocstyle
    "E",   # pycodestyle
    "F",   # Pyflakes
    "I",   # isort
    "UP",  # pyupgrade
    "RUF", # ruff
]
pydocstyle.convention = "google"
```

This centralisation is significant. Because the rules live in `pyproject.toml`, running `ruff` on your laptop and running it inside a GitHub Actions runner produce identical results. There is no "works on my machine" gap to argue about (yay!).

You can also use `pyproject.toml` to record deliberate exceptions. For example you can quarantine known type errors rather than weakening the rules globally:

```toml
# --- Pre-existing type debt in the hardware-driver code -----------------
# These modules predate the package split and carry type errors that only
# become visible now that CI installs `opentrons` ...
[[tool.mypy.overrides]]
module = [
    "opentrons_drivers.common.helpers",
    "opentrons_drivers.common.methods",
    ...
]
ignore_errors = true
```

The comment explaining *why* is as valuable as the config itself. A bare `ignore_errors = true` with no explanation is indistinguishable from carelessness six months later, so is practically useless.

## Managing dependencies

Your project depends on other packages, and those packages depend on further packages. Two problems follow. First, you need to record what you depend on. Second, you need everyone (and every CI run) to install the *same* versions, or you will spend ages debugging failures that only reproduce on one machine.

The solution in both cases is a **lock file**: a machine generated file recording the exact resolved version of every package in the tree, direct and transitive. You commit it to the repo. There are various ways to arrive at this file, including:

### Poetry

Poetry handles dependency resolution, lock files, virtual environments and packaging in one tool.

```bash
# Install everything, including dev and docs dependency groups
poetry install --with dev,docs

# Activate the environment (or prefix every command with `poetry run`)
eval $(poetry env activate)
```

In this example we split dependencies into optional **groups**, so that a CI job installing only what it needs stays fast:

```toml
[tool.poetry.group.dev]
optional = true

[tool.poetry.group.dev.dependencies]
mypy = "^2.3.0"
pytest = "^9.1.1"
pytest-cov = "^7.1.0"
pre-commit = "^4.6.0"
ruff = "^0.15.21"
...

[tool.poetry.group.docs]
optional = true

[tool.poetry.group.docs.dependencies]
mkdocs = "^1.6.1"
mkdocs-material = "^9.7.6"
...
```

The resolved versions land in `poetry.lock`, which is committed. When CI runs `poetry install`, it reads the lock file and gets the exact environment you have locally.

### pip-tools

You can also use plain `pip` with `pip-tools`. Dev dependencies are declared in `pyproject.toml`:

```toml
[project.optional-dependencies]
dev = [
    "ruff",
    "mypy",
    "pip-tools",
    "pre-commit",
    "pytest",
    ...
]
```

and `pip-compile` resolves those into a pinned `dev-requirements.txt`, which is committed and is what CI installs. The installation steps are then:

```bash
pip install -r dev-requirements.txt
pip install -e .
```

The `-e` flag installs in **editable** mode: the installed package points at your working directory rather than copying files, so your edits take effect immediately without reinstalling.

### Which should you use?

For a new single package project, Poetry is the gentler option: one tool with the lock file is managed for you. `pip-tools` is a better fit when you need finer control over the install, when a monorepo makes a single Poetry environment awkward, or when the server or environment you're deploying on constrains you to plain `pip`.

The choice matters far less than committing a lock file at all so make sure you do that either way.

## A `Makefile` for common commands

You can put frequently used commands behind `make` targets, which is a small thing that pays off constantly. For example:

```makefile
install-dev:   # Install dev tooling + package (editable)
lint:          # Run pre-commit (ruff, mypy, ...) on all files
test:          # Run the test suite
build-wheel:   # Build the package wheel into dist/wheels
```

New group members can then run `make install-dev` and `make test` without first learning which of Poetry, pip, pytest and pre-commit this particular project uses. It also gives you one obvious place to document how the project is built, which tends to stay accurate because people run it.

## `CONTRIBUTING.md`

This isthe file that turns "ask someone how to set up the repo" into a link, and it is an important piece of documentation in a group project with changing members.

It should essentially cover:

1. **Overview**: the tools used and why (Poetry, pre-commit, pytest, MkDocs, GitHub Actions).
2. **Initial setup**: numbered commands from `git clone` to `pre-commit install`.
3. **Contribution workflow**: branch, commit, push, open a pull request, address review.
4. **What to expect**: that CI runs automatically, that all checks must pass, that a maintainer approval is required before merge.

Point 4. ensures that if someone opens their first pull request and it immediately goes red with a `mypy` failure, having been told in advance that this is normal and how to fix it is the difference between a productive afternoon and a discouraging one.

## Next

With the repository laid out, move on to [Pre-commit Hooks](#), which sets up the quality checks that run on your machine. Those same checks are then re-run in CI, so it is the natural next step.

# Setting Up a Python Repository on GitHub

This wiki is a practical guide to setting up a Python project on GitHub properly: automated testing, code quality checks, dependency updates, documentation deployment and the review process that ties them together.

## Who this is for

You already write Python, you may have used `git` to save your work, and you have probably cloned a repository. What you have likely not done is set up the automation that runs around your code: checks that run when you open a pull request, bots that keeps your dependencies current and the rules that stop somebody pushing a bad commit to the `main` branch.

That automation is what this guide covers. None of it is particularly difficult; it is mostly a matter of putting YAML files in the right place plus a few settings in the GitHub web interface.

## Reading order

The pages build on each other in the order below, so if you are setting up a new repository from scratch, work through them in sequence. If you are looking up one specific thing, jump straight to it.

| Page | What it covers |
| --- | --- |
| [Repository Foundations](#) | Creating the repository and laying out the files that everything else assumes: `pyproject.toml`, `.gitignore`, the `.github/` directory, and how the two example repos manage dependencies. |
| [Pre-commit Hooks](#) | Automatic formatting, linting and type checking that runs on your machine before a commit is created. This is your first and fastest quality gate that catches problems in seconds rather than minutes. |
| [Continuous Integration](#) | GitHub Actions from first principles: workflows, jobs, steps and runners. Walks through the `ci.yml`, explains matrix builds across operating systems, and shows how the pre-commit hooks are re-run in CI as a QA step. |
| [Deployment](#) | The "CD" half of CI/CD. How to build a MkDocs site and publish it to GitHub Pages automatically on every merge to `main`, including the Pages settings and token permissions that make it work. |
| [Protecting the Main Branch](#) | Why `main` should be read only to everyone (including you), and how to configure a ruleset so changes can only arrive through a reviewed pull request with passing checks. |
| [Dependabot](#) | The bot that opens pull requests when your dependencies release new versions. Covers what it monitors, how to configure it, and how to have its pull requests approved and merged automatically without that being reckless. |
| [Issue and PR Templates](#) | Structured forms that prompt contributors for the information you actually need when they report a bug, request a feature or open a pull request. |
| [GitHub Settings Checklist](#) | A consolidated reference for every setting in the GitHub web interface that the rest of this guide depends on. Useful as a final sweep once your files are in place. |

## The shape of the finished thing

By the end you will have a repository where:

1. Nobody can push directly to `main`; all changes arrive as pull requests.
2. Every pull request automatically runs formatting, linting, type checking and the full set of tests across the operating systems you care about.
3. A pull request cannot be merged until those checks pass and a human has approved it.
4. Dependency updates arrive on their own, prove themselves against the test suite, and merge without you touching them.
5. Documentation rebuilds and republishes itself whenever `main` changes.

The aim is that the tedious, error prone parts of maintaining shared scientific software (does this still work on Windows? did that dependency update break anything? has anyone actually read this change?) get answered by machines so that you can spend your attention on the chemistry.

> [!NOTE]
> GitHub moves its settings around and renames menus periodically. Where a page gives a navigation path such as `Settings > Rules > Rulesets`, the labels may have shifted slightly by the time you read it. The underlying concept will be in the same area of the settings sidebar.

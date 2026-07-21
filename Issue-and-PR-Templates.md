# Issue and PR Templates

Templates prefill the description box when somebody opens an issue or a pull request, prompting them for the information you will otherwise have to ask for.

The problem they solve is mundane and constant. Someone reports "the balance driver is broken" with no information about which balance or what the error was.A template asks all the questions up front, at the only moment when the reporter has the details in front of them.

## Issue templates

Modern issue templates are **issue forms**: YAML files that render as a proper web form with labelled fields, some of which can be mandatory. They live in `.github/ISSUE_TEMPLATE/`, one file per template.

Common use cases are `bug.yml` and `feature.yml`.

### The bug report form

```yaml
name: Bug report
description: Report a bug or issue with the software
title: 'BUG: '
body:
  - type: markdown
    attributes:
      value: |
        Please fill in as much detail as possible.
  - type: textarea
    id: description
    attributes:
      label: Bug description
      description: What is the bug?
      placeholder: A clear and concise description of what the bug is.
    validations:
      required: true
  - type: textarea
    id: steps
    attributes:
      label: Steps to reproduce
      description: How can we reproduce the bug?
      placeholder: A clear and concise description of the steps to reproduce the bug.
    validations:
      required: true
  - type: textarea
    id: expected
    attributes:
      label: Expected behavior
      description: What do you expect to happen?
      placeholder: A clear and concise description of what you expected to happen.
    validations:
      required: true
```

The top level keys control how the template is offered:

- **`name`** and **`description`**: what appears on the template chooser when somebody clicks **New issue**.
- **`title`**: a prefix for the issue title. `'BUG: '` means every bug report is titled `BUG: something`, which makes the issue list scannable at a glance and easy to filter.

Then `body` is a list of fields. Each has a `type`, an `id` for referring to it, and `attributes` controlling how it renders:

- **`type: markdown`**: just text shown to the person filling the form. Use it for instructions.
- **`type: textarea`**: a multi line box, which is what you want for anything that might contain a traceback.
- **`label`**: the field name.
- **`description`**: help text under the label.
- **`placeholder`**: greyed out example text inside the empty box.
- **`validations: required: true`**: the form cannot be submitted while this is empty.

The three required fields here are chosen well:

1. **What is the bug?**
2. **How do we reproduce it?**
3. **What did you expect instead?**

The third looks redundant but catches the case where described behaviour turns out to be correct and the reporter's expectation was wrong! That is a documentation problem, not a code problem, and you can only tell them apart if you asked.

### The feature request form

```yaml
name: Feature suggestion
description: Suggest a new feature or enhancement for the software
title: 'FEATURE: '
body:
  - type: markdown
    attributes:
      value: |
        Please fill in as much detail as possible.
  - type: textarea
    id: description
    attributes:
      label: Feature description
      description: What is the feature?
      placeholder: A clear and concise description of what the feature is.
    validations:
      required: true
  - type: textarea
    id: motivation
    attributes:
      label: Motivation
      description: Why is this feature needed?
      placeholder: A clear and concise description of why this feature is needed.
    validations:
      required: true
  - type: textarea
    id: further
    attributes:
      label: Further details
      description: Any further details about the feature?
```

The **Motivation** field separates "this would be neat" from "three of us are working around this weekly". Six months later, that distinction could be the basis for prioritisation.

Note that **Further details** has no `validations` block, so it is optional. Make required only what you genuinely cannot do without because a form with eight mandatory fields gets abandoned half filled or just filled with "n/a".

### Other field types

Beyond `markdown` and `textarea`:

**`input`** for a single line:

```yaml
  - type: input
    id: version
    attributes:
      label: Korobka version
      description: Output of `poetry version`
      placeholder: 0.1.0
    validations:
      required: true
```

**`dropdown`** for a fixed set of choices. Better than a free text field for anything you want to filter on later, since it prevents the same thing being written three different ways:

```yaml
  - type: dropdown
    id: instrument
    attributes:
      label: Which instrument?
      options:
        - Opentrons OT-2
        - Sartorius balance
        - Dobot arm
        - xArm
        - Other / not instrument specific
    validations:
      required: true
```

**`checkboxes`** for acknowledgements or multi select:

```yaml
  - type: checkboxes
    id: checks
    attributes:
      label: Before submitting
      options:
        - label: I have searched existing issues for a duplicate
          required: true
        - label: I am running the latest version from `main`
```

Adding an environment field (operating system, Python version, instrument firmware) to the bug form is usually worth it. A surprising share of bugs turn out to be platform specific, and asking automatically saves time.

### Automatic labels and assignees

Any template can apply labels and assign people automatically:

```yaml
name: Bug report
description: Report a bug or issue with the software
title: 'BUG: '
labels: ["bug", "triage"]
assignees:
  - dandavies99
```

Labels applied at creation time mean your issue list is filterable from the start.

### The template chooser

Add `.github/ISSUE_TEMPLATE/config.yml` to control the screen shown when someone clicks **New issue**:

```yaml
blank_issues_enabled: false
contact_links:
  - name: Questions and general discussion
    url: https://github.com/imperial-college-london/korobka/discussions
    about: Ask a question about using Korobka here rather than opening an issue.
  - name: Group documentation
    url: https://imperial-college-london.github.io/korobka/
    about: Check the docs before reporting a problem.
```

`blank_issues_enabled: false` removes the "open a blank issue" option, forcing everyone through a template. It does improve consistency, but it also blocks the legitimate case of an issue that fits no existing category, and people respond by cramming a mismatched issue into whatever template is closest. Leaving blank issues enabled is absolutely ok for an internal research repository where everyone reporting is a colleague.

`contact_links` add entries to the chooser that lead elsewhere instead of opening an issue. 

## Pull request templates

The pull request template is a single Markdown file, `.github/PULL_REQUEST_TEMPLATE.md`, and its contents become the prefilled description of every new pull request. There is no YAML form equivalent.

Example:

```markdown
# Description

_Please include a summary of the change and which issue is fixed (if any). Please also
include relevant motivation and context. List any dependencies that are required for
this change._

Fixes # (issue)

## Type of change

Please delete all options that do not apply to your pull request. For example, if your change is a bug fix, keep only the "Bug fix" option and delete the others.

- Chore (non-breaking change that doesn't change the code)
- Documentation (non-breaking change that adds or improves the documentation)
- New feature (non-breaking change which adds functionality)
- Optimization (non-breaking, back-end change that speeds up the code)
- Refactor (non-breaking change that restructures existing code)
- Bug fix (non-breaking change which fixes an issue)
- Breaking change (whatever its nature)

## Checklist

- [ ] All tests pass (eg. `python -m pytest`)
- [ ] The documentation builds and looks OK (eg. `mkdocs serve`)
- [ ] Pre-commit hooks run successfully (eg. `pre-commit run --all-files`)
- [ ] Code is commented, particularly in hard-to-understand areas
- [ ] Tests added if appropriate.
- [ ] Issues have been opened to tackle unresolved problems in the future. (Indicate issue here: # (issue))
```

**Description** prompts for what changed and why. The italic text is instructions to the author, meant to be deleted.

`Fixes # (issue)` is functional rather than decorative. Writing `Fixes #42` makes GitHub link the pull request to issue 42 and **close that issue automatically when the pull request merges**. The recognised keywords are `Fixes`, `Closes` and `Resolves`. This is the mechanism that keeps an issue tracker honest; without it, issues stay open long after the work is done and the backlog becomes fiction.

**Type of change** classifies the work. This shapes review: a reviewer reads a refactor differently from a bug fix, and the word "Breaking" appearing in a description is a prompt to check who else depends on the code before approving.

**Checklist** is the interesting one, and worth being clear eyed about. Several items duplicate what CI already enforces: tests passing and pre-commit succeeding are checked automatically and cannot be lied about, because a red check blocks the merge. Their value here is as a reminder to run them *before* pushing, which saves a slow round trip through CI.

The items CI cannot check are the ones that matter most:

- Is the code commented where it is hard to follow?
- Were tests added for the new behaviour? (CI can measure coverage but cannot tell whether the tests are meaningful.)
- Have follow up issues been opened for the things you knowingly left undone?

That last item is quietly one of the best things in Korobka's template. The realistic alternative to "open an issue for it" is a `TODO` comment nobody reads again.

### The two repositories differ

opentrons-drivers uses checkboxes for the type of change rather than asking you to delete lines, and splits the checklist into two sections:

```markdown
## Key checklist

- [ ] All tests pass (eg. `python -m pytest`)
- [ ] Pre-commit hooks run successfully (eg. `pre-commit run --all-files`)

## Further checks

- [ ] Code is commented, particularly in hard-to-understand areas
- [ ] Tests added or an issue has been opened to tackle that in the future. (Indicate issue here: # (issue))
```

The split acknowledges something real: a checklist where every item is equally weighted gets ticked uniformly without thought. Separating the two things that always matter from the ones that sometimes do gives the author a reason to actually read them.

The delete versus tick distinction is a genuine trade off. Ticking is less effort and the boxes remain visible as a record. Deleting produces a cleaner final description and forces an explicit choice. Neither is wrong; pick one and be consistent.

### Keeping it short

The strongest advice about pull request templates is to keep them shorter than feels right. Every item you add dilutes the ones already there. A twenty item checklist is not twice as rigorous as a ten item one; it is a form people tick through without reading, which is worse than five items they actually consider.

Both examples here sit at a defensible length. If you add to yours, consider removing something.

### Multiple pull request templates

You can offer several by putting them in `.github/PULL_REQUEST_TEMPLATE/` (a directory, note) and selecting one with a URL query parameter such as `?template=bugfix.md`. In practice this is rarely worth it, because nobody remembers the URLs. One good template beats four unused ones.

## Where these files can live

Both templates and workflows are read from `.github/` on the **default branch**. Two consequences:

- Editing a template on a feature branch has no visible effect until it merges. This confuses people testing a new template, since the chooser stubbornly shows the old version.
- If your organisation has a `.github` repository, templates defined there apply to every repository that lacks its own. Useful for a group standardising across many projects; a source of confusion if you do not know it exists and templates appear from nowhere.

## Verifying your templates

Issue forms are validated against a schema, and a malformed file is **silently ignored**: the template simply does not appear in the chooser, with no error anywhere.

Guard against this by extending the `check-jsonschema` hook already present in both repositories' pre-commit configs. It currently validates workflows:

```yaml
  - repo: https://github.com/python-jsonschema/check-jsonschema
    rev: 0.28.3
    hooks:
      - id: check-github-workflows
```

The same repository provides `check-github-issue-forms` alongside it, so adding that hook id gives your issue templates the same protection your workflows already have. Worth doing, given that the failure mode is invisible.

Otherwise, test by clicking **New issue** on GitHub after merging and confirming each template appears and each required field behaves.

## Next

The [GitHub Settings Checklist](#) collects every web interface setting the whole guide depends on, as a final pass to confirm nothing is missing.

# Protecting the Main Branch

By default, anyone with write access to a repository can push any commit directly to `main` at any time. Branch protection removes that ability, so that changes can only arrive through a pull request that has passed its checks and been reviewed.

This is the setting that makes everything else in this guide binding rather than advisory. CI that reports a failure nobody has to act on is a suggestion; CI that blocks the merge button is a guarantee.

## Why bother

You may think that if everyone is careful the protection mostly gets in your own way. BUT:

**`main` is what other people get.** When a collaborator clones the repository to run an experiment tomorrow, they get `main`. If `main` is broken, they are upset and angry, and they will probably assume they did something wrong before they suspect the repository. The cost of a broken `main` scales with the number of people depending on it, and it is paid by people who did not break it.

**Every change gets read by a second person.** In research code this is where the bugs are really are found. A unit test confirms the code does what you told it to; a reviewer notices that what you told it to do isn't quite right, scientifically!

**It creates a record.** Six months later, when the results from March look wrong, "what changed and why" is answerable. Each pull request carries a description, a discussion, a review and, ideally, link to the issue that prompted it. A stream of direct commits to `main` is less useful.

**It makes automated dependency merging safe.** Approving a bot's pull requests automatically sounds alarming, and would be, except that a protected `main` means the bot's changes still have to pass the test suite before they end up in `main`. See [Dependabot](#).

Protection stops *you* pushing to `main` accidentally, which is a mistake experienced developers make regularly. 

## Rulesets and the older interface

GitHub has two systems for this. **Branch protection rules** are the original; **rulesets** are the newer replacement, offering layering, bypass lists and the ability to apply one policy across many repositories in an organisation.

Both work but use rulesets for anything new.

## Setting up a ruleset

1. Go to the repository's **Settings** tab.
2. Select **Rules > Rulesets** in the left sidebar.
3. Click **New ruleset > New branch ruleset**.
4. Give it a name, for example `Protect main`.
5. Set **Enforcement status** to **Active**. (**Evaluate** is a dry run mode that reports what would have been blocked without blocking it - useful when introducing new rules.)
6. Under **Target branches**, click **Add target > Include default branch**. This tracks whatever your default branch is called rather than hardcoding the name.
7. Tick the rules below.
8. Click **Create**.

## The rules

### Restrict deletions

Prevents `main` from being deleted. Nobody deletes the default branch on purpose but people delete it by accident while cleaning up merged branches.

### Block force pushes

A normal push adds commits. A **force push** replaces history, and any commits that were on the branch but are not in the new version are gone, along with anyone else's work built on top of them.

Force pushing your own feature branch is fine and often necessary. Force pushing a shared branch is not ok. Always on for `main`.

### Require a pull request before merging

Direct pushes to `main` are rejected; changes must arrive as a pull request. Several sub options appear:

**Required approvals**: set to `1` for a small group. This is the number of approving reviews needed before the merge button activates. Setting it to `0` while keeping the rule still forces changes through pull requests, which preserves the audit trail even if you cannot always find a reviewer.

> [!IMPORTANT]
> With required approvals set to `1`, you cannot merge your own pull request unaided. In a two person project where the other person is away, this is blocking. Decide either to accept `0` approvals (keeping the pull request trail without the review gate) or add a bypass list, described below. Best not to discover this at the point where you need to merge something urgently.

**Dismiss stale pull request approvals when new commits are pushed**: an approval applies to the code that was reviewed. If further commits arrive afterwards, the approval no longer describes what would be merged. Turn this on to make approvals more meaningful. 

**Require review from Code Owners**: only relevant once you have a `CODEOWNERS` file mapping paths to people. Useful in a larger project where the person who understands a certain part of the code should change that part. Skip it initially.

**Require conversation resolution before merging**: every review comment thread must be marked resolved. Prevents the common case where a reviewer raises a substantive question, the author pushes an unrelated fix, and the question is left without an answer.

### Require status checks to pass

Tick it, then add the checks that must be green.

The checks are identified by job name, and **they only appear in the search box once they have run at least once on the repository**. If the list is empty, push a commit, let CI run, then come back. 

For example you could require:

- `pre-commit`, the formatting, linting and type checking job.
- The `test` job. Because it runs as a matrix, each combination appears as its own check (`test (ubuntu-latest, 3.12)`, `test (windows-latest, 3.12)`, `test (macos-latest, 3.12)`). Add all of them, or your protection only covers one platform.

> [!NOTE]
> Matrix jobs produce one check per combination, and the names embed the matrix values. If you later change the Python version or add an operating system, the check names change, and your required checks silently no longer match anything. Revisit this list whenever you edit the matrix. Requiring a check that never runs blocks every pull request forever.

**Require branches to be up to date before merging**: forces a pull request to include the latest `main` before it can merge, so the tested state is the state that will exist after merging. It catches conflicts where two changes are individually correct and jointly broken. The cost is that every merge invalidates every other open pull request, which becomes tedious with more than a few at once. For a small group, turn it on.

### Require linear history

Rejects merge commits, so `main` reads as a straight sequence rather than a braid. Combined with squash merging (each pull request becoming one commit) this produces a history where every entry is one reviewed change with a description, which is far easier to read months later.

Optional, but recommended for a project where the history is a record of what happened to the experiment.

### Require signed commits

Requires cryptographic signatures proving each commit came from who it claims. Skip unless you have a real compliance reason.

## Bypass permissions

A ruleset can list actors who are exempt. Under **Bypass list**, add roles (Repository admin, Maintain) or specific apps.

Use this sparingly. An admin bypass that everyone has is not really protection. The pattern for a small group is no bypass at all, with admins retaining the ability to temporarily set the ruleset to **Disabled** in a genuine emergency.

One case where a bypass entry is legitimate is a GitHub App that needs to push automation commits. Prefer granting it narrowly over granting it to human roles.

## How this interacts with auto-merge

**Allow auto-merge** (in **Settings > General > Pull Requests**) adds a button to every pull request meaning "merge this as soon as its requirements are satisfied". The pull request then sits there until checks pass and reviews arrive, and merges itself the moment they do.

This is what makes protection tolerable in practice. You are not sitting watching a CI run so you can click merge. You can just queue it and move on. It's the mechanism the bot auto-merge workflow uses:

```yaml
      - name: Enable auto-merge for Dependabot PRs
        run: |
          gh pr review --approve "$PR_URL"
          gh pr merge --auto --merge "$PR_URL"
```

`gh pr merge --auto` requests auto-merge; the branch ruleset decides whether the requirements are met. The bot cannot bypass anything. It supplies the approval, and the protection still demands that every required check passes before the merge happens. If Dependabot proposes an update that breaks your tests, the pull request stays open with a red cross, exactly as a human's would.

If **Allow auto-merge** is not enabled in settings, `gh pr merge --auto` fails and the whole automation does nothing. See the [GitHub Settings Checklist](#).

## Verifying it works

Test the protection rather than assuming it:

```bash
git checkout main
git pull
echo "# test" >> README.md
git commit -am "Test protection"
git push
```

You should be rejected:

```console
remote: error: GH006: Protected branch update failed for refs/heads/main.
remote: error: Changes must be made through a pull request.
```

Then clean up:

```bash
git reset --hard origin/main
```

If the push succeeds, the ruleset is not targeting the branch you think it is. Check that **Enforcement status** is **Active** rather than **Evaluate**, that the target includes the default branch, and that you are not exempt through the bypass list.

## Next

With `main` protected and CI required, automated dependency updates become safe to merge without review. That is [Dependabot](#).

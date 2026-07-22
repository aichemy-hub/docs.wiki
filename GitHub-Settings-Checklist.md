# GitHub Settings Checklist

Roughly half of the setup in this guide is files you commit. The other half is settings in the GitHub web interface, and those are easier to forget because nothing in your repository records them.

Use this page when setting up a new repository, or when something in the automation is not working and you suspect a missing toggle.

> [!NOTE]
> GitHub reorganises and renames its settings periodically. Where a path below no longer matches exactly, the setting will usually be in the same region of the sidebar under a similar name.

Everything below starts from the repository's **Settings** tab, which is visible only if you have admin access. If you cannot see it, ask whoever owns the repository or the organisation.

## Order of operations

Some settings depend on others, so this sequence avoids backtracking:

1. General settings and merge behaviour.
2. Actions permissions.
3. Commit the workflow files and let CI run once. **Status checks do not appear in the ruleset picker until they have run at least once.**
4. Branch ruleset, including required status checks.
5. Dependabot and security settings.
6. Pages, after the deployment workflow exists.
7. Collaborators.

## 1. General

**Settings > General**

### Features

| Setting | Recommendation |
| --- | --- |
| Wikis | On, if you are keeping documentation like this here |
| Issues | On. Templates and `Fixes #` linking both depend on it |
| Discussions | Optional. Useful for keeping questions out of the issue tracker |
| Projects | Optional |

### Pull Requests

This section is key for several pieces of the automation.

| Setting | Recommendation | Why |
| --- | --- | --- |
| Allow merge commits | Your choice | Preserves branch structure in history |
| Allow squash merging | Recommended | Collapses a pull request to one commit; required if you enable linear history |
| Allow rebase merging | Optional | Replays commits individually onto `main` |
| **Allow auto-merge** | **On** | **Required.** Without it, `gh pr merge --auto` fails and bot auto-merge silently does nothing |
| Automatically delete head branches | On | Otherwise Dependabot's branches accumulate indefinitely |

Enable at least one merge method, or nothing can merge at all. If you enabled **Require linear history** in your ruleset, do not rely on merge commits, since the two are contradictory and produce a pull request that cannot be merged by any available method.

## 2. Actions

**Settings > Actions > General**

### Actions permissions

Controls which actions your workflows may use. **Allow all actions and reusable workflows** is the simplest and is what both example repositories need, since they use third party actions (`pre-commit/action`, `umbrelladocs/action-linkspector`, `peter-evans/create-pull-request`, `browniebroke/pre-commit-autoupdate-action`).

If your organisation restricts this to verified creators only, those third party actions are blocked and the relevant workflows fail. An organisation owner has to allowlist them individually.

### Workflow permissions

**The radio buttons**: choose **Read repository contents and packages permissions**, the more restrictive option. This sets the *default* `GITHUB_TOKEN` scope for workflows that do not declare their own. Individual workflows then request exactly what they need through a `permissions:` block, as the examples we saw do:

```yaml
permissions:
  contents: read
  pages: write
  id-token: write
```

The permissive alternative grants write access to every workflow whether or not it needs it, which is precisely the situation a compromised action would exploit.

**The checkbox**: tick **Allow GitHub Actions to create and approve pull requests**.

This is off by default and is required for the bot auto-merge workflow, whose first command is `gh pr review --approve`. Without it that command fails with a permissions error.

It can also be locked at organisation level, in which case the checkbox appears greyed out and an organisation owner must enable it under the organisation's own Actions settings.

## 3. Rules and branch protection

**Settings > Rules > Rulesets > New ruleset > New branch ruleset**

Covered fully in [Protecting the Main Branch](#). In summary:

| Field | Value |
| --- | --- |
| Ruleset name | `Protect main` |
| Enforcement status | Active |
| Target branches | Add target > Include default branch |

Rules to enable:

- **Restrict deletions**
- **Block force pushes**
- **Require a pull request before merging**
  - Required approvals: `1` (or `0` in a very small group; see the caveat below)
  - Dismiss stale pull request approvals when new commits are pushed
  - Require conversation resolution before merging
- **Require status checks to pass**
  - Require branches to be up to date before merging
  - Add each required check by name
- **Require linear history** (optional, recommended alongside squash merging)

For our earlier example, the required checks are `pre-commit` plus each matrix combination of the `test` job: `test (ubuntu-latest, 3.12)`, `test (windows-latest, 3.12)`, `test (macos-latest, 3.12)`.

> [!IMPORTANT]
> Three ways this rule commonly misfires:
>
> - **Checks are missing from the picker.** They only appear after running once. Push a commit, wait for CI, then return.
> - **A required check no longer exists.** Matrix check names embed the matrix values, so changing the Python version or adding an operating system changes the names. A required check that never runs blocks every pull request permanently. Revisit this list whenever you edit the matrix.
> - **Code Owners review is required.** A bot's approval does not satisfy it, so auto-merge appears to work while nothing ever merges.

On required approvals: with `1`, you cannot merge your own pull request unaided. In a two person project this will block you at some point.

## 4. Code security

**Settings > Code security** (may appear as **Code security and analysis**, or under an **Advanced Security** heading)

| Setting | Recommendation | Why |
| --- | --- | --- |
| Dependency graph | On | Nothing else here works without it and is often off by default on private repositories |
| Dependabot alerts | On | Warns when a dependency has a known vulnerability |
| Dependabot security updates | On | Opens a fix pull request automatically |
| Secret scanning | On if available | Catches an API key or password committed by accident |
| Push protection | On if available | Blocks the push before the secret enters history at all |

Routine version updates are configured by `.github/dependabot.yml` in your repository rather than here. See [Dependabot](#).

Secret scanning and push protection are free on public repositories; on private ones availability depends on your plan. Push protection in particular is worth enabling wherever you can, because removing a secret from git history after the fact is harder than being stopped at the point of pushing.

## 5. Dependabot secrets

**Settings > Secrets and variables > Dependabot**

Only relevant if you depend on a private package registry or a private repository. Dependabot cannot see secrets stored under **Actions**; it has its own separate store, and this catches people out.

## 6. Pages

**Settings > Pages**

Under **Build and deployment**, set **Source** to **GitHub Actions**.

The default is **Deploy from a branch**, which expects prebuilt HTML on a `gh-pages` branch. With that default, the `actions/deploy-pages` step fails with an error that does not obviously point at this setting. If your documentation deployment fails on its final step, check here first.

Set this only after the deployment workflow exists. See [Deployment](#).

On a private repository, published Pages sites require GitHub Enterprise. On other plans the workflow runs and then fails at the publish step.

## 7. Environments

**Settings > Environments**

The `github-pages` environment is created automatically by the first successful deployment, so there is nothing to do before then.

Afterwards, open it and set **Deployment branches** to `main` only. That prevents a workflow running on any other branch from publishing to the live site.

## 8. Collaborators and teams

**Settings > Collaborators and teams**

Roles, from least to most access:

| Role | Can |
| --- | --- |
| Read | Clone, open issues, comment |
| Triage | The above, plus manage issues and pull requests without write access |
| Write | Push to branches, open pull requests. **The right level for most contributors** |
| Maintain | The above, plus most settings, excluding destructive actions |
| Admin | Everything, including deleting the repository and changing rulesets |

Write is enough for everyday work once `main` is protected; branch protection is what stops write access from meaning "can break `main`". Keep Admin to one or two people. In a university group, make sure at least two of those people are staff rather than students, so that access does not leave with a graduating cohort.

## Verifying the whole setup

Once the settings are in place, confirm the behaviour rather than assuming it.

**Direct push to `main` is blocked:**

```bash
git checkout main && git pull
echo "# test" >> README.md
git commit -am "Test protection"
git push
# Expect: remote: error: GH006: Protected branch update failed
git reset --hard origin/main
```

**Checks run and gate the merge:** open a small pull request. Confirm that CI starts, that the checks panel lists everything you marked required, and that the merge button is disabled while they run.

**Auto-merge is available:** on that same pull request, confirm an **Enable auto-merge** button appears. If it does not, **Allow auto-merge** is off in General settings.

**Templates appear:** click **New issue** and confirm the chooser lists your templates. Open a pull request and confirm the description is prefilled. Remember that both are read from the default branch, so they do nothing until merged.

**Dependabot is running:** check **Insights > Dependency graph > Dependabot**. It shows the last check per ecosystem and reports errors parsing `dependabot.yml`, which otherwise fails silently.

**Deployment works:** merge something to `main` and watch the Actions tab. The URL appears in **Settings > Pages** and in the Environments panel on the repository home page.

## Quick reference

| Setting | Location | Needed for |
| --- | --- | --- |
| Allow auto-merge | General > Pull Requests | Bot auto-merge, queued human merges |
| Automatically delete head branches | General > Pull Requests | Keeping the branch list clean |
| Allow Actions to create and approve PRs | Actions > General > Workflow permissions | `gh pr review --approve` in auto-merge |
| Read only default token | Actions > General > Workflow permissions | Least privilege |
| Branch ruleset on default branch | Rules > Rulesets | All protection |
| Required status checks | Rules > Rulesets | Making CI binding |
| Dependency graph | Code security | Everything Dependabot |
| Dependabot alerts and security updates | Code security | Vulnerability patching |
| Pages source set to GitHub Actions | Pages | Documentation deployment |
| Deployment branch restriction | Environments > github-pages | Preventing stray deployments |

## Things that are files, not settings

For completeness, the parts of this guide that live in the repository rather than the web interface:

| File | Purpose |
| --- | --- |
| `.github/workflows/ci.yml` | Tests and quality checks |
| `.github/workflows/docs.yml` | Documentation deployment |
| `.github/workflows/auto-merge.yml` | Approving and merging bot pull requests |
| `.github/workflows/check-links.yml` | Finding broken links |
| `.github/workflows/pre-commit_autoupdate.yml` | Weekly hook version bumps |
| `.github/dependabot.yml` | Which dependencies to monitor |
| `.github/ISSUE_TEMPLATE/*.yml` | Issue forms |
| `.github/PULL_REQUEST_TEMPLATE.md` | Pull request description |
| `.pre-commit-config.yaml` | Local quality hooks |
| `pyproject.toml` | Package metadata and tool configuration |

As a useful consequence, because these are files, copying them to a new project gives you most of the setup immediately. Only the settings on this page have to be redone by hand each time.

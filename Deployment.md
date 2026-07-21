# Deployment

Continuous deployment (CD) is the other half of CI/CD: once a change has been proved good, it is published automatically, with no human running a command.

Deployment could also simply target a package's documentation site. Every merge to `main` rebuilds the MkDocs site from the current source and publishes it to GitHub Pages.

## Why automate documentation

The recurring failure mode automated docs fixe is specific: API documentation generated from docstrings drifts out of date the moment the build becomes a manual step. Somebody builds it before a group meeting, then nobody builds it for eight months, and the published site describes a version of the code that no longer exists. Automating it means the site is never more than one merge behind the source.

## Example deployment workflow

`.github/workflows/docs.yml`:

```yaml
name: Deploy to GitHub Pages

on:
  push:
    branches: [main]
  workflow_dispatch:

# Sets permissions of the GITHUB_TOKEN to allow deployment to GitHub Pages
permissions:
  contents: read
  pages: write
  id-token: write

# Allow only one concurrent deployment, skipping runs queued between the run in-progress and latest queued.
# However, do NOT cancel in-progress runs as we want to allow these production deployments to complete.
concurrency:
  group: pages
  cancel-in-progress: false

jobs:
  test:
    uses: ./.github/workflows/ci.yml

  # Single deploy job since we're just deploying
  deploy:
    needs: test
    timeout-minutes: 15
    environment:
      name: github-pages
      url: ${{ steps.deployment.outputs.page_url }}
    runs-on: ubuntu-latest
    steps:
      - name: Checkout
        uses: actions/checkout@v7

      - uses: actions/setup-python@v6
        with:
          python-version: '3.12'

      - name: Install Poetry
        run: python -m pip install --upgrade pip poetry

      - name: Install dependencies
        run: poetry install --with docs
      - name: Build docs with MkDocs
        run: poetry run mkdocs build --strict
      - name: Setup Pages
        uses: actions/configure-pages@v6
      - name: Upload artifact
        uses: actions/upload-pages-artifact@v5
        with:
          path: site
      - name: Deploy to GitHub Pages
        id: deployment
        uses: actions/deploy-pages@v5
```

### Triggering only on `main`

```yaml
on:
  push:
    branches: [main]
  workflow_dispatch:
```

Unlike `ci.yml`, which runs on every branch, this runs only when `main` changes. This is because branch protection means the only way for `main` to change is a reviewed and tested pull request being merged, "push to `main`" is equivalent to "a change was approved and merged".

`workflow_dispatch` keeps a manual button available, which you will want the first time a deployment fails for an external reason and you need to retry without inventing a commit.

### Reusing the CI workflow

```yaml
jobs:
  test:
    uses: ./.github/workflows/ci.yml

  deploy:
    needs: test
```

Rather than copying the test steps, the deploy workflow **calls** `ci.yml` as a reusable workflow. That is what the `workflow_call:` trigger in `ci.yml` exists to permit.

`needs: test` then makes `deploy` wait for it and skip entirely if it fails.

Two benefits. First, no duplication: when the test setup changes, it changes in one file. Second, the guarantee is airtight; the site is only ever built from a commit that passed the full suite, including the pre-commit job, on all three operating systems.

The reason this check is worth having, given that CI already ran on the pull request, is that pull request CI tests the *merge preview*, not the final merged commit. If two pull requests merge in quick succession, each was tested against a `main` that no longer exists. Re running on the actual merged commit catches the rare case where two individually fine changes conflict semantically.

### Permissions and OIDC

```yaml
permissions:
  contents: read
  pages: write
  id-token: write
```

Every workflow run gets an automatic credential called `GITHUB_TOKEN`, scoped to that run and discarded when it ends. The `permissions` block declares what that token may do. Anything not listed is denied.

The principle is least privilege: this workflow needs to read your code and write to Pages, so those are granted, and nothing else is. If the workflow were compromised (say through a malicious dependency in an action) the damage is bounded by this list. Notice that `contents` is `read`, not `write`: a documentation deployment does not need to be able to modify the repository.

`id-token: write` permits the workflow to request an **OIDC token**: a short lived, cryptographically signed statement of the form "this is workflow `docs.yml` running on branch `main` of repository `korobka`". The Pages deployment action presents that token instead of a stored secret.

This eliminates a long lived credential. There is no deployment key sitting in your repository secrets that could leak, that needs rotating, or that still works after the student who created it graduates. The token is created per run, expires in minutes, and is bound to this specific workflow.

### Concurrency

```yaml
concurrency:
  group: pages
  cancel-in-progress: false
```

If two pull requests merge within a minute of each other, two deployments start. Without coordination they can finish out of order, leaving the site showing the older build.

A concurrency `group` allows only one run in that group at a time. `cancel-in-progress: false` lets a running deployment finish rather than being killed part way, which for a live site is the behaviour you want. Queued runs collapse so that only the newest waits, since intermediate builds are already obsolete.

For a pull request CI workflow the opposite setting is usually right: if you push three times in quick succession, cancelling the first two runs saves time and you only care about the latest.

### The environment

```yaml
    environment:
      name: github-pages
      url: ${{ steps.deployment.outputs.page_url }}
```

An **environment** is a named deployment target. It gives you a deployment history in the repository's Environments tab, shows the live URL on the pull request that caused each deployment, and, if you configure them, enforces protection rules such as required reviewers or a branch allow list.

The `url` is filled in from the output of the step with `id: deployment`. Referring to a step's outputs by its `id` is a general pattern in Actions.

`timeout-minutes: 15` caps the job. Without a timeout, a hung job can occupy a runner for six hours before GitHub gives up. Setting a realistic maximum is a good insurance policy.

### The build and publish steps

```yaml
      - name: Install dependencies
        run: poetry install --with docs
      - name: Build docs with MkDocs
        run: poetry run mkdocs build --strict
```

`--with docs` installs the optional docs group defined in `pyproject.toml` (MkDocs, the Material theme, `mkdocstrings` and its plugins) on top of the main dependencies.

`mkdocs build --strict` writes the static site into `site/`. As on the CI page, `--strict` turns warnings into failures, so a broken cross reference or an unimportable module stops the deployment rather than publishing a page with a big gap.

```yaml
      - name: Setup Pages
        uses: actions/configure-pages@v6
      - name: Upload artifact
        uses: actions/upload-pages-artifact@v5
        with:
          path: site
      - name: Deploy to GitHub Pages
        id: deployment
        uses: actions/deploy-pages@v5
```

Three GitHub maintained actions handle publication. `configure-pages` reads your Pages settings and exposes them to the build. `upload-pages-artifact` packages the `site/` directory and uploads it. `deploy-pages` takes that artifact and puts it live, authenticating with the OIDC token enabled earlier.

The split between upload and deploy is deliberate: the artifact is a versioned, inspectable object. If a deployment publishes something unexpected, you can download the exact artifact from the run summary and look at it.

## Setting up GitHub Pages

The workflow alone is not enough and Pages must be switched on and pointed at Actions.

1. Go to the repository's **Settings** tab.
2. Select **Pages** in the left sidebar.
3. Under **Build and deployment**, set **Source** to **GitHub Actions**.

The default source is **Deploy from a branch**, which expects a `gh-pages` branch containing prebuilt HTML. With that setting, `deploy-pages` fails with a permissions error that does not obviously point at the cause. If your deployment fails on its final step, check this setting first.

Once a deployment succeeds, the site URL appears at the top of the same Pages settings screen, typically `https://<owner>.github.io/<repository>/`.

### Private repositories

On a private repository, published Pages sites require GitHub Enterprise. On other plans the workflow will run and then fail at the publish step. If your repository is private and this is where you are stuck, the options are to make the repository public, use Enterprise, or keep the `mkdocs build --strict` check in CI (which still validates that the docs compile) and skip publication for now.

### Checking the environment

After the first successful run, look at **Settings > Environments**. A `github-pages` environment will have been created automatically. You can add protection rules there; the useful one for a shared project is **Deployment branches**, restricted to `main`, which prevents a workflow on any other branch from publishing to the live site.

## Deploying software rather than documentation

Some repos will have a genuine software deployment rather than just docs. For example. a wheel built the package and installed onto the physical machines. In some cases, it is deliberately **not** automated in CI, and the reasons are instructive.

Three reasons to keep it manual:

1. **The target is physical.** E.g. robots sit on a lab network a GitHub runner cannot reach. Automating it would require a self hosted runner inside that network, which is a meaningful piece of infrastructure to maintain.
2. **The timing is not the machine's to choose.** Pushing new firmware to a robot part way through an experiment is unacceptable.
3. **The blast radius is different.** A bad documentation deployment is embarrassing. A bad driver deployment can crash a pipetting tip into a plate.

The general principle: automate deployment when the target is stateless, reversible and reachable. Keep a human in the loop when it is none of those things. Note you could have the *preparation* be automated (e.g `build-wheel` producing a reproducible artifact) and only the final act of pushing to hardware is manual, with a `--dry-run` option available.

## Next

All of this rests on `main` being trustworthy. [Protecting the Main Branch](#) is what makes it so.

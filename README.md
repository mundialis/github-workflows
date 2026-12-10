# Code quality setup for github repositories

## Workflows

### (Python) Linting

The python3 linting workflow uses `black`, `flake8`, `pylint`, `ruff` and `super-linter` to check the
code quality.

You can use it e.g. like this: [templates/workflows/linting.yml](https://github.com/mundialis/github-templates/blob/main/templates/workflows/linting.yml)

with the `with` section e.g. like this:

```yaml
    with:
      pylint-version: '2.17.4'
      VALIDATE_JAVASCRIPT_ES: false
      BASH_SEVERITY: 'warning'
```

or use e.g. `pylint-version: ''` to skip checks with pylint. (If one of
the versions is set to an empty string the code quality check will be skipped.)

Examples how `flake8`, `pylint`, `markdownlint`, `shellcheck` and `ruff` can be
configured are in the [linting-config-examples](linting-config-examples)
folder. The `pylint` and `ruff` configuration files do not need to be created if
they are not to be customized, since they will be copied by the workflow if they
do not exists, although an additional `ruff.toml` file will be merged.
See [linting-config-examples](linting-config-examples/README.md) for more
details on how to configure the individual linters.

To exclude files (files, folders or patterns) to be linted with super linter completely
(e.g. to exclude specific files from JSON linting via super-linter)
add them to the `linting.yml` in the repo where the workflow is used, e.g.:

```yaml
    with:
      SUPER_LINTER_FILTER_REGEX_EXCLUDE: ".*processing/templates/template_MAIN_loop.json"
```

Attention: This skips the whole file to be linted with super-linter!
 -> all-or-nothing per file
To exlude python files, use the dedicated exclude configs (e.g. `.flake8`).

Always prefer to exlude more specific rules instead of a whole file
as explained in the [linting-config-example](https://github.com/mundialis/github-workflows/tree/main/linting-config-examples#superlinter)


#### (Python) Linting - Post PR

For `ruff` and `black` linting, another workflow can propose suggestions to a pull request.
For this the additional file `post-pr-reviews.yml` has to be created e.g. like this example:

[templates/workflows/post-pr-reviews.yml](https://github.com/mundialis/github-templates/blob/main/templates/workflows/post-pr-reviews.yml)

It needs to be in the `main` branch to become active.
Code suggestions are only made for ruff and black if they are fixable by these tools.
Also suggestions can only be added near to lines changed in the PR.


### GRASS GIS addon tests

The GRASS GIS addon tests can be added to a repo with one GRASS GIS test.

The workflow downloads the NC sample location if the workflow is configured using `with`
`NC_TEST_DATA: 'NC'`.

You can use it like seen in this example:

[templates/workflows/grass-test.yml](https://github.com/mundialis/github-templates/blob/main/templates/workflows/grass-test.yml)


### GRASS GIS addon manual

The GRASS GIS addon (and multi addon) manual workflow can be added to a repo
with a GRASS GIS addon inside to create the addon manual and pubish the manual
to GitHub Pages.

You can use it e.g. like this: [workflows/grass-manual.yml](https://github.com/mundialis/github-templates/blob/main/templates/workflows/grass-manual.yml)

Attention: you have to activate GitHub Pages for the repository (see
[documentation](https://docs.github.com/en/pages/getting-started-with-github-pages/configuring-a-publishing-source-for-your-github-pages-site#publishing-from-a-branch))

After the GitHub Page is created you can go to the repo and click on the Settings next to "About" and check there "Use your GitHub Pages website". The GitHub Pages will appear under the description of the repo.

### Python Publishing

The python publish workflow creates a wheel and uploads it to release assets.
Also the python package is published on PyPI or test PyPI.

To use this workflow in the repo the **secrets** `TEST_PYPI_API_TOKEN` or
`PYPI_API_TOKEN` have to be set. Additional, you have to check under `Settings > Actions > General > Workflow permissions` the `Read and write permissions`.

For publishing on PyPI use a worflow like this: [workflows/python-publish.yml](https://github.com/mundialis/github-templates/blob/main/templates/workflows/python-publish.yml).

For publishing on test PyPI (initial setup only!!) only add `with` section and change secret name:

```yaml
jobs:
  publish-python:
    uses: mundialis/github-workflows/.github/workflows/python-publish.yml@main
    with:
      test_pypi: true
    secrets:
      PYPI_PASSWORD: ${{ secrets.TEST_PYPI_API_TOKEN }}
```

### CodeQL Code Scan

The CodeQL Code Scan scans the codebase for vulnerabilities. Supported
languages are python, C and github workflow files.
The vulnerability results are uploaded to GitHub Code Scanning at category "/language:${{matrix.language}}".

You can use it e.g. like this: [templates/workflows/codeql.yml](https://github.com/mundialis/github-templates/blob/main/templates/workflows/codeql.yml)


### SBOM Vulnerability Scan

The SBOM vulnerability scan workflow generates a CycloneDX SBOM and scans
dependencies for known vulnerabilities with Grype. The workflow supports
Docker images, Python projects using either `requirements.txt`
or `pyproject.toml` and static security scanning of Jupyter notebooks.

For Docker-based projects, the SBOM is generated from the built container
image and scanned with Grype. For Python projects, a virtual environment is
created from the provided dependency file and scanned directly to provide
valid SARIF artifact locations for GitHub Code Scanning.

Optionally, the generated SBOM can also be uploaded to Dependency-Track.
When Dependency-Track integration is enabled, findings without an existing
analysis state are initialized as `IN_TRIAGE` through a CycloneDX VEX
document. Existing manual or previous analysis states are preserved.

Based on the Dependency-Track analysis states, the workflow generates a
CSAF 2.0 VEX document and validates it automatically. The currently supported
Dependency-Track analysis states are mapped as follows:

- `IN_TRIAGE` → `under_investigation`
- `NOT_AFFECTED` → `known_not_affected`
- `EXPLOITABLE` → `known_affected`

Findings without a supported analysis state are not included in the CSAF
document. If no applicable findings are available, CSAF generation and
validation are skipped.

Optionally, the workflow can send email notifications when new findings are
detected or when the analysis state of an existing finding changes and a
CSAF VEX report can be generated. The validated CSAF VEX document is attached
to the notification email. The timestamp of the last successfully notified
event is stored as a Dependency-Track project property to prevent duplicate
notifications.

You can use the workflow for a Docker-based project e.g. like this: [templates/workflows/sbom-vulnerability-scan.yml](https://github.com/mundialis/github-templates/blob/main/templates/workflows/sbom-vulnerability-scan.yml).

To add manual trigger of the job, add it to `on` section:
```yaml
on:
  workflow_dispatch:
```

The `with` section differs, depending on docker usage:
```yaml
    with:
      dockerfile: docker/actinia-core-alpine/Dockerfile
      fail-build: false

      dependency-track: true
      dependency-track-url: ${{ vars.DEPENDENCY_TRACK_API_URL }}
      dependency-track-project-name: ${{ github.event.repository.name }}-container
      dependency-track-project-version: ${{ github.ref_name }}
      csaf-publisher-name: ${{ vars.CSAF_PUBLISHER_NAME }}
      csaf-publisher-namespace: ${{ vars.CSAF_PUBLISHER_NAMESPACE }}
      email-notification: true
      email-address: ${{ vars.CYBERSECURITY_EMAIL }}
```
For a Python project using `pyproject.toml` or `requirements.txt`,
the `with` section can look like this:
(mind difference of `dependency-track-project-name`!)

```yaml
    with:
      pyproject: pyproject.toml
      fail-build: false

      dependency-track: true
      dependency-track-url: ${{ vars.DEPENDENCY_TRACK_API_URL }}
      dependency-track-project-name: ${{ github.event.repository.name }}-application
      dependency-track-project-version: ${{ github.ref_name }}
      csaf-publisher-name: ${{ vars.CSAF_PUBLISHER_NAME }}
      csaf-publisher-namespace: ${{ vars.CSAF_PUBLISHER_NAMESPACE }}
      email-notification: true
      email-address: ${{ vars.CYBERSECURITY_EMAIL }}
```
For a repository containing Jupyter notebooks, the `with` section can look like this:

```yaml
with:
  notebooks: notebooks
```

The `notebooks` input can point to a single `.ipynb` file or to a directory containing notebooks.

If reviewed `detect-secrets` findings should be ignored, a repository-specific baseline can optionally be provided:

```yaml
with:
  notebooks: notebooks
  notebook-detect-secrets-baseline: .github/notebook-secrets-baseline.json
```

Notebook scanning can be used on its own or together with one of the Docker or Python scan targets.

For repositories where GitHub Code Scanning is not available, the GitHub
Security upload can be disabled while still using Dependency-Track:

```yaml
with:
  github-security: false
  dependency-track: true
```
Provide at most one dependency scan target:

- `dockerfile`: Path to the Dockerfile.
- `requirements`: Path to the `requirements.txt` file.
- `pyproject`: Path to the `pyproject.toml` file.

Jupyter notebooks can additionally or independently be scanned with:

- `notebooks`: Path to a Jupyter notebook or directory containing notebooks.

At least one scan target must be provided.

The calling job requires the following permissions:

- `contents: read` to check out the repository.
- `security-events: write` is required when `github-security` is enabled to upload
  vulnerability results to GitHub Code Scanning.

Optional inputs:
- `fetch_depth`: Number of commits to fetch during checkout. Use `0` to fetch the full history
 and tags. Default: `1`.
- `notebook-detect-secrets-baseline`: Path to a repository-specific `detect-secrets` baseline
 used for Jupyter notebook scanning.
- `fail-build`: Set to `true` if the workflow should fail when vulnerabilities above the severity
 cutoff are found. Default: `false`.
- `github-security`: Upload vulnerability scan results to GitHub Security. Default: `true`.
   Set to `false` for repositories where GitHub Code Scanning is not available.
- `additional-packages`: Space-separated list of additional system packages
  to install before creating a Python environment. For projects requiring
  GDAL, the required system packages can be provided through this input.
  The GDAL version in `requirements.txt` should not be pinned to a conflicting
  fixed version, because the workflow aligns it with the installed system
  version.
- `dependency-track`: Enable Dependency-Track integration. Default: `false`.
- `dependency-track-url`: Dependency-Track base URL. In mundialis and actinia-org
  repositories, use the organization variable `DEPENDENCY_TRACK_API_URL`.
- `dependency-track-project-name`: Project name used in Dependency-Track.
  The recommended convention is `${{ github.event.repository.name }}-container`
  for Docker scans and `${{ github.event.repository.name }}-application`
  for Python scans.
- `csaf-publisher-name`: Name of the CSAF publisher. Required when
  `dependency-track` is enabled. In mundialis and actinia-org repositories,
  use the organization variable `CSAF_PUBLISHER_NAME`.
- `csaf-publisher-namespace`: Namespace URI of the CSAF publisher. Required when
  `dependency-track` is enabled. In mundialis and actinia-org repositories,
  use the organization variable `CSAF_PUBLISHER_NAMESPACE`.
- `dependency-track-project-version`: Project version used in Dependency-Track.
  The recommended value is `${{ github.ref_name }}` so the project version
  follows the current branch, tag, or release reference.
- `email-notification`: Enable CSAF email notifications. Requires
  `dependency-track` to be enabled. Default: `false`.
- `email-address`: Email address used as the SMTP account, sender, and
  notification recipient. In mundialis and actinia-org repositories, use
  the organization variable `CYBERSECURITY_EMAIL`.

When Dependency-Track integration is enabled, the secret `dependency-track-api-key` must be
provided by the calling workflow.

When email notifications are enabled, `email-address` and the secret `smtp-password` must also
be provided. The mundialis and actinia-org organizations provide the following configuration
for this purpose:

- `CYBERSECURITY_EMAIL` as an organization variable.
- `CYBERSECURITY_EMAIL_APP_PASSWORD` as an organization secret.

The caller can pass them to the reusable workflow as follows:

```yaml
with:
  email-notification: true
  email-address: ${{ vars.CYBERSECURITY_EMAIL }}

secrets:
  smtp-password: ${{ secrets.CYBERSECURITY_EMAIL_APP_PASSWORD }}
```

The generated Docker or Python SBOM is uploaded as a workflow artifact.

The generated CSAF VEX document is validated within the workflow and is not
uploaded as a workflow artifact. When email notifications are enabled and a
relevant Dependency-Track event is detected, the validated CSAF document is
attached to the notification email.

### Generate Third-Party-License list on release

The workflow generates a json file with third-party-licenses as release asset.
The workflow can be used with a `Dockerfile`, a `requirements.txt` file, or a `pyproject.toml` file.

You can use it e.g. like this: [templates/workflows/third-party-licenses.yml](https://github.com/mundialis/github-templates/blob/main/templates/workflows/third-party-licenses.yml)

with `with` section e.g. like this:
```yaml
    with:
      # dockerfile: docker/actinia-core-alpine/Dockerfile
      requirements: requirements.txt
      # pyproject: pyproject.toml
      # additional-packages: "libgdal-dev gdal-bin build-essential"
```

Provide exactly one of the following inputs:

- `dockerfile`: Path to the Dockerfile.
- `requirements`: Path to the requirements.txt file.
- `pyproject`: Path to the pyproject.toml file.

Additional packages can be installed e.g. for gdal see example. In the
requirements.txt the gdal version not not be set to a fixed version, because
the system version of GDAL is used.

The workflow contains two jobs:
1. `generate`: The generation of the THIRD_PARTY_LICENSES.json file
2. `license-scan`: A scan of the file where warnings will be given when a license contains:
* "unknown": this should be fixed if possible, you can use following commands
to update the THIRD_PARTY_LICENSES.json
  ```bash
  # list all releases
  gh release list
  VERSION="0.0.0"
  # view assets from release
  gh release view ${VERSION}
  # download assets
  gh release download ${VERSION}
  # TODO adjust THIRD_PARTY_LICENSES.json
  # delete old THIRD_PARTY_LICENSES.json from release
  gh release delete-asset ${VERSION} THIRD_PARTY_LICENSES.json
  # upload adjusted THIRD_PARTY_LICENSES.json to release
  gh release upload ${VERSION} THIRD_PARTY_LICENSES.json
  ```
* OR "GLP/AGPL/LPGL": these versions need to be checked for
compability with the other licenses, see:
  * [Wiki licenses overview](https://en.wikipedia.org/wiki/Comparison_of_free_and_open-source_software_licenses#Approvals)
  * [compatibility-checker](https://joinup.ec.europa.eu/collection/eupl/solution/joinup-licensing-assistant/jla-compatibility-checker)


## Pre-commit
### Python Linting

The python3 linting pre-commit hook uses `black`, `flake8`, `pylint`
and `ruff` to check the code quality.

You can use it by adding a `.pre-commit-config.yml` file to the repo containing e.g.:

```yaml
repos:
-   repo: https://github.com/mundialis/github-workflows
    rev: 1.6.0
    hooks:
    -   id: linting
```

**Note**: Might need to adapt/update the release tag of repo within `pre-commit-config.yml`

It might take a while initially because the Dockerfile is build, after that cache is used.
To enable pre-commit, run

```bash
pip install pre-commit
pre-commit install
```

Then the code is linted before every commit.

To test the hooks without commits, you can run

```bash
pre-commit run -a
```

As configuration is reused from github workflows, a linting workflow using above reusable
workflow must exist at `.github/workflows/linting.yml`. It is configurable:

- Linter versions:
  - Default versions specified in github-workflows/.github/workflows/linting.yml are used.
  - If overwritten in workflow which uses this workflow, only '' is supported for now
    to skip this linter.
  - Overwriting the version is not supported yet, the default version
    will still be used due to permission errors.
- Linter config files:
  - Files in code repository will be used.
  - If no config file in code repository exists, will be downloaded from github-workflows
    from main branch (same behaviour as in workflow)

In general what happens during pre-commit is that the Dockerfile of this repository is build
while having access to all files in this repository - if needed later, they need to be copied.
The linting.sh is then executed with the code repository mounted, so all files of that
repository are accessible only during runtime of the docker container.

When the linting config files do not exist in your repository because no general adjustments
are necessary, the default configs are downloaded. To avoid duplicate downloads and to be
able to lint locally, they are kept and it makes sense to add them to the `.gitignore` file.
So if .pylintrc and .pylintrc_allowed_to_fail already exist, do nothing, else add them to
`.gitignore`. Also add some temporary config files for ruff to `.gitignore` like so:

```gitignore
.pylintrc
.pylintrc_allowed_to_fail
ruff-github-workflows.toml
ruff-merged.toml
```

Once in a while you can remove them manually to be in sync with the github-workflows default configs.

It is also recommended to add a `renovate.json` config with pre-commit enabled to your repository:

```json
{
  "$schema": "https://docs.renovatebot.com/renovate-schema.json",
  "extends": [
    "config:recommended"
  ],
  "pre-commit": {
    "enabled": true
  }
}
```

#### Development

To develop the pre-commit hook locally, cd into a code repository where you want to use it and run

```bash
pre-commit try-repo ../../github-workflows linting -a --verbose
```

If you want to start a container to debug the executed file, check last build docker image and run

```bash
docker run --rm -it --entrypoint sh -v $PWD:/src:rw,Z pre-commit-33a9cd78e77e8963da808aa71baf0b54
```

### Local linting


For quick local linting with the same flags as the linters use in the workflow and pre-commit,
you can add this snippet to your `~/.bashrc`:

Requirements:
- `pip install toml-union`
- have a local checkout of this repo at `~/repos/github-workflows` (or adjust below)

```bash
flake8() {
    if [ -z "$1" ]
    then
        LINT_TARGET=.
    else
        LINT_TARGET=$1
    fi

    /home/`whoami`/.local/bin/flake8 --count --statistics --show-source --jobs=4 $LINT_TARGET
}

alias black="black --check --diff --line-length 79 ."
alias pylint="pylint ."

ruff () {
    wget --continue https://raw.githubusercontent.com/mundialis/github-workflows/refs/heads/main/linting-config-examples/ruff.toml -O /tmp/ruff.toml -q
    toml-union ruff.toml /tmp/ruff.toml -o ruff-merged.toml
    /home/`whoami`/.local/bin/ruff check --config ruff-merged.toml --output-format=concise . --preview --unsafe-fixes
}

lint() {
    echo "Which Tool?"
    select tool in flake8 pylint black ruff
    do
        echo "Linting with $tool..."
        case $tool in
          flake8)
            flake8
            break
            ;;
          pylint)
            pylint
            break
            ;;
          black)
            black
            break
            ;;
          ruff)
            ruff
            break
            ;;
        esac
    done
}
```

Example usage:
```bash
17:49 $ lint
Which Tool?
1) flake8
2) pylint
3) black
4) ruff
#? 3
Linting with black...
All done! ✨ 🍰 ✨
208 files would be left unchanged.
```

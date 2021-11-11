## Pre-requisites

1. Update the version number in `pyproject.toml` and `netts/version.py` to, let's say, `0.6.4`.
1. Check that all tests are passing on the `main` branch.

## Automated Release


1. Create a [release](https://docs.github.com/en/repositories/releasing-projects-on-github/managing-releases-in-a-repository) and call that, also, `0.6.4`.

Whenever a new GitHub release is made, the `.github/workflows/pypi-release.yml` action should build and publish the package to PyPI. It will use a GitHub secret containing a PyPI token to authorise the release.

## Manual Release

If the automated release does not work, you may want to try publishing from the commandline:

1. Check out / pull the `main` branch.
1. Get a PyPI token from <https://pypi.org/manage/account/token/>, scoped to the `netts` project.
1. Tell Poetry to use it with `poetry config pypi-token.pypi $YOUR_PYPI_TOKEN`.
1. Build `netts` with `poetry build`.
1. Publish `netts` with `poetry publish`.

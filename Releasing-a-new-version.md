## Automated Release

Whenever a new GitHub [release](https://docs.github.com/en/repositories/releasing-projects-on-github/managing-releases-in-a-repository) is made, the `.github/workflows/pypi-release.yml` action should build and publish the package to PyPI. It will use a GitHub secret containing a PyPI token to authorise the release.

## Manual Release

1. Update the version numbers in 
1. Check that all tests are passing on the `main` branch.
1. Check out / pull the main branch to your machine.
1. Update the version number in `pyproject.toml` and `netts/version.py` to, let's say, `0.6.4`.

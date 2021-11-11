## Developer Dependencies

### Python dependencies

To get started install [Poetry](https://python-poetry.org/docs/).

Then ensure all dependencies are installed:

```bash
poetry install
```

Install additional dependencies to `~/netts`:

```bash
netts install
```

### Pre-commit

```bash
poetry run pre-commit run --all-files
```

### Unit tests

Run all unit tests excluding slow tests (require downloads) and those that write to `~/netts` (these run on GitHub Actions).

```bash
poetry run pytest --cov=netts --cov-report=xml tests -m "not ci_only"
```

### Preview docs

```bash
poetry run mkdocs serve --config-file docs/mkdocs.yml
```


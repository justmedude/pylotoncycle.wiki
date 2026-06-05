This page is a reminder for how releases work now.

References:
- https://realpython.com/pypi-publish-python-package/
- the GitHub workflows in this repo

Current release flow:

1. Bump the version everywhere it is tracked in the repo.
   Use `scripts/set_version.py` so `setup.py` and `pylotoncycle/__init__.py`
   stay aligned.
   ```bash
   python3 scripts/set_version.py 0.9.4
   ```
   Also update `.github/workflows/publish-testpypi-snapshot.yml` so the
   `base_version` default matches the new release line, and keep the README
   snapshot example in sync.

2. Run the local checks.
   ```bash
   python3 -m unittest discover -s examples/tests -p 'test_*.py'
   python3 -m black --check .
   python3 -m build
   ```

3. Open a PR for the version bump and merge it after CI is green.

4. Create a GitHub release from `main` using the release tag convention
   `v.X.Y.Z` and the release title `X.Y.Z`.
   For example, `v.0.9.4` created the `0.9.4` release.

5. The GitHub release triggers the `Publish to PyPI` workflow automatically.
   That workflow builds the distributions and publishes them to PyPI.

Optional test snapshot flow:

1. Run the `Publish TestPyPI Snapshot` workflow from GitHub Actions.
2. It bumps the package to a dev version like `0.9.4.dev6`, builds the
   artifacts, and publishes them to TestPyPI.
3. Use that snapshot to smoke test before cutting the final release.

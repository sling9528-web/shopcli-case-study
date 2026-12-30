# ShopCLI CI Pipeline

[Back to the case study](../README.md) · [My contributions](my-contributions.md)

## 1. Pipeline Overview

I configured GitLab CI to run three checks on merge requests, pushes to the default branch and Git tags. We enabled GitLab’s **Pipelines must succeed** setting so that a failed check would block a merge.

Running the pipeline again on the default branch checks how the merged code works with other changes that landed during development.

## 2. Pipeline Configuration

The jobs use a Python 3.10 image. The lint and test jobs run `uv sync --frozen` to install the dependencies recorded in `uv.lock`. The installation job starts without the cached environment and skips the shared setup.

I set `needs: []` on the test and installation jobs because neither depends on the output of an earlier stage. With enough runners, all three jobs can run in parallel. This can increase peak resource usage, but developers can see the test and installation results even when linting fails.

## 3. Quality Checks

### 3.1 Static Code Analysis

I used `uv run ruff check .` to flag unused imports and other violations of the project’s linting rules. This gave the team a consistent way to catch issues that might leave application behaviour unchanged.

### 3.2 Automated Testing

I configured `uv run pytest -v` to run the full test suite in a consistent environment. This reduced reliance on developers running tests manually and helped the team detect regressions before merging changes into the main branch.

### 3.3 Clean Installation Check

I used two commands to check whether ShopCLI could start without development dependencies.

```bash
uv sync --frozen --no-dev
uv run --no-sync shop --help
```

The first command installs the application without the development dependency group. The second runs the help command without changing that environment. This checks that the CLI entry point works and can reveal missing dependencies needed at startup.

## 4. Pipeline Validation

We deliberately added an unused `import os` in a separate merge request to test whether GitLab would block a change that passed the functional tests but failed linting.

| Check | Result | Observation |
|---|---|---|
| Ruff | Failed | Ruff reported F401 for the unused import. |
| pytest | Passed | The automated tests still passed. |
| Clean installation | Passed | The CLI displayed its help text. |

**GitLab blocked the merge.** This negative test confirmed that one failed job was enough to enforce the merge rule. We closed the request without merging it and verified that all three checks passed on the main branch.

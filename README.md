# Native merge queue lab

Disposable public synthetic fixtures; no production data or deployment.

Base: mode v1, feature disabled. PR A switches mode to v2. PR B enables a feature without v2 support. Each passes alone; A+B must fail. Fix B by adding v2 support, then let the native queue retest and merge.

The required `compatibility` job runs on both `pull_request` and `merge_group: checks_requested`. It checks actual fixture content, records the event and checkout SHA, and waits 45 seconds on merge groups solely to allow observation. There are no deployments, secrets, generated success statuses, or skipped assertions.

## Modes

The synthetic config supports modes v1 and v2; test.py rejects an enabled feature that lacks support for the active mode.

## How to run the tests

From the repository root, with Python 3 (no dependencies to install):

```sh
python3 test.py
```

It reads `config.json` and `feature.json`, prints `PASS` with both on success, and exits non-zero with an `AssertionError` if the fixtures are incompatible. This is the same command the `compatibility` CI job runs.

The README checks run with `python3 -m unittest discover -s tests`.

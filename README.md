# Assignment 6 – CI/CD Gatekeeper Pipeline

## Overview
This assignment implements strict conditional execution in a GitHub Actions workflow to prevent resource waste on broken code or unauthorized branches.

## Gatekeeper Logic
The expensive `train` job only runs when **all three conditions** are met:

1. **Dependency**: The lightweight `linter` job must pass first
2. **Branch Protection**: The push must be on the `main` branch
3. **Manual Intent**: The commit message must contain `[run-train]`

## Failure Handling
- If the `train` job fails, an `error_logs.txt` file is uploaded as a GitHub Actions Artifact for offline debugging
- A cleanup step runs via `always()` to print "Cleaning up temporary cloud volumes..." regardless of outcome

## How to Trigger Training
```bash
git commit -m "Update model config [run-train]"
git push origin main
```

## How to Skip Training
Simply push to `main` without the `[run-train]` tag:
```bash
git commit -m "Fix typo in README"
git push origin main
```
The `train` job will appear as **Skipped** in the Actions UI.

# Setup Guide

## For Existing Repositories

### 1. Copy Workflows
```bash
cp -r security-infrastructure/.github/workflows/* your-repo/.github/workflows/
cp security-infrastructure/configs/renovate.json your-repo/renovate.json
```

### 2. Add GitHub Secrets
1. Go to GitHub repo → Settings → Secrets and variables → Actions
2. Add `SNYK_TOKEN` from https://app.snyk.io/account/api-token

### 3. Commit and Push
```bash
git add .github/workflows/ renovate.json
git commit -m "ci: add security infrastructure"
git push origin main
```

## For New Repositories

Use the `workflow-sync` repository - it automatically adds all workflows to any new repo you create.

## Verification

- Go to repo → Actions tab
- Should see: `Comprehensive Security Scan`, `Renovate`, `Monthly Compliance Audit`
- First scan runs on next PR or push

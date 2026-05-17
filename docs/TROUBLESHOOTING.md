# Troubleshooting

## Workflow Not Running

1. Check if `.github/workflows/` files exist
2. Verify files are on `main` branch
3. Refresh page (Cmd+Shift+R)

## SNYK_TOKEN Error

1. Go to repo → Settings → Secrets
2. Verify `SNYK_TOKEN` exists
3. Get fresh token from https://app.snyk.io/account/api-token

## ORT Installation Failed

This is OK - ORT is optional. Other tools (Syft, ScanCode) will run.

## Renovate Not Creating PRs

1. Check if renovate.json exists
2. Verify GitHub App has access to repo

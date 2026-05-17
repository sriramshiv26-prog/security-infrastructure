# Architecture

## Defense-in-Depth Security

```
Code Created
    ↓
Pre-commit (Local)
├─ Semgrep
├─ Bandit
├─ ScanCode
└─ Gitleaks
    ↓
Git Push
    ↓
GitHub Actions (CI/CD)
├─ Semgrep, Bandit, Trivy
├─ Snyk (dependency CVEs)
├─ Syft (SBOM)
└─ ScanCode (licenses)
    ↓
Dependency Updates Detected
    ↓
Renovate (Auto-Patch)
├─ Create PR for updates
├─ Run tests
└─ Auto-merge if safe
    ↓
Monthly Compliance
├─ Generate SBOM
├─ License scan
├─ ORT analysis
└─ Archive (7 years)
```

## Cost Breakdown

| Component | Cost | Purpose |
|-----------|------|---------|
| GitHub Actions | Free (2k min/mo) | CI/CD |
| Snyk | Free tier | CVE scanning |
| Renovate | Free | Auto-patching |
| All other tools | $0 | Open source |
| **Total** | **$0/mo** | Complete security |

## ROI

- Time saved: 30+ min/week per repo
- Incidents prevented: ~2/year per repo
- Compliance ready: Full audit trail
- Cost: $0

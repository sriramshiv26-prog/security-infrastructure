# Workflow Documentation

## 1. Comprehensive Security Scan (security-scan.yml)

**When**: Every PR, push, and weekly Sunday
**What**: Scans code for vulnerabilities
**Tools**: Semgrep, Bandit, Trivy, Snyk, Syft, ScanCode

## 2. Renovate (renovate.yml)

**When**: Every Monday 3am
**What**: Auto-patches dependencies
**Rules**:
- Auto-merge minor/patch updates
- Auto-merge security vulnerabilities
- Manual review for major updates

## 3. Monthly Compliance (compliance.yml)

**When**: 1st of each month at 1am
**What**: Generates SBOM and compliance reports
**Tools**: Syft, ScanCode, ORT
**Output**: 7-year audit trail

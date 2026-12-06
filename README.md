# ci-templates

Reusable GitHub Actions workflows for small projects: free, open-source DevSecOps
checks plus basic language CI. Built to stay inside the free Actions minutes.

| Workflow | What it runs | Blocks the build? |
|---|---|---|
| `security.yml` | [Gitleaks](https://github.com/gitleaks/gitleaks) secret scan | Yes, on any secret |
| | [Trivy](https://github.com/aquasecurity/trivy) `fs` scan: dependencies and IaC misconfig | Report only (opt in with `trivy-fail-on`) |
| | [Semgrep CE](https://github.com/semgrep/semgrep) SAST, `--metrics=off` | Report only |
| `python.yml` | ruff, pip-audit, tests | Tests only |
| `powershell.yml` | PSScriptAnalyzer | Report only (opt in with `fail-on-error`) |

Results go to the job summary and a 14-day artifact. On public repositories,
Trivy and Semgrep SARIF is also uploaded to the Security tab (code scanning is
not available for private repositories without GitHub Advanced Security).

## Usage

Copy [`examples/ci.yml`](examples/ci.yml) to `.github/workflows/ci.yml` and keep the jobs you need.

```yaml
jobs:
  security:
    permissions:
      contents: read
      security-events: write
    uses: ahmetskulekci/ci-templates/.github/workflows/security.yml@v1
    with:
      trivy-fail-on: "CRITICAL"   # optional
```

## Design choices

- **Supply chain:** third-party actions are pinned to commit SHAs. Scanners are
  downloaded from their official releases at a fixed version and checked
  against the published checksums, instead of using wrapper actions.
- **Least privilege:** `contents: read` everywhere; `security-events: write`
  only for SARIF upload. Checkout does not persist credentials. No
  `pull_request_target`, no inherited secrets.
- **Minutes:** Linux runners only, `timeout-minutes` on every job, and callers
  cancel superseded runs with `concurrency`.
- **Secrets found in history:** rotate the credential, then rewrite or
  allowlist. Allowlisting alone leaves a live key in the history.

## Versioning

Callers pin `@v1`. Breaking changes get a new major tag.

## License

MIT

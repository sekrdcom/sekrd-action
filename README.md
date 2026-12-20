[![Sekrd on the GitHub Marketplace](https://img.shields.io/badge/Marketplace-Sekrd%20Deep%20Security%20Scanner-2A2F34?logo=github&logoColor=white)](https://github.com/marketplace/actions/sekrd-security-scan)

# Sekrd GitHub Action

Run a [Sekrd](https://sekrd.com) deep security scan against your deployed site
from any GitHub workflow. Uploads findings as SARIF so they show up in the
**Security** tab. Posts a PR comment with score + critical/high findings.

Built for teams deploying AI-built / vibe-coded apps (Lovable, Bolt, v0,
Next.js on Vercel, Supabase, Firebase) that want a per-PR security signal
without setting up self-hosted DAST infrastructure.

## Quick start

### 1. Get an API key

Sign in at [sekrd.com](https://sekrd.com) and create an API key under
[Dashboard → Settings](https://sekrd.com/dashboard/settings). Keys start with `sk_sekrd_`.

### 2. Add the key as a repository secret

In your GitHub repository, open **Settings → Secrets and variables → Actions**,
click **New repository secret**, name it `SEKRD_API_KEY`, and paste the key.

### 3. Pick the scan type for your plan

| `scan-type` | What runs | Plan |
|---|---|---|
| `free` | Free URL scan | Any plan, including Free |
| `deep` (action default) | Deep scan, all 15 providers | Paid plan: [Pre-Launch Audit or Continuous Pro](https://sekrd.com/pricing) |

The action defaults to `scan-type: deep`. On the Free plan a deep scan is
rejected with `403 paid plan required`, so set `scan-type: free` unless your
account has a paid plan.

SARIF upload to GitHub Code Scanning also needs a paid plan, because the API
only serves the SARIF export to paid accounts. On the Free plan, set
`upload-sarif: false`.

### 4. Add the workflow

Save this as `.github/workflows/sekrd.yml`. Replace `https://your-app.example.com`
with the public URL of your deployed site or preview deployment. The URL must be
reachable from the public internet.

**Free plan:**

```yaml
name: Security
on:
  pull_request:
  push:
    branches: [main]

permissions:
  contents: read
  pull-requests: write    # required for PR comments

jobs:
  sekrd:
    runs-on: ubuntu-latest
    steps:
      - uses: sekrdcom/sekrd-action@v1
        with:
          url: https://your-app.example.com
          api-key: ${{ secrets.SEKRD_API_KEY }}
          scan-type: free
          upload-sarif: false
```

**Paid plan (deep scan + SARIF upload):**

```yaml
name: Security
on:
  pull_request:
  push:
    branches: [main]

permissions:
  contents: read
  security-events: write  # required for SARIF upload
  pull-requests: write    # required for PR comments

jobs:
  sekrd:
    runs-on: ubuntu-latest
    steps:
      - uses: sekrdcom/sekrd-action@v1
        with:
          url: https://your-app.example.com
          api-key: ${{ secrets.SEKRD_API_KEY }}
          scan-type: deep
```

### Scanning preview deployments

To scan a different URL per run (for example a Vercel or Netlify preview), pass it
explicitly instead of hard-coding it:

- Store a fixed staging URL as a repository variable (**Settings → Secrets and
  variables → Actions → Variables**, name `PREVIEW_URL`) and use
  `url: ${{ vars.PREVIEW_URL }}`.
- For hosts that report deployments to GitHub, trigger on `deployment_status` and
  use `url: ${{ github.event.deployment_status.target_url }}`.

```yaml
name: Security (preview)
on:
  deployment_status:

permissions:
  contents: read
  pull-requests: write

jobs:
  sekrd:
    if: github.event.deployment_status.state == 'success'
    runs-on: ubuntu-latest
    steps:
      - uses: sekrdcom/sekrd-action@v1
        with:
          url: ${{ github.event.deployment_status.target_url }}
          api-key: ${{ secrets.SEKRD_API_KEY }}
          scan-type: free
          upload-sarif: false
```

## Inputs

| Input | Required | Default | Description |
|---|---|---|---|
| `url` | ✓ | — | Public URL to scan (preview deploys work) |
| `api-key` | ✓ | — | Sekrd API key — store as the `SEKRD_API_KEY` secret |
| `scan-type` |   | `deep` | `deep` (all 15 providers, paid plan) or `free` (free URL scan, any plan) |
| `fail-on` |   | `critical` | When to fail the job: `critical` (any critical finding), `high` (any critical or high finding), or `never` |
| `upload-sarif` |   | `true` | Upload SARIF to GitHub Code Scanning (paid plan required; set `false` on the Free plan) |
| `comment-on-pr` |   | `true` | Post score + top findings as PR comment |

## Outputs

| Output | Description |
|---|---|
| `scan-id` | The scan UUID |
| `score` | Score 0-100 (higher = more secure) |
| `verdict` | `SHIP`, `BLOCK_GRACE`, or `BLOCK` |
| `critical-count` | Number of critical findings |
| `high-count` | Number of high findings |
| `report-url` | Public HTML report URL |

## What Sekrd scans

15 providers running in parallel per deep scan:

- **Secrets** — leaked Stripe / OpenAI / GitHub / AWS keys in client JS
- **Supabase** — RLS bypass detection (anon-key table reads, open policies)
- **Firebase** — Firestore / RTDB / Storage public-rule detection (multi-region)
- **Payments** — Stripe / Paddle / LemonSqueezy webhook signature verification
- **Auth** — security headers (CSP, HSTS, COOP, CORP, Permissions-Policy), cookie flags
- **DAST** — Nuclei-backed: CSRF, rate limiting, error-page leaks, open redirects, reflected XSS
- **Active DAST** — CORS origin reflection, IDOR sequential-ID probes
- **Compliance** — GDPR posture (privacy policy, cookie consent, data deletion, trackers)
- **JS Security** — dangerous sinks (`innerHTML=`, `eval`), internal-URL leaks, localStorage auth tokens
- **MCP** — Model Context Protocol server security (7 rules: tool-poisoning, rug-pull, command injection)
- **Cost Exposure** — public API keys (Google Maps, Mapbox) without domain restriction
- **Network** — edge port scanning + SSL/TLS posture
- **Infra** — DNS email security (SPF, DMARC)
- **Dependencies** — known-vulnerable package detection
- **IaC** — Terraform / CloudFormation posture (where accessible)

Every finding carries CWE, OWASP Top 10 2021, ASVS 4.0, and CVSS v3.1 — see the full
[CWE mapping](https://sekrd.com/docs/cwe-mapping).

## Example: fail PR only on critical

```yaml
- uses: sekrdcom/sekrd-action@v1
  with:
    url: https://deploy-preview-123--my-site.netlify.app
    api-key: ${{ secrets.SEKRD_API_KEY }}
    fail-on: critical       # default
```

## Example: block on high too

```yaml
- uses: sekrdcom/sekrd-action@v1
  with:
    url: https://your-app.example.com
    api-key: ${{ secrets.SEKRD_API_KEY }}
    fail-on: high
```

## Example: report only, don't fail the build

```yaml
- uses: sekrdcom/sekrd-action@v1
  with:
    url: https://my-site.com
    api-key: ${{ secrets.SEKRD_API_KEY }}
    fail-on: never
    upload-sarif: true
    comment-on-pr: true
```

## Example: use the scan-id output

```yaml
- uses: sekrdcom/sekrd-action@v1
  id: sekrd
  with:
    url: https://my-site.com
    api-key: ${{ secrets.SEKRD_API_KEY }}

- name: Notify Slack on critical
  if: steps.sekrd.outputs.critical-count > 0
  run: |
    curl -X POST -H 'Content-Type: application/json' \
      -d "{\"text\":\"🚨 Sekrd found ${{ steps.sekrd.outputs.critical-count }} critical on ${{ steps.sekrd.outputs.report-url }}\"}" \
      $SLACK_WEBHOOK_URL
```

## Privacy

- Sekrd scans black-box: no source code uploaded. We fetch the public URL and analyze the response.
- API keys are stored encrypted at rest.
- Scan results are retained per your plan's retention policy (see [sekrd.com/pricing](https://sekrd.com/pricing)).
- Full privacy policy: https://sekrd.com/privacy
- Responsible-disclosure policy: https://sekrd.com/security-policy

## License

MIT. See `LICENSE`.

## Links

- Product: https://sekrd.com
- Pricing: https://sekrd.com/pricing
- Rule catalog: https://sekrd.com/rules
- CWE mapping: https://sekrd.com/docs/cwe-mapping
- Docs: https://sekrd.com/docs
- Trust center: https://sekrd.com/trust

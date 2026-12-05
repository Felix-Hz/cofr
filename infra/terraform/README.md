# Terraform: landing page

cofr is self-host only. The only thing we run is the static landing page at `cofr.cash`:

- private S3 bucket (`cofr-landing`), all public access blocked, TLS-only bucket policy
- CloudFront in front of it, reading the bucket through Origin Access Control
- ACM certificate (us-east-1) for `cofr.cash` and `www.cofr.cash`
- CloudFront Function: `www` → apex 301, `/terms` → `/terms/index.html`
- security headers (HSTS, nosniff, `X-Frame-Options: DENY`, referrer and permissions policies)
- DNS stays on Cloudflare: DNS-only CNAMEs to CloudFront plus the ACM validation records
- IAM roles GitHub Actions assumes over OIDC: `cofr-landing-deploy` (deploy), `cofr-terraform-plan`
  (read-only, PRs and `main`) and `cofr-terraform-apply` (admin, `production` environment). No long-lived AWS keys.

Cost is close to zero for a landing page: S3 storage is a few MB, CloudFront's free tier covers 1 TB and
10M requests a month, `PriceClass_100` keeps edge pricing at the cheapest tier, and one `/*`
invalidation per deploy stays inside the 1,000 free paths. No Route 53, WAF, or access logging.

## Setup

GitHub secrets: `CLOUDFLARE_API_TOKEN` (Zone → DNS → Edit on `cofr.cash`). See [Credentials and rotation](#credentials-and-rotation).

GitHub variables: `CLOUDFLARE_ZONE_ID`, `TF_PLAN_ROLE_ARN`, `TF_APPLY_ROLE_ARN`, and `GITHUB_OIDC_PROVIDER_ARN`
if the AWS account already has a GitHub Actions OIDC provider (only one is allowed per account).

The Terraform roles are created by this configuration, so a fresh account needs one local apply first.

Before the first apply, delete the existing `cofr.cash` and `www.cofr.cash` records in Cloudflare
(they point at the old tunnel), or Terraform cannot create its own. Leave every other record alone:
the MX, SPF, DMARC and DKIM records carry the domain's email.

Apply via the `Infrastructure` workflow, or locally:

```bash
cd infra/terraform
aws sso login --sso-session <session>
export AWS_PROFILE=cofr CLOUDFLARE_API_TOKEN=...
terraform init
terraform apply -var cloudflare_zone_id=<zone id>
```

Then copy the outputs into GitHub variables for the `Deploy Landing` and `Infrastructure` workflows:

| Output                     | GitHub variable           |
| -------------------------- | ------------------------- |
| `bucket_name`              | `LANDING_BUCKET`          |
| `distribution_id`          | `LANDING_DISTRIBUTION_ID` |
| `deploy_role_arn`          | `LANDING_DEPLOY_ROLE_ARN` |
| `terraform_plan_role_arn`  | `TF_PLAN_ROLE_ARN`        |
| `terraform_apply_role_arn` | `TF_APPLY_ROLE_ARN`       |

## Credentials and rotation

No secret values live in this repo. This table records what each credential is and when it expires.

| GitHub secret / variable | What it is | Scope | Expires |
| --- | --- | --- | --- |
| `CLOUDFLARE_API_TOKEN` (secret) | Cloudflare account-owned token for Terraform DNS | DNS Write on zone `cofr.cash` only | **2027-10-13** |
| `CLOUDFLARE_ZONE_ID` (variable) | `cofr.cash` zone ID | n/a | never |
| `TF_PLAN_ROLE_ARN` (variable) | IAM role for `terraform plan`, assumed over GitHub OIDC | `ReadOnlyAccess`, PRs and `main` | no long-lived key |
| `TF_APPLY_ROLE_ARN` (variable) | IAM role for `terraform apply`, assumed over GitHub OIDC | `AdministratorAccess`, `production` environment | no long-lived key |
| `LANDING_DEPLOY_ROLE_ARN` (variable) | IAM role assumed over GitHub OIDC by the `deploy / landing` job | S3 sync + CloudFront invalidation, `main` only | no long-lived key |

Rotating the Cloudflare token, before it expires:

1. Cloudflare dashboard → Manage Account → Account API Tokens → the Terraform DNS token → Roll
   (or create a new token with the same single permission and zone, valid for one year).
2. Paste the new value with `gh secret set CLOUDFLARE_API_TOKEN` (prompts, so it never lands in shell history).
3. Re-run the `Infrastructure` workflow; `infra-plan` should report no changes.
4. Update the expiry date in the table above.


## Deploys

`Deploy Landing` runs on every push to `main` that touches `apps/client`. The `build / landing` job
builds the client with `VITE_LANDING=1`, which prerenders `/`, `/terms` and `/privacy` to static HTML
and drops the PWA, and uploads it as an artefact. It has no cloud credentials, so dependency code that
runs during the build can't reach the bucket. The `deploy / landing` job downloads the artefact,
assumes the landing role, syncs it to S3 and invalidates CloudFront, running no project code.

It also publishes `apps/client/landing/sw.js`, a self-destructing service worker that clears the
hosted app's old worker and caches from browsers that installed it.

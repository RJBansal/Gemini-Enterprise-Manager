# Target Project Idle-Seat Reaper Terraform Module (`Org-2` / `BA-2`)

Deploys a least-privilege daily idle-seat Reaper Cloud Run Job into an **existing client project** by default (`create_project = false`), or optionally creates a brand-new isolated GCP project (`create_project = true`). Default cleanup policy: unassign seats never logged into after **7 days**, or inactive for **30+ days**.

> Note: Recipients can view their received seats anytime in GEM's **Seats Received** tab or the Broker's `/seats?project=<projectNumber>` page with zero extra setup. This Terraform kit is only needed if you want automated daily idle-seat cleanup and aggregate usage sync.

## Security & IAM Isolation

- **Zero `Org-1` IAM in `Org-2`:** The Buyer's billing account (`BA-1`) and Broker SA never receive IAM permissions inside `Org-2`.
- **3-Permission Custom Role (`geIdleSeatReaper`):** Grants only `discoveryengine.userStores.get`, `discoveryengine.userStores.listUserLicenses`, and `discoveryengine.userStores.batchUpdateUserLicenses` — zero access to data stores, search indexes, or user conversations.
- **Zero-PII Heartbeats:** `reaper.py` signs aggregate integer seat counts using a **per-project derived HMAC key** (`whsec_...`) stored in `ge-broker-heartbeat-hmac`. User emails (`userPrincipal`) never leave `Org-2`.

## Quick Start (1 Command from Downloaded ZIP Kit)

If you downloaded the **Client Auto-Cleanup & Usage Sync Kit (.zip)** from **Licenses -> License Broker -> Setup & Downloads**, unzip it and run:

```bash
bash deploy.sh
```

`deploy.sh` enables Cloud Build and Artifact Registry, creates the Docker repository if needed, builds and pushes the stdlib-only Reaper image, and runs `terraform init && terraform apply`.

## Manual Usage (Inspect `terraform plan` First)

1. Build and push the stdlib-only Reaper image to an Artifact Registry repository inside `Org-2` (for true cross-org deployments, leave `broker_host_project_id = ""`).
2. Populate `terraform.tfvars` (default `create_project = false` deploys into an existing project without requiring `recipient_org_id` or `recipient_billing_account_id`):

```hcl
create_project         = false
project_id             = "my-existing-client-project"
allocation_slug        = "sub-a"
ge_location            = "global"
cloud_run_region       = "us-central1"
reaper_container_image = "us-central1-docker.pkg.dev/my-existing-client-project/ge-reaper/reaper:latest"
broker_url             = "https://ge-license-broker-xxxx-uc.a.run.app"
idle_days_threshold    = 30
never_activated_days   = 7
license_config_name    = ""
```

To create a brand-new GCP project instead, set `create_project = true` and also provide `recipient_org_id` and `recipient_billing_account_id`.

3. Apply Terraform:

```bash
terraform init
terraform plan
terraform apply
```

4. If you did not pass `webhook_hmac_secret` via `terraform.tfvars`, store the per-project `heartbeatSecret` (`whsec_...`) from the Buyer handoff in Secret Manager:

```bash
printf '%s' 'whsec_...' | gcloud secrets versions add ge-broker-heartbeat-hmac \
  --project=my-existing-client-project \
  --data-file=-
```

5. Open the scoped `/approve?id=...#token=...` URL provided by the Buyer to approve or reject the seat allocation. After accepting, view your project's seats anytime at `/seats?project=<target_project_number>` or in GEM's **Seats Received** tab.

## Cross-Org vs. Same-Org Image Pulls

- **Cross-org (`Org-2` isolated from `Org-1`):** Leave `broker_host_project_id = ""` and point `reaper_container_image` to an Artifact Registry repository inside `Org-2`.
- **Same-org / single-operator testing:** Setting `broker_host_project_id` grants `roles/artifactregistry.reader` on that host project to both `reaper_sa` and the target project's Cloud Run service agent.

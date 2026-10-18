# Ephemeral GitLab Docker Runner on GitHub Actions (Template)

Run GitLab CI/CD pipelines on-demand inside isolated Docker containers on GitHub Actions VMs with zero idle cost, **JIT Stage-Level Auto-Bursting**, and native **dual-lane (AMD64 & ARM64)** support.

---

## 🥷 Recommended Setup: Anonymous Throwaway Account (100% Free Compute)

GitHub Actions provides **unlimited, 100% free compute** for **Public** repositories for both:
- **AMD64**: `ubuntu-latest` (standard x86_64 VMs)
- **ARM64**: `ubuntu-24.04-arm` (native 4-vCPU Arm64 VMs)

By setting up a dedicated, anonymous GitHub account (e.g. using a throwaway/private email):
1. **$0.00 Compute Cost**: Your GitLab pipelines run completely free on GitHub VMs without consuming any paid quotas or needing a credit card.
2. **Complete Isolation & Security**: The runner repo contains **only generic container workflows** — zero application source code lives here. Application code and credentials stay strictly on GitLab.
3. **Encrypted Credentials**: The GitLab runner token (`glrt-...`) is encrypted via GitHub Actions Secrets, never rendered publicly, and masked in all logs.

---

## 📐 Architecture & Central Dispatch Bridge

A **single, central Cloudflare Worker** routes webhooks from any number of GitLab projects to their respective GitHub Actions runner repositories:

```text
GitLab Project A (Webhooks) ──┐
GitLab Project B (Webhooks) ──┼──► Central Cloudflare Worker (Router)
GitLab Project C (Webhooks) ──┘         │
                                        ├──► GitHub Repo A (N VMs: AMD64 / ARM64)
                                        ├──► GitHub Repo B (N VMs: AMD64 / ARM64)
                                        └──► GitHub Repo C (N VMs: AMD64 / ARM64)
```

```text
┌───────────────────────────┐
│ GitLab Project            │
│  Pipeline stage transition│
└─────────────┬─────────────┘
              │ 1. Webhook (Pipeline & Job events with builds[] list)
              ▼
┌───────────────────────────┐
│ Central Cloudflare Worker │
│  - Verifies HMAC signature│
│  - Filters by job name    │
│    (only= / exclude=)     │
│  - Counts pending jobs    │
│  - Uses GH_PAT to dispatch│
└─────────────┬─────────────┘
              │ 2. POST /repos/{GH_OWNER}/{target-repo}/dispatches
              ▼
┌───────────────────────────┐
│ GitHub Actions Runner Repo│
│  - Bursts exact N VMs     │
│  - amd64 (ubuntu-latest)  │
│    or arm64 (ubuntu-24.04)│
│  - Runs gitlab-runner     │
│    container with glrt-.. │
└─────────────┬─────────────┘
              │ 3. Pulls jobs & streams logs via Docker executor
              ▼
┌───────────────────────────┐
│ GitLab Job Execution      │
│  - Containers run on GHA  │
│  - Auto-shuts down on idle│
└───────────────────────────┘
```

---

## 📦 How to Use This Template for New Projects

To provision an ephemeral runner for a new GitLab project in under 2 minutes:

1. Click **Use this template** > **Create a new repository** on GitHub.
   - Set visibility to **Public** (standard GitHub-hosted AMD64 and ARM64 runners are **100% free with unlimited minutes** for public repos).
   - Name it after your project (e.g. `runner-my-app`).
2. In GitLab: create a Project Runner (**Settings** > **CI/CD** > **Runners** > **New project runner**).
   - Copy the generated runner token (`glrt-...`).
3. In your new GitHub repository: add secret `GITLAB_RUNNER_TOKEN` with the token (**Settings** > **Secrets and variables** > **Actions**).
4. In GitLab: add webhook (**Settings** > **Webhooks** > **Add new webhook**):
   - **URL**: `https://<YOUR_WORKER_URL>/dispatch/runner-my-app`
   - **Triggers**: Check **Pipeline events** and **Job events**.

---

## 🔐 Secrets & Tokens Reference

| Token / Secret | Where It Is Stored | Purpose & How It Is Used | Required |
| :--- | :--- | :--- | :--- |
| **`GH_PAT`** | **Cloudflare Worker Secret** (`mise run worker:secret:pat`) | **GitHub Personal Access Token**. The Cloudflare Worker uses this token in the `Authorization: Bearer <GH_PAT>` header to call GitHub's API (`POST /repos/{owner}/{repo}/dispatches`) to trigger your GitHub Actions runner workflows. | **Yes** |
| **`GH_OWNER`** | **`cloudflare-worker/wrangler.toml`** (`[vars] GH_OWNER = "..."`) | Target GitHub username or organization holding the runner repositories. The Worker uses this to construct GitHub API URLs. | **Yes** |
| **`GITLAB_SIGNING_TOKEN`** | **Cloudflare Worker Secret** (`mise run worker:secret:signing-token`) | **Webhook HMAC-SHA256 Signing Key** (`whsec_...`). Generated in GitLab Webhook settings. The Cloudflare Worker uses this key to cryptographically verify that incoming webhooks genuinely originated from your GitLab instance. | **Recommended** |
| **`GITLAB_RUNNER_TOKEN`** | **GitHub Repository Secret** (GitHub Repo > Settings > Secrets > Actions) | **GitLab Runner Authentication Token** (`glrt-...`) for standard amd64 runner. The `gitlab-runner` container uses this token to register and fetch pending pipeline jobs from GitLab. | **Yes** |
| **`GITLAB_RUNNER_TOKEN_ARM64`** | **GitHub Repository Secret** (GitHub Repo > Settings > Secrets > Actions) | **GitLab Runner Authentication Token** (`glrt-...`) for the arm64 runner tagged `arm64`. Falls back to `GITLAB_RUNNER_TOKEN` if hosted in a dedicated repository. | Optional (for ARM64) |
| **`WORKERS`** / **`MAX_WORKERS`** | **GitHub Repository Variable** (GitHub Repo > Settings > Variables > Actions) | *(Optional)* Maximum concurrency ceiling (e.g. `4` or `8`). Cloudflare Worker automatically bursts the exact number of VMs needed for each stage up to this limit. Defaults to `10` if omitted. | Optional |
| **`GITLAB_URL`** | **GitHub Repository Secret** | *(Optional)* Target GitLab instance URL (e.g. `https://gitlab.example.com`). Defaults to `https://gitlab.com` if omitted. | Optional |

---

## 🚀 Setup Guide

### 1. Deploy the Central Cloudflare Bridge (One-Time Setup)

The Cloudflare Worker acts as the central router for all your runner repositories.

1. **Create GitHub Personal Access Token (`GH_PAT`)**:
   - In GitHub (on your runner account): **Settings** > **Developer Settings** > **Personal access tokens** > **Fine-grained tokens**.
   - Click **Generate new token**.
   - **Repository access**: Select *All repositories* (or select your runner repositories).
   - **Repository permissions**:
     - **Actions**: `Read and write` (Required to trigger `repository_dispatch` events).
     - **Metadata**: `Read-only`.
   - Copy the generated token (`github_pat_...`).

2. **Configure & Deploy the Worker**:
   - Open [`cloudflare-worker/wrangler.toml`](cloudflare-worker/wrangler.toml) and set `GH_OWNER` to your GitHub username:
     ```toml
     [vars]
     GH_OWNER = "your-github-username"
     ```
   - Authenticate with Cloudflare, save `GH_PAT`, and deploy:
     ```bash
     cd cloudflare-worker && mise exec wrangler -- wrangler login
     mise run worker:secret:pat        # Paste your github_pat_... token when prompted
     mise run worker:deploy
     ```
   - Note the published worker URL (e.g. `https://gitlab-gha-bridge.<subdomain>.workers.dev`).

---

### 2. Register Runner in GitLab

1. In your GitLab project: go to **Settings** > **CI/CD** > expand **Runners**.
2. Click **New project runner**.
3. Under **Platform**, choose **Linux**.
4. Under **Tags**, add a tag (e.g. `docker-runner`) or check **Run untagged jobs**.
5. Click **Create runner**.
6. Copy the generated **Runner authentication token** (starts with `glrt-...`).

---

### 3. Create the Project Runner Repository

1. Click **Use this template** to create a repository (e.g. `runner-my-project`).
2. In GitHub: **Settings** > **Secrets and variables** > **Actions**:
   - **Secrets tab** > **New repository secret**:
     - Name: `GITLAB_RUNNER_TOKEN`
     - Value: Paste the `glrt-...` token from Step 2.
   - **Variables tab** > **New repository variable** *(optional)*:
     - Name: `WORKERS`
     - Value: `4` (max parallel VMs ceiling, default is `10`).

---

### 4. Configure GitLab Webhook

1. In your GitLab project: go to **Settings** > **Webhooks** > **Add new webhook**.
2. **URL**: `https://<YOUR_CLOUDFLARE_WORKER_URL>/dispatch/<GITHUB_RUNNER_REPO_NAME>`  
   *(Example: `https://my-worker-name.my-subdomain.workers.dev/dispatch/runner-my-project`)*
3. **Authentication**:
   - Under **Signing token**, click **Generate signing token** and copy the `whsec_...` key.
   - Save the key into your Cloudflare Worker:
     ```bash
     mise run worker:secret:signing-token   # Paste whsec_... key when prompted
     mise run worker:deploy
     ```
4. **Trigger**: Check **Pipeline events** and **Job events**.
5. Click **Add webhook**.

---

## 🏗️ Native ARM64 Lane Setup (`ubuntu-24.04-arm`)

To run ARM64 jobs natively without QEMU emulation (e.g. `build:backend:image` building an `arm64` container), configure a dedicated ARM64 lane running on GitHub Actions `ubuntu-24.04-arm`.

### Why Route by Job Name?
GitLab's pending webhook payloads contain job names and stages, but **not runner tags**. The Cloudflare Worker uses query parameter prefix routing (`only=` and `exclude=`) to ensure:
- AMD64 runners only boot for untagged / standard jobs (ignoring ARM jobs).
- ARM64 runners only boot for designated ARM jobs (e.g. `build:backend:image`).

### 1. Register an ARM64 Project Runner in GitLab
1. In GitLab: **Settings** > **CI/CD** > expand **Runners** > click **New project runner**.
2. **Platform**: Linux.
3. **Tags**: Add `arm64`.
4. **Important**: Ensure **Run untagged jobs** is **UNCHECKED (OFF)**.
5. Click **Create runner** and copy the generated token (`glrt-...`).

### 2. Configure GitHub Secrets & Workflows
1. Ensure [`.github/workflows/runner-arm64.yml`](.github/workflows/runner-arm64.yml) is present in the runner repository.
2. In GitHub repository **Settings** > **Secrets and variables** > **Actions**:
   - If using the **same repository**: add secret `GITLAB_RUNNER_TOKEN_ARM64` with the ARM64 runner token.
   - If using a **separate dedicated repository**: add secret `GITLAB_RUNNER_TOKEN` with the ARM64 runner token.

### 3. Webhook URLs for Both Lanes
In GitLab **Settings** > **Webhooks**, configure the two webhooks:

* **AMD64 Lane Webhook**:
  ```text
  https://<YOUR_WORKER_URL>/dispatch/<amd64-repo>?exclude=build:backend:image
  ```
  - **Triggers**: Check **Pipeline events** AND **Job events**.
  - **Behavior**: Dispatches `gitlab_pipeline` to `<amd64-repo>` for all jobs *except* `build:backend:image`.

* **ARM64 Lane Webhook**:
  ```text
  https://<YOUR_WORKER_URL>/dispatch/<arm-repo>?only=build:backend:image&event_type=gitlab_pipeline_arm64
  ```
  - **Triggers**: Check **Pipeline events** AND **Job events**.
  - **Behavior**: Dispatches `gitlab_pipeline_arm64` to `<arm-repo>` *only* when `build:backend:image` is pending.

---

## 🛠️ Local Tasks (`mise`)

```bash
mise run lint                        # Lint GitHub Actions workflow definitions
mise run worker:dev                  # Start local Cloudflare Worker dev server
mise run worker:deploy               # Deploy Cloudflare Worker to production
mise run worker:secret:pat           # Save GH_PAT secret to Cloudflare Worker
mise run worker:secret:signing-token # Save GitLab HMAC signing token to Cloudflare Worker
mise run worker:secret:token         # Save legacy GitLab secret token to Cloudflare Worker
```

---

## 🛠️ Troubleshooting & FAQ

| Error / Issue | Root Cause | Solution |
| :--- | :--- | :--- |
| **HTTP 500: Missing GH_OWNER or GH_PAT** | `GH_PAT` secret is not configured in Cloudflare Worker. | Run `mise run worker:secret:pat`, paste your GitHub token (`github_pat_...`), then run `mise run worker:deploy`. |
| **HTTP 401: Invalid webhook-signature HMAC** | The `whsec_...` key in GitLab does not match `GITLAB_SIGNING_TOKEN` in Cloudflare. | Run `mise run worker:secret:signing-token`, paste the key from GitLab, then run `mise run worker:deploy`. |
| **HTTP 400: Missing target repository** | Webhook URL path does not contain the GitHub repo name. | Ensure webhook URL is `https://<WORKER_URL>/dispatch/<GITHUB_RUNNER_REPO>`. |
| **HTTP 400: Invalid query parameter** | Query parameter contains illegal characters or exceeds length limit. | Use only allowed characters `[A-Za-z0-9:_.,-]` in `only=`, `exclude=`, `event_type=`. |
| **GitLab jobs stuck in "Pending"** | Runner tag mismatch or missing `GITLAB_RUNNER_TOKEN`. | In GitLab runner settings, verify tags match `.gitlab-ci.yml` (untagged vs `arm64`), and check repository secrets. |
| **GitHub Actions run fails immediately** | Invalid workflow syntax or permissions. | Verify workflow file is on the default branch and that `GH_PAT` has `Actions: Read and write` permission. |
| **ARM64 Worker fails architecture check** | Runner did not boot with `aarch64` architecture. | Verify `runs-on: ubuntu-24.04-arm` is supported in the repository. |

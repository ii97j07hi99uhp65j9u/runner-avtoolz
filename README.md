# Ephemeral GitLab Docker Runner on GitHub Actions

Run GitLab CI/CD pipelines on-demand inside isolated Docker containers on GitHub Actions VMs with zero idle cost, **JIT Stage-Level Auto-Bursting**, and native **dual-lane (AMD64 & ARM64)** support.

---

## 📐 Architecture & Dispatch Flow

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
1. GitLab Pipeline / Job event triggers webhook (includes builds[] list).
2. Cloudflare Worker verifies HMAC signature & filters pending jobs (only= / exclude=).
3. Worker calls GitHub REST API: POST /repos/{GH_OWNER}/{target-repo}/dispatches.
4. GitHub Actions runner repository bursts the exact number of VMs required.
5. Each VM runs gitlab/gitlab-runner:latest inside Docker, claims jobs, and auto-exits on idle.
```

---

## 🥷 Zero-Cost Strategy: Anonymous Public Repositories

GitHub Actions provides **unlimited, 100% free compute** for **Public** repositories for both architectures:
- **AMD64**: `ubuntu-latest` (standard x86_64 VMs)
- **ARM64**: `ubuntu-24.04-arm` (native 4-vCPU Arm64 VMs)

By setting up a dedicated, anonymous GitHub account hosting public runner repositories:
1. **$0.00 Compute Cost**: Standard AMD64 and ARM64 runners run completely free without consuming private quota minutes or requiring credit cards.
2. **Complete Isolation**: The runner repository contains **only generic container orchestration workflows** — zero application source code lives on GitHub. Your source code, build artifacts, and private variables remain strictly inside GitLab.
3. **Encrypted Credentials**: The GitLab runner token (`glrt-...`) is encrypted via GitHub Actions Secrets, masked in all logs, and never exposed publicly.

---

## 🔐 Secrets & Variables Reference

| Name | Storage Location | Description | Required |
| :--- | :--- | :--- | :--- |
| **`GH_PAT`** | **Cloudflare Worker Secret** (`mise run worker:secret:pat`) | GitHub Personal Access Token. Requires **`Contents: Read and write`** and **`Actions: Read and write`** (or Classic PAT with `repo` scope). | **Yes** |
| **`GH_OWNER`** | **`cloudflare-worker/wrangler.toml`** (`[vars] GH_OWNER = "..."`) | Target GitHub username or organization holding your runner repositories. | **Yes** |
| **`GITLAB_SIGNING_TOKEN`** | **Cloudflare Worker Secret** (`mise run worker:secret:signing-token`) | Webhook HMAC-SHA256 signing secret (`whsec_...`) generated in GitLab. | **Recommended** |
| **`GITLAB_RUNNER_TOKEN`** | **GitHub Repository Secret** (GitHub Repo > Settings > Secrets > Actions) | GitLab Runner authentication token (`glrt-...`) for standard AMD64 runner. | **Yes** |
| **`GITLAB_RUNNER_TOKEN_ARM64`** | **GitHub Repository Secret** (GitHub Repo > Settings > Secrets > Actions) | GitLab Runner authentication token (`glrt-...`) for ARM64 runner tagged `arm64`. Falls back to `GITLAB_RUNNER_TOKEN` if hosted in a dedicated repo. | Optional (for ARM64) |
| **`WORKERS`** / **`MAX_WORKERS`** | **GitHub Repository Variable** (GitHub Repo > Settings > Variables > Actions) | Concurrency ceiling for parallel VMs (e.g. `4`). Defaults to `10` if omitted. | Optional |
| **`GITLAB_URL`** | **GitHub Repository Secret** | Target GitLab instance URL. Defaults to `https://gitlab.com` if omitted. | Optional |

---

## 🚀 Setup Guide

### Part 1: Central Webhook Bridge (One-Time Setup)

The Cloudflare Worker routes incoming webhooks from all your GitLab projects to their corresponding GitHub runner repositories.

1. **Create GitHub Personal Access Token (`GH_PAT`)**:
   - In GitHub (on your runner account): **Settings** > **Developer Settings** > **Personal access tokens** > **Fine-grained tokens**.
   - Click **Generate new token**:
     - **Repository access**: Select **All repositories** (or select your runner repositories).
     - **Repository permissions**:
       - ⚠️ **`Contents`**: **`Read and write`** *(Crucial: Required by GitHub's `/dispatches` API; omitting this causes HTTP 403).*
       - **`Actions`**: **`Read and write`**
       - **`Metadata`**: **`Read-only`**
     *(Alternatively, generate a **Classic Token** with the `repo` scope).*
   - Copy the generated token (`github_pat_...`).

2. **Configure & Deploy Cloudflare Worker**:
   - Open [`cloudflare-worker/wrangler.toml`](cloudflare-worker/wrangler.toml) and set your GitHub username:
     ```toml
     [vars]
     GH_OWNER = "your-github-username"
     ```
   - Authenticate with Cloudflare, store `GH_PAT`, and deploy:
     ```bash
     cd cloudflare-worker && mise exec wrangler -- wrangler login
     mise run worker:secret:pat        # Paste your github_pat_... token when prompted
     mise run worker:deploy
     ```
   - Note your published worker URL (e.g. `https://runner-avtoolz.<subdomain>.workers.dev`).

---

### Part 2: Project Runner Setup (Per GitLab Project)

Whenever you onboard a new GitLab project (e.g. `my-app`):

1. **Create GitHub Runner Repository**:
   - Click **Use this template** > **Create a new repository** on GitHub.
   - Name it after the project (e.g. `runner-my-app`).
   - Set visibility to **Public** to guarantee free unlimited AMD64 and ARM64 compute.

2. **Register Runners in GitLab**:
   - In your GitLab project: go to **Settings** > **CI/CD** > expand **Runners** > click **New project runner**.
   - **AMD64 Runner (Standard)**:
     - Platform: **Linux**.
     - Tags: Add `docker-runner` or check **Run untagged jobs**.
     - Click **Create runner** and copy the `glrt-...` token.
   - **ARM64 Runner (Native ubuntu-24.04-arm)** *(Optional)*:
     - Platform: **Linux**.
     - Tags: Add `arm64`.
     - ⚠️ **Important**: Ensure **"Run untagged jobs" is UNCHECKED (OFF)**.
     - Click **Create runner** and copy the `glrt-...` token.

3. **Configure Secrets in GitHub**:
   - In your new GitHub repository: go to **Settings** > **Secrets and variables** > **Actions**:
     - **Secrets**:
       - `GITLAB_RUNNER_TOKEN`: Paste the AMD64 runner token (`glrt-...`).
       - `GITLAB_RUNNER_TOKEN_ARM64`: Paste the ARM64 runner token (`glrt-...`) (if using dual-lane in the same repo).
     - **Variables** *(optional)*:
       - `WORKERS`: Set concurrency ceiling (e.g. `4`).

4. **Configure Webhook(s) in GitLab**:
   - In your GitLab project: go to **Settings** > **Webhooks** > **Add new webhook**.
   - **Triggers**: Check both **Pipeline events** and **Job events**.
   - **Authentication**: Click **Generate signing token**, copy the `whsec_...` key, and save it into Cloudflare:
     ```bash
     mise run worker:secret:signing-token   # Paste whsec_... key when prompted
     mise run worker:deploy
     ```
   - **Webhook URLs**:
     - **Single Lane (AMD64 only)**:
       ```text
       https://<YOUR_WORKER_URL>/dispatch/runner-my-app
       ```
     - **Dual Lane (AMD64 + ARM64)**:
       - *AMD64 Webhook* (routes all jobs except ARM64 jobs):
         ```text
         https://<YOUR_WORKER_URL>/dispatch/runner-my-app?exclude=build:backend:image
         ```
       - *ARM64 Webhook* (routes only ARM64 jobs):
         ```text
         https://<YOUR_WORKER_URL>/dispatch/runner-my-app?only=build:backend:image&event_type=gitlab_pipeline_arm64
         ```

5. **Verify Delivery**:
   - In GitLab **Settings** > **Webhooks**, click **Test** > **Pipeline events**.
   - A success banner (`HTTP 200` / `201 Created`) confirms end-to-end communication.

---

## 🛠️ Local Tasks (`mise`)

```bash
mise run lint                        # Lint GitHub Actions workflow definitions
mise run worker:dev                  # Start local Cloudflare Worker development server
mise run worker:deploy               # Deploy Cloudflare Worker to production
mise run worker:secret:pat           # Save GH_PAT secret to Cloudflare Worker
mise run worker:secret:signing-token # Save GitLab HMAC signing token to Cloudflare Worker
mise run worker:secret:token         # Save legacy GitLab secret token to Cloudflare Worker
```

---

## 🛠️ Troubleshooting & FAQ

| Error / Issue | Root Cause | Solution |
| :--- | :--- | :--- |
| **HTTP 403: Resource not accessible by personal access token** | `GH_PAT` lacks **`Contents: Read and write`** permission or target repo is not selected. | In GitHub token settings, ensure repository access covers target repo and set **`Contents: Read and write`** + **`Actions: Read and write`**. Then re-upload via `mise run worker:secret:pat` and redeploy. |
| **HTTP 500: Missing GH_OWNER or GH_PAT** | `GH_PAT` secret is not configured in Cloudflare Worker. | Run `mise run worker:secret:pat`, paste your token, then run `mise run worker:deploy`. |
| **HTTP 401: Invalid webhook-signature HMAC** | The `whsec_...` key in GitLab does not match `GITLAB_SIGNING_TOKEN` in Cloudflare. | Run `mise run worker:secret:signing-token`, paste key from GitLab, then run `mise run worker:deploy`. |
| **HTTP 400: Missing target repository** | Webhook URL path does not contain the GitHub repo name. | Ensure webhook URL is `https://<WORKER_URL>/dispatch/<GITHUB_RUNNER_REPO>`. |
| **HTTP 400: Invalid query parameter** | Query parameter contains illegal characters or exceeds length limit. | Use only allowed characters `[A-Za-z0-9:_.,-]` in `only=`, `exclude=`, `event_type=`. |
| **GitLab jobs stuck in "Pending"** | Webhook not firing, or runner tag mismatch. | 1. Test webhook in GitLab (`HTTP 200`/`201`).<br>2. Ensure runner tag matches `.gitlab-ci.yml` (untagged vs `arm64`).<br>3. Verify `GITLAB_RUNNER_TOKEN` is set in GitHub repository secrets. |
| **GitHub Actions run fails immediately** | Invalid workflow syntax or missing permissions. | Verify workflow file is on default branch (`main`) and token has `Actions: Read and write`. |
| **ARM64 Worker fails architecture check** | Runner did not boot with `aarch64` architecture. | Verify workflow specifies `runs-on: ubuntu-24.04-arm` and repository visibility is **Public**. |

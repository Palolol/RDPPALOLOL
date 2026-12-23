# Windows RDP + Power BI Desktop (Tailscale)

Temporary Windows Remote Desktop (RDP) session on GitHub Actions (`windows-latest`) with Power BI Desktop pre-installed, Tailscale networking for connecting from a Mac, and automatic `SavedWork` sync back to this repository.

## Pre-Run Checklist

### 1. Required GitHub Secrets
Add these under **Settings > Secrets and variables > Actions > New repository secret**:

- [ ] `TAILSCALE_AUTH_KEY` — Tailscale auth key (recommended: reusable or ephemeral auth key from the Tailscale Admin Console)
- [ ] `RDP_USER` — Windows administrator username to create for RDP login
- [ ] `RDP_PASSWORD` — Strong Windows password for `RDP_USER` (must satisfy Windows password complexity rules)

### 2. Required Repository Permission
Enable workflow write access under **Settings > Actions > General > Workflow permissions**:

- [ ] Select **Read and write permissions** and click **Save**

## How to Use

1. Optional: Place any starter `.pbix` or data files in the repository's `SavedWork/` folder before starting. They will be copied to `C:\Users\runneradmin\Desktop\SavedWork` (also accessible via the `SavedWork` shortcut on your Desktop).
2. Go to **Actions > Windows RDP Power BI Session > Run workflow** (leave **Install Power BI Desktop** checked, or uncheck it for a plain Windows RDP session).
3. Open the running job logs and look for the `Tailscale IP : 100.x.x.x` line in the **Setup RDP user and Tailscale** step.
4. On your Mac, make sure Tailscale is connected, then open **Windows App** (formerly Microsoft Remote Desktop) and connect to `100.x.x.x` using `RDP_USER` and `RDP_PASSWORD`.
5. Save your work inside `C:\Users\runneradmin\Desktop\SavedWork`.
6. When finished, click **Cancel workflow** in GitHub Actions—the `Sync SavedWork back to repository` step (`if: always()`) will commit and push `SavedWork/` back to your branch before the runner shuts down.

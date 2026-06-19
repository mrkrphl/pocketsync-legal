# Pockets — legal & support (GitHub Pages)

Public static site for App Store Connect **Privacy Policy URL** and **Support URL**.

Keep this repo **public**. The main app repo can stay private.

## Live URLs (after Pages is enabled)

| Page | URL |
|------|-----|
| Home | https://mrkrphl.github.io/pocketsync-legal/ |
| Privacy | https://mrkrphl.github.io/pocketsync-legal/privacy.html |
| Support | https://mrkrphl.github.io/pocketsync-legal/support.html |

## First-time setup

1. Create a **new public** GitHub repo named `pocketsync-legal`.
2. Push the contents of this folder (`legal-site/`) to the **root** of that repo (not in a subfolder).
3. **Settings → Pages → Build from branch `main` → folder `/ (root)`**.
4. Wait 1–2 minutes, then open the URLs above.

## Updating

Edit the HTML files here, commit, and push to `pocketsync-legal`. Pages redeploys automatically.

The mobile app reads URLs from `apps/mobile/lib/appLinks.ts` in the private PocketSync-Mobile repo.

# Twofold — marketing + legal (GitHub Pages)

Public static site for App Store Connect **Marketing URL**, **Privacy Policy URL**, and **Support URL**.

Keep this repo **public**. The main app repo can stay private.

## Live URLs (after Pages is enabled)

| Page | URL |
|------|-----|
| **Marketing / home** | https://mrkrphl.github.io/pocketsync-legal/ |
| Privacy | https://mrkrphl.github.io/pocketsync-legal/privacy.html |
| Support | https://mrkrphl.github.io/pocketsync-legal/support.html |
| App Store | https://apps.apple.com/app/id6782168325 |

URLs stay on `pocketsync-legal` GitHub Pages; page content uses the **Twofold** product name.

`index.html` is the thin product landing (Mine/Ours pitch + App Store CTA). Privacy and Support remain separate pages linked from the footer/nav.

## First-time setup

1. Create a **new public** GitHub repo named `pocketsync-legal`.
2. Push the contents of this folder (`legal-site/`) to the **root** of that repo (not in a subfolder). Omit `publish.sh` (monorepo helper only).
3. **Settings → Pages → Build from branch `master`** (or `main` if you renamed) → folder `/ (root)`.
4. Wait 1–2 minutes, then open the URLs above.
5. In App Store Connect, set **Marketing URL** to the home URL above (see `apps/mobile/store/APP_STORE_CONNECT.md`).

## Updating (preferred)

From **PocketSync-Mobile** (this monorepo), with a sibling clone of `pocketsync-legal`:

```bash
# once
cd ..   # parent of PocketSync-Mobile
git clone https://github.com/mrkrphl/pocketsync-legal.git

# every update
cd PocketSync-Mobile
git checkout cursor/twofold-ph-gtm-af9f   # or master after merge
npm run publish:legal
```

`npm run publish:legal` runs [`publish.sh`](publish.sh): copies `legal-site/` → `../pocketsync-legal/`, commits, pushes `master`.

Override clone path if needed:

```bash
POCKETSYNC_LEGAL_DIR=/absolute/path/to/pocketsync-legal npm run publish:legal
```

**Wrong path:** do **not** `git checkout cursor/twofold-ph-gtm-af9f` inside `pocketsync-legal` — that branch only exists on PocketSync-Mobile.

### Manual copy (macOS / Linux)

```bash
cp -f legal-site/index.html legal-site/privacy.html legal-site/support.html \
      legal-site/styles.css legal-site/README.md \
      ../pocketsync-legal/
cd ../pocketsync-legal
git checkout master
git add -A
git commit -m "Ship Twofold product landing as Marketing URL home"
git push origin master
```

### Manual copy (Windows PowerShell)

```powershell
Copy-Item -Path .\legal-site\index.html,.\legal-site\privacy.html,.\legal-site\support.html,.\legal-site\styles.css,.\legal-site\README.md `
  -Destination ..\pocketsync-legal\ -Force
cd ..\pocketsync-legal
git add -A
git commit -m "Ship Twofold product landing as Marketing URL home"
git push origin master
```

The mobile app reads Privacy/Support from `apps/mobile/lib/appLinks.ts` in the private PocketSync-Mobile repo.

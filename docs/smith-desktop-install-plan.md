# Plan: Smith desktop installable on Mac and Windows

Written 2026-12-26 from the state of `dennis8984/smithrakazo` that day.
Goal: anyone can go to smith.ph, click **Download for Mac** or **Download for
Windows**, install Smith with no security warnings, and get updates on their own.
The iPhone/iPad App Store build is phase 7, after the desktop builds ship.

---

## Where things stand (checked 2026-12-26)

| Item | Value today | Problem |
|---|---|---|
| Release pipeline | `.github/workflows/release-desktop.yml`: builds Mac (universal DMG + zip) and Windows (NSIS `.exe`), signs, notarizes, publishes to GitHub Releases from a `vX.Y.Z` tag on `main` | Built and documented, never run |
| GitHub Actions on the repo | **disabled** (`actions enabled=false`) | Nothing can build |
| Actions billing on the `dennis8984` account | Jobs on `dennis8984/smith` have failed in 2-3 s with "recent account payments have failed or your spending limit needs to be increased" (seen 2026-11-20) | Builds would fail even once Actions is enabled |
| Repo secrets | **0** set; the `desktop-release` environment exists but is empty | No signing possible |
| Releases | **none** | Nothing to download, no update feed |
| Apple Developer Program | Team **BORA GLOBAL LIMITED** (`NSLK3RH46C`), **membership expired**; only the Account Holder (Kendany Go) can renew or create App Store Connect API keys (from `docs/desktop-public-download.md`, 2026-11-26) | No Developer ID certificate, no notarization |
| Windows signing | Azure Trusted Signing (now "Artifact Signing") wired into the workflow, account **not set up** | Without it, the `.exe` ships unsigned and Windows SmartScreen warns |
| Branch the release needs | Workflow requires the tag on `main`; Smith work lives on `smith/main`, which is **3 commits ahead** of `main` | A tag on `main` today would ship upstream Rakazo |
| App identity | `appId` = **`dev.rakazo.desktop`** (upstream's id), Mac icon `Rakazo.icon` | Same id as the real Rakazo app: they would collide on one Mac, and it isn't ours to sign under |
| "Smith Cloud" option on first launch | Sends users to **`https://app.rakazo.com`** (`RAKAZO_CLOUD_URL`), and passkeys use `rakazo.com` as their domain | Smith-branded app signing people into upstream's service |
| Licence | Upstream `elie222/rakazo` is **Apache 2.0** | Redistribution allowed; must keep `LICENSE`, note our changes, and must not use the Rakazo name or logo |
| Version | `apps/desktop/package.json` `version` = **0.16.0**, `productName` = Smith | Fine as a first Smith release number |

---

## Phase 1: Accounts and money (owner, outside the code)

1. **Apple Developer Program**: choose one:
   - renew **BORA GLOBAL LIMITED** (Account Holder must log in and pay US$99/year), or
   - enrol a new organisation account for the company that will publish Smith
     (needs a D-U-N-S number; Apple's review usually takes days).
   Whoever is Account Holder must then:
   - create a **Developer ID Application** certificate and export it as `.p12`;
   - create an **App Store Connect API key** with Developer access (for notarization), and download the `.p8` once.
2. **Windows code signing**: choose one:
   - **Azure Artifact Signing** (what the workflow already uses). Roughly US$10/month,
     no USB token, signs from CI. Eligibility is limited to certain business locations
     and identity checks; confirm the publishing company qualifies before starting.
   - **A code-signing certificate from a CA** (OV/EV, cloud-HSM type, e.g. SSL.com or
     Certum). Works anywhere; the workflow's Windows signing step would need changing.
3. **GitHub billing**: fix the failed payment / spending limit on the `dennis8984`
   account, then enable Actions on `dennis8984/smithrakazo`. Mac runners bill at a higher
   rate than Linux; one release is one Mac job plus one Windows job.

**Done when:** Apple membership active, Windows signing account approved, an Actions run starts.

## Phase 2: Make the app ours (code, on a branch off `smith/main`)

1. **App id**: change `appId` from `dev.rakazo.desktop` to a Smith id (proposed
   **`ph.smith.desktop`**). Do it now: after the first public release it can't change without
   breaking auto-update.
2. **Icons**: Smith icon for Mac (`.icon`/`.icns`), Windows (`assets/icon.ico`), DMG background
   and installer sidebar; no Rakazo artwork left in the packaged app.
3. **"Smith Cloud" option**: point `RAKAZO_CLOUD_URL` at Smith's own hosted server, or remove
   the option and keep **This computer** and **Existing instance**. Passkey domain follows it.
4. **Update feed and the Rakazo name**: `publish` already points at `dennis8984/smithrakazo`.
   Search the packaged app for remaining "Rakazo" strings and `rakazo.com` links (help, legal,
   about) and repoint them at smith.ph.
5. **Licence notice**: keep `LICENSE`, add a `NOTICE` saying Smith is a modified version of
   Rakazo (Apache 2.0) and listing what changed. Show it in **About**.
6. **Windows "This computer"**: confirm what it does on Windows. The no-Docker server bundle is
   built only for Apple silicon (`rakazo-server-darwin-arm64-*.tar.xz`). If Windows needs Docker
   Desktop, the setup screen must say so plainly, or offer only Cloud/Existing instance on Windows.
7. Merge `smith/main` into `main` (the release workflow requires `main`), through a reviewed PR.

**Done when:** a local unsigned build (`pnpm --filter @rakazo/desktop` package script) shows Smith
everywhere, uses the new id, and never contacts `rakazo.com`.

### Phase 2 progress (branch `feat/smith-desktop-identity`, 2026-12-26)

| Item | State |
|---|---|
| 1. App id `ph.smith.desktop` (+ speech helper `ph.smith.desktop.speech`) | **Done** |
| 2. Smith icons | **Done** from the owner's logo (orange circuit brain, 2048 px, 2026-12-26): foreground extracted into `packages/ui-tokens/assets/Rakazo.icon/Assets/orange-bot.png` (file names kept for upstream merges), `export:brand` rerun (desktop `icon.png`/`icon.ico`, web + www favicons, mobile favicon/splash), `icon-macos.png` regenerated. DMG background has no Rakazo branding, kept. Not yet: Android adaptive/monochrome and notification icons (phase 7) |
| 3. Smith Cloud from `SMITH_CLOUD_URL` at build time; unset = setup screen, Cloud hidden | **Done**; URL still to be chosen |
| 4. Rakazo text in the app | Desktop UI clean. Remaining `rakazo` strings are internal storage keys (`rakazo.composerDraft.` etc.), never shown; kept for upstream merges |
| 5. Licence notice | **Done** (`NOTICE` opens with the Smith/Rakazo Apache 2.0 statement) |
| 6. This computer on Windows / Intel Mac | Runs through **Docker Desktop**. Found: it pulled **upstream Rakazo images** (`ghcr.io/elie222/rakazo/app`, `/computer`) pinned to the app's version. **Done:** desktop defaults now `ghcr.io/dennis8984/smithrakazo/{app,computer}`, which `publish-server-image` builds from the same release tag. Those images don't exist until the first tagged release runs |
| 7. Merge `smith/main` → `main` | To do, after review |

New follow-up found while doing item 6 (not desktop-blocking): the **self-hosting** scripts still
point at upstream: `install-images.sh` / `setup-server.sh` download from `elie222/rakazo`,
`docker-compose.prod*.yml` default to upstream images, `packages/core/src/deployment/compose-update.ts`
checks `elie222/rakazo` for updates, and Linux update signatures (`linux-update-signature.ts`) verify
against upstream releases. Switch these when Smith publishes its own server images.

Tests: the desktop suite had **29 failing tests on `smith/main` before this work** (translation
catalogue, `rakazo://` deep-link and Advanced-window bridge tests broken by the November rebrand).
All fixed on this branch: desktop + ui-tokens **1132 passed, 1 skipped, 0 failed**.

## Phase 3: Secrets (owner provides, agent sets with `gh secret set`, values never printed)

Mac (repo secrets):

| Secret | From |
|---|---|
| `DESKTOP_MAC_CSC_LINK` | base64 of the Developer ID Application `.p12` |
| `DESKTOP_MAC_CSC_KEY_PASSWORD` | the `.p12` export password |
| `APPLE_API_KEY_ID` | App Store Connect API key id |
| `APPLE_API_ISSUER` | Issuer id |
| `APPLE_API_KEY_P8` | contents of `AuthKey_*.p8` |

Windows (Azure Artifact Signing, `desktop-release` environment + repo variables):
`DESKTOP_WIN_AZURE_TENANT_ID`, `DESKTOP_WIN_AZURE_CLIENT_ID` (secrets);
`DESKTOP_WIN_SIGNING_ENDPOINT`, `DESKTOP_WIN_SIGNING_ACCOUNT`, `DESKTOP_WIN_SIGNING_PROFILE`,
`DESKTOP_WIN_PUBLISHER` (variables). The federated credential's subject must be copied
exactly from the first run's "Federated token details" (see `docs/desktop-release.md`).

**Done when:** `gh secret list` shows all names; nothing was pasted into chat or Git.

## Phase 4: First release (test, private)

1. Release PR on `main`: `CHANGELOG.md` section + version (`.agents/skills/release/SKILL.md`).
2. Tag a **pre-release** first, e.g. `v0.16.1-rc.1`, if the workflow accepts it; otherwise
   tag `v0.16.1` and keep the GitHub Release as a draft until checks pass.
3. Workflow must finish: Mac signed + notarized + stapled, Windows signed, update metadata
   (`latest-mac.yml`, `latest.yml`) attached.

**Done when:** the Release page has `Smith-0.16.1-universal.dmg`, `.zip`, `Smith-Setup-0.16.1.exe`
and both `latest*.yml` files.

## Phase 5: Install test on real machines

| Check | Mac (Apple silicon) | Mac (Intel) | Windows 11 |
|---|---|---|---|
| Download from a browser, open with no Gatekeeper / SmartScreen warning | ☐ | ☐ | ☐ |
| `spctl -a -vv` says "Notarized Developer ID" / file Properties show the publisher | ☐ | ☐ | ☐ |
| First launch: setup screen shows Smith, no Rakazo | ☐ | ☐ | ☐ |
| Existing instance → sign in → Settings → Integrations loads | ☐ | ☐ | ☐ |
| This computer works (or is clearly unavailable on Windows) | ☐ | ☐ | ☐ |
| Install `0.16.1`, publish `0.16.2`, app updates itself | ☐ | ☐ | ☐ |
| Uninstall leaves no running background process | ☐ | ☐ | ☐ |

A new publisher's `.exe` can still get a SmartScreen "not commonly downloaded" prompt for its
first downloads even when signed; reputation builds with installs. Plan for it in support copy.

## Phase 6: Public download

1. smith.ph: **Download for Mac** → `.../releases/latest/download/Smith-<v>-universal.dmg`,
   **Download for Windows** → `.../Smith-Setup-<v>.exe` (or a smith.ph redirect that always
   resolves the latest asset, so the site never needs editing per release).
2. Detect the visitor's OS and show the right button first.
3. Short install page: system requirements, what "This computer" needs, how updates work.

**Done when:** a stranger can install from smith.ph on both platforms with no warnings.

## Phase 7: Stores (after desktop ships)

- **iPhone/iPad (App Store)**: `apps/mobile` (Expo) already supports our own bundle id, team and
  Expo project via `RAKAZO_IOS_BUNDLE_ID`, `RAKAZO_APPLE_TEAM_ID`, `RAKAZO_EXPO_PROJECT_ID`
  (`docs/mobile-release.md`). Needs the same Apple membership plus App Store review.
- **Mac App Store**: not recommended for now. Store apps must run sandboxed, and Smith starts
  a local server and talks to Docker, which a sandbox blocks. The signed DMG covers Mac users.
- **Microsoft Store**: optional later; it can list the existing signed installer.

---

## Decisions (owner, 2026-12-26)

1. Apple account: **renew BORA GLOBAL LIMITED** (`NSLK3RH46C`). The Account Holder renews,
   then creates the Developer ID Application certificate and the App Store Connect API key.
2. Windows signing: **CA code-signing certificate** (OV/EV, cloud-HSM type). The workflow's
   Windows step changes from Azure Artifact Signing to the CA's signing tool; secrets in
   Phase 3 change to match the chosen CA.
3. "Smith Cloud" on first launch: **point it at a Smith-hosted server**. Its public HTTPS URL
   is still to be chosen (no public Smith server exists yet; today's runtime is reachable
   only over Tailscale).
4. App id: **`ph.smith.desktop`**.
5. Smith Cloud address: **`https://app.smith.ph`** (owner, 2026-12-26). The server isn't set up yet;
   until it answers, builds leave `SMITH_CLOUD_URL` unset and the Cloud choice stays hidden. Once it
   does, the release workflow sets `SMITH_CLOUD_URL=https://app.smith.ph` (and passkeys follow).
6. Windows certificate vendor: not chosen yet. **Cloudflare can't be used**: its certificates are
   TLS (website/domain) certificates; Windows Authenticode needs a code-signing certificate that a
   CA issues after verifying the company (OV/EV), which Cloudflare doesn't sell.

## Order and rough timing

Phase 1 is the long pole (Apple renewal is quick; a new Apple organisation account or Windows
identity checks can take days to weeks). Phase 2 can run in parallel. Phases 3-6 take about a
day once accounts exist.

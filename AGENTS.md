# CleanFrame

## Project

CleanFrame is a quiet home screen for a Samsung Tizen TV: your apps, a photograph and the time, made for the TV remote. This repo is our fork of [nthnclrk/CleanFrame](https://github.com/nthnclrk/CleanFrame), adapted for our own Samsung UE58NU7100. Not applicable: no backend, TV app only.

- **Stack:** a Tizen web widget in `app/` (HTML, CSS and ES5 JavaScript, no framework, no runtime dependencies). Development tools in `scripts/`: Node (`*.mjs`) and Python (`*.py`). Playwright `1.64.1`, pinned, for the browser checks.
- **Versions:** Node.js 22+ and Python 3.10+; CI uses Node 22 and Python 3.12. Install with `npm ci`, then once `npx playwright install chromium`. The app version in `package.json` and `app/config.xml` must match; `scripts/check.py` checks it.
- **Target TV:** Samsung UE58NU7100 (2018), Tizen 4.0, `required_version="4.0"` in `app/config.xml`. On Tizen 1 to 4 the compositor does not clip the glass lens to its rounded plate, so those versions get a plain translucent plate; keep that fallback. Upstream's reference TV (QA55LS03D, Tizen 9.0) is described in `docs/tv-status.md`.
- **Identity:** our own app identity is `w5NDRdHNPF.CleanFrame` (package `w5NDRdHNPF`), signed with our own author certificate. It is set in `app/config.xml`, asserted in `scripts/check.py`, filtered as self in `app/device.js` (`SELF`) and listed in `scripts/check-browser.mjs`. Keep it stable: another ID installs a different app. If it ever changes, change all four together.

| Command | What it does |
| --- | --- |
| `npm run dev` | Browser preview at http://localhost:4795/home/, with local paid fonts when present |
| `npm run dev:public` | The same preview with only the bundled public fonts |
| `npm run check` | Syntax check of `app/main.js` and `app/device.js`, then `scripts/check.py` (identity, version, bundled resources) |
| `npm run check:browser` | Playwright interaction checks in isolated Chromium. With public fonts: `CLEANFRAME_PUBLIC_FONTS=1 npm run check:browser` in bash, `$env:CLEANFRAME_PUBLIC_FONTS='1'; npm run check:browser` in PowerShell |
| `npm run check:public` | Checks that the public source contains no proprietary files |
| `npm run export:public` | Offline, unsigned public build: `dist/CleanFrame-public-unsigned.wgt` |
| `npm run package` | Builds and signs with the Tizen SDK: `dist/CleanFrame.wgt`. Does not contact the TV |
| `npm run tv:info`, `tv:install`, `tv:launch` | Connect to the TV. Only in an explicit device task |

- **CI:** `.github/workflows/check.yml` runs `check`, `check:public`, `check:browser` and `export:public` with public fonts on every push and pull request. Dependabot (`.github/dependabot.yml`) opens weekly PRs for npm and GitHub Actions, minor and patch updates grouped in one PR per ecosystem; `playwright` is ignored because it is pinned.
- **Deploy:** a merge to `main` deploys nothing; there is no web deploy. This replaces the global rule that a merge deploys to production. A TV install (`npm run package`, then `npm run tv:install` and `npm run tv:launch`) is only done as an explicit device task. `tv.py` uploads to one fixed path on the TV and empties it afterwards, because leftover uploads filled the TV's small storage until installs failed with `download failed[116]`.
- **Local TV setup (Windows):** `scripts/package.py` and `scripts/tv.py` use Tizen Studio in `C:\tizen-studio` and the Certificate Manager signing profile `CleanFrame` with saved passwords. The macOS flow (`.local/tizen-sdk`, profile `FrameHome`) is upstream's. `.local/device.json` holds `host` (the TV address) and optionally `sdk`, `profile`, `wallpapers` (limit the packaged wallpapers) and `photoQuality` (re-encode the photos) for TVs with little storage.
- **GitHub:** `origin` is `keimpyy/CleanFrame`, `upstream` is `nthnclrk/CleanFrame`. Always pass `--repo keimpyy/CleanFrame` to `gh`; in a fork it can default to upstream. Never push to `nthnclrk/CleanFrame`. Get upstream changes by merging `upstream/main` into a branch from `origin/main`, with a pull request here.

## Rules

`app/` is the current packaged UI. Read `docs/development.md` and `docs/interaction-behaviour.md` before app changes; they describe upstream's Mac and reference TV, so the Windows and identity details above apply to this fork. For a new contributor or a separate TV installation, also read `docs/for-agents.md`.

Use simple HTML, CSS and ES5-compatible JavaScript for the TV. Node tooling can use modern JavaScript. Preserve remote focus/navigation, preference migrations and cached rendering. Read `docs/assets.md` before changing images, glass geometry or icon sizing; keep live blur and pixel analysis off the TV animation path.

Run `npm run check` for app changes. For interaction changes, run the browser preview (`npm run dev:public`) and `npm run check:browser` with public fonts; public contributors must not need proprietary fonts. Screenshots: the stage is 1920 × 1080, so take them at 1920 × 1080 and 1280 × 720. This repo rule replaces the global desktop-and-phone-width rule. Run `npm run check:public` and `npm run export:public` before preparing a public download. Follow `CONTRIBUTING.md` and retain third-party notices.

Browser/repository tasks do not authorise device access. Read `docs/tv-status.md` before compatibility claims. It is reference documentation of what was tested on which TV, not a status list; it does not yet record results for the UE58NU7100. Open physical checks are GitHub issues. Read `docs/agent-tv-setup-guide.md` before a new TV setup. An explicit device task is required even for queries that stage a helper. Announce any installation, app launch or restart; confirm visible results with the owner. Treat native Home/startup writes as a separate task with explicit authority and an exact-value recovery baseline.

On our TV, preserve the identity `w5NDRdHNPF.CleanFrame` and its author certificate. The Home-button helper in `scripts/native-home/` is not for the UE58NU7100: it still targets upstream's `nClrkHome1.FrameHome` and is guarded for the reference TV's firmware 2130.0 (Tizen 9.0). Do not run it on our TV; retargeting it is tracked in [issue #3](https://github.com/keimpyy/CleanFrame/issues/3). For an independent user's installation, generate their own identity and certificates, and update manifest checks, launch/self-filter IDs and helper targets consistently. `scripts/package.py`, `scripts/tv.py` and `scripts/native-home/` contain machine assumptions; they are not an unattended installer.

Local material lives in the ignored `.local/` (fonts, certificates, SDK, `device.json`, native recovery values) and `dist/` (generated packages) folders. Never commit device identifiers or TV addresses, also not in docs or PR text. Never commit paid font binaries or publish a private-font widget. Public-code licensing does not replace the terms in `THIRD_PARTY_NOTICES.md`.

Publication/visibility changes require a separate instruction.

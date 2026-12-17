# YGO Deck Studio - Read First

## Where the full rules are

This file holds only what every change needs. The detailed rules, gotchas and feature notes that used to be here were moved word for word to [`docs/agents/`](docs/agents/README.md) on 2026-12-15; they still apply. **Before you change a feature, search `docs/agents/` for the feature, file or function you are touching and read what it says.** New detailed rules go there too, as numbered rules in `docs/agents/rules/` with a line in [the index](docs/agents/README.md); keep this file under 16,000 characters (CI checks it, `docs/REPOSITORY_STANDARDS.md` section 5).

## Standing release rules

Follow the [shared release standard](https://github.com/TechSavageWorks/.github/blob/main/docs/CROSS_AGENT_HANDOFF.md#standing-release-rules) for every release. Where this app ships on Windows, build, validate, sign as required, publish, and verify its Windows release before starting the related README, tour, screenshots, or demo. Required release metadata stays in the release path. For apps without a Windows deliverable, ship the primary deliverable first.

Reduce runner wait, reuse only matching verified results, cache pinned dependencies and compiler outputs where safe, and run independent work in parallel. Aim for 5–8 minutes from release start to verified publication where feasible, without skipping required tests, signing, or platform checks.

## Current baseline

The current development baseline is 3.0.0-alpha.221-duelcore.1-rc265.

This project is a recovered-source continuation. The original native Go source for the rc189 application shell was not available. The current browser entry points, launcher/updater, tests, and release handoff are maintained in Git. The complete recovered-source tree, including web dependencies, artwork, and the verified rc189 native baseline, is distributed in the versioned Source ZIP identified in docs/SOURCE_SNAPSHOT.md. Use that complete snapshot together with newer confirmed Git changes; do not reconstruct missing files from older revisions. tools/patch_embedded_web.py patches the maintained browser assets into the verified rc189 native baseline before the launcher embeds that core executable.

Do not replace the recovered native baseline or reconstruct duel-engine behavior unless the project owner explicitly requests it.

## Repository and release feed

Repository: https://github.com/TechSavage1989/YGO-Deck-Studio

Expected release feed: GitHub Releases from the same repository.

App identity: com.techsavage1989.ygo-deck-studio

Stable public executable filename: YGODeckStudio.exe

Do not change repository visibility, publish source, create credentials, embed tokens, overwrite a published release, or change release ownership without explicit owner approval.

## Versioning

Increment the release candidate consistently in:

- launcher/version.go
- tools/patch_embedded_web.py
- web/index.html
- web/js/app.js
- web/js/duel-core.js
- release changelog and validation filenames

Published tags use v followed by the complete application version. Never reuse an existing tag or overwrite its release assets.

Publishing: use the publish button (GitHub -> Actions -> Build and Release -> Run workflow on main, type "publish"). The button builds main, signs YGODeckStudio.exe, and creates the tag and release named by launcher/version.go; it refuses if that tag already exists. Since rc265 a pushed version tag fails on purpose, because Azure trusts sign-ins only from main and a release must be signed. The workflow also refuses a release whose built manifest does not match the tag, so a tag placed on the wrong commit cannot publish a mislabeled release. Claude cloud sessions cannot push tags or create releases through their git proxy; the button is how to publish without a local git client. Every build is published as a full release and marked Latest (owner request, 2026-11-17; rc261 and earlier were published as prereleases). To make an older release Latest again, use Actions -> Mark Latest Release -> Run workflow with its tag; it changes only the prerelease and Latest flags, never assets. The in-app updater ignores the prerelease flag (it skips only drafts and compares version numbers), so neither changes what the app offers.

## Build

Primary build command:

Windows:
py -3 scripts\build_release.py --out dist

Linux/macOS development environments with Go and Python:
python3 scripts/build_release.py --out dist

The build produces a standalone Windows executable named YGODeckStudio.exe, a portable ZIP containing the stable launch filename, source ZIP, update-manifest.json, validation report when present, and SHA-256 manifest.

The Windows launcher must link launcher/rsrc_windows_amd64.syso. The checked-in object contains the original application icon and is verified against web/assets/app_icon.ico in the finished executable during every release build. Run python tools/generate_windows_icon.py to regenerate it after an icon change. Never patch the completed launcher to add icons.

## Tests

Run at minimum:

- node --check web/js/app.js
- node --check web/js/duel-core.js
- go test ./launcher/updater
- python tests/test_rc236_update_client_timers.py
- python tests/test_rc238_update_banner_clicks.py (loads source and packaged stylesheets; real mouse clicks only)
- current targeted duel-selection, Xyz-material, shared-EMZ, visual-log, and named-identity regressions

Release gate (owner, 2026-12-06: quicker releases, fewer tests): the release builder runs only the core set in CORE_TESTS of scripts/build_release.py, plus any tests/*.py file the change touched (the workflow passes them in YGO_EXTRA_TESTS). The full suite (`--tests full`) and the Source ZIP rebuild run nightly in .github/workflows/nightly-full-tests.yml, not before each release. When a new feature becomes a main feature, add its test to CORE_TESTS; otherwise add new tests to FULL_TESTS only. Never drop signing, the icon check, manifest/checksum generation or the release guards to save time.

## Update architecture

The stable launcher embeds the current recovered native core and starts it from per-user application storage. The browser UI discovers the launcher's loopback update service and performs scheduling/UI only. The launcher performs GitHub release queries, ETag/backoff handling, download validation, staging, replacement, health confirmation, and rollback.

Automatic checks occur at startup, every five minutes while active/online, and on focus/visibility return after two minutes. Automatic download/install/restart is prohibited.

Update release requirements:

- update-manifest.json asset
- YGODeckStudio.exe launcher asset named by update-manifest.json
- matching SHA-256 and file size in the manifest
- GitHub Release tag matching the manifest tag

A matching hash is integrity validation, not publisher code signing.

Code signing hook: scripts/build_release.py calls tools/sign_windows.py on YGODeckStudio.exe right after `go build`, before the icon check, updater candidate tests, manifest hash and portable ZIP, so the manifest's SHA-256 and size describe the signed file. It runs YGO_SIGN_COMMAND (with {file} for the path) from the environment and verifies a certificate table exists afterwards; without it the build stays unsigned, and YGO_REQUIRE_SIGNING=1 makes that an error. Never commit certificates, keys or tokens; signing credentials belong in repository secrets. The embedded core is not signed (it is extracted to per-user storage without a download mark). tests/test_code_signing_hook.py covers the hook.

Signing setup (rc265): Azure Artifact Signing account networktoolkit-signing (endpoint eus.codesigning.azure.net, certificate profile jpaull-codesign, owner's subscription), shared with the owner's other apps. The release workflow signs in with azure/login through OIDC as the Entra app github-codesign, which holds the Artifact Signing Certificate Profile Signer role on the account and a federated credential named ygo-deck-studio-main with subject repo:TechSavage1989@44094233/YGO-Deck-Studio@1432770484:ref:refs/heads/main. Repository secrets AZURE_CLIENT_ID and AZURE_TENANT_ID hold only identifiers; there is no client secret. The workflow then fetches an access token and runs jsign 7.1 from Maven Central, pinned by SHA-1, with RFC 3161 timestamping. Signing runs only for the publish button (workflow_dispatch on main). Pull request and push builds stay unsigned.

The public standalone asset, manifest asset_name, and portable EXE must all use YGODeckStudio.exe, without any release or version suffix. Versioned archive/tag names remain supported. The installer must continue replacing and restarting the actual running launcher path. Preserve existing custom or legacy executable paths so current shortcuts remain valid; never derive the installed target name from the release asset name.

## Data locations

Launcher/updater data on Windows:

%LOCALAPPDATA%\YGO Deck Studio 3\

Important subfolders:

- App - extracted current core payload
- Updater - ETag/cache state, downloads, helper, health markers, last result, and one rollback backup
- Logs - reserved launcher/update diagnostics

Do not persist updater downloads, caches, staging files, or settings beside the portable executable. Temporary same-volume replacement files may exist beside the executable only during an install and must be cleaned after the helper exits.

## Repository layout contract

Keep the root limited to the entries in `scripts/check_layout.py`. Put implementation in the existing source directories, tests in `tests/`, automation in `scripts/` or `tools/`, and longer documentation/evidence in `docs/`. Do not add generated builds, logs, dependency trees, or versioned notes to the root. Any deliberate layout change must update the guard, all build/test/package path consumers, and this handoff in the same change. Run `python scripts/check_layout.py` before committing; CI and packaging enforce it. Preserve public executable/DLL/archive names and update endpoints.

## Repository standards (all contributors and AI tools)

This repository follows the shared TechSavage1989 standard in [`docs/REPOSITORY_STANDARDS.md`](docs/REPOSITORY_STANDARDS.md), the same file in every app repository. Read it before changing anything. In short:

- **README:** centered header (real icon, one `<h1>`, tagline, quick links Download · Get started · Features · Screenshots · Updates · Development, hero image), then the standard section order. Update it in the same pull request as any user-visible change.
- **Screenshots:** real captures with fictional data in `docs/images/` (`hero.png` + kebab-case names). Recapture any screenshot a UI change makes stale, in the same pull request.
- **Layout:** compact root; respect the root allowlist and checks above. Never commit build output, binaries, archives, logs, caches or secrets.
- **Branches:** short-lived `feat/` `fix/` `docs/` `chore/` `release/` branches, one focused change per pull request, merge only on green checks, delete the branch after merging.
- **Instructions:** this file is the single source of project rules for every tool; `CLAUDE.md` imports it. Add new rules and gotchas here.

Where this file's project-specific rules differ from the shared standard, this file wins; an enforced check script wins over both.

## Cloud agent handoffs

For Claude Code and Codex Cloud, follow the [shared handoff standard](https://github.com/TechSavageWorks/.github/blob/main/docs/CROSS_AGENT_HANDOFF.md). Record approved project scope in the issue or draft PR before editing. Push small, reviewed checkpoints during the work and before long builds; include actual test results, blockers, and the next step. Have one writer per task branch, and preserve this repository’s existing release rules. The GitHub checkpoint captures pushed work only.

## Moved topics

- [Preservation rules](docs/agents/preservation-rules.md)

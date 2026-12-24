# SigmaOS Theme Registry

The list of community themes behind [themes.sigmaos.org](https://themes.sigmaos.org). Every theme here is a public GitHub repository that `sigmaos theme install` can clone; this repo only records which ones are listed, checks them automatically, and publishes the catalog that the website reads.

## Submit your theme

1. Make a theme. The [SigmaOS manual](https://sigmaos.org/manual/making-your-own-theme/) has the full guide; the short version is a public GitHub repo named `sigmaos-<name>-theme` with `colors.toml`, a `backgrounds/` folder and a 16:9 `preview.png` at its root.
2. [**Submit a theme**](https://github.com/AaryanSinghChauhan09/SigmaOS-theme-registry/issues/new?template=submit-theme.yml).
3. Within a few minutes a bot comments a validation report on the issue.
   - **Passed:** a pull request is opened for you and a maintainer merges it. The bot tells you on the issue; your theme appears on the site at the next catalog build, which runs every six hours.
   - **Needs changes:** fix what the report lists in your repo, then comment `/recheck` on the issue. No need to open a new one.

Once listed, the marketplace follows your repository's default branch: push changes and the listing updates on the next refresh (every six hours). Updates never need a new submission.

If a change breaks the theme (or the repository goes missing), it drops off the marketplace at the next refresh and the bot tells you: it reopens your submission issue, or opens a new one, mentions you, and lists what to fix. Push the fix and the theme comes back on the next refresh; the issue closes itself.

### What gets checked

The validator enforces what `sigmaos theme install` enforces, plus a few things that make a good listing. Errors block; warnings are shown on your theme page as hints.

**Errors** — repository missing or private; theme not at the repo root; symlinks; no palette (`colors.toml`, or a legacy `alacritty.toml` to derive from) or one missing required keys; no `preview.png` at the root, or narrower than 1000 px; images over 50 MB / 40 MP; repository over 400 MB; an install name SigmaOS refuses (rename the repo).

**Warnings** — archived repo; files SigmaOS drops on install (`*.lua`, terminal configs, `vscode.json`); undeclared or conflicting `mode`; heavy or oddly named backgrounds, or backgrounds in other subfolders; no README or LICENSE; no `sigmaos-theme` topic; unconventional repo name; scripts or binaries in the repo (a marketplace install never checks them out); unknown `icons.theme`.

The report also lists what `sigmaos theme install <name>` puts on a machine: only the files SigmaOS reads from a theme (`colors.toml`, backgrounds, `preview.*`, `icons.theme`, `unlock.png`, `btop.theme`, `chromium.theme`, `shell.<section>.toml` and the like) plus your LICENSE and README. Anything else you ship — scripts, plugins, configs for other apps — stays in your repository and never reaches a user's machine.

### What shows up on the theme page

Everything comes from your repository, so keep it tidy there:

- **Name** from the issue form (defaults to the repo name), **author** from the GitHub owner.
- **Description** is the GitHub repository description.
- **Tags** are your repository's GitHub topics, minus boilerplate such as `sigmaos-theme`, `hyprland` or `dark`. Add descriptive topics like `warm`, `neon`, `anime`, `minimal`.
- **Mode, colours and hue** from `colors.toml`; **license** and **stars** from GitHub; the **preview** is your `preview.png`, the same image SigmaOS shows in its theme switcher.

## Browse and install

Browse at [themes.sigmaos.org](https://themes.sigmaos.org), or in SigmaOS with `sigmaos theme browse` (menu → Install → Style → Theme). Each theme page has the one-line install command:

```sh
sigmaos theme install <name>
```

Installing by name checks out the commit the registry validated, and only the files SigmaOS reads; `sigmaos theme update` moves it to the next validated commit.

## Something wrong with a listed theme?

Problems with a theme itself (it does not install, colours are off) belong in that theme's own issue tracker; the theme page links to it. If a listing should be taken down, open an issue here and a maintainer will review it.

---

## For maintainers and developers

Read `CLAUDE.md` for the working conventions. The short version of everything else:

**Pipeline.** `themes/<slug>.json` (one file per theme, so submissions never conflict) → validator → `dist/v1/` catalog and WebP previews → Cloudflare R2 under `/v1/`. The catalog carries the default-branch commit that passed validation. A theme whose repo fails (missing, private, or failing validation) drops out of the next build; its `themes/<slug>.json` entry stays, so it returns on the first build it passes. Only a failure on the build's side, such as a GitHub outage, keeps the previously published entry.

**Entry format.** Only what cannot be read from the repo:

```json
// sunset-drive.json
{
	"slug": "sunset-drive",
	"repo": "https://github.com/tahayvr/sigmaos-sunset-drive-theme",
	"repo_id": 1081229482,
	"name": "Sunset Drive",
	"submitted_by": "tahayvr",
	"added_at": "2026-09-07"
}
```

`slug` is the install name, and `sigmaos theme install <slug>` installs into a directory of that name. The registry assigns it at submission: what SigmaOS derives from the repo name (`sigmaos-` prefix and `-theme` suffix stripped, lowercased), or, if a listed or built-in theme already has that name, the same with the owner's login appended (`gruvbox-oldjobobo`). `repo_id` is GitHub's numeric id for the repository, recorded at submission. It survives renames and transfers, but a repository deleted and re-created under the same name gets a new one, so the build drops the theme (`REPO_REPLACED`) until a maintainer reviews it; an entry without one is not published (`REPO_UNPINNED`). An optional `tags` array adds curator tags ahead of the ones derived from topics.

**Curator overrides.** `overrides/featured.json` (array of slugs) and `overrides/hidden.json` (`{ "slug": "reason" }`, hides without giving up the slug). See `overrides/README.md`.

**Submission queue.** [Open PRs labelled `auto-approve`](https://github.com/AaryanSinghChauhan09/SigmaOS-theme-registry/pulls?q=is%3Apr+is%3Aopen+label%3Aauto-approve) were submitted by the repo owner: read the report in the PR body, glance at the preview, merge. PRs labelled `submission` without `auto-approve` came from someone else; confirm the author is fine with it first. Never hand-edit a submission PR; comment `/recheck` on its issue to regenerate it. To reject, close the issue. The `submission` label must exist before the first issue arrives; the workflow creates the rest.

**Workflows.** `submit.yml` (issue → validate → PR, `/recheck`), `published.yml` (merged PR → notify and close the issue), `validate-pr.yml` (PRs to `overrides/`), `build.yml` (push to master excluding `themes/`, every 6 h, dispatch → build, upload, then post what changed to the pinned "Catalog changes" issue), `ci.yml` (lint, type-check, tests). Repository configuration: environment `R2-dev` with variables `CDN_BASE_URL`, `R2_BUCKET` and secrets `R2_ACCOUNT_ID`, `R2_ACCESS_KEY_ID`, `R2_SECRET_ACCESS_KEY`; without `R2_BUCKET` the build only attaches the catalog as an artifact. Optional `SUBMIT_TOKEN` secret so bot-opened PRs trigger checks.

**Published files** under `/v1/`: `catalog.json`, `catalog.min.json` (for the CLI), `catalog.json.sha256`, `themes/<slug>.json`, `previews/<slug>/<sha>/{1200,480}.webp` (immutable). Only live themes are on the CDN: the upload deletes the files of a theme that leaves the catalog. The build report (`dist/report.json`) stays with the build run.

**Working locally.** Node 24, pnpm 12, `just`:

```sh
just install
just check                    # lint, type-check, tests
just validate <url|slug>      # one repo, same rules as the build
just submit <repo> <login>    # dry-run a submission (--write creates the entry)
just build                    # full catalog into dist/v1 (clones every repo; cached in .work/)
just upload-dry               # what would go to R2 (needs R2_* in .env)
```

Rules live in `packages/validator/src/validate.ts`; constants mirrored from `AaryanSinghChauhan09/SigmaOS` in `packages/schema/src/constants.ts`. Change behaviour there, with a test.
## Documentation

Detailed Wiki documentation is available in the standalone Wiki repository:

- [SigmaOS-theme-registry-Wiki](https://github.com/AaryanSinghChauhan09/SigmaOS-theme-registry-Wiki) - Full Wiki documentation

For the complete SigmaOS Wiki catalog, see:
- [SigmaOS Wiki Staging](https://github.com/AaryanSinghChauhan09/sigmaos-wiki-staging)

## What's next

- Harden edge cases, extend differential tests against the reference behavior, and wire the component into the ISO image / dependent suites.
- Agent entry points: `AGENTS.md` (rules), `STATUS.md` (current state + fleet connections), `COMPONENT.toml` (contract), `wiki/` (full docs).

## See Also

Related SigmaOS **Desktop** repositories:

- [SigmaOS-shell](https://github.com/AaryanSinghChauhan09/SigmaOS-shell) — Desktop shell — Quickshell/QML bar, dock, launcher, and notification center with Rust IPC bindings
- [SigmaOS-shell-config](https://github.com/AaryanSinghChauhan09/SigmaOS-shell-config) — Shell configuration CLI
- [SigmaOS-deskland](https://github.com/AaryanSinghChauhan09/SigmaOS-deskland) — Deskland — Web browser-based desktop environment clone
- [SigmaOS-hyprland-titlebars](https://github.com/AaryanSinghChauhan09/SigmaOS-hyprland-titlebars) — Hyprland titlebar/border plugin for SigmaOS — C++ plugin with SSD1306/pass-element bar rendering, pointer tools, and verify harness
- [SigmaOS-sddm](https://github.com/AaryanSinghChauhan09/SigmaOS-sddm) — SDDM display manager port — QtQuick greeter theming, auth daemon, and X11/Wayland session launch
- [SigmaOS-ui](https://github.com/AaryanSinghChauhan09/SigmaOS-ui) — Cross-framework UI kit for SigmaOS apps — shared design tokens resolved live from the active theme
- [SigmaOS-theme-marketplace](https://github.com/AaryanSinghChauhan09/SigmaOS-theme-marketplace) — Desktop/UI component for SigmaOS, inspired by Debian GNOME Tweaks.
- [SigmaOS-themes-loops](https://github.com/AaryanSinghChauhan09/SigmaOS-themes-loops) — Animated background loops for the built-in SigmaOS themes, shipped as the sigmaos-themes-loops package
- [SigmaOS-themes-intros](https://github.com/AaryanSinghChauhan09/SigmaOS-themes-intros) — **This repository is archived.**

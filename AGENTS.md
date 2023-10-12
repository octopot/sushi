# Working on Sushi

Sushi is a local prompt composer for macOS with an icon in the menu bar. Caps Lock shows a glass panel with a single text field (⌃⇧Space when Caps Lock is not available). With ⌘K the user edits the selection or the whole text through the selected model, Ollama by default, and sees the diff right in the editor. ⌘← and ⌘→ step through the version chain, ⌘L opens the library, ⌘↵ copies the prompt and returns focus to the previous app. On a diff the right-hand version is copied, on text the version shown. ⌘, and **Settings…** in the menu open a settings window over the same files. [Chain specification](docs/specs/version-history.md) · [Keys and files](README.md)

**On the working Mac, check changes in the background.** Use synthetic text, a temporary profile and input addressed to the Playwright page. Open the app in the user's session only when the user explicitly asks for it. Capture the look of the real window with [background capture](#background-capture-of-the-real-window). Check system key presses, dictation, the real clipboard and focus switching inside a guest macOS or on a separate Mac. Run one-off browser scripts with the IPC stub too: without it ⌘↵ writes to the real clipboard.

## Where to look in the code

| What changes | Where to start |
| --- | --- |
| Version chain, text/diff positions, the copy rule | [src/history.ts](src/history.ts) — the `Chain` class, no DOM. |
| Selection, input, diff markup, locking during an edit | [src/editor.ts](src/editor.ts) — the CodeMirror 6 document and transactions. |
| A field with a filtered list: arrows, Enter, paste | [src/palette.ts](src/palette.ts) — the shared component. Ranking and matching of dictated phrases are in [src/fuzzy.ts](src/fuzzy.ts). |
| Library sections, Tab, the T/P/D sequences and 1–9 | [src/library.ts](src/library.ts). |
| ⌘K actions, starting and cancelling an edit, the hint above the bottom line, keys, the draft in `localStorage` | [src/main.ts](src/main.ts) ties together the editor, the palettes and the Tauri commands. |
| Window look, keycaps, colors on glass | [src/style.css](src/style.css), markup in [index.html](index.html), icons in [src/icons.ts](src/icons.ts). |
| A command's arguments or reply, an event between Rust and the page | [src/ipc.ts](src/ipc.ts) — the command and event map; replies and payload types come from `src/bindings/`, generated from Rust by [src-tauri/src/bindings.rs](src-tauri/src/bindings.rs). After changing a Rust type or a command's return type run `make bindings`, then fix what `tsc` reports in `src/` and in [docs/demo/shim.ts](docs/demo/shim.ts). `make bindings` also writes `tests/fixtures/prefs/`: the real `Prefs` replies for each state of the settings window, which the browser stub of [tests/settings.test.mjs](tests/settings.test.mjs) starts from; `preferences::tests::prefs_fixtures_are_current` fails when they are stale. |
| Edit quality and speed, warm-up and cancelling the model request | [src-tauri/src/rewrite.rs](src-tauri/src/rewrite.rs) — finding and starting Ollama, the local model check, the system instruction, the Ollama call. |
| A hosted provider: its request, failures, connecting, the keychain | [src-tauri/src/providers.rs](src-tauri/src/providers.rs) lists what a provider supplies and holds the Model menu and the connect flow; requests and failure messages are in [src-tauri/src/hosted.rs](src-tauri/src/hosted.rs), the OpenRouter sign-in in [src-tauri/src/signin.rs](src-tauri/src/signin.rs), keys in [src-tauri/src/keychain.rs](src-tauri/src/keychain.rs), `model.json` in [src-tauri/src/model.rs](src-tauri/src/model.rs). [Specification](docs/specs/model.md). |
| Build info, the diagnostic log, Report a problem | [src-tauri/src/build_info.rs](src-tauri/src/build_info.rs) and `build.rs`; [src-tauri/src/diagnostics.rs](src-tauri/src/diagnostics.rs); [src-tauri/src/report.rs](src-tauri/src/report.rs), the report's own window in [src-tauri/src/report_window.rs](src-tauri/src/report_window.rs), its page [report.html](report.html) with [src/report-window.ts](src/report-window.ts) and the flow in [src/report.ts](src/report.ts); its scenarios are in [tests/report.test.mjs](tests/report.test.mjs). The menu bar menu is built in [src-tauri/src/tray.rs](src-tauri/src/tray.rs). |
| The settings window: its panes, saving, drafts, conflicts, broken files, recording the key | The page is [settings.html](settings.html) and [src/settings/](src/settings/); its scenarios are in [tests/settings.test.mjs](tests/settings.test.mjs). What each pane shows and every save are in [src-tauri/src/preferences.rs](src-tauri/src/preferences.rs), the one writer of the settings files (a lock per file, revisions, restoring a broken file) in [src-tauri/src/files.rs](src-tauri/src/files.rs), the window, its sheets and the folder picker in [src-tauri/src/settings_window.rs](src-tauri/src/settings_window.rs), the menu in [src-tauri/src/tray.rs](src-tauri/src/tray.rs). [Specification](docs/specs/settings.md). |
| Reading Markdown, template titles, choosing the Tuna folder | [src-tauri/src/library.rs](src-tauri/src/library.rs). For a separate library set `SUSHI_LIBRARY_DIR`. |
| Action and dictionary files | [src-tauri/src/settings.rs](src-tauri/src/settings.rs), [examples and CUE schemas](docs/specs/local-files.md). |
| Glass, the icon menu, the global hotkey, showing the window, the active Space, returning focus, copying, capture mode | [src-tauri/src/main.rs](src-tauri/src/main.rs) registers the commands and manages the window. [src-tauri/src/macos.m](src-tauri/src/macos.m) calls AppKit. Window parameters and Liquid Glass are in [src-tauri/tauri.conf.json](src-tauri/tauri.conf.json). |
| The site, the release notes and the specifications | [docs/](docs/README.md): the Nextra site published at sushi.octolab.org, `docs/content/changelog/` and `docs/specs/`. |
| A check only a real macOS session can make | The scenario in `docs/specs/<spec>.feature`, beside the specification of its rules; [.github/scripts/scenarios.mjs](.github/scripts/scenarios.mjs) checks them and renders the checklist. |
| Release pipeline, the cask, the hooks | [.github/workflows/README.md](.github/workflows/README.md), [.github/scripts/release.mjs](.github/scripts/release.mjs), the cask template [.github/homebrew/sushi.rb](.github/homebrew/sushi.rb), and [Releasing](#releasing) below. |

**Interface text uses sentence case.** A capital goes to the first word and to names: Sushi, Caps Lock, Ollama, Finder, the panes of the settings window. `Report a problem…`, `Copy build info`, `Model settings…`; not `Report a Problem…`. The tests and the specifications quote labels as the app shows them, so a label changes in all three.

The window is frameless and transparent: macOS draws Liquid Glass with radius 26 under the page, and the page adds the translucent `--tint`. Outside the app there is no glass, so the `stage` class on `<html>` paints the panel with an opaque substitute. `main.ts` sets it in an ordinary browser, and the test sets it in headless Chrome.

## The short change loop

1. Start with observable behavior. For example, "after going back to the original text, ⌘↵ copies the original". Take a short reproducible text and name the action after which the error shows.
2. Reproduce the failure at the nearest level of the table below. For a regression the current check misses, add a concrete example and make sure it fails before the fix.
3. Make the change and repeat the same check. For a change across layers, check both sides. For example, correct text from Rust still has to be inserted into the original range in the editor.
4. Before handing over the result, say which scenario passed, which command checked it and where the stub was used. Attach a frame to a visual change and say whether it was taken in Chrome or from the real window.

Run commands from the repository root. In a fresh checkout install the dependencies with `npm ci`, or `make setup`, which also wires the Git hooks. The frontend needs Node.js and npm, the browser test an installed Google Chrome, the native part Rust and the Xcode Command Line Tools.

| When | What to run | What the result shows |
| --- | --- | --- |
| Tuning styles and markup | `npm run dev` | Vite refreshes the page at `http://127.0.0.1:1420`. For an agent's inspection use a headless browser. Tauri commands are available only in the app. |
| A change to the behavior of the editor, palettes or chain | `npm test` | TypeScript, the Vite build, the chain model and ranking in [tests/history.test.mjs](tests/history.test.mjs), scenarios in headless Chrome with a temporary profile in [tests/composer.test.mjs](tests/composer.test.mjs). The model response and system actions are stubbed. |
| The same scenarios in the app's engine | `SUSHI_ENGINE=webkit node --test tests/composer.test.mjs tests/report.test.mjs` after `npm run build` | The scenarios pass in Playwright WebKit. Install the engine once: `npx playwright-core install webkit`. |
| Interface frames in Chrome | `SUSHI_REVIEW_SCREENS=<folder> npm test` | PNGs of all screens at 750 × 470 in the dark theme and two light ones. The glass is replaced with an opaque background. |
| The look of the real window on glass | `tests/stage/capture.sh <folder>` | PNGs of the real window on Liquid Glass over the wallpaper. Details below. |
| The settings window in the real app | `tests/stage/settings.sh <folder>` | The real page, IPC, Rust and files in the stage profile: PASS/FAIL per check, `cue vet` of every JSON file written; then PNGs of each pane in both appearances. Details below. |
| A change to the window of Report a problem | `npm test` | The scenarios of [tests/report.test.mjs](tests/report.test.mjs) in headless Chrome with the IPC stubbed: the steps, the recording, the report's text, closing and reopening. `SUSHI_REVIEW_SCREENS=<folder>` keeps frames of its steps. |
| The window of Report a problem in the real app | `tests/stage/report.sh [<folder>]` | The real page, IPC and Rust in the stage profile, to the report's text: PASS/FAIL per check, with the hidden panel answering for the snapshot; with a folder, PNGs of two steps in both appearances. |
| A change to the settings window's page | `npm test` | The scenarios of [tests/settings.test.mjs](tests/settings.test.mjs) in headless Chrome with a temporary profile and the IPC stubbed from the replies in `tests/fixtures/prefs/`: each pane, drafts, conflicts, broken files, the key recorder, and that the stub answers what Rust answered. `SUSHI_REVIEW_SCREENS=<folder>` keeps frames of every pane in both appearances. |
| A change to the file library or settings | `cargo test --manifest-path src-tauri/Cargo.toml --release` | Rust checks reading Markdown and frontmatter, allowed paths, first creation, validation and writing of the settings files in a temporary folder, a change on disk between a read and a write, and the menu's rows. |
| A change to a settings file's format, its validator or a choice the window offers | `make config-vet` | `cue vet` of the examples, then a Rust test writes files through the window's save paths and `.github/scripts/files-schema.mjs` checks them and the window's choices against `docs/specs/files.cue`. |
| A change to the instruction, the model or its call | `npm run test:local` | The browser scenario and the Rust tests, including a real Russian edit through an already running Ollama. If the server is off, the test says so. |
| Everything the pre-push hook and ci check | `make verify` | `tsc`, `cargo fmt --check`, `cargo clippy -D warnings`, `npm test`, the Rust tests, the release helper tests, `make scenarios`, `make config-vet` and `actionlint`. |
| A change to packaging or preparing a build | `make dist`, then `codesign --verify --deep --strict src-tauri/target/release/bundle/macos/Sushi.app` | The bundle, `artifacts/sushi_<version>_darwin-arm64.zip`, `checksums.txt` and the cask for those bytes, as `cd` builds them, without launching the app or publishing anything. |
| The hotkey, Space, dictation, returning focus, the settings window, the menu, a native sheet or a provider's real API | `make checklist ARGS='--rule PN-8'` (or `--id PR-10`, `--tag smoke`), then `npm run app` inside a separate macOS graphical session | The [acceptance scenarios](docs/specs/panel.md#regression-scenarios), Gherkin in `docs/specs/*.feature` beside each specification: full screen, dictation, focus after hiding, a click elsewhere, Mission Control, the panel with the settings window, the menu, the key recorder, the connect sheets, each provider with a real account, a report by hand and the quiet start. The checklist gives the setup, the actions and a box per expectation, for a person or an agent. Add a row to [docs/specs/runs.md](docs/specs/runs.md) with the build, who ran it and the result. |
| A change to a scenario, or to a rule a scenario names | `make scenarios` | Every scenario has one ID (`PR-n`), one runner (`@hands` or `@agent`) and rules that exist; every `PR-n` the specifications mention is a scenario; the index in `docs/specs/panel.md` is current (`node .github/scripts/scenarios.mjs index --write` writes it). |

### Background capture of the real window

The window server draws the glass from what lies under the window on the display, so it can be captured only from the real window. `tests/stage/capture.sh` builds a separate bundle `me.octopot.sushi.stage` and runs it with `SUSHI_STAGE=1`. In this mode the app places its window and a backdrop with a picture of the desktop **under the wallpaper** and ignores the mouse. The hotkey, the menu bar icon, activation, the clipboard and starting Ollama are off. A build with the real identifier exits with code 2 in this mode. If the wallpaper does not cover the window area entirely, the app shows nothing and exits with code 3.

[tests/stage/frames.js](tests/stage/frames.js) sets the screen states: it puts a draft into the `localStorage` of a temporary profile and sends synthetic key presses to the page. [tests/stage/stagecap.swift](tests/stage/stagecap.swift) stitches the frame from two windows through ScreenCaptureKit. The terminal needs Screen Recording access; without it the capture exits and no access prompt appears. `SUSHI_STAGE_APPEARANCE=light` or `dark` before the command captures the given theme without switching the system one. The window is not active in this mode: frames have no caret and no focus highlight. The script rebuilds `src-tauri/target/release/sushi`, so run `npm run bundle` again after a capture if you need the regular bundle.

`tests/stage/settings.sh <folder> [frame …]` does the same for the settings window: with `SUSHI_STAGE_WINDOW=settings` (and `SUSHI_STAGE_PANE=<pane>`) the stage run makes the settings window instead of the panel, puts it under the wallpaper as it is, without the panel's window setup, and runs the script in the settings page only. In this mode the window's commands read and write the stage profile, `~/Library/Application Support/me.octopot.sushi.stage`, which the script removes; nothing is registered, Caps Lock is not taken, the keychain is not read, and the folder picker, Finder, the browser and the editor do not open. First an end-to-end run: [tests/stage/settings.js](tests/stage/settings.js) drives the real page through the DOM and reports `STEP` and `CHECK` lines as `stage-report` events, which the stage run prints; the script checks the files at each step and answers through a file in `SUSHI_LIBRARY_DIR`. This part needs no Screen Recording access. Then frames of each pane at rest and in one open state, dark and light, as `settings-<frame>-<appearance>.png`; without the access the script says so and skips them.

`tests/stage/report.sh [<folder>]` does it for the window of Report a problem, with `SUSHI_STAGE_WINDOW=report`: [tests/stage/report.js](tests/stage/report.js) walks the flow to the report's text through the real commands. A stage run records nothing, saves no file, asks no model and never asks the login keychain; the panel's page stays, hidden, and answers what the panel shows.

## Localizing a failure

- **The edit landed in the wrong fragment.** In `src/main.ts`, follow the path from `openActions()` and the saved `target` range to `rewrite()`. The editor is locked during the request, so the range stays valid. When the shown and the copied text differ, compare `chain.text`, the `index`/`diff` position and the `editor.show()` call.
- **A keyboard scenario failed only in the test.** Run `DEBUG=pw:api npm test`. Find the first wait or action that ended in an error. Compare the accessible name of the element, the open palette and the response of the IPC stub. To repeat after changing only the test file, `node --test tests/composer.test.mjs` with an already built `dist/` is enough.
- **Ollama is unavailable or the answer changed.** For a running server, `curl --noproxy '*' -fsS --max-time 2 http://127.0.0.1:11434/api/version` shows the version. At the same address `/api/tags` shows the downloaded models and `/api/ps` the ones loaded into memory. The working request uses `qwen3.5:4b-mlx` and `think: false`. For a narrow check run `cargo test --manifest-path src-tauri/Cargo.toml --release rewrite::tests::local_russian_edit -- --ignored --nocapture`. Compare the facts and the deadline in the printed test phrase.
- **It got slower.** Repeat one command on one test fragment. Record the model state before the first request, the time of the first answer and the median of several repetitions. Say where the timer stops: when the Ollama answer arrives or when the diff appears. The latter needs a native run in a separate session.
- **A key does not fire only in the real window.** First check whether the app is active: a visible window of an inactive app receives no keys. The WebKit scenarios rule out an error in the page code. Start an updated build without showing the window: quit the installed Sushi, then `open -g src-tauri/target/release/bundle/macos/Sushi.app --args --hidden`. Two copies with the same identifier confuse Launch Services and the single-instance plugin.
- **An element is invisible only in a native frame.** Check whether its appearance animation starts at zero opacity: in a hidden window WebKit does not advance animations. `frames.js` turns them off.

## Closing the loop with reviews

The project materials live outside the repository, in the maintainer's notes folder for Sushi on this Mac; ask for its location if your context does not have it. `Research/` holds research, `Reviews/` the galleries and the history of remarks. The current gallery is `Reviews/sushi-ux-02/`. The user's remarks on the first interface are in `Reviews/sushi-ux-01/feedback/`.

1. To work through a remark, open `feedback/<round>/comments.md` and the snapshot from `screens/` **of the same round**. `result.json` holds the original Plannotator answer. A folder with snapshots only means the session result has not been written yet.
2. Turn the remark into a checkable scenario, fix it and run the matching test. For example, for the remark "after a step back the edit is copied", check the clipboard content after going back and stepping forward again.
3. For the next version of the interface, create a sibling gallery, for example `Reviews/sushi-ux-03/`, move `review.sh` into it, update `README.md` and put current PNGs into `screens/` under the former numbers of comparable screens. Earlier rounds stay as history. The user runs `./review.sh` from the new gallery's folder. The script saves a separate snapshot of the materials for every run and writes the answer after the session ends.
4. Write the answer into `feedback/<round>/response.md` next to the original `comments.md` and `result.json`. Keep the numbers of the remarks and mark where a solution is proposed and where the fix is already verified. Copy the references the user attached from the Plannotator temporary folder into `attachments/` of that round and link them relatively.
5. Add the user's clarifications and your follow-up answers to the same `response.md` with a date and the item numbers. After the check, link the screen of the next gallery. When told "the round is ready" in the chat or the Inbox, read the folder. Send a short answer with a link to the write-up to the Sushi for macOS thread in the Plannotator Inbox.

## Releasing

<!-- hub:presentation v1 -->
### How the hubs present this project

The OctoLab hubs (Go modules, skills, the Homebrew tap, install scripts) build this project's card from what this repository publishes. Nothing is written by hand in the hubs, so keep these in order.

Once:

- **Repository description** — one line, `<emoji> <what it is>.` Every hub shows it.
- **Website** — the https address of the project's site, if it has one.
- **Topics** — declare the axes with topics of the form `<axis>--<value>`: one `kind--<kind>` (a template repository needs none: the Template flag says it), one `theme--<theme>`, at most one `family--<family>`, optionally one `series--<slug>` within that family, and `status--<status>` when the project is not active. An archived project is declared by the Archived flag. The prefixes `kind--`, `theme--`, `family--`, `series--`, `status--` are reserved. Values are open; the ones in use today are:
  - kinds: `cli`, `app`, `action`, `service`, `library`, `research`, `catalog`, `template`, `site`
  - themes: `agents`, `dev-workflow`, `knowledge`, `productivity`, `go-toolkit`, `platform`
  - families: `octolab`, `tact`, `sparkle`, `hugs`, `lifeos`
  - statuses: `experimental`, `legacy`
- **Project guides** — `.github/hugs.json` may hold `{"guides":{"human":"docs/","agent":"docs/agents/"}}`. Supply either path or both, relative to the HTTPS website. Remove or adapt this file when creating a project from a template. Activate guides or series only once every target showcase accepts them.
- **README** — open it with `# Name` and a paragraph about the project before the first subheading. The hubs take the title from that heading and the description from that paragraph. For them to get both: the heading is a `#` line, not `<h1>` and not an underlined title, and not a generic word (`Tool`, `Service`, `Module`, `Library`, `Template`, `Project`); the paragraph stands outside a quote, is not set wholly in bold or italics, and is at most 400 characters. A quote, badges and a bold line in the header are fine, but none of them becomes the description.
- **`docs/public/thumb.png`** — PNG, 2400×1260 or 1200×630, at most 2 MiB. Use the same file as the site's `og:image`.
- **`docs/public/icon.svg`** — a square mark, at most 64 KiB, no scripts and no external references.

For every release:

- If the project publishes a GitHub release, title it `<tag> — Slogan.` with a slogan of at most 48 characters, the same as the heading of the release note. The hubs show the slogan as "what is new". A project released by a tag alone needs nothing here.
- Before creating the tag, run `command: check` of every hub action this repository uses and fix what it refuses; read its warnings.
- The release publishes to every hub this repository uses in one run: `cd.yml` calls `.github/workflows/cd.hub.yml` after the release is built. The `check` steps run in CI on every pull request and push to `main`.

Between releases the hubs do not follow this repository: a change of the description, website or topics reaches them only when the project publishes again. To update the cards without a new release, run the `Hubs` workflow (`.github/workflows/cd.hub.yml`) by hand; an empty tag means the latest stable release.
<!-- /hub:presentation -->

<!-- hub:brew v1 -->
### Homebrew tap

`cd.hub.yml` publishes this project's Formula or Cask to the Homebrew tap that `catalog-repository` names with `octomation/brew-action` (`command: publish`) after the release is built, on stable tags only; on a prerelease tag it does nothing. The card in the tap holds facts only: the site of the tap (Hugs) makes the page and the `brew` commands from them.

- GoReleaser writes the package file: `brews` (or `homebrew_casks`) with `skip_upload: true`. The release job keeps `dist/homebrew` as the artifact `homebrew`; the `brew` job of `cd.hub.yml` downloads it and passes the file as the `formula` (or `cask`) input. Every `url` downloads an asset of the tag's GitHub release, and its `sha256` is that asset's checksum.
- A service: the Formula's `service do` block (from `service:` of the `brews` entry), with its address `http://<name>.localhost:<port>/` in `caveats`, or the `service-url` input. Set `service-open` only when the address alone shows nothing (such as `<binary> service open`).
- The axes must agree with the package: `kind--service` for a Formula with a `service do` block, `kind--app` for a Cask with an `app`. `check` runs locally with zero network calls from `event-file` (or `repository-file`) and refuses a mismatch when given the package file (`package-checked: true`).
- The `link` step writes the link of this channel to `.hub-links/brew.json`: the tap, the name, the tag, Formula or Cask and whether it runs a service, read from `.goreleaser.yml` at the tag. The job `links` merges the files of every channel into one list (`jq -s . .hub-links/*.json`), and `publish` keeps the links of the other showcases as its neighbours. Nothing to set by hand.
- To publish again without a release (a new description, topics, neighbours), run the `Hubs` workflow by hand with the tag, or empty for the latest: the run has no artifact, and `publish` takes the package file of that version from the tap. An older tag writes only its entry in the tap's history.
- When `publish` is refused because the tap does not admit this repository, its message carries the command for an owner of the tap's organization (`PUB_BREW`, keyed by the repository id). Once it has run, rerun the failed job. A name another repository holds in the tap is refused by the tap itself: choose another name.
<!-- /hub:brew -->

A release is a curated note plus a signed tag. `cd` builds `Sushi.app` on a
`macos-26` runner, packs it into `sushi_X.Y.Z_darwin-arm64.zip` with
`checksums.txt`, publishes the GitHub release with the note's title and body,
then commits `Casks/sushi.rb` to
[octolab/homebrew-tap](https://github.com/octolab/homebrew-tap), signed as the
OctoLab Releaser App. A prerelease (`vX.Y.Z-rcN`) is a release too: it has its
own note and tag, never becomes *Latest* and leaves the tap as it is. Pipeline
mechanics, secrets and hooks are in
[.github/workflows/README.md](.github/workflows/README.md); site conventions
are in [docs/README.md](docs/README.md).

The build is ad-hoc signed and not notarized, Apple Silicon and macOS 26 or
newer only. The cask removes the quarantine attribute before installing the
app; Developer ID signing and notarization switch on in `cd` once the
`APPLE_*` secrets exist, and the cask then drops that step by itself.

### Ground rules

- The agent brings the shells, the maintainer fires: the agent prepares each
  step in full and hands over one command; the maintainer reviews it, commits,
  tags and pushes. Nothing else waits for him.
- What can be verified mechanically the agent does without asking: the checks
  before the release, the release commit, the note, the tag annotation, the
  checks after the push, the upgrade of this Mac through the cask,
  `.github/self-control.md` and the cleanup. It asks only for decisions:
  scope, wording the owner cares about, a criterion to change.
- Product changes first, release commit last: `chore(release): prepare vX.Y.Z`.
  It sets the version in `package.json`, `src-tauri/Cargo.toml` and
  `src-tauri/tauri.conf.json` (`cargo` follows in `src-tauri/Cargo.lock`) and
  in the site, and adds the note. `make release-check` refuses a tag whose
  commit disagrees with any of them.
- The app is the source of truth for what the docs and the notes claim.
- A published release is frozen: its tag, annotation, archive and cask entry
  stay as tagged. Its note may still get pictures or wording that keep it true
  to the tag. A missed fix ships in the next patch, or in the next candidate
  before the final tag.
- A release that changes the files in `~/Library/Application Support/me.octopot.sushi`
  ships with the way to move to it, and the agent moves this Mac with it: it
  backs the folder up, migrates it, checks the library and the actions in the
  installed app, and removes the backup once the owner confirms.

### Before you start

`git fetch` and reconcile `main` with `origin/main`, then:

```sh
for w in ci cd.docs doctor; do gh run list -w "$w.yml" -b main -L 1; done
make doctor
gh api repos/octolab/homebrew-tap/contents/Casks/sushi.rb -q .sha
```

- The latest `ci` and `cd.docs` runs on `main` are green.
- `doctor` is green: it mints the tap token from the OctoLab Releaser App,
  which proves the App can write to the tap. If the App, its installation, the
  secrets or `doctor.yml` changed since its last run, run it again:
  `make workflow-doctor REASON="before vX.Y.Z"` dispatches it on `main` and
  waits for the result.
- `make doctor` has no `fail`; it names the signing mode the next release will
  use (ad-hoc, or Developer ID with notarization).
- Record the cask `sha` (empty before the first release): after a prerelease
  it must be unchanged.

- The acceptance scenarios are run on the candidate build. The agent renders the
  checklist into `.agents/release/vX.Y.Z/`: `make checklist ARGS='--tag smoke --rule PN-8 --out …'`
  with `@smoke` and the scenarios of every rule the release changed, or the whole
  set before a minor release. The owner or an agent runs it, in a real macOS
  session; the result becomes a row in [docs/specs/runs.md](docs/specs/runs.md),
  and a scenario that failed is fixed or filed before the tag.

On the candidate commit:

```sh
make verify
make dist
```

`make dist` builds the app and leaves in `artifacts/` the archive,
`checksums.txt` and the cask rendered for those bytes; unpack the archive into
a temporary folder and run `codesign --verify --deep --strict` on the
unpacked `Sushi.app`.

### 1. Changelog

The note covers everything that changed since the last stable release. Read the
whole range before writing:

```sh
base="$(git describe --tags --abbrev=0 --exclude='*-rc*' 2>/dev/null || git rev-list --max-parents=0 HEAD)"
git log --oneline "$base"..HEAD
git diff --stat "$base"..HEAD -- . ':!docs' ':!.github' ':!AGENTS.md'
```

Go through every product change: the panel, the keys, the version chain, the
library, the model and its instruction, the macOS integration, packaging and
the dependencies the app ships with (`src-tauri/Cargo.lock`,
`package-lock.json`), whose own notes say whether users see a difference. Only
what users get goes into the note; tooling, CI, docs and tests stay out.

Write `docs/content/changelog/vX.Y.Z.md`; it becomes the GitHub release:

```md
---
title: vX.Y.Z — Slogan.
description: "One sentence on what changed for the user."
---

# vX.Y.Z — Slogan.

Lead paragraph: what the release does, in keys and results.

## A section per user-facing change

- Short, concrete bullets.

**Upgrade:** run `brew upgrade --cask octolab/tap/sushi`. Homebrew quits Sushi, replaces it and opens it again.
```

- English; a short slogan ending with a period.
- Only what users get. Explain jargon in user terms; no comparisons to release
  candidates.
- Links are site-relative with a trailing slash. Markdown and HTML, no MDX:
  `release.mjs render` makes the links absolute for the GitHub release.

A prerelease note, `vX.Y.Z-rcN.md`, is short and self-contained: what to try,
what to report, and links only to pages already on the site. Hide it from the
sidebar as [docs/README.md](docs/README.md) describes.

Then, in the same release commit, change exactly these places. A prerelease
changes none of them: it adds only its own hidden note.

- The version files that `make release-check` compares with the tag
  (`x-release.versions` in [.github/settings.json](.github/settings.json)):
  `"version"` in `package.json` and `src-tauri/tauri.conf.json`, `version` in
  `src-tauri/Cargo.toml`, and in `docs/release.mjs` `version`, `tag`,
  `archive` and `slogan`. The lock files follow by command, never by hand:
  `npm install --package-lock-only --ignore-scripts` for `package-lock.json`,
  `cargo update -p sushi --offline --manifest-path src-tauri/Cargo.toml` for
  `src-tauri/Cargo.lock`.
- `docs/content/changelog/_meta.js`: the new entry on top,
  `'vX.Y.Z': 'vX.Y.Z — Slogan.'`.
- `docs/content/changelog/index.mdx`: a new card `vX.Y.Z · LATEST` on top
  with the slogan as its heading and two short paragraphs; the previous card
  becomes `· STABLE`.
- `docs/content/index.mdx`: `Documentation for Sushi vX.Y.Z.` in the
  description and the release pill's link `/changelog/vX.Y.Z/` (its label
  reads `release.mjs`).
- `README.md`: the archive name and the release link in Install, and
  `vX.Y.Z composes one prompt at a time` in the scope paragraph.
- `docs/README.md`: `An English site for Sushi vX.Y.Z`, the content table (the
  new note becomes *The latest release notes*, the previous one gets a row of
  its own) and `not notarized in vX.Y.Z` while builds are not notarized.
- `docs/specs/`: the status line of each specification whose rules changed
  in this release, and its row in `docs/specs/README.md`, name `vX.Y.Z`;
  so does *These are deliberate limits of …* in the specifications that have it.
- The social preview `docs/public/og.png` has no version label and stays as
  it is.

```sh
grep -rn 'X\.Y\.W' README.md docs --exclude-dir=node_modules --exclude-dir=dist --exclude-dir=out --exclude=package-lock.json  # only old notes, cards and "since" facts may remain
node .github/scripts/release.mjs version                                         # X.Y.Z, or the files disagree
node .github/scripts/release.mjs render vX.Y.Z --site-url https://sushi.octolab.org/ --out "$(mktemp -d)/notes.md"
(cd docs && npm ci && TARGET=static SITE_URL=https://sushi.octolab.org/ npm run build)
```

### 2. Tag annotation

Follow the previous tag, `git tag -l --format='%(contents)' vX.Y.W`:

```text
vX.Y.Z — Slogan.

One or two sentences on what the release does, wrapped
at 72 columns.

- lowercase imperative bullets without trailing periods

Release notes: docs/content/changelog/vX.Y.Z.md
```

Same scope as the note. Write it to `.agents/release/vX.Y.Z/annotation.txt`:
`.agents/` is not tracked, so it never reaches a commit.

### 3. Tag, check, push

The maintainer runs one line, which the agent hands over with the release
commit:

```sh
git tag -s vX.Y.Z -F .agents/release/vX.Y.Z/annotation.txt && git tag -v vX.Y.Z && make release-check TAG=vX.Y.Z && git push --atomic origin main vX.Y.Z
```

Run it on `main` with the release commit checked out: `make release-check`
checks the tag against the branch you are about to push, as the `pre-push`
hook does: the tag pattern, the committed note and the version in every
version file.

`git tag -v` must report a good signature from a key GitHub knows for your
email: `cd` checks that GitHub verifies the tag before anything is published.

If the push lock is set (`remote.origin.pushurl` is `no_push`), lift it for
this push only and set it again afterwards.

Never push the tag separately. A tag pushed by mistake can be deleted only
before the GitHub release exists; after that, ship the next patch.

### 4. After the push

The agent runs this section by itself once the push is done: the push is the
owner's request to upgrade this Mac. It reports what it saw and hands the
owner the checks that need his hands.

```sh
gh run watch --exit-status "$(gh run list -w cd.yml -c "$(git rev-parse 'vX.Y.Z^{commit}')" -L 1 --json databaseId -q '.[0].databaseId')"
gh release view vX.Y.Z --json name,isPrerelease,isDraft,assets -q '.name, .isPrerelease, .isDraft, .assets[].name'
gh api repos/octolab/homebrew-tap/commits/main -q '.commit.verification.verified, .commit.message'
gh api repos/octolab/homebrew-tap/contents/Casks/sushi.rb -H 'Accept: application/vnd.github.raw' | grep -E '^\s+(version|sha256) '
```

- `cd` is green; for a prerelease, its tap job is skipped. If `gh run watch`
  says the run is not found, `cd` hasn't started yet: run the line again.
- The release has the note's title and body, `sushi_X.Y.Z_darwin-arm64.zip`
  and `checksums.txt`, and is not a draft.
- A stable release: the tap commit `Brew cask update for sushi version vX.Y.Z`
  is verified, signed as the App, and the cask's `sha256` is the one in
  `checksums.txt`.
- A prerelease: `isPrerelease` is `true`,
  `gh release view --json tagName -q .tagName` still names the previous stable
  release, and the cask has the recorded `sha`.
- The site shows the new changelog page once `cd.docs` finishes for the
  release commit.

Then upgrade this Mac through the cask. The first time, the hand-built copy in
`~/Applications` gives way to the cask's copy in `/Applications`: quit it and
move it to `.agents/release/vX.Y.Z/` as a backup, so only one app carries the
identifier.

```sh
brew update
brew upgrade --cask octolab/tap/sushi || brew install --cask octolab/tap/sushi
defaults read /Applications/Sushi.app/Contents/Info.plist CFBundleShortVersionString   # X.Y.Z
/Applications/Sushi.app/Contents/MacOS/sushi version                                   # the tag's commit, not dirty, signing as doctor named
xattr -p com.apple.quarantine /Applications/Sushi.app 2>&1 | grep -q 'No such xattr' && echo 'not quarantined'
codesign --verify --deep --strict /Applications/Sushi.app && echo 'signature intact'
pgrep -lf /Applications/Sushi.app/Contents/MacOS/sushi                               # running again after the upgrade
```

`brew upgrade` quits the running app (`uninstall quit:`) and opens it again;
after a first `brew install`, start it with `open -g -a Sushi --args --hidden`,
which keeps the panel closed. The owner then checks in the running app: the
menu bar icon is there, Caps Lock shows the panel, ⌘K edits a short phrase with
Ollama running, ⌘↵ pastes the result into the previous app, and the library
(⌘L) still lists his prompts. What he has not checked yet goes to
[.github/self-control.md](.github/self-control.md).

### When `cd` fails

- **Before the GitHub release is published** (the tag checks, the tests, the
  build or the packaging; `gh release view vX.Y.Z` finds no release or a
  draft): nothing is public. Delete the tag with
  `git push --delete origin vX.Y.Z && git tag -d vX.Y.Z`, fix the cause on
  `main` or in your signing setup, and go back to step 3. A draft left behind
  is replaced by the next run.
- **Only the tap job failed**: the release is out and stays. Fix the cause, for
  example the App's installation on the tap, and run the failed job again:
  `gh run rerun <run-id> --failed`. It takes the checksum from the published
  release; a cask already in the tap with the same text is left alone, an
  older version is updated and a newer one is never overwritten.
- **A prerelease reached a stable channel** (*Latest* or the tap changed):
  restore the previous stable release as *Latest* and the cask, then file an
  issue before the next candidate.
- **Anything else after the release is published**: it is frozen; ship the fix
  in the next patch.

### 5. Announcement

Add a row for "Latest contributions" in the
[kamilsk/kamilsk](https://github.com/kamilsk/kamilsk) profile README, in its
local checkout, stage it and hand over the commit command with a message
that tells the release:

```text
chore: add sushi vX.Y.Z to contribution log

Announce vX.Y.Z, "Slogan.": what the user gets from the release, in one
or two sentences of the note's scope, wrapped at 72 columns.

Other changes of the table, if any, such as a row grouped under its date.

Release notes: https://github.com/octopot/sushi/releases/tag/vX.Y.Z
```

For example, the row, with the date, emoji and phrase to be chosen at
release time:

```md
| 2026-11-20   | 🍣 [sushi][]                 | [v0.1.0][os010]                   | A prompt composer one keystroke away      |

[os010]:  https://github.com/octopot/sushi/releases/tag/v0.1.0
```

Newest first, one row per release day; a prerelease gets no row. Another
project released the same day keeps its row under the date's first one, with
`↳` in place of the date. The
reference label is `o` + project initials + version digits. Notes is a short
phrase, no longer than the existing ones, saying what the user gets. Follow
the emoji and the column widths of the existing rows.

### 6. Self-control and cleanup

[.github/self-control.md](.github/self-control.md) holds the checks that
outlive a session: each item says when to look, what proves it and what to do
if it fails. The agent adds the checks a release leaves open, removes an item
once it is proven or filed as an issue, and keeps the follow-ups that still
need one. The file is public: no private paths, notes, secrets or names of
agent sessions.

The drafts of a release live in `.agents/release/vX.Y.Z/` (plan, note,
annotation, the backup of the hand-built app). After the checks of step 4 the
agent removes them, `artifacts/`, its scratch builds and test folders, and any
backup the owner has confirmed.

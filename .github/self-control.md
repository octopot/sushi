# Self-control

Open checks that outlive a working session: things to look at later, decisions
that are waiting, and follow-ups that still need an issue. Each item says when
to look, what proves it and what to do if it fails. An item is removed once it
is proven or moved into an issue; a release adds the checks it leaves open
([AGENTS.md](../AGENTS.md#6-self-control-and-cleanup)).

## Watch

### After v0.3.1

On 2026-11-24 `cd` published v0.3.1; the tap commit `Brew cask update for
sushi version v0.3.1` is verified as the Releaser App and the cask's `sha256`
matches `checksums.txt`. This Mac upgraded through the cask from a running
Sushi: 0.3.1 of the tag's commit, not quarantined, the signature intact, the
settings files unchanged. Two things the release was to prove hold: the build
date is the time the tag was made (`2026-11-24T15:29:56Z`, #12 closed), and
after Homebrew opened Sushi again no window of it was on screen.

The owner ran the scenarios by hand on the code of this release; the rows are
in [docs/specs/runs.md](../docs/specs/runs.md). PR-10 to PR-17, PR-19, PR-20
and PR-22 to PR-25 passed; #13, #14 and #15 are closed.

- [ ] **PR-9 on the Mac where the panel hid** (#11): the Summary of Writing
  Tools over the panel, with Caps Lock on, on v0.3.1 from the cask. PR-10
  passes here with a test sheet. #11 closes on PR-9; if the panel still
  hides, the diagnostic log says which window took the keyboard.
- [ ] **What the run changed, in the installed app**: PR-28 (**Cancel** while
  the browser waits, #7), the line under the key field of PR-22, and PR-21
  with a dead proxy (#7). The tests cover each; nobody has seen them in the
  app.
- [ ] **Not run yet**: PR-26 (**Choose folder…** as a sheet, the path that
  wraps after a slash) and PR-27 (VoiceOver), which #17 waits for.
- [ ] **The first hosted edit after the upgrade** must not ask for the
  keychain password (#7): `security` read the key without a prompt after the
  upgrades to v0.3.0 and v0.3.1, and Sushi reads it through the same tool; no
  edit was run right after either.
- [ ] **The report in its own window, by its steps**: PR-24. The owner saw
  the window open, stay among other apps and show in Mission Control. ⌘S,
  and the window closing after **Copy** and **Save…** with the report kept,
  came after that look: the tests and `tests/stage/report.sh` cover them,
  nobody has pressed them in the app.
- [ ] **Whether the settings window and the report helped**, on 2026-12-24:
  ask the people who use Sushi whether they changed a setting or connected a
  provider without help, and read the reports that came through **Report a
  problem…**; each should be enough to start on without terminal output. No
  reports means no data, not success.
- [ ] **Scenarios an agent can run** (#18): every scenario in
  `docs/specs/*.feature` is tagged `@hands`. Each one the app lets an agent
  drive moves to `@agent`, and the checklist of a release shrinks by it.

### After v0.2.1

On 2026-11-19 `cd` published v0.2.1; the tap commit `Brew cask update for
sushi version v0.2.1` is verified as the Releaser App and the cask's `sha256`
matches `checksums.txt`. This Mac upgraded through the cask: 0.2.1, not
quarantined, the signature intact. On 2026-11-23 the owner's check in the
installed app passed, and the reporter confirmed the full-screen, click-away
and Ollama-window fixes on their Mac; #3, #4, #5 and #6 are closed.

- [ ] **On a second display**: run PR-7 of the
  [scenarios](../docs/specs/panel.md#regression-scenarios) and add a row
  to [the runs](../docs/specs/runs.md). Not run: this Mac has one display. The Stage Manager half of
  PR-7 passed on 2026-11-23.

### After v0.2.0

v0.2.0 renames Susi to Sushi and moves the panel to Caps Lock. Before the tag
the upgrade was rehearsed on Homebrew 7.0.15 with throwaway tokens and bundle
identifiers: a trusted tap migrates on `brew update`; a tap trusted cask by
cask needs `brew upgrade --cask octolab/tap/sushi` by its full name; install
steps cannot launch the app from Homebrew's sandbox; the first launch moved the
settings, the library and the draft; the Caps Lock mapping was set and removed
on this Mac.

On 2026-11-19 `cd` published v0.2.0; the tap commit through
`createCommitOnBranch` added `Casks/sushi.rb`, deleted `Casks/susi.rb` and
added `cask_renames.json`, verified as the Releaser App. Both other users
confirmed that the panel opens on Caps Lock with their old prompt. This Mac
upgraded by the release note: `brew update` migrated the cask, the upgrade replaced
`Susi.app`, Homebrew's reopen of `me.octopot.susi` failed as expected, and
`open -a Sushi` brought over the draft byte for byte and the settings
unchanged. The `susi` record left in the Caskroom (a symlink here, an empty
receipt when only the cask was trusted) is removed with `rm -rf` without
touching Sushi; the note says so.

- [ ] **An external keyboard** connected while Sushi runs gets the Caps Lock
  mapping. Not tried: this Mac had only the built-in keyboard. If Caps Lock
  does not show the panel on a keyboard connected later, the IOKit
  notification in `macos.m` is the place to look.
- [ ] **After Sushi crashes or is killed**, Caps Lock stays mapped to F18
  until the next launch, which takes the mapping over: `is_ours` accepts
  Sushi's own entry. Not tried live. If the next launch falls back to
  ⌃⇧Space with "Another app already remaps Caps Lock", the check in
  `sushi_caps_take` is the place to look.
- [ ] **The criteria of #2 against evidence.** #2 closed with none of its
  nine criteria ticked, so `roadmap` warns `issue-criteria-open` on M1.
  Tick a criterion only with its evidence named in a comment on #2: a run in
  [the runs](../docs/specs/runs.md), a test such as `a_held_key_toggles_once`
  in `hotkey.rs`, or the release that shipped it; the menu switch held in
  v0.2.0 and moved to Settings ▸ Keyboard in v0.3.0. The two checks above
  stay open until they are run.

### After v0.1.1

v0.1.0 and v0.1.1 were released on 2026-11-18: `cd` published both releases,
the tap commits are verified, the cask installs without the quarantine
attribute, and `brew upgrade` from 0.1.0 to 0.1.1 quit Susi, replaced it and
opened it again with the signature intact.

- [ ] **On a Mac without Ollama**: v0.1.1 was verified by tests with replaced
  search locations only. On a clean Mac an edit must answer at once with
  "Ollama is not installed on this Mac. Download Ollama", the link must open
  the download page, and ⌘K must show the same note. With only the
  command-line tool, the first edit must start `ollama serve`, and the server
  must outlive Susi. If any of these fails, fix it in the next patch.
- [ ] **After a `brew upgrade` of Sushi**: Homebrew opens the app again with
  `open -b`, an ordinary start, and until v0.3.0 the panel showed after every
  upgrade. Fixed on main: a start shows the panel only on the first run on a
  Mac (PN-11). Proven when the upgrade to the next release leaves the panel
  closed and Caps Lock shows it.
- [ ] **On every upgrade until Developer ID**: Homebrew warns that "sushi's
  signer changed so macOS may prompt at next launch": every ad-hoc build has a
  new signature. After 0.1.0 → 0.1.1 on this Mac Susi was running again
  right away; whether macOS showed a prompt was not observed.

### Homebrew and Gatekeeper

- [ ] **On every Homebrew minor release**: the cask still installs with the
  quarantine attribute removed. Homebrew 7 removed `--no-quarantine`,
  deprecates Ruby flight blocks in favour of `*_flight_steps` ("available
  temporarily for third-party tap compatibility") and disables official casks
  that fail Gatekeeper. A tap cask is not audited for that today; if Homebrew
  starts refusing quarantine removal in tap casks, Developer ID signing and
  notarization become the only way to keep `brew install` working. Last
  checked on 2026-11-23: Homebrew 7.0.15, no new minor release.

### Dismissed dependency alerts

Dismissed on 2026-11-19 with the reasons on each alert; none reaches the app.

- [ ] **On the first Nextra release after 4.6.1** (shuding/nextra#4990): move
  the `nextra-theme-docs` override in `docs/package.json` to zod 4.6.6 or
  later, or drop it, and drop the katex and minimatch overrides its own
  ranges cover. Proven when `npm audit` in `docs/` is clean and the site
  builds.

Overrides in `docs/package.json`:

| Package | Override | Why |
| --- | --- | --- |
| katex | `^0.18.2` | advisories below 0.18.2; Nextra and mermaid ask for 0.16 |
| minimatch | `^11.0.1` | advisories below 11.0.1; Nextra → ts-morph asks for 10 |
| zod | `4.1.12` under `nextra-theme-docs` | **kept vulnerable on purpose**: newer zod breaks Nextra 4.6.1 (shuding/nextra#5036). It validates the repository's own config at build time only; the alert (GHSA-mrhx-c7xc-m3w5) is dismissed as a tolerable risk |
| @xmldom/xmldom | `^0.9.12` under `speech-rule-engine@4.1.4` | advisories of the version speech-rule-engine asks for |

- [ ] **Tauri on gtk 0.19 or later, or a Linux build of Sushi**: glib 0.18
  (GHSA-wrw7-89jp-8q8g) comes only through gtk for Linux, and
  `cargo tree -i glib --target aarch64-apple-darwin` is empty. When either
  changes, update Tauri so that glib is 0.20 or later. On 2026-11-23 (Tauri
  2.12.6) the macOS tree has no glib and no alert is open.

## Decisions waiting

- [ ] **Developer ID.** Join the Apple Developer Program, create a Developer ID
  Application certificate and an App Store Connect API key, and set the
  `APPLE_*` secrets ([workflows README](workflows/README.md#common-ground)).
  `cd` then signs, notarizes and staples, and the cask drops the quarantine
  step by itself. Proven when a tag's run passes `stapler validate` and
  `spctl --assess`, and the tap's cask has no `preflight_steps`.
- [ ] **The minimum macOS.** `minimumSystemVersion` and the cask say macOS 26,
  the only version Sushi has run on. The code has fallbacks for older systems
  (the untinted Visual Effect window without `NSGlassEffectView`, focus
  hand-off without macOS 14 APIs), and the web bundle targets Safari 16.4,
  so macOS 13.3 is the floor the code itself sets. Lower it only after
  running the app on macOS 13, 14 and 15.

## Follow-ups to file

- [ ] The Tauri updater plugin as an in-app update path next to
  `brew upgrade`: it needs its own signing key pair (`TAURI_SIGNING_PRIVATE_KEY`)
  and an update manifest published with each release. File it when the owner
  wants updates outside Homebrew.

## Checks by occasion

Not open work: what to check each time the occasion comes.

### After Dependabot fails or a security alert opens

A security update of a transitive dependency of `docs/` fails with
`security_update_not_possible` when its parent pins an older range.

- [ ] **Lift it with `overrides`** in `docs/package.json`, then `npm install`
  and `npm audit` in `docs/`, and build the site. Proven when `npm ls <name>`
  shows the patched version and the site builds; add a row to the table of
  overrides above.
- [ ] **When an override cannot be lifted** (the site breaks), dismiss the
  alert as a tolerable risk with the reason and the upstream issue, and say
  so in the table.

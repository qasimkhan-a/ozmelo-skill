---
name: ozmelo
description: >-
  Create and edit mobile store screenshots with Ozmelo from uploaded images
  or Android app captures. Use for Ozmelo Studio projects, screenshot layouts,
  captions, fonts, phone frames, and exports, or the configured flow-based CLI
  screenshot and preview-video pipeline.
---

# Ozmelo

Use the user's existing Ozmelo project and requested inputs. Prefer the Studio
workflow for images and physical Android phones. Use the older flow-based CLI
only for an existing, compatible capture setup or an explicitly requested one.
Do not add video generation to a screenshots-only request.

## You run Ozmelo; the user never types commands

People use Ozmelo only by asking you. Run every `ozmelo` command yourself and
never ask the user to type one. Report results in plain words: what you made,
where it is, and the Studio link. The user's part is browser pages (sign-in,
upgrade, Studio) and physical steps on their phone.

## Sign in first: Ozmelo needs Pro

Every command except `help`, `version`, `login`, `logout`, `whoami` and `doctor`
needs a signed-in Ozmelo Pro account, including `studio`, `capture`, `frame`,
`verify`, `manifest` and `push`. Check with `ozmelo whoami` before starting work.
If the computer is not signed in or the account is Free, follow
[Sign-in and plans](#hand-the-project-to-cloud-studio) below, then continue.

## Choose the runtime and preserve the project

- Run Ozmelo with `npx -y ozmelo@latest <command>`; it needs Node >=20.12.0 and
  nothing else installed first. The first run downloads the package, so allow a
  minute. Where this skill says `ozmelo <command>`, run it that way. If `ozmelo`
  is already on the PATH, `ozmelo <command>` is the same thing.
- Only when working inside Ozmelo's own source checkout, run
  `bun src/cli.ts <command>` from that checkout instead.
- Check `OZMELO_CONFIG`, the project's `ozmelo.config.ts`, and any adjacent
  `ozmelo.design.json` before making edits. The sidecar overrides the config;
  preserve existing captions, ordering, crops, and styling when editing it.
- Honor the requested store and device. Ask only if a missing choice blocks
  the work. A phone frame is a rendering choice, not a capture device.
- Do not launch an emulator or simulator automatically. Use uploaded images
  or an already connected device unless the user requests virtual-device capture.
  Respect any explicit no-emulator constraint throughout the task.

## Start Studio

```bash
OZMELO_CONFIG=/absolute/path/ozmelo.config.ts npx -y ozmelo@latest studio --no-open
```

Leave `OZMELO_CONFIG` out when there is no config yet: Studio then opens a personal
workspace in `~/.ozmelo/studio/`. It keeps running, so start it in the background,
then open `http://localhost:4321/studio`. It does not capture an app. Uploads are in
Studio's + dialog at the top right; inside a project, Projects and dark mode are in
the menu next to it.

Read [Studio workflows](references/studio.md) for imports, capture, editing,
AI captions, project storage, and exports.

## Pick the input workflow

### Screenshots supplied by the user

Use the + button to upload or paste PNG, JPEG, or WebP files. No APK, Android
SDK, emulator, or phone is needed. Add to the current project or create one as
requested. Then edit and export in Studio. Do not run CLI `capture` or `all`
for an image-only project.

### Android APK with a connected phone

Use the Studio APK workflow. Check `adb devices -l`; an authorized device has
state `device`. The user enables Developer options and USB debugging, connects
a data cable, unlocks the phone, and accepts the computer authorization prompt.
If selection is ambiguous, set `OZMELO_ANDROID_SERIAL` to the intended serial
before starting/restarting the Studio server. Never silently switch devices.

Studio reuses an installed app with the same package name without reinstalling
or uninstalling it. Otherwise it installs the APK temporarily and cleans that
installation up afterward. Do not use the legacy CLI capture path as a substitute
on a personal phone: it reinstalls apps and can clear their data.

Exploration discovers accessible controls and navigation routes before replaying
screens for capture, then keeps the best eight; the rest are listed under the
project with **Add to project**. It is bounded, not guaranteed whole-app coverage.
For screens behind a login, the user can enter a test account in the upload
card's optional **Sign in to the app** fields; Studio types it on the phone and
does not save it. Never ask for, choose, or type those details yourself. Codes,
CAPTCHAs, Google/Apple sign-in, unlabeled controls, custom canvases, or
permissions can still need manual help.
For missed screens, let the user navigate on the phone and use **Capture current
phone screen** in the project's uploads dialog, or import additional images.
Do not bypass login or complete purchases/account-changing actions for captures.

### Existing argent flow pipeline

Read [Config reference](references/config.md) and [Flow reference](references/flows.md).
The legacy CLI has different device setup and app-reset behavior from Studio.
Inspect the configured device backend before running capture; use it only on a
disposable test installation with user-authorized device setup. Never assume
`OZMELO_ANDROID_SERIAL` makes the legacy pipeline safe for a physical phone.

Prefix commands with the actual config path:

```bash
OZMELO_CONFIG=/absolute/path/ozmelo.config.ts npx -y ozmelo@latest doctor
OZMELO_CONFIG=/absolute/path/ozmelo.config.ts npx -y ozmelo@latest frame
OZMELO_CONFIG=/absolute/path/ozmelo.config.ts npx -y ozmelo@latest manifest
```

`frame` requires existing raw captures. `capture` replays flows and resets the
app; `all` includes capture. Use them only when fresh capture is required and
its reset behavior is acceptable. Use `preview` only for requested videos with
recorded clips and ffmpeg installed. `verify` checks the generated assets.
When `capture` or `all` finishes, it sends the captures to the user's own private
cloud Studio account and opens the editor (see below); pass `--no-push` when the
user wants to keep them on the computer. Do not commit or publish results unless
requested.

## Follow-up changes

Use the smallest relevant stage. Design-only edits reuse raw captures; they do
not require a connected phone or another exploration run. Studio autosaves to
`ozmelo.design.json` next to the active project's config. Editing only the config
can appear ineffective when a saved override exists. Merge the intended fields
into the sidecar or deliberately update the matching override; do not erase it.

For agent-driven changes, read [Studio workflows](references/studio.md) for the
saved design field names. Regenerate with `frame`/`manifest` when working through
the CLI, or use Studio's export workflow for its selected output sizes. Reload
the editor to inspect external file changes. Report where the output is saved
and what was actually verified; do not claim a device capture or AI call was
successful merely because the UI is configured.

## Hand the project to cloud Studio

`capture` and `all` end by sending the captured screens and the current design
(captions, order, layout, background, frame) to the user's cloud Studio account
and opening the editor in the browser; `--no-open` prints the link instead. If
that step reports it could not send them, the captures are still saved locally:
fix the cause below, then run `ozmelo push`, which does the same for existing
captures (for example after design work). Each push creates a new Studio project.
Do not tell the user the project is in Studio until a command has printed the
link; then show that link verbatim.

```bash
OZMELO_CONFIG=/absolute/path/ozmelo.config.ts npx -y ozmelo@latest push --name "App name"
```

Sign-in and plans are the user's, never the agent's:

- "Not signed in" → run `ozmelo login` (add `--no-open` in a shell that cannot
  open a browser), show the user the printed `https://…/cli-auth?…` link, and
  wait for them to finish in the browser. Never ask for or type a password;
  when the page shows a code, the user pastes it into the waiting sign-in command.
- A Free account → the sign-in is declined, the browser opens the pricing page,
  and the command stops with the upgrade link (any later command gives a 402
  with the same link). Show the user the link and stop. Offer to sign in again
  after they upgrade; do not retry, work around it, or change accounts.
- `ozmelo whoami` shows the signed-in account and plan; `ozmelo logout` signs
  this computer out without touching the browser session.

The same rules apply when any other command stops with "Sign in first" or a 402.

## Coding-agent and remote environments

This skill is an instruction package for agents with filesystem and terminal
access, including Claude Code, Codex, and Cursor. It is not an MCP server or a
hosted API. Use the platform's available skill-loading mechanism, or read this
file explicitly; do not assume another agent's installation commands apply.
A cloud agent cannot access the user's USB phone without a local worker/bridge.
Use supplied images or a user-run local Studio instance in that situation.

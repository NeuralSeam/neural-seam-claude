# Changelog

Notable changes to the Neural Seam plugin for Claude Code. Format based on
[Keep a Changelog](https://keepachangelog.com/); independent SemVer.

Entries are newest first and record what you can notice when you install or update: new behaviour,
fixes, security changes, compatibility changes, and anything you have to do by hand.

## [0.7.0] - 2026-12-08

### Changed

- **Opening a session sets up the project's harness for Claude Code.** The `SessionStart` hook now
  runs `neural-seam hook session-start --host claude`. In a directory bound to a Neural Seam
  project, the runtime writes the Claude Code files of the project's harness when they are missing
  or out of date, and a project that is already set up opens without writing anything. In a
  directory with existing code and no project, the session explains that `neural-seam import` would
  create the project and asks you before anything runs. In an empty directory it shows where to
  create the project. Any failure leaves the session opening as before, with the status line.
  This needs a `neural-seam` runtime that knows `--host`; an older runtime ignores the flag and
  shows the status line as before.

## [0.6.1] - 2026-10-20

### Changed

- **Binding a project happens in the terminal.** `/neural-seam:ns-connect` and `/neural-seam:ns-start` present the link
  that `check_setup` returns, which opens the Neural Seam web app, where you find the project
  identifier. Nothing is bound from the browser: the command then runs `neural-seam connect <projectId>`,
  which fetches the signed manifest, verifies it and binds the current directory.
- **`/neural-seam:ns-create` says how a new project reaches this directory.** Creating it in the web app binds
  nothing here; the web app shows the `neural-seam connect <projectId>` command to run in this
  directory.
- **`/neural-seam:ns-open` shows the dashboard of the Neural Seam web app.** The command no longer describes a
  dashboard served locally or a tray app.

## [0.6.0] - 2026-10-01

### Added

- **`/neural-seam:ns-generate` can regenerate a backlog.** When a previous generation left cards tagged
  `generated` that are still in `BACKLOG`, the command lists them (title, id, board, status) and asks
  whether to keep them or regenerate. Regenerating deletes exactly those cards, after a dry run and
  your explicit confirmation, and then generates a new batch. Cards you created by hand, or already
  picked up, are never touched. This needs a `neural-seam` runtime that provides the
  `delete_activities` tool; on an older runtime the command says so and generates as before.
- **Regenerating a backlog that has EPICs asks before deleting their sub-activities.** The dry run
  refuses an EPIC with sub-activities unless `cascade` is set, so the command now shows those
  EPICs and their children and repeats the dry run with `cascade: true` only if you agree.

### Changed

- **`/neural-seam:ns-generate` no longer creates the cards one by one after saving.** The runtime's
  `save_insumos` now creates the backlog cards itself, in one batch, so the command stopped telling the
  model to create each one again with `create_activity`.
- **The copyright notice names the holder.** `LICENSE` now reads "Copyright (c) 2026 Caio de Souza e
  Silva" instead of the brand, and the new `NOTICE` records that Neural Seam is registered with the
  Brazilian INPI under no. BR512026005698-5. The licence is still MIT and nothing you install changes.

## [0.5.4] - 2026-09-29

`/neural-seam:ns-start` now binds the project instead of pointing at a command it could not run, and
a fourth hook hands your project's Design System to the agent.

### Added

- **Design System hook.** On the first write to a frontend file in a session, the plugin runs
  `neural-seam hook design-context`, which reads your project's Design System from Neural Seam and
  passes it to the agent as context. Once per session, time-bounded, and it never declines a tool
  call: when no design is set, or the request fails, it does nothing. It needs a `neural-seam` runtime
  that knows this hook; an older one exits without effect. See
  [SECURITY.md](./SECURITY.md#what-the-hooks-do).

### Fixed

- **Hook timeouts are now in seconds.** Claude Code reads a hook's `timeout` in seconds, but the
  `Stop` hook declared `5000`, so it was allowed about 83 minutes instead of 5 seconds. The `Stop`
  and Design System hooks now declare `5`. Update the `neural-seam` runtime too, so a project
  connected without the plugin gets the same limit.
- **`ns-start` binds an unbound directory itself.** It used to name `/neural-seam:ns-connect` and
  stop, but that command can only be run by the developer, so the start flow never got the directory
  bound. It now takes the guided path the runtime returns, or runs `neural-seam connect <projectId>`
  after you confirm, and checks the state again before moving on.

## [0.5.3] - 2026-09-08

Documentation only. No change to the commands, the MCP registration or the hooks.

### Changed

- **The runtime's own documentation is now linked directly**, rather than described here. Privacy,
  security, support, the user manual and the licence for the `neural-seam` runtime live with the
  runtime: [privacy](https://github.com/NeuralSeam/neural-seam-releases/blob/main/PRIVACY.md), [security](https://github.com/NeuralSeam/neural-seam-releases/blob/main/SECURITY.md), [support](https://github.com/NeuralSeam/neural-seam-releases/blob/main/SUPPORT.md),
  [user manual](https://github.com/NeuralSeam/neural-seam-releases/blob/main/USER-MANUAL.md), [licence](https://github.com/NeuralSeam/neural-seam-releases/blob/main/LICENSE.md).
- **[COMPATIBILITY.md](./COMPATIBILITY.md) now records a published runtime.** Plugin 0.5.3 was tested
  against Claude Code 2.1.263 and `neural-seam` 0.16.1 on Windows 11, using the published binary
  checked against the release's own checksums. The previous warning about testing against a
  development build is gone because it no longer applies.

- **The documentation now states plainly that the `neural-seam` runtime is a separate commercial
  product**, distributed as signed binaries from its own repository, and that the MIT licence here
  covers the Claude Code integration in this repository and nothing else.
- **[PRIVACY.md](./PRIVACY.md) no longer restates the runtime's data handling.** It says what the
  plugin does, which is collect nothing and store nothing, and points at the runtime's own
  documentation for how the runtime processes, stores and deletes data.
- The README is shorter and organised around using the plugin. Detail about how the plugin and the
  runtime divide the work between them has been removed; it belongs in the runtime's documentation,
  not in an integration's README.
- [COMPATIBILITY.md](./COMPATIBILITY.md) keeps the tested matrix and the two Claude Code behaviours
  that affect you, without the history of how they were found.

### Fixed

- **The release verification instructions were incomplete in a way that mattered.**
  [SECURITY.md](./SECURITY.md#release-signing) told you to run `git verify-tag` and treated the
  allowed-signers file as an optional extra for naming the signer. Without that file the command
  prints `Good "git" signature` for a signature made by **any** key and exits non-zero, which reads
  like success. Setting up allowed-signers is now the first step, and the expected output is stated.
- The signing identity published for verification is now `release@neuralseam.cloud` rather than a
  personal address. **The key itself has not changed**, and tags signed before this release continue
  to verify with it.

## [0.5.2] - 2026-09-07

### Security

- **Commands that change something are no longer invoked for you.** `ns-clone`, `ns-connect`,
  `ns-doctor`, `ns-exec`, `ns-generate` and `ns-start` now declare `disable-model-invocation: true`,
  so they run when you type them rather than because a model judged one relevant. That covers every
  command that writes a binding, fetches code, repairs your environment, generates a backlog or
  starts implementation work.

  The five read-only commands are unchanged and stay available to the model. Nothing you could do
  before, you cannot do now.

### Fixed

- **The install and reload instructions were wrong.** They said a plugin only takes effect in the
  next session and that you must restart Claude Code. Current versions can activate a plugin during
  the install, and `/reload-plugins` applies a change to the session you are in. Restarting is now
  described as the fallback.
- **Compatibility no longer claims more than was tested.** The previous release said the plugin
  worked with any published release of the runtime, which had not been verified.
- The per-path conventions advisory was described as something the host could not support. It is
  simply not part of this plugin, and is handled by the runtime.

### Added

- [COMPATIBILITY.md](./COMPATIBILITY.md), listing the versions this has been run against.
- A CodeQL workflow, and mutation tests for the repository's own checks.

### Changed

- [README.pt-BR.md](./README.pt-BR.md) rewritten in proper Brazilian Portuguese, with the accents it
  was missing. It now covers installing, checking, updating and removing the plugin without needing
  the English text.

## [0.5.1] - 2026-09-07

### Fixed

- **0.5.0 installed and then failed to load. Update to this version.** `/plugin` reported
  `failed to load`, with no commands and no MCP server. The cause, and the check that now prevents
  it, are in
  [COMPATIBILITY.md](./COMPATIBILITY.md#the-hooks-file-must-not-be-declared-in-the-manifest).

  The hooks themselves never changed and still load, from the same file, at the same events.

## [0.5.0] - 2026-09-06

The repository is now written for someone outside the team, and the commands stopped keeping their
own copy of the product's flow.

### Changed

- **All 11 commands rewritten in English, as thin wrappers over the runtime.** Each one presents the
  state and message the runtime returns, instead of deciding from a table kept in the command file.
  A state the file has never seen is handled like any other, so the plugin no longer has to be
  released for the runtime to teach you a new step.
- **Documentation is now in English**, with [README.pt-BR.md](./README.pt-BR.md) as a short
  Portuguese guide.

### Fixed

- **No hardcoded addresses.** Three commands printed an example dashboard URL with a fixed port. The
  runtime picks its port at startup, so anyone who trusted the example opened a page that was not
  there. The commands now show only the URL the runtime returned.
- **No card lookup by literal title.** A card is addressed by the identifier the runtime returns; a
  title can be rewritten at any time, and the lookup silently stopped matching when it was.

### Added

- Security, privacy, support, contributing and trademark policies, issue and pull request templates,
  and a CI check that runs on every pull request.

## [0.4.0] - 2026-09-02

Closes the first-run hole where a developer bound a project in the wrong folder.

### Added

- `ns-start` handles the case where the project exists in Neural Seam but this folder is not its
  repository: it offers the clone first.
- After a clone the code lands in a subdirectory, and the session has to be reopened **inside** it
  before binding. The guided command now explains that instead of letting you bind in the wrong
  place.

### Changed

- `ns-status` reports the same new state and points at the clone.

## [0.3.1] - 2026-07-24

### Changed

- README wording about how the plugin and the runtime divide the work. No behaviour change.

## [0.3.0] - 2026-07-24

### Changed

- **Breaking, for installation:** the marketplace is now called `neural-seam` (it was `neuralseam`),
  so the install reference is `/plugin install neural-seam@neural-seam`. If you added the old
  catalog, run `/plugin marketplace update`, or add the marketplace again.
- With the plugin installed, the runtime no longer writes the same setup into each project as well.
  Without the plugin it writes it as before.

## [0.2.0] - 2026-07-02

Redesign of the command surface: one guided command, one read-only compass, and individual commands.

### Added

- `ns-create`, `ns-connect`, `ns-clone`, `ns-generate`, `ns-list`, `ns-open`, `ns-exec`, `ns-help`.

### Changed

- `ns-check` renamed to `ns-status`.
- `ns-start` became a thin guided engine that advances one step and hands off, instead of doing the
  backlog generation itself.

### Removed

- `ns-sync`, which welded binding and cloning into one step. Use `ns-connect` and `ns-clone`, or let
  `ns-start` sequence them.

## [0.1.0] - 2026-07-01

First release of the Claude Code plugin.

### Added

- Plugin and marketplace manifests, the `neural-seam-runtime` MCP registration, the three lifecycle
  hooks, and the commands `ns-check`, `ns-doctor`, `ns-sync` and `ns-start`.

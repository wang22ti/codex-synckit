# Changelog

## 0.3.2-alpha - 2026-12-02

- Manage MiniMax skills through the main skills directory and preserve existing legacy skills during in-place exports.
- Verify Python executables before use in memory hooks and policy updates. Improve project and shared registry discovery on Windows.

## 0.3.1-alpha - 2026-11-15

- Disable shared global-memory Git initialization and automatic commits with a
  portable .memory-no-git marker, including namespace overrides and linked paths.
- Preserve memory capture and maintenance when older settings enable Git, and
  prevent fallback into a parent repository after the memory repository is archived.
- Create the marker during memory export and linked-memory installation or repair.
  Existing Git histories remain available for an explicitly requested external archive.


- Clear the optional nominal next-run timestamp along with the actual next-run
  timestamp when importing a newer completed automation run, while retaining
  compatibility with older scheduler schemas.

- Synchronize renamed existing conversations from the authoritative shared title
  index during Managed Pull, including Unicode and literal punctuation. Back up
  the local catalog and retain thread identity, activity timestamps, and history.

- Retain the newest five completed automation results per definition, including
  accepted results, and archive older results during Managed Pull. Preserve
  running/failed states, back up the scheduler locally, and report retention counts.
- Give the synchronized Windows entry its own `ChatGPT - CodexKit` shortcut
  name so it cannot be confused with the official direct entry.

## 0.3.0-alpha - 2026-09-21

- Synchronize custom sidebar section names, ordering, collapsed state, and
  project/task membership, with device-local native section reconciliation.
- Repair paginated task history mode, missing display names, and stale rollout
  paths in place, preserving original task IDs and existing nonempty names.
- Add 15 conservative OneDrive dependency/cache folder exclusions with additive
  registry updates, rollback backups, per-machine UAC, and a normal-user restart.
- Apply the same exclusions to workspace Pull/Push and package export; skip
  directory links and ignore old cache baselines without deleting their files.
- Add regression coverage for native sections, old-client compatibility,
  registry preservation/idempotency, and cache/link boundaries.
- Allow an explicit desktop-state source during export.

### Earlier unreleased changes

- Added an idempotent recovery helper for paginated Codex tasks that preserves
  source rollout pages, creates a legacy-compatible copy, and registers its
  title for cross-device Managed Pull.
- Prevented derived rollout filenames containing two UUIDs from being grouped
  as divergent copies of the indexed top-level task.

## 0.2.0-alpha - 2026-08-01

- Reconciled completed automation runs into each device-local scheduler during
  Managed Pull, preventing another PC from repeating a run already completed
  elsewhere while keeping all SQLite databases local to that device.
- Archived imported completed runs so cross-device history does not create a
  new unread notification, and stopped retired automation IDs from blocking
  Managed launch.
- Added fail-closed scheduler coverage and database-hash checks before Managed
  ChatGPT starts, plus regression coverage for cross-device imports,
  watermarks, repaired pending rows, and retired definitions.
- Added the local Memory Observatory dashboard with registry/sidebar/global
  coverage, bounded discovery, explicit registration and recoverable removal,
  sortable directory tables, activity details, and allowlisted on-demand text
  previews.
- Merged automation run history across machines by rollout thread ID and
  repaired missing or stale local automation rollout paths without sharing the
  device-local SQLite database.
- Added inline project-workspace conflict resolution to Managed launch:
  explicitly keep the local or OneDrive version, quarantine the replaced copy,
  and retry synchronization.
- Fixed false conflicts when a baseline-tracked project file was deleted on
  both sides.
- Reorganized the `memory-and-improvement` README around the same five-part
  structure as the main project, while moving detailed maintainer material to
  dedicated technical references.
- Made the `UserPromptSubmit` memory hook fully reminder-only, including
  user-profile prompts; recall and reflection remain main-session decisions.
- Replaced the projectless-workspace Junction with controlled Pull/Push
  synchronization so current Codex desktop builds can create projectless
  tasks while workspace files still move through OneDrive.
- Made projectless workspace paths portable inside shared desktop state and
  added conflict detection, quarantine, migration, and regression tests.

## 0.1.0-alpha - 2026-07-25

- Renamed the public project from CodexKit Sync to Codex SyncKit.
- Initial public-source packaging.
- Added a PowerShell bootstrap installer.
- Added an allowlist-based public release builder.
- Added private-data and credential release gates.
- Added Windows CI for PowerShell parsing and regression tests.
- Added manifest drift checks for core CodexKit files.
- Documented privacy, security, compatibility, and uninstall boundaries.
- Made conversation and desktop-organization synchronization part of the
  default recommended setup, with explicit opt-out switches.
- Prevented stale-file cleanup from deleting conversation or desktop-state
  data, including when a file cannot be hashed while ChatGPT is using it.
- Bundled the optional `memory-and-improvement` long-term memory subsystem in
  the public source and Release.
- Required an explicit Yes or No installation choice for the memory subsystem,
  with matching switches for unattended installation.
- Added a double-click setup entry point and simplified installation to
  download, extract, and launch.
- Made one-click setup distinguish a new Kit from an existing shared Kit,
  preventing later PCs from exporting stale local conversations, sidebar
  state, skills, or memory over OneDrive data.
- Added fail-closed checks for nonempty unrecognized destinations and
  initialize/join installer regression coverage.
- Added issue and pull-request templates with a private security-reporting
  route.
- Added full memory-subsystem CI coverage, local Markdown-link validation, and
  post-build scanning of the extracted Release archive.
- Added a tag-driven workflow that builds, verifies, and publishes GitHub
  Release assets.
- Added a versioned product marker and installer hash check before another PC
  executes an existing shared Kit installer.
- Made tag releases wait for the full reusable test workflow and forced Shell
  and AWK files to retain LF line endings across Windows checkouts.

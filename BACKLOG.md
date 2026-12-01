# Backlog

Order does not imply priority. Completed work and decisions are recorded in
[DEVELOPMENT_HISTORY.md](DEVELOPMENT_HISTORY.md).

## Active

- None currently. Native conversion covers scores, placeholders, item bookmarks
  and page bookmarks. The Open Setlist schema and the bookmark page-range
  limitation are documented in [docs/usage.md](docs/usage.md).

## Deferred

- Output control: `-o` path, stdout and dry-run. There is no current need.
- Batch conversion: directories or multiple input files. There is no current
  need.
- Promote `convert` to a public package if a second consumer appears.
- Represent native bookmark page ranges if a future Open Setlist version adds
  attributes for `First Page` and `Last Page`.
- Distribution stays as manual ZIP installs from numbered GitHub Releases.
  Dedicated installers and automatic updates are deferred.
- Signing and notarisation are deferred until distribution reaches non-technical
  users, a public release requirement appears, or Gatekeeper/SmartScreen friction
  becomes a support burden. Release checksums check integrity only.
- A download website is deferred while GitHub Releases and `INSTALL.md` are
  sufficient.

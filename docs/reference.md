# Account commands and development reference

These source-documented account workflows were not exercised against Apple during the cleanup. The [README](../README.md) starts with a verified offline codec example. Private endpoints and live account behavior require separate validation.

## Status

This is a private-endpoint client. Apple can change the web APIs without notice, so release builds are best treated as automation tooling, not a compatibility promise.

The source exposes these command groups. They were not exercised against Apple in this review:

- Reminders: sync, list, list management, add, add-batch, edit, complete, and delete.
- Notes: sync, list, folders, get, create, update, move, delete, search, and Markdown export.
- Hide My Email: list, generate, reserve, deactivate, and delete aliases.
- Search: local full-text search across Notes, Reminders, and Hide My Email VFS paths.
- Bash/VFS: `icloud bash` exposes Notes, Reminders, Hide My Email, and `/tmp` through the embedded `bashbox` shell.

## Install

From a checkout:

```bash
cargo install --path crates/icloud-cli
```

For local development:

```bash
cargo build --workspace
cargo test --workspace
```

No `.envrc` or Homebrew-specific `LIBRARY_PATH` is required. The repo selects the moving stable Rust channel and its components in `rust-toolchain.toml`.

The release workflow targets Linux and macOS. Windows builds and release artifacts are not supported.

## Quick Start

Sign in and persist a reusable session:

```bash
icloud login --username you@example.com
```

For automation, avoid putting passwords in shell history or process lists:

```bash
pass show apple-id | icloud login --username you@example.com --password-stdin
```

Common commands:

```bash
icloud whoami
icloud reminders list today
icloud reminders add --list Inbox "Pay invoice" --due tomorrow
icloud notes list --folder Notes
icloud notes get "Project plan"
icloud hme list
icloud search "invoice" --path /Reminders
icloud bash -c 'find /Notes -name "*.md" | head'
```

Use `--json` for machine-readable output and `--plain` for stable tab-separated output. Diagnostics and hints go to stderr.

## Authentication And Storage

`icloud login` stores a reusable session under the platform config directory by default. Treat session files like credentials.

Secrets backends:

- `--secrets file` stores the full session in a local JSON file. This is the default and works in headless environments.
- `--secrets keychain` stores public session metadata on disk and secrets in the OS keychain.

2FA is explicit. Interactive use prompts for a trusted-device or SMS code when Apple requires it. Automation can pass `--code` or `ICLOUD_2FA_CODE`; use `--no-input` to fail instead of blocking.

## Virtual Filesystem

`icloud bash` runs `bashbox` against this layout:

```text
/
├── Notes/<Folder>/<Title>.md
├── Reminders/<List>/<Title>.md
├── HideMyEmail/aliases.json
└── tmp/
```

`/tmp` is in-memory per shell session. Notes and Reminders files are Markdown with YAML frontmatter where needed.

### Notes Markdown Contract

Notes bodies are exchanged as Markdown. The current codec is intended to round-trip the supported Apple Notes features that map cleanly to Markdown:

- headings and the first `# Title` line
- bold, italic, bold+italic, strikethrough, underline, and links
- bullet lists and checklists
- Apple Notes tables represented as Markdown pipe tables

Attachments are read as `/Attachments/<id>.<ext>` references where metadata is available, but attachment mutation is not a v1 feature. Rich Apple Notes features without a stable Markdown representation, including collaboration metadata and password-protected notes, are outside the current release scope.

`icloud notes delete` and folder deletion follow Apple Notes semantics: notes are moved to Recently Deleted. Active CLI, VFS, search, and export surfaces hide those trashed records, but the CLI does not currently hard-purge Recently Deleted items.

## Development

Install the pre-push hook:

```bash
./scripts/install-hooks.sh
```

The hook runs:

```bash
cargo fmt --all
cargo clippy --workspace --all-targets --fix --allow-dirty --allow-staged --locked -- -D warnings
cargo test --workspace --locked
```

If formatting or clippy applies fixes, the hook stops the push so you can review and commit the generated changes. Set `ICLOUD_SKIP_PRE_PUSH=1` to bypass it intentionally.

Manual release-readiness checks:

```bash
cargo fmt --all -- --check
cargo clippy --workspace --all-targets --locked -- -D warnings
cargo test --workspace --locked
```

## Releases

Build locally from the same clean commit on Linux x86_64 (GNU) and macOS 26
(Intel and Apple Silicon). Set `tag` to the matching `vX.Y.Z` version. On each
native host, with the default Cargo target directory, run:

```sh
set -eu
make check
cargo build --release --locked --bin icloud
test "$(target/release/icloud --version)" = "icloud ${tag#v}"
host=$(rustc -vV | sed -n 's/^host: //p')
name="icloud-$tag-$host"
out=$(mktemp -d)
mkdir "$out/$name"
cp target/release/icloud README.md LICENSE "$out/$name/"
tar -czf "$out/$name.tar.gz" -C "$out" "$name"
tar -tzf "$out/$name.tar.gz"
echo "$out/$name.tar.gz"
```

No signing or notarization is configured. For an explicitly approved release
only, verify that the pushed tag points to the tested commit. Collect the
three verified archives in a fresh `dist/` and publish from the checkout with
GitHub CLI (contents: write):

```sh
gh release create "$tag" --verify-tag --generate-notes \
  "dist/icloud-$tag-x86_64-unknown-linux-gnu.tar.gz" \
  "dist/icloud-$tag-x86_64-apple-darwin.tar.gz" \
  "dist/icloud-$tag-aarch64-apple-darwin.tar.gz"
```

## Security Notes

- Do not commit Apple IDs, passwords, session files, cookies, CloudKit tokens, or keychain exports.
- This tool will not bypass Apple account security, captcha, rate limits, or abuse protections.
- Hide My Email generation can be rate-limited by the service. No fixed quota was verified for this review.

## License

MIT. See [LICENSE](../LICENSE).

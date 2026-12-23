# Data and privacy

Back to the [README](../README.md). Reporting and update channel details are in [SECURITY.md](../SECURITY.md).

## Permissions

No Accessibility, Automation, Screen Recording, or Full Disk Access is needed. Launch at login is optional. Claude quota requires reading Claude Code’s existing OAuth credential from the macOS Keychain; macOS may request access depending on that item’s access policy. TokenGauge never creates, directly renews, rotates, or exports the credential. Optional automatic reconnection briefly starts Claude Code in safe mode without a prompt so Claude Code can renew its own expired session. This requires one-time consent, can be disabled in Settings, and uses bounded retries. Missing or revoked access still requires signing in through Claude Code. During temporary failures, last-known limits remain explicitly marked as historical.

## What is read and stored

Codex metrics come from the local `codex app-server` account methods. Claude quota comes from its read-only usage endpoint, using the existing credential only in memory. This integration depends on provider behavior and is not an official provider product.

Local activity scans decode timestamps, message IDs, model identifiers, reasoning effort, skill names, turn durations, and numeric counters. Prompt and response fields are not decoded, logged, or persisted. Only normalized metrics and aggregate history are saved under `~/Library/Application Support/TokenGauge`, with user-only permissions. No usage is sent to a TokenGauge server. Provider quota requests contact the provider, and update checks contact GitHub.

## Development installs

The development installer requires an Apple Development signing identity and installs to `/Applications/TokenGauge.app`, where macOS lets menu bar managers keep its icon visible, and removes an older copy in `~/Applications`. It touches Claude Code’s configuration only when the status-line script already runs the TokenGauge capture, to keep that path current. To stage a local bundle without installing, use `make stage`.

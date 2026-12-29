# Changelog

## 0.1.1

Hermes plugin:

- Denying a suggested job on the card Hermes shows after a turn is now recorded. On Hermes Agent 1.1.1 it was not. Only the exact job the card lists is recorded; when that is unclear, nothing is.
- Denying the card for a job that can act outside your chat (`cron_create_outward`) is now recorded.
- In the CLI, TUI and Desktop, declining a job with no delivery target now holds in later sessions of the same profile. It used to end with the session.
- A long turn no longer lets the snapshot expire: finished tool calls refresh it.
- A read error no longer moves a good decline store aside as corrupt.
- A malformed record no longer switches off the check for the others.
- `/declines` gives up after 2 seconds on a held lock instead of waiting.
- Large histories are compared faster, newest first.

Claude Code port:

- Two calls checked at once on a fresh install now share one salt, so both declines hold.

Also: a Known limits section, `SECURITY.md` and CI.

## 0.1.0

First release.

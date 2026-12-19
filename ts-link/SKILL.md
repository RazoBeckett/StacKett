---
name: ts-link
description: use when the user asks for a “ts link”
---

Expose a local listening port on the tailnet only using `tailscale serve`. Never use `tailscale funnel`.

Run `tailscale serve --help` first for the current flags and subcommands. Do not guess syntax.

- Share the target port over `tailscale serve` using the same port on the `ts.net` URL as the local port, and return that URL from its status.
- If the project enforces CORS or `Host` header checks, temporarily add the `ts.net` origin or host so the link works cleanly.
- This setup is ephemeral. Always revert temporary CORS or host edits, never commit them.
- When tearing down, remove only the serve rule you added. Never run `tailscale serve reset`, since it wipes all active serve rules.

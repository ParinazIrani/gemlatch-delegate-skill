# Security policy

## Never commit secrets

This project talks to a loopback MCP gateway protected by a 43-character bearer
key. Keep the following out of issues, pull requests, logs, screenshots, and
commits:

- `secret.key` and any rotated key material
- `current-mcp-url.txt` or any full `https://<host>/mcp/<key>` URL
- cookies, Chrome profile data, Gemini conversation exports
- `.env` files, private keys, customer data, or proprietary source excerpts

The gateway's `/health` endpoint is safe to check locally; external requests to
`/health` are expected to return `403`. Do not expose the gateway control plane
on a public interface.

## Safe defaults

- Run the gateway on `127.0.0.1` only.
- Use a dedicated Chrome profile for Gemini Web automation.
- Keep shell execution, read-image, and unrestricted filesystem modes off unless
  you explicitly need them.
- Use read-only `recon` / `review` templates and the narrowest workspace path.
- Never automate clicks on Gemini Web's Allow/Deny approval cards.
- Treat model output as untrusted until verified by the host agent.

## Reporting

If you find a security issue in this skill or its documentation, please open a
private security advisory on the repository (or contact the maintainer through
their GitHub profile) rather than posting exploit details or leaked credentials
publicly. If a secret was exposed, rotate it immediately: stop the gateway,
replace the key file, restart, and re-register the Custom MCP App with the new
URL.

This repository contains documentation and an Agent Skill only. Security issues
in GemLatch itself should be reported to
[DicSeek/gemlatch](https://github.com/DicSeek/gemlatch) through its own channels.

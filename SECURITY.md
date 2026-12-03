# Security Policy

We take the security of NovusTerm seriously. Thank you for helping keep it and
its users safe.

## Reporting a vulnerability

**Do not report security vulnerabilities through public GitHub issues,
discussions, or pull requests.** A public report exposes users before a fix
exists.

Use **either** of these private channels — whichever you prefer:

1. **GitHub private vulnerability reporting** (preferred) —
   [open a private advisory](https://github.com/NovusTerm/novus-term-support/security/advisories/new).
   It is private between you and the maintainer.
2. **Email** — **security@novusterm.com**. If you want to encrypt, say so in a
   first plaintext message and we will exchange keys.
   If an email gets no acknowledgement within 72 hours, use the GitHub channel
   above: it does not depend on mail delivery.

## What to include

- The version of NovusTerm and your operating system.
- What the vulnerability is, and what an attacker could achieve with it.
- Step-by-step reproduction, a proof of concept, or a crash trace if you have one.
- Anything you think we would otherwise miss.

**Please redact secrets from anything you send.** Terminal output routinely
contains API keys and tokens.

## What happens next

| Stage | Target |
|---|---|
| We acknowledge your report | within **72 hours** |
| We confirm the issue and give you an assessment, with its severity (CVSS v3.1) | within **7 days** |
| A fixed release — **Critical** (9.0–10.0) | within **7 days** of the assessment |
| A fixed release — **High** (7.0–8.9) | within **30 days** |
| A fixed release — **Medium** (4.0–6.9) | within **90 days** |
| A fixed release — **Low** (0.1–3.9) | in the next planned release |

These are targets, not guarantees; when one will be missed, we tell you why and when instead.

We practise **coordinated disclosure**: we will agree a disclosure date with you,
credit you in the advisory and the changelog unless you ask us not to, and we
will not take legal action against good-faith research that respects these rules.

## Scope

**In scope** — the NovusTerm desktop application, its auto-updater and update
feed, its licensing/activation flow, and the signed release artifacts published
in [`novus-term-releases`](https://github.com/NovusTerm/novus-term-releases).

**Out of scope** — vulnerabilities in third-party dependencies that we merely
consume (report those upstream, then tell us), issues requiring an already fully
compromised machine, and social engineering.

## Supported versions

Security fixes ship in a new release. Only the **latest `1.x` release** is supported; an
older build is not patched, so update before reporting — the issue may already be fixed.

| Version | Supported |
|---------|-----------|
| Latest `1.x` | ✅ |
| Older `1.x`, any `0.x` | ❌ |

## How releases are signed

Every release is signed with an Apple **Developer ID Application** certificate, **Team ID
`88Q856RL2A`**, with the hardened runtime, and notarized by Apple. The in-app updater refuses
an update whose signature does not match the key built into the app. Check a copy with
`codesign --verify --deep --strict /Applications/NovusTerm.app` and
`spctl -a -vv /Applications/NovusTerm.app`.

# Security

Plug Buddy handles a household's vehicle and location history, so security
reports matter here and are handled privately.

## Reporting a vulnerability

Use GitHub's private vulnerability reporting on this repository
(Security tab, "Report a vulnerability"). Do not open a public issue for
anything that could expose an owner's tokens, trip history, or home
network.

In your report, use sanitized reproductions only: the demo fixture, fake
tokens, fake places. Never include real charging history, real addresses,
or real credentials, yours or anyone else's.

## Supported versions

Only the latest release is supported. The recipe pins the TeslaMate
version it was tested against; running a different TeslaMate version is
untested by definition, and the front end's data adapter is expected to
fail visibly rather than guess when the schema changes.

## The standing rules

- Read-only. Plug Buddy never sends vehicle commands.
- Tokens are pasted by the owner into their own TeslaMate, never shared
  in chat, issues, or logs.
- The stack is served only over the owner's private network.

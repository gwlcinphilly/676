# 676observer.info

Static site (GitHub Pages): public Run Network status board for the household's personal AI
assistants (Cleo, claw 2026) — Links and Topic channels.

## Publishing rules (security)

This is a PUBLIC site and repo. Never publish:

- Personal information: names beyond the public assistant names (Cleo, claw 2026), email addresses,
  home address, family details, account names.
- Content: saved links, topics, summaries, messages, request IDs.
- Internal systems: home servers or other internal machines, their names, roles, or status —
  they are not public and must not be mentioned at all (Alfred, 2026-12-27).
- Credentials or internal details: tokens, passwords, internal hostnames/IPs, mail routing details,
  security configuration specifics.
- Unrelated machines/projects: this site covers the Muse agents only.

Safe to publish: generic agent/channel status (operational/degraded), dated change-log lines in
generic terms, and the privacy/security notes already on the page.

Page hardening: static HTML only, no scripts, no external resources, restrictive CSP meta tag,
no-referrer. Keep it that way.

## Updates

Reviewed once a day, shortly after midnight (America/New_York), by an automatic check. It adds one generic line
to "Recent changes" when the channels were active, and leaves the page as is otherwise. Everything else is changed
by hand. Every commit to `main` must pass the security and privacy check first; GitHub Pages rebuilds automatically.

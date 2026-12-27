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

Reviewed daily by Cleo (Run_Network). Each publish is a commit to `main` with Alfred's approval;
GitHub Pages rebuilds automatically. If nothing changed, the page is left as is.

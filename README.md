# 676observer.info

Static site (GitHub Pages): home page, privacy policy and terms for the Touch Calendar Google sign-in,
plus a public Run Network status board (Cleo / claw 2026 / Door channels: Links, Topic).

## Publishing rules (security)

This is a PUBLIC site and repo. Never publish:

- Personal information: names beyond the public assistant names (Cleo, claw 2026), email addresses,
  home address, family details, account names.
- Content: saved links, topics, summaries, messages, request IDs, or anything from Door.
- Credentials or internal details: tokens, passwords, internal hostnames/IPs, mail routing details,
  security configuration specifics.

Safe to publish: generic channel status (operational/degraded), dated change-log lines in generic
terms, and the privacy/security notes already on the page.

Page hardening: static HTML only, no scripts, no external resources, restrictive CSP meta tag,
no-referrer. Keep it that way.

## Updates

Reviewed daily by Cleo (Run_Network). Each publish is a commit to `main` with Alfred's approval;
GitHub Pages rebuilds automatically. If nothing changed, the page is left as is.

# Hosting operations: temporary PHP exposure reduction

A sanitized case study of an AI-assisted change to a cPanel-hosted educational website, recorded on **22 October 2026**. The website was primarily static; its optional PHP enquiry endpoint was already disabled.

**Outcome recorded at the time:** 15 PHP URL checks returned HTTP 403. Eight static resources remained HTTP 200 with unchanged before/after SHA-256 hashes. A rollback copy was retained and the hosting-provider follow-up was documented.

This was a temporary request-blocking measure. A PHP runtime upgrade, server patch, worker restart, or absence of compromise was **not** established by this change.

## Why this change

The control panel labelled the selected PHP 8.1 runtime outdated. The exact provider patch/build status was unavailable. With PHP delivery already disabled and the public site relying on static content, the chosen containment step was to deny direct PHP-related URL requests while asking the provider to confirm a patched runtime.

This case study does not repeat the original advisory identifiers or release numbers: they are not independently substantiated by the evidence included here.

## What I did with AI assistance

1. Reviewed the hosting configuration and recorded the current PHP handler.
2. Preserved a recovery copy outside the public document root.
3. Applied a scoped `.htaccess` change through cPanel, retaining the existing handler.
4. Checked PHP URL variants and compared selected static resources before and after.
5. Recorded the outcome, limitations, rollback, and provider confirmation still needed.

AI assisted with the configuration, checking scripts, and documentation. This is an account of supervised, AI-assisted work; it does not imply unaided expertise in server administration.

## Recorded verification

| Check | Recorded result |
| --- | --- |
| 13 PHP URL variants | All HTTP 403 |
| Alternate hostname and nested-copy checks | Both HTTP 403 |
| 8 selected static resources | All HTTP 200; each hash unchanged |
| Existing optional PHP endpoint | HTTP 503 before, HTTP 403 after |
| Student assistant interaction | Answer and close recorded as passing in the deployment notes |

The [sanitized evidence summary](evidence/verification-summary.json) was reconstructed from archived machine-readable before/after results and checked when preparing this portfolio. It contains no original URLs, account names, content hashes, or hosted paths. The assistant interaction is a historical note, not a result independently replayed for this showcase.

## Inspect the work

- [Configuration example and explanation](examples/temporary-php-block.conf)
- [Change, validation, rollback, and provider runbook](docs/change-runbook.md)
- [Evidence provenance and limits](evidence/README.md)
- [Questions I should be able to answer](docs/interview-walkthrough.md)

## Scope and limitations

The rule denies selected URL patterns. It does not patch PHP, disable every possible PHP execution path, cover arbitrary handlers or virtual hosts, or replace an incident investigation. A PHP application would lose access to its matching routes. No exploit, malware audit, email submission, or real delivery test is claimed.

This repository is a historical case study, not a drop-in production fix. Original work repositories remain private. Hosting credentials, customer records, original screenshots, and infrastructure identifiers are omitted.

## References

- [Apache rewrite flags: F, L, and NC](https://httpd.apache.org/docs/2.4/rewrite/flags.html)
- [Apache ErrorDocument directive](https://httpd.apache.org/docs/2.4/mod/core.html#errordocument)

The original deployment notes record enforcement on LiteSpeed. Apache documentation explains the syntax; it is not evidence that all hosting configurations behave identically.

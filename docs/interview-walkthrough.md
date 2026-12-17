# Explaining this project

## A short introduction

“With AI assistance, I implemented temporary PHP request blocking on a cPanel-hosted website. I kept a rollback copy, preserved the provider's PHP handler, and checked that selected static pages still worked. Archived results showed 15 blocked PHP URL checks and eight static resources with unchanged hashes. I documented that provider patch confirmation was still needed.”

## Questions to understand before presenting

| Question | Key point |
| --- | --- |
| Did you upgrade PHP? | Not in the change documented here. Runtime remediation required provider confirmation. |
| Why was blocking acceptable? | The public site was mainly static; its optional PHP endpoint was already disabled. |
| What does 403 mean? | The web server refuses access to the requested resource. It is not evidence of a patched PHP engine. |
| Why retain the handler? | Removing a handler can change how files are served. Preserve known host configuration and make only the scoped change. |
| Why compare hashes? | To check that sampled static response bodies had not changed. It does not prove every site feature works. |
| Does this stop all PHP execution? | No. Other handlers, aliases, jobs, virtual hosts, and application behaviour need separate assessment. |
| What did AI do? | Helped produce and explain configuration, checks, and documentation. Describe your actual supervision and what you understand. |
| What would you improve? | Verify the provider's patched build and active runtime, test compatibility, and rehearse recovery in staging. |

If you do not know an answer, explain the next check you would make. Do not turn the historical result into a claim about the server's current state.

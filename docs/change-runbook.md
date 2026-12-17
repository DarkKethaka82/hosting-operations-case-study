# Change and verification runbook

This describes the reasoning behind the historical change. Adapt it to an authorised staging environment before considering production use.

## Decide whether containment fits

Identify the affected application and its dependencies. Establish which routes require PHP, including forms, admin tools, scheduled tasks, error documents, and nested applications. Blocking PHP is disruptive to a PHP-backed site. In this case the public site was primarily static and the optional PHP enquiry endpoint was already disabled.

Ask the provider for the installed package and build, the relevant patch/backport status, and whether the updated runtime and workers are active. An available version in a dropdown is not evidence of an installed patch.

## Preserve recovery

Save the actual hosted `.htaccess` outside the public document root. Record the restoration procedure and check that the copy can be read. Do not substitute a local configuration that contains unrelated, undeployed policies. Preserve the provider-generated handler mapping.

## Record a baseline

For a small agreed set of public static pages and assets, record HTTP status and a SHA-256 body digest. Record the existing PHP endpoint status separately. Hash equality demonstrates unchanged sampled response bytes, not complete application correctness. Dynamic pages, compression, or changing content can require a different comparison strategy.

## Apply and validate

Apply only the scoped rule. Check the primary and alternate hostnames, mixed-case extensions, encoded-dot handling, path suffixes, and known nested copies. The original checks used harmless GET requests, not exploit payloads. Check static pages, assets, and relevant browser interactions as well as blocked routes.

For an authorised test host, a basic manual check is:

```sh
curl -I https://example.test/
curl -I https://example.test/example.php
```

The historical evidence used GET requests and body digests. HEAD checks alone do not reproduce it. The example host is a placeholder; this repository performs no network probes.

## Roll back if the change breaks required behaviour

Restore the exact saved configuration through the hosting control panel. Recheck static resources and PHP behaviour. Removing containment can reintroduce exposure, so coordinate that decision with the provider rather than treating rollback as a security resolution.

## Complete the permanent remediation

Obtain provider confirmation of the effective patched runtime/build, confirm any required worker restart, and validate application compatibility. Remove the temporary rule only when the replacement protection is verified and required PHP routes have been tested. Do not claim this final stage happened based on the containment results.

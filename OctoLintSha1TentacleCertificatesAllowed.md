`OctoLintSha1TentacleCertificatesAllowed` reports when the Octopus Server accepts Tentacles that identify themselves with SHA-1 certificates.

**Severity:** Warning (15). Warning results are only shown when `octolint` is run with `-minSeverity 15` or lower. See [[Home]] for the severity levels.

# Recommendation

The Octopus Server and Tentacles [identify each other with certificates](https://octopus.com/docs/security/octopus-tentacle-communication). Older Tentacles generated certificates signed with SHA-1, which is [no longer considered secure for signatures](https://octopus.com/docs/security/cve/shattered-and-octopus-deploy).

The check reads `/api/configuration/machines/values`, and reports if `AllowSha1Certificates` is turned on. While it is on, the Octopus Server keeps accepting Tentacles that use SHA-1 certificates.

# Warning

The setting is turned on by default, so a server where nobody has changed it is reported.

Reading the server configuration needs the AdministerSystem permission. If the API key used by `octolint` doesn't have it, the check reports that it doesn't have permission.

# Remediation

Regenerate the certificate of every Tentacle that still uses a SHA-1 certificate, for example with `Tentacle new-certificate`, and update the thumbprint of each target or worker in Octopus. Then turn off Allow SHA1 certificates in the Machines settings, and confirm that health checks still succeed.

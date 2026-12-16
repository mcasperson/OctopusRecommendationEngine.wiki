`OctoLintSha1CertificatesCheck` returns a warning if any deployment targets, workers or the Octopus Server itself is using a certificate with an older, **SHA-1** certificate which is now considered to be insecure.

**Severity:** Error (20).

# Recommendation

Change the certificates used by deployment targets, workers, or the Octopus Server itself to use a **SHA-256** certificate algorithm.

See [this article](https://octopus.com/blog/removing-sha1-tentacles) for more details.

# Remediation

- Ensure all Deployment targets or workers are updated to use **SHA-256**. To configure a Tentacle to use a new certificate, ensure your Tentacle version is on the latest version and [follow the instructions in our docs](https://octopus.com/docs/security/octopus-tentacle-communication/regenerate-certificates-with-octopus-server-and-tentacle#ConfiguringATentacleToUseANewCertificate).
- For the Octopus Server certificate, [follow the instructions in our docs](https://octopus.com/docs/security/octopus-tentacle-communication/regenerate-certificates-with-octopus-server-and-tentacle#ConfiguringOctopusServerToUseANewCertificate).

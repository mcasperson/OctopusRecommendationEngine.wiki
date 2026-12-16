`OctoLintUnscopedCertificates` reports [certificates](https://octopus.com/docs/deployments/certificates) that are not restricted to any environments.

**Severity:** Error (20).

# Recommendation

A certificate can be restricted to the environments that are allowed to use it. A certificate with no environments listed is not restricted at all: it is available in every environment.

That means, for example, that a production certificate and its private key could be used by a deployment to a development environment, so anyone able to change a process in any environment can get access to it. Restricting each certificate to the environments that need it limits that access.

Each finding includes the certificate's subject common name, and the number of environments it is available in. The certificate's private key and password are never read or reported.

The check skips:

* Archived certificates, and certificates that have been replaced by a newer one, because they are no longer offered to deployments.
* Spaces with one environment or fewer, because restricting a certificate to the only environment changes nothing.

# Remediation

Edit each reported certificate, and add the environments that need to use it. Make sure the environments of every project and deployment target that uses the certificate are included, or deployments to the environments that are left out won't be able to use it.

If different environments need different certificates, for example a production certificate and a test certificate for the same host name, create a separate certificate for each, restricted to its own environments.

`OctoLintOidcServiceAccountApiKeys` reports API keys of service accounts that also sign in with OIDC.

**Severity:** Warning (15). Warning results are only shown when `octolint` is run with `-minSeverity 15` or lower. See [[Home]] for the severity levels.

# Recommendation

A service account with an [OIDC identity](https://octopus.com/docs/octopus-rest-api/openid-connect) signs in with a token from an identity provider, such as GitHub Actions, and gets short-lived access to Octopus. Once a service account signs in with OIDC, it doesn't need an [API key](https://octopus.com/docs/octopus-rest-api/how-to-create-an-api-key).

API keys keep working after an OIDC identity is added, and are often forgotten after the switch. A leftover API key is a long-lived credential that can be used from anywhere, which is what OIDC is meant to remove.

The check reads the OIDC identities and API keys of every active service account, and reports each API key of a service account that has at least one OIDC identity. Expired API keys can't be used, and aren't reported. Each finding includes when the key was last used and when it expires.

# Warning

A recent last use date means something still uses the API key. Find what uses it, and move it to OIDC, before deleting the key.

Reading users and their API keys needs permission to view users. Service accounts whose OIDC identities or API keys the API key used by `octolint` can't read are skipped.

# Remediation

Find what uses each reported API key, and change it to sign in with the service account's OIDC identity, or with an OIDC identity of its own. Then delete the API key.

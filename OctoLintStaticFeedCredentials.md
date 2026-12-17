`OctoLintStaticFeedCredentials` reports [feeds](https://octopus.com/docs/packaging-applications/package-repositories) that store a long-lived secret when they could use OpenID Connect (OIDC) instead.

**Severity:** Error (20).

# Recommendation

Some feed types can authenticate with OpenID Connect. Octopus then gets a short-lived token from the provider each time it uses the feed, so no secret is stored in Octopus, and there is nothing to leak or rotate.

The check reports these feed types when they store a secret instead:

| Feed type | Stored secret |
|---|---|
| Azure Container Registry | A password |
| Google Container Registry | A password |
| AWS Elastic Container Registry | An access key |
| Google Cloud Storage | A service account JSON key |

An AWS Elastic Container Registry feed that uses the credentials of the machine it runs on is not reported. Each finding includes the feed type and the kind of secret it stores. The secret itself is never read or reported.

Feeds that store a secret, whatever their type, are also checked for secrets that haven't been changed recently by [[OctoLintUnrotatedFeedCredentials]].

# Remediation

Configure your cloud provider to trust Octopus as an identity provider, then change the feed to use OpenID Connect authentication. Once the feed works with OIDC, revoke the old secret with the provider.

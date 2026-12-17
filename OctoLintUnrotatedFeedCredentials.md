`OctoLintUnrotatedFeedCredentials` reports [feeds](https://octopus.com/docs/packaging-applications/package-repositories) that store a secret, such as a password or access key, that hasn't been changed in 90 days.

**Severity:** High (50).

# Recommendation

The longer a secret goes unchanged, the more likely it is to have been copied, logged or leaked somewhere, and the longer a leaked secret stays useful. Feed secrets should be rotated regularly.

The check reports any feed that stores a password, access key or service account JSON key, and that has not been created or modified in the last 90 days. Octopus doesn't record when a feed was last changed on the feed itself, so the check reads the feed's Created and Modified events from the [audit log](https://octopus.com/docs/security/users-and-teams/auditing).

Feeds that use OpenID Connect, or the credentials of the machine they run on, are not reported. Each finding includes the feed type and the kind of secret it stores. The secret itself is never read or reported.

# Warning

Any change to a feed counts as an update, not only a change to its secret, so a feed whose secret is old but whose other settings were recently changed is not reported.

If the server keeps audit events for less than 90 days, feeds changed before then are reported.

# Remediation

Create a new secret with the feed's provider, update the feed in Octopus with it, and then revoke the old secret.

If the feed type supports OpenID Connect, consider using it instead, so there is no secret to rotate. See [[OctoLintStaticFeedCredentials]].

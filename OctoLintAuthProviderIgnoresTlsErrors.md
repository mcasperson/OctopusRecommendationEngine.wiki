`OctoLintAuthProviderIgnoresTlsErrors` reports enabled [authentication providers](https://octopus.com/docs/security/authentication) that ignore TLS certificate errors.

**Severity:** Error (20).

# Recommendation

When an authentication provider ignores certificate errors, Octopus accepts any certificate from the identity provider, including one presented by an attacker. Anyone able to intercept the connection between Octopus and the identity provider can then impersonate it, and read or change what is sent. For [LDAP](https://octopus.com/docs/security/authentication/ldap), that includes the passwords users sign in with.

The check reads the settings of these authentication providers, and reports each one that is enabled and has `IgnoreSslErrors` turned on:

| Provider | Settings |
|---|---|
| LDAP | `/api/configuration/authentication-ldap/values` |
| Azure AD | `/api/configuration/authentication-aad/values` |
| Google Apps | `/api/configuration/authentication-googleapps/values` |
| Generic OIDC | `/api/configuration/authentication-generic-oidc/values` |
| Octopus ID | `/api/configuration/authentication-octopusid/values` |
| Guest | `/api/configuration/authentication-guest/values` |

Currently only the LDAP provider has an `IgnoreSslErrors` setting. The others are checked so that a provider that adds the setting in a later version of Octopus is reported too.

# Warning

Providers that aren't installed on the server are skipped.

Reading some provider settings needs more permissions than others. For example, reading the Octopus ID settings needs the AdministerSystem permission. Providers whose settings the API key used by `octolint` can't read are named in the result as not checked.

# Remediation

Turn off the Ignore SSL Errors setting of each reported provider. If the provider then fails to connect, make sure the Octopus Server trusts the certificate the identity provider presents, for example by installing the certificate authority that issued it on the Octopus Server, rather than turning the setting back on.

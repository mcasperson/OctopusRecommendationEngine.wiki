`OctoLintStaticCloudCredentials` reports cloud accounts that store a long-lived credential when an [OpenID Connect](https://octopus.com/docs/infrastructure/accounts/openid-connect) (OIDC) account could be used instead.

**Severity:** Error (20).

# Recommendation

OIDC accounts store no secret. Octopus issues a short-lived token for each deployment, which the cloud provider exchanges for temporary credentials. There is nothing stored in Octopus to leak, and nothing to rotate.

The check reports these account types:

| Account type | Stored credential | Replacement |
|---|---|---|
| Azure Service Principal | A client secret | Azure OpenID Connect account |
| AWS Account | An access key | AWS OpenID Connect account |
| Google Cloud Account | A JSON key file | Google Cloud OpenID Connect account |
| Azure Subscription | An Azure management certificate | Azure OpenID Connect account |

Azure management certificates are being deprecated, and Octopus can no longer verify Azure Subscription accounts.

Unlike [[OctoLintUnrotatedAccounts]], which reports credentials that have not been rotated recently, this check recommends removing the stored credential altogether.

# Remediation

Configure your cloud provider to trust Octopus as an identity provider, create an [OpenID Connect account](https://octopus.com/docs/infrastructure/accounts/openid-connect) for the same cloud subscription or account, and update the steps and targets that use the old account to use the new one. Once nothing uses the old account, delete it, and revoke its credential with the cloud provider.

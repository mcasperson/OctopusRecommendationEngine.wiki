`OctoLintOidcAccountSubjectWithoutEnvironment` reports [OIDC accounts](https://octopus.com/docs/infrastructure/accounts/openid-connect) whose deployment token subject doesn't include the environment.

**Severity:** Warning (15). Warning results are only shown when `octolint` is run with `-minSeverity 15` or lower. See [[Home]] for the severity levels.

# Recommendation

An OIDC account, such as an [Azure](https://octopus.com/docs/infrastructure/accounts/azure), [AWS](https://octopus.com/docs/infrastructure/accounts/aws), Google Cloud or generic OIDC account, gets cloud credentials without storing a secret. During a deployment or runbook run, Octopus gives the cloud provider a signed token, and the cloud provider's trust policy, such as an Azure federated credential or an AWS IAM role trust policy, decides from the token's subject whether to issue credentials.

The subject is built from the account's deployment subject keys. By default it includes the space, project, environment and tenant, for example `space:default:project:web:environment:production`. If the keys are changed to leave out the environment, a deployment to development gets a token with the same subject as a deployment to production, so the trust policy can't tell them apart. A development deployment, or anyone who can change a step that runs in development, can then get production cloud credentials.

The check reads the accounts in the space, and reports accounts whose deployment subject keys don't include `environment`. The finding says when the project is missing too.

Accounts without deployment subject keys use the default keys, which include the environment, and aren't reported. Keys that can't be used for deployments are ignored, the same way Octopus ignores them.

# Warning

Restricting the account to environments in Octopus doesn't help the cloud provider tell environments apart. Only the token's subject does. See also [[OctoLintUnscopedAccounts]].

# Remediation

Add `environment` to the account's deployment subject keys, and usually `project` too. Then update the cloud provider's trust policy to match the new subjects, so that only deployments to production get the production role or federated credential. Do both together, because deployments fail while the subject and the trust policy don't match.

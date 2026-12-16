`OctoLintUnscopedAccounts` reports [accounts](https://octopus.com/docs/infrastructure/accounts) that are not restricted to any environments.

**Severity:** Error (20).

# Recommendation

An account can be restricted to the environments that are allowed to use it. Octopus refuses to use an account in a deployment to any other environment. An account with no environments listed is not restricted at all: it can be used in every environment.

That means, for example, that an account for a production cloud subscription could be used by a deployment to a development environment, or by any runbook, so anyone able to change a process or runbook in any environment can reach production resources. Restricting each account to the environments that need it limits that access.

Each finding includes the type of account, and the number of environments it can be used in. The account's secrets are never read or reported.

Spaces with one environment or fewer are not checked, because restricting an account to the only environment changes nothing.

# Remediation

Edit each reported account, and add the environments that need to use it. Make sure the environments of every project, runbook and deployment target that uses the account are included, or deployments to the environments that are left out will fail.

If different environments need access to the same cloud resources with different permissions, consider creating a separate account for each, for example one for production and one for everything else.

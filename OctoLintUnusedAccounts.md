`OctoLintUnusedAccounts` reports [accounts](https://octopus.com/docs/infrastructure/accounts) that are not used by anything in the space.

**Severity:** Warning (15). Warning results are only shown when `octolint` is run with `-minSeverity 15` or lower. See [[Home]] for the severity levels.

# Recommendation

An account that nothing uses is a stored credential with no purpose. If its secret leaks, it still works, and because nothing is expected to use it, its use would go unnoticed. Accounts that are no longer needed should be deleted.

The check uses the account usage information that Octopus shows on each account's page. An account is reported when it is not used by any:

* Deployment target.
* Deployment process or runbook.
* Release or runbook snapshot.
* Project variable set or library variable set.
* Tenant variable.

An account used only by old releases or runbook snapshots is not reported, because deploying an old release, or running an old snapshot, still needs it.

Each finding includes the type of account. The account's secrets are never read or reported.

# Warning

The account usage information is based on what Octopus stores in its database. Accounts referenced only from the deployment processes, runbooks or variables that version-controlled projects store in Git may not be detected, and are reported as unused.

Confirm an account is no longer needed before deleting it.

# Remediation

Check each reported account's usage in the Octopus web portal, confirm with the team that created it that it is no longer needed, then delete it. Also revoke the credential with the service that issued it, such as the cloud provider, so that it can't be used anywhere else.

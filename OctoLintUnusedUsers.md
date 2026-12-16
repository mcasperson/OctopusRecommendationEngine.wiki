`OctoLintUnusedUsers` reports active user accounts, including service accounts, that have no recorded activity in the last 90 days.

**Severity:** Error (20).

# Recommendation

An account that nobody uses is a credential that nobody is watching. If its password or API key leaks, it can be used without anyone noticing, and it keeps whatever permissions it was given. Accounts that are no longer needed should be disabled.

Octopus doesn't record when a user last signed in on the user itself, but every successful sign in, and every change a user makes, is recorded in the [audit log](https://octopus.com/docs/security/users-and-teams/auditing) against the user. The check reports active users with no audit events in the last 90 days. Each finding includes the date of the user's last recorded activity, or notes that the user has no recorded activity.

The check skips:

* Disabled users, because they can't be used.
* Users created in the last 90 days, because they haven't had the whole period to be used.
* The built-in `guest` user, which is controlled by the guest login setting.

[Service accounts](https://octopus.com/docs/security/users-and-teams/service-accounts) are reported with the type `unused-service-account`, and other users with the type `unused-user`.

# Warning

The check can report accounts that are still in use:

* Octopus doesn't audit API requests that only read data. A service account that only reads, for example for a monitoring tool or a dashboard, has no audit events and will be reported.
* The API key used by `octolint` needs permission to view users, and to view audit events in every space. Activity in a space the API key can't view isn't counted.
* If the server keeps audit events for less than 90 days, activity older than that can't be seen.

Confirm an account is no longer needed before disabling it.

# Options

| Option | Default | Description |
|---|---|---|
| `-maxUnusedUsers` | 0 | The maximum number of users to check. Set to 0 to check all users. |

# Remediation

Confirm with the account's owner, or the team that uses a service account, that it is no longer needed, then [disable the user](https://octopus.com/docs/security/users-and-teams). Disabling, rather than deleting, keeps the user's history in the audit log, and the account can be re-enabled if it turns out to be needed.

For a service account that is still needed but only reads data, consider whether it could use an API key that expires, so that an unused key stops working on its own.

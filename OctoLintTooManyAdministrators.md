`OctoLintTooManyAdministrators` reports when the Octopus Administrators team has more members than a configured limit.

**Severity:** Warning (15). Warning results are only shown when `octolint` is run with `-minSeverity 15` or lower. See [[Home]] for the severity levels.

# Recommendation

Members of the built-in Octopus Administrators team have full control of the whole Octopus Server: every space, every project, every account and certificate, and the server's own configuration. Each administrator account is another way for an attacker to take control of everything Octopus manages, so the team should only include the people who need it. Other users should be granted [roles](https://octopus.com/docs/security/users-and-teams/user-roles) limited to what they do.

The check counts:

* Each active user in the team, including service accounts. Disabled users are not counted, because they can't sign in.
* Each identity provider group linked to the team, as one member, because the users in a group can't be listed through the Octopus API.

When the team has more members than the limit, the check lists each counted member, and notes whether it is a user, a service account, or an identity provider group.

# Warning

Only the built-in Octopus Administrators team is counted. Other teams that have been granted the System administrator role give their members the same access, but are not included.

An identity provider group counts as a single member, however many users it contains, so the real number of administrators may be higher than reported.

# Options

| Option | Default | Description |
|---|---|---|
| `-maxAdministrators` | 5 | The maximum number of members of the Octopus Administrators team before the check reports it. |

# Remediation

Review the members of the Octopus Administrators team, and remove the users and groups that don't need full control of the server. Give them a [team](https://octopus.com/docs/security/users-and-teams) with roles limited to the spaces and tasks they work on instead.

Service accounts rarely need to be administrators. Give each one a team with only the permissions its automation needs.

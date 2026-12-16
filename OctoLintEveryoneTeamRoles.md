`OctoLintEveryoneTeamRoles` reports roles granted to the built-in Everyone team.

**Severity:** Error (20).

# Recommendation

Every user is a member of the Everyone team, and its members can't be changed. That includes the [guest user](https://octopus.com/docs/security/authentication/guest-login), when guest login is enabled, and users created automatically when someone first signs in with a single sign on provider. A [role](https://octopus.com/docs/security/users-and-teams/user-roles) granted to the Everyone team is therefore granted to anyone who can sign in to Octopus, including people who should only have limited access, and anyone who gets access to the server in future.

Octopus creates the Everyone team with no roles, so any role it has was added deliberately at some point.

The check reports every role granted to the Everyone team, in every space and at the system level. Each finding includes:

* The space the role applies in, or `system` for a role that applies across the whole server.
* The name of the role.
* What the role is restricted to, such as specific projects, project groups, environments or tenants, or that it is not restricted.
* How many space and system permissions the role grants.

# Warning

These are server-wide settings, so the API key used by `octolint` needs permission to view teams and user roles. Without it, the check reports that it does not have permission to run.

# Remediation

Remove the roles from the Everyone team, and grant them instead to [teams](https://octopus.com/docs/security/users-and-teams) whose members actually need them. If everyone in your organization really does need a role, create a team for your organization's users, for example one synchronized with a group in your identity provider, so that the guest user and other unexpected accounts are not included.

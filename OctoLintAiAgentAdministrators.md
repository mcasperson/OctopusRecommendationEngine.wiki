`OctoLintAiAgentAdministrators` reports AI agent [service accounts](https://octopus.com/docs/security/users-and-teams/service-accounts) that are members of teams with administrative access.

**Severity:** High (50).

# Recommendation

AI agents, such as those connected through the [Octopus MCP server](https://octopus.com/docs/octopus-ai/mcp), sign in to Octopus with an AI agent service account. Octopus treats them as a separate kind of actor, which is what lets controls such as Manual Intervention steps block AI agents (see [[OctoLintUnrestrictedManualInterventions]]).

An agent with administrative access can remove those controls, give itself or anyone else more access, create API keys, or change the server. Because an agent acts on what it reads, a prompt injection in an issue, a commit message or a deployment log can lead it to do so, and so can anyone who gets its token.

The check reads the active AI agent service accounts, and reports each one that is a member of a team with administrative access. A team has administrative access when:

* It is a built-in administrator team: Octopus Administrators, Octopus Managers, or a space's Space Managers.
* One of its roles grants a permission that changes who can do what, or changes the server: `AdministerSystem`, `ConfigureServer`, `SpaceCreate`, `SpaceEdit`, `TeamCreate`, `TeamEdit`, `UserEdit`, `UserInvite` or `UserRoleEdit`.

Teams in every space are checked, including the Everyone team. Each finding names the team, its space, and the roles and permissions that make it administrative.

Standard service accounts and users aren't reported. See [[OctoLintTooManyAdministrators]] for the members of the Octopus Administrators team.

# Warning

Reading users, teams and roles needs permission to view them. Teams whose roles the API key used by `octolint` can't read are skipped.

# Remediation

Remove each reported AI agent service account from the team, and give the agent its own team with only the roles it needs, such as Project viewer, restricted to the projects and environments it works with.

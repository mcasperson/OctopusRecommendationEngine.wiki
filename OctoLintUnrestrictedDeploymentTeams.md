`OctoLintUnrestrictedDeploymentTeams` reports team roles that let members deploy, or run runbooks, in every environment.

**Severity:** Warning (15). Warning results are only shown when `octolint` is run with `-minSeverity 15` or lower. See [[Home]] for the severity levels.

# Recommendation

A [team](https://octopus.com/docs/security/users-and-teams) grants its members [user roles](https://octopus.com/docs/security/users-and-teams/user-roles), and each role can be restricted to projects, project groups, environments and tenants. A role that grants the `DeploymentCreate` or `RunbookRunCreate` permission without an environment restriction lets every member of the team deploy, or run runbooks, in every environment, including production.

Most organizations mean to limit production deployments to a smaller group than the people who deploy to development and test environments. Without an environment restriction, a user who only needs to deploy to test can also deploy to production, and so can anyone who takes over their account.

The check reads the teams in the space, and the system teams, which can also have roles in the space. It reports each role in the space that grants `DeploymentCreate` or `RunbookRunCreate` with no environment restriction. Each finding includes the role, how many members and external security groups the team has, and any project or tenant restrictions that still apply.

These teams aren't checked:

* Built-in teams, such as Octopus Administrators, Octopus Managers and Space Managers. These teams can't be deleted, and are covered by [[OctoLintTooManyAdministrators]] and [[OctoLintEveryoneTeamRoles]].
* Teams with no members or external security groups, because they grant nothing.

# Warning

Roles such as Space manager grant deployment permissions along with many others. Reported roles like these give the team much more than unrestricted deployments.

Reading teams and roles needs permission to view teams and user roles. Teams whose roles the API key used by `octolint` can't read are skipped.

# Remediation

Restrict each reported role to the environments the team needs, such as development and test. Grant deployments to production with a separate role, restricted to the production environments, on a team with only the people who need it.

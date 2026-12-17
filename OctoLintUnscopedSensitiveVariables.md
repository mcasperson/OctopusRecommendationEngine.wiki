`OctoLintUnscopedSensitiveVariables` reports [sensitive variables](https://octopus.com/docs/projects/variables/sensitive-variables) that are not restricted to any environments, in projects that deploy to more than one environment.

**Severity:** Warning (15). Warning results are only shown when `octolint` is run with `-minSeverity 15` or lower. See [[Home]] for the severity levels.

# Recommendation

A variable that is not [scoped](https://octopus.com/docs/projects/variables/getting-started#scoping-variables) to any environments applies in every environment. For a sensitive variable, that means the same secret is used for every environment the project deploys to, for example development and production. Anyone able to run a deployment or runbook in a development environment can then use the production secret, and a secret leaked from a less protected environment gives access to production.

The check reports:

* Sensitive project variables with no environment scope, in projects whose lifecycle deploys to two or more environments.
* Sensitive variables with no environment scope in library variable sets that are used by at least one such project.

A variable scoped only to roles, machines or other values, but not to environments, still applies in every environment, so it is reported.

The number of environments a project deploys to comes from the project's lifecycle. A lifecycle with no phases, or with a phase that lists no environments, deploys to every environment in the space.

The values of sensitive variables are never read or reported.

# Warning

Some secrets are intentionally shared by every environment, for example a single API key for an external service. Review each finding before changing it.

Only each project's default lifecycle is considered. Channels that use other lifecycles are not.

# Options

| Option | Default | Description |
|---|---|---|
| `-maxUnscopedSensitiveVariablesProjects` | 100 | The maximum number of projects to check. Set to 0 to check all projects. |

The global `-excludeProjects` and `-excludeProjectsExcept` options also apply.

# Remediation

Give each environment its own secret: add a value of the variable for each environment, scoped to that environment, and use a different secret for each. Then remove the unscoped value, so that an environment without its own value fails to deploy rather than silently using another environment's secret.

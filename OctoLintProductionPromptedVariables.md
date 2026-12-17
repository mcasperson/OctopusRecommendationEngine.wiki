`OctoLintProductionPromptedVariables` reports [prompted variables](https://octopus.com/docs/projects/variables/prompted-variables) that apply in production environments.

**Severity:** Warning (15). Warning results are only shown when `octolint` is run with `-minSeverity 15` or lower. See [[Home]] for the severity levels.

# Recommendation

The value of a prompted variable is entered by whoever creates the deployment, or runbook run, when they create it. They only need permission to deploy, not permission to edit variables, and the value they enter isn't reviewed or audited the way a change to a variable is.

If a prompted variable feeds a connection string, a URL, a container image tag, a feature flag or a script argument, then anyone who can deploy to production can change what production does for that deployment, without anyone else knowing.

The check reads each project's variables, and reports prompted variables that apply in a production environment, because they are:

* Restricted to one or more environments whose names match the production environment regular expression.
* Not restricted to any environment, so they apply in every environment, including production.

Each finding lists the production environments the variable applies in, whether a value is required, and whether the variable is sensitive. A sensitive prompted variable at least keeps the value secret. A prompted variable that holds a secret, but isn't sensitive, stores the value in plain text with the deployment.

The variables of version-controlled projects are read from the project's default branch.

# Options

| Option | Default | Description |
|---|---|---|
| `-productionEnvironmentRegex` | `(?i)prod` | The regular expression that matches the names of production environments. |
| `-maxProductionPromptedVariablesProjects` | 100 | The maximum number of projects whose variables are checked. Set to 0 to check all projects. |

The global `-excludeProjects` and `-excludeProjectsExcept` options also apply.

If no environment matches the regular expression, nothing is reported.

# Warning

Projects that are used to run jobs, such as reports, often use prompted variables as inputs on purpose. Exclude those projects with `-excludeProjects`, or restrict their prompted variables to the environments that need them.

# Remediation

For each reported variable, decide whether the person deploying to production should be able to choose its value:

* If not, remove the prompt, and set the value for the production environment in the project's variables, where changes need permission to edit variables and are recorded in the audit log.
* If so, restrict the prompted variable to the environments that need it, limit what the value can do, for example with a drop-down list of allowed values, and make it sensitive if it holds a secret.

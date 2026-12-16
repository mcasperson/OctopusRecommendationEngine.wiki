`OctoLintPotentialSecrets` reports values that look like secrets, such as API keys, access tokens and passwords, stored in plain text in variables or printed in deployment logs.

**Severity:** Critical (100).

# Recommendation

Secrets should be stored in [sensitive variables](https://octopus.com/docs/projects/variables/sensitive-variables). Octopus encrypts sensitive variable values, never returns them through the API or the web portal, and masks them in deployment logs. A secret stored in a regular variable can be read by anyone who can view the variable or the deployment.

The check scans:

* Project variables, including the variables that version-controlled projects store in Git, on the default branch.
* Library variable sets.
* Tenant variables.
* The logs of the most recent deployments.

Sensitive variables are skipped, because Octopus never returns their values.

Secrets are detected with the rules from [betterleaks](https://github.com/betterleaks/betterleaks), which recognize the formats of many providers' keys and tokens. `octolint` adds a rule for variables whose name suggests a credential, such as `Secret`, `Db.Password` or `Azure Storage Access Key`, when the value looks random enough to be one.

A secret found in a deployment log was either printed by a script or tool, or never stored in a sensitive variable, because Octopus masks the values of sensitive variables in logs.

By default, the report lists where each secret was found and the type of secret, but not the secret itself, because reports are often shared or saved to files.

# Warning

The check looks for values that resemble secrets, so it may report false positives. Review each finding before acting on it.

# Options

| Option | Default | Description |
|---|---|---|
| `-maxPotentialSecretsProjects` | 100 | The maximum number of projects to scan. Set to 0 to scan all projects. |
| `-maxPotentialSecretsTenants` | 100 | The maximum number of tenants to scan. Set to 0 to scan all tenants. |
| `-maxPotentialSecretsDeploymentLogs` | 50 | The maximum number of recent deployment logs to scan. Set to 0 to scan all deployment logs. |
| `-printPotentialSecrets` | false | Include the suspected secret values in the report. Anyone who can read the report will see the values. |

The global `-excludeProjects` and `-excludeProjectsExcept` options also apply.

# Remediation

Move any secret found in a variable into a sensitive variable.

Treat any real secret that was stored in plain text, or printed in a log, as exposed: rotate it with the service that issued it, then update Octopus with the new value. Removing the secret from the variable or script does not remove it from existing deployment logs, which are kept until they are deleted by a [retention policy](https://octopus.com/docs/administration/retention-policies).

For secrets found in deployment logs, find the step that printed the value and change the script or tool so it no longer writes the secret to the output.

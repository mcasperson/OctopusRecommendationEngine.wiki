`OctoLintSecretsInScripts` reports values that look like secrets, such as API keys, access tokens and passwords, written directly into scripts.

**Severity:** Critical (100).

# Recommendation

A secret written into a [script](https://octopus.com/docs/deployments/custom-scripts) is visible to anyone who can view the process, and is copied into every release and runbook snapshot created from it. Unlike a [sensitive variable](https://octopus.com/docs/projects/variables/sensitive-variables), it isn't encrypted, and isn't masked if the script prints it.

The check scans the inline scripts in:

* Deployment processes, including those that version-controlled projects store in Git, on the default branch.
* Runbooks of projects that are not version-controlled.
* Step templates.
* [Script modules](https://octopus.com/docs/deployments/custom-scripts/script-modules).

Both the main script of a step and its pre-deployment, deployment and post-deployment scripts are scanned.

Secrets are detected with the same rules as [[OctoLintPotentialSecrets]]. By default, the report lists where each secret was found, the line it is on, and the type of secret, but not the secret itself.

# Warning

The check looks for values that resemble secrets, so it may report false positives. Review each finding before acting on it.

Scripts loaded from packages, and the runbooks of version-controlled projects, are not scanned.

# Options

| Option | Default | Description |
|---|---|---|
| `-maxSecretsInScriptsProjects` | 100 | The maximum number of projects whose scripts are scanned. Set to 0 to scan all projects. Step templates and script modules are always all scanned. |
| `-printPotentialSecrets` | false | Include the suspected secret values in the report. Anyone who can read the report will see the values. |

The global `-excludeProjects` and `-excludeProjectsExcept` options also apply.

# Remediation

Move each secret into a sensitive variable, and reference the variable from the script, for example `#{Api.Token}`.

Treat any real secret that was written into a script as exposed: rotate it with the service that issued it. Removing it from the script does not remove it from existing releases and runbook snapshots.

`OctoLintDebugVariablesEnabled` reports projects and library variable sets that turn on debug variable logging with the `OctopusPrintVariables` or `OctopusPrintEvaluatedVariables` variables.

**Severity:** Info (10). Info results are only shown when `octolint` is run with `-minSeverity 10` or lower. See [[Home]] for the severity levels.

# Recommendation

When `OctopusPrintVariables` or `OctopusPrintEvaluatedVariables` is set to `True`, every deployment or runbook run writes all of its variables, before or after evaluation, into the task log. The log then shows values that were never meant to be printed, such as connection strings stored as regular variables, to anyone who can view the deployment.

These variables are intended for one-off troubleshooting, as described in [debug problems with Octopus variables](https://octopus.com/docs/support/debug-problems-with-octopus-variables). A variable that turns them on permanently is usually left over from debugging.

The check reports a variable when its value is `True`, or when its value is an expression, such as `#{Debug.Enabled}`, that may evaluate to true. Scoped values are reported too, and are marked as scoped.

# Options

| Option | Default | Description |
|---|---|---|
| `-maxDebugVariablesProjects` | 100 | The maximum number of projects to check. Set to 0 to check all projects. Library variable sets are always all checked. |

The global `-excludeProjects` and `-excludeProjectsExcept` options also apply.

# Remediation

Remove the `OctopusPrintVariables` and `OctopusPrintEvaluatedVariables` variables once you have finished troubleshooting. When you need the debug output again, turn it on for a single deployment or runbook run rather than for every run.

Review recent deployment logs for any values that should not have been printed. Treat any secret that appears in them as exposed, and rotate it.

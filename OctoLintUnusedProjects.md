`OctoLintUnusedProjects` lists projects that have not performed a deployment in the last 30 days.

**Severity:** Warning (15). Warning results are only shown when `octolint` is run with `-minSeverity 15` or lower. See [[Home]] for the severity levels.

# Recommendation

Projects are measured for licensing purposes. Unused projects may be disabled to prevent them from contributing to licensing costs.

# Remediation

If the project is no longer used it can be disabled.

# Configuration

The number of days since the last task was created associated with a project, which is how `octolint` determines any activity on a project, can be configured with the `-maxDaysSinceLastTask` option.
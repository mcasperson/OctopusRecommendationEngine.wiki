`OctoLintUnusedProjects` lists projects that have not performed a deployment in the last 30 days.

**Severity:** Warning (15).

# Recommendation

Projects are measured for licensing purposes. Unused projects may be disabled to prevent them from contributing to licensing costs.

# Remediation

If the project is no longer used it can be disabled.

# Configuration

The number of days since the last task was created associated with a project, which is how `octolint` determines any activity on a project, can be configured with the `-maxDaysSinceLastTask` option.
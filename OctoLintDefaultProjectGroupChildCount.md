`OctoLintDefaultProjectGroupChildCount` returns a warning if the default project group contains more than 10 projects.

**Severity:** Info (10). Info results are only shown when `octolint` is run with `-minSeverity 10` or lower. See [[Home]] for the severity levels.

# Recommendation

Project groups show the progression of project deployments on the Octopus dashboard. The dashboard can also be filtered to show only a subset of project groups.

Project groups also provide a security boundary with user roles able to be scoped to a project group.

# Remediation

Consider splitting projects into more specific project groups.
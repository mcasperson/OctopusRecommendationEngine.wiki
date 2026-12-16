`OctoLintDuplicatedVariables` returns a warning if project variables have duplicate values.

**Severity:** Info (10). Info results are only shown when `octolint` is run with `-minSeverity 10` or lower. See [[Home]] for the severity levels.

# Recommendation

Projects will often share common values. Copying and pasting these values into each project's individual variables can make it difficult to update them. Library variable sets are a better solution when common variables are shared between many projects.

# Remediation

Consider using library variable sets to define shared variables.

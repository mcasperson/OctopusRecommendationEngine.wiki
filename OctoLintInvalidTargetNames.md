`OctoLintInvalidTargetNames` returns a warning if any deployment targets are named incorrectly, according to a specified regular expression.

**Severity:** Warning (15). The check reports Error (20) if the supplied regular expression is not valid. Warning results are only shown when `octolint` is run with `-minSeverity 15` or lower. See [[Home]] for the severity levels.

# Recommendation

Without established naming conventions, the maintenance of targets can increase cognitive load unnecessarily. Try to create deployment targets with meaningful names so that you can easily see what type of machine they are, and/or where they are geographically located.

# Remediation

Consider changing the deployment target names to valid ones.
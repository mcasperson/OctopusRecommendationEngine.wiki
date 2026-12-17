`OctoLintEmptyProject` warns about any projects with no runbooks and no deployment steps.

**Severity:** Warning (15). Warning results are only shown when `octolint` is run with `-minSeverity 15` or lower. See [[Home]] for the severity levels.

# Recommendation

Every project should either have a deployment process, or one or more runbooks.

# Remediation

Empty projects likely indicate projects that were never properly configured, and should be deleted.
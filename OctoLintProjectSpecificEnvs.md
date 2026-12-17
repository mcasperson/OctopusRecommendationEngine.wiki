`OctoLintProjectSpecificEnvs` checks for environments that are specific to a single project.

**Severity:** Warning (15). Warning results are only shown when `octolint` is run with `-minSeverity 15` or lower. See [[Home]] for the severity levels.

# Recommendation

Environments typically represent high level business processes and copies of infrastructure that deployments progress through. Environments  used by one project may indicate an antipattern, as this can lead to unnecessarily specific environments being created, which in turn can be difficult to manage.

# Remediation

Consider if the project specific environment can be represented with a more general, shared environment.
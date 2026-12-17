`OctoLintTooManySteps` returns a warning if project contains a deployment process contains more than 20 steps.

**Severity:** Warning (15). Warning results are only shown when `octolint` is run with `-minSeverity 15` or lower. See [[Home]] for the severity levels.

# Recommendation

Complex deployments can often involve many steps. But when deployment processes include too many steps, they can become brittle and hard to manage.

# Remediation

Consider if environment specific deployment steps can be moved into runbooks or separate projects.

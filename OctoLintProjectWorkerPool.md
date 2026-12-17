`OctoLintProjectWorkerPool` returns a warning if any project has steps in the deployment process where a worker pool is referenced that is invalid, according to a specified regular expression. 

**Severity:** Warning (15). The check reports Error (20) if the supplied regular expression is not valid. Warning results are only shown when `octolint` is run with `-minSeverity 15` or lower. See [[Home]] for the severity levels.

# Recommendation

Establish an easy-to-understand naming convention for worker pools. For example, name the worker pools to match the purpose, location, and environment. e.g., `Azure Central US Production Worker Pool`.

# Remediation

Consider changing the project's steps which have an invalid worker pool name referenced to one that is valid, according to your desired naming convention.
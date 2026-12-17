`OctoLintUnusedLibraryVariableSets` reports [library variable sets](https://octopus.com/docs/projects/variables/library-variable-sets) that are not used by any project.

**Severity:** Warning (15). Warning results are only shown when `octolint` is run with `-minSeverity 15` or lower. See [[Home]] for the severity levels.

# Recommendation

Library variable sets often hold credentials and connection details shared between projects. A set that no project uses keeps that information around, visible to anyone who can view it, for no purpose, and makes the variables that are in use harder to find.

A library variable set is reported when:

* No project includes it.
* Octopus's usage information for the set lists no projects, releases or runbook snapshots that use it.

Usage that the API key used by `octolint` can't view is treated as use, so a set is only reported when it can be shown to be unused.

Projects record the library variable sets they include outside of Git, so version-controlled projects are taken into account.

Script modules, which are also stored as library variable sets, are not reported.

# Remediation

Confirm with the team that created each reported set that it is no longer needed, then delete it. If it holds credentials, also revoke them with the services that issued them.

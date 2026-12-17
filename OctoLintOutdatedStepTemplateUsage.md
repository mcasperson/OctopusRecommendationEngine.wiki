`OctoLintOutdatedStepTemplateUsage` reports deployment and runbook steps that use an older version of a step template.

**Severity:** Warning (15). Warning results are only shown when `octolint` is run with `-minSeverity 15` or lower. See [[Home]] for the severity levels.

# Recommendation

When a [custom step template](https://octopus.com/docs/projects/custom-step-templates) or [community step template](https://octopus.com/docs/projects/community-step-templates) is changed, the steps that use it keep running the version they were created with until each step is updated. Fixes to the template, including fixes to its scripts, don't reach those steps until then.

The check uses the same information Octopus uses to show that a step template has updates available. Each finding identifies the project, and the runbook if there is one, and the step, along with:

* The name of the step template.
* The version of the template the step uses, and the template's current version.
* For version-controlled projects, the branch, and the release if there is one.

For version-controlled projects, Octopus reports the steps in the most recent release or runbook snapshot, so a step that has been updated in Git is reported until a new release or snapshot is created.

# Remediation

Open each reported step template in the Octopus web portal, review the changes in its latest version, and update the steps that use it to the latest version. For version-controlled projects, commit the updated steps and create a new release or runbook snapshot.

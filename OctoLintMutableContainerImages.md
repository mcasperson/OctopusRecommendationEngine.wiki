`OctoLintMutableContainerImages` reports steps that run in an [execution container](https://octopus.com/docs/projects/steps/execution-containers-for-workers) whose image has no tag, or the `latest` tag.

**Severity:** Warning (15). Warning results are only shown when `octolint` is run with `-minSeverity 15` or lower. See [[Home]] for the severity levels.

# Recommendation

An execution container runs a step's scripts on a worker, and gets the step's variables, including sensitive values and cloud credentials. A tag such as `latest` can be moved to a different image at any time, so whoever can push to the image repository decides what runs in your next deployment. A compromised or mistaken push reaches every deployment that uses the image, and the same release can behave differently each time it is deployed.

The check reads the enabled steps in each project's deployment process and runbooks, and reports execution container images that:

* Have no tag, such as `octopusdeploy/worker-tools`, so they use `latest`.
* Have the `latest` tag.

Images pinned to a digest, such as `octopusdeploy/worker-tools@sha256:…`, or to another tag, aren't reported. Images that come from a variable can't be checked.

The deployment process of a version-controlled project is read from its default branch. The runbooks of version-controlled projects are stored in Git, and aren't checked.

# Options

| Option | Default | Description |
|---|---|---|
| `-maxMutableContainerImagesProjects` | 100 | The maximum number of projects to check. Set to 0 to check all projects. |

The global `-excludeProjects` and `-excludeProjectsExcept` options also apply.

# Warning

Other tags can be moved too. Only a digest guarantees the same image every time. Tags such as `ubuntu.22.04` that follow the newest build of a release aren't reported, but they change in the same way as `latest`.

# Remediation

Pin each image to a version tag, such as `octopusdeploy/worker-tools:6.3.0-ubuntu.22.04`, or to a digest. Update the pinned version deliberately, and test it before deploying to production.

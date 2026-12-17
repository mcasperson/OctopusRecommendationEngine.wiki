`OctoLintBuiltInWorkerEnabled` reports when the [built-in worker](https://octopus.com/docs/infrastructure/workers/built-in-worker) is enabled.

**Severity:** High (50) when steps in the space run on the built-in worker, otherwise Warning (15). Warning results are only shown when `octolint` is run with `-minSeverity 15` or lower. See [[Home]] for the severity levels.

# Recommendation

The built-in worker runs deployment and runbook scripts on the Octopus Server itself. By default, those scripts run as the same account as the Octopus Server, so anyone who can edit a deployment process or runbook can run code on the server, with access to its files, its master key, and its database connection string. From there, they can read every sensitive value Octopus stores and change anything Octopus controls.

The check reads `/api/featuresconfiguration`, and reports if `IsBuiltInWorkerEnabled` is turned on. The built-in worker is enabled by default on self-hosted Octopus Servers. Octopus Cloud disables it.

The Octopus Server only runs steps on the built-in worker when they use the space's default [worker pool](https://octopus.com/docs/infrastructure/workers/worker-pools), the default worker pool is a static pool, and it has no enabled workers. The check looks at the default worker pool of the space being checked:

* If the default worker pool is a static pool with no enabled workers, steps that use it run on the Octopus Server, and the check reports High severity.
* Otherwise, the check reports Warning severity. Steps in this space don't currently run on the built-in worker, but other spaces may, and steps in this space will if the workers in the default worker pool are removed or disabled.

# Warning

The API doesn't say which account the built-in worker runs as. If you keep the built-in worker enabled, check under Configuration > Settings whether it runs as the Octopus Server's account or a separate, low-privileged account.

Reading the features configuration may need permissions the API key used by `octolint` doesn't have, in which case the check reports that it doesn't have permission.

# Remediation

Add at least one [worker](https://octopus.com/docs/infrastructure/workers) to the default worker pool of every space, or make a pool with workers the default, then disable the built-in worker under Configuration > Features.

If you must keep the built-in worker, configure it to run as a dedicated, low-privileged account that can't read the Octopus Server's files or configuration.

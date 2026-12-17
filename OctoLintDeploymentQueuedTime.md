`OctoLintDeploymentQueuedTime` returns a warning if more than 10 tasks were queued for more than a minute.

**Severity:** Warning (15), when 10 or more deployments were queued for longer than a minute. Fewer than that are listed without a warning. Warning results are only shown when `octolint` is run with `-minSeverity 15` or lower. See [[Home]] for the severity levels.

# Recommendation

The Octopus task cap limits how many tasks are executed in parallel. When the task queue exceeds the task cap, tasks wait for their turn to be started. If too many tasks take too long to start, deployments and runbooks can be delayed.

# Remediation

Consider increasing the task cap or adding a HA instance to spread tasks between instances.

`OctoLintTentacleLocalAdmin` reports Windows workers and deployment targets whose Tentacle runs as a local administrator, according to their most recent health check.

**Severity:** Error (20).

# Recommendation

Tentacle runs deployment and runbook scripts as the account its service runs as. When that account is a local administrator, such as the default `Local System` account, any step, script or person able to run a script on the machine gets full control of it, and of anything the machine can reach.

Run Tentacle as a [dedicated account](https://octopus.com/docs/infrastructure/deployment-targets/tentacle/windows/running-tentacle-under-a-specific-user-account) that has only the permissions your deployments need.

The built-in Windows health check reports the account Tentacle runs as, and whether it is a local administrator, with a line like:

```
Running As: WORKGROUP\SYSTEM (Local Administrator: True)
```

The check reads the space's most recent health check tasks, including health checks of whole environments and worker pools, and finds this line in the log of each machine. Only each machine's most recent health check is used, so a machine stops being reported after it has been changed and health checked again.

Each finding includes the account Tentacle runs as, and the health check task that reported it.

# Warning

Some machines can't be checked, and are never reported:

* Linux and SSH machines, which run a different health check script.
* Windows machines whose [machine policy](https://octopus.com/docs/infrastructure/deployment-targets/machine-policies#custom-health-check-scripts) uses a custom health check script that doesn't write the `Running As` line.
* Machines that are not included in the health checks the check reads. Machine policies health check machines regularly, so recent health checks usually include every machine, but a machine that hasn't been health checked recently, such as a disabled machine, may be missed.

# Options

| Option | Default | Description |
|---|---|---|
| `-maxLocalAdminHealthChecks` | 100 | The maximum number of recent health check tasks to read. Set to 0 to read all health checks. |

# Remediation

Create a dedicated account for Tentacle, give it only the permissions your deployments need, and [change the Tentacle service to run as that account](https://octopus.com/docs/infrastructure/deployment-targets/tentacle/windows/running-tentacle-under-a-specific-user-account). Then run a health check on the machine to confirm the new account is not a local administrator.

If some deployments genuinely need administrator rights, consider running them on a separate, dedicated set of machines, so that the rest of your workers and targets can run with fewer permissions.

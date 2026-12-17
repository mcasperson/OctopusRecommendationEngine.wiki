`OctoLintOutdatedTentacles` reports workers and deployment targets whose Tentacle the Octopus Server says should be upgraded.

**Severity:** Warning (15). Warning results are only shown when `octolint` is run with `-minSeverity 15` or lower. See [[Home]] for the severity levels.

# Recommendation

Tentacle updates include security fixes, so an outdated Tentacle can leave a machine exposed to known issues. Tentacles that fall too far behind the Octopus Server are also no longer supported.

Each time the Octopus Server health checks a machine, it records the Tentacle's version and whether it should be upgraded. The check reports the server's own assessment, rather than comparing versions itself:

| Finding | Meaning |
|---|---|
| `tentacle-upgrade-required` | The Octopus Server reports that the Tentacle must be upgraded. |
| `tentacle-upgrade-suggested` | The Octopus Server suggests upgrading the Tentacle. |

Each finding includes the installed Tentacle version, and notes when automatic upgrades are blocked for the machine.

Upgrades that only add patch releases are not reported.

# Warning

The check relies on the version details the Octopus Server recorded at each machine's most recent health check, so a machine that was upgraded since then is reported until it is health checked again.

Some machines are never reported:

* Machines without a Tentacle, such as SSH targets and cloud targets.
* Disabled machines, because they aren't health checked, so their version details may be out of date.

# Remediation

Upgrade the Tentacle on each reported machine. You can upgrade Tentacles from the Octopus web portal, from the machine's page or from the worker pool or environment that contains it, or install the latest Tentacle on the machine directly.

To keep Tentacles up to date automatically, configure the machine updates settings in the [machine policy](https://octopus.com/docs/infrastructure/deployment-targets/machine-policies) used by your workers and targets. If a finding notes that automatic upgrades are blocked for a machine, either upgrade it manually, or remove the block so it can be upgraded with the others.

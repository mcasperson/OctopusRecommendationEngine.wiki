`OctoLintDeploymentQueuedByAdmin` warns of any deployments that were initiated by an admin user.

**Severity:** Error (20).

# Recommendation

Octopus provides many roles to represent typical responsibilities in a deployment pipeline. Admin users initiating deployments may indicate that deployment responsibilities are not reflected in the Octopus RBAC configuration.

This is like a Windows administrator or Linux root account being used for day to day operations.

# Remediation

Consider creating users with restricted permissions to perform deployments.

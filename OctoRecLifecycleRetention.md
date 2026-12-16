`OctoRecLifecycleRetention` returns a warning if lifecycles are configured to retain all items.

**Severity:** Warning (15).

# Recommendation

Lifecycle retention rules provide the option specify that resources like releases and packages are retained for a certain amount of time or retain the last specified number of resources. Lifecycles can also be configured to retain resources indefinitely.

Retaining resources indefinitely is inefficient and can introduce performance issues over time.

# Remediation

Consider changing the lifecycle rules to not retain all resources.
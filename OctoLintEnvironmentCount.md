`OctoLintEnvironmentCount` returns a warning if there are more than 10 environments in a space.

**Severity:** Warning (15). Warning results are only shown when `octolint` is run with `-minSeverity 15` or lower. See [[Home]] for the severity levels.

# Recommendation

At a high level, environments are used to model business processes and group distinct copies of infrastructure. 

Environments typically represent copies of infrastructure that deployments progress through as they gain more stability and confidence that changes are ready to be exposed to end users. Teams may have special responsibilities for given environments e.g. only product owners can approve production deployments.

# Remediation

Too many environments may indicate that environments are being used to model concepts at too low a level. Examples may include project, region, or customer specific environments.

Consider using tenants to represent concepts such as customers, users, or regions.

# Further Reading
* [Octopus Best Practices](https://octopus.com/docs/getting-started/best-practices/environments-and-deployment-targets-and-roles#environments)


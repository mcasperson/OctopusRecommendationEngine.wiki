`OctoLintPotentialPII` reports personally identifiable information (PII), such as email addresses, phone numbers, credit card numbers and national identity numbers, stored in plain text in variables or printed in deployment logs.

**Severity:** Severe (80).

# Recommendation

PII stored in a regular variable, or printed in a deployment log, can be read by anyone who can view the variable or the deployment. Deployment configuration and logs rarely need personal information, and keeping it there can conflict with privacy regulations.

The check scans:

* Project variables, including the variables that version-controlled projects store in Git, on the default branch.
* Library variable sets.
* Tenant variables.
* The logs of the most recent deployments.

Sensitive variables are skipped, because Octopus never returns their values.

PII is detected with [alcatraz](https://github.com/hoophq/alcatraz), which recognizes more than 50 types of PII from many countries. Detection runs entirely within `octolint`; nothing is sent to an external service. Each finding reports its type using an alcatraz [entity code](https://pkg.go.dev/github.com/hoophq/alcatraz/entities), such as `EMAIL_ADDRESS`, `PHONE_NUMBER` or `CREDIT_CARD`. Values verified by a checksum, such as credit card numbers, are reported with the most confidence.

To reduce noise in deployment data:

* Dates, URLs and IP addresses are not reported by default, because they appear throughout deployment configuration and logs.
* Phone numbers are only reported when they are labelled, for example `Support.Phone = +1 415 555 0132`, because logs contain many other 10 digit numbers, such as timestamps.
* US Social Security numbers in deployment logs are only reported when they are written with separators, such as `078-05-1120`, because logs contain many other 9 digit numbers, such as byte counts.
* Package references that look like email addresses, such as `airflow@7.13.2`, and ServiceNow record numbers, such as `CHG0030001`, are ignored.

By default, the report lists where the PII was found and its type, but not the value itself, because reports are often shared or saved to files.

# Warning

The check looks for values that resemble PII, so it may report false positives. Review each finding before acting on it.

# Options

| Option | Default | Description |
|---|---|---|
| `-maxPotentialPIIProjects` | 100 | The maximum number of projects to scan. Set to 0 to scan all projects. |
| `-maxPotentialPIITenants` | 100 | The maximum number of tenants to scan. Set to 0 to scan all tenants. |
| `-maxPotentialPIIDeploymentLogs` | 50 | The maximum number of recent deployment logs to scan. Set to 0 to scan all deployment logs. |
| `-potentialPIIMinScore` | 0.5 | The minimum confidence, from 0 to 1, for PII to be reported. A value verified by a checksum scores 1. |
| `-potentialPIIIgnoreTypes` | `DATE_TIME,URL,IP_ADDRESS` | A comma separated list of [entity codes](https://pkg.go.dev/github.com/hoophq/alcatraz/entities) not to report, for example `DATE_TIME,URL,IP_ADDRESS,EMAIL_ADDRESS`. |
| `-printPotentialPII` | false | Include the suspected PII values in the report. Anyone who can read the report will see the values. |

The global `-excludeProjects` and `-excludeProjectsExcept` options also apply.

# Remediation

Remove PII from variables where it isn't needed. If a deployment genuinely needs a personal value, such as a contact email address, store it in a [sensitive variable](https://octopus.com/docs/projects/variables/sensitive-variables) so it is encrypted and masked in logs.

For PII found in deployment logs, find the step that printed the value and change the script or tool so it no longer writes it to the output. Existing deployment logs are kept until they are deleted by a [retention policy](https://octopus.com/docs/administration/retention-policies).

If a type of PII is always a false positive in your deployments, exclude it with `-potentialPIIIgnoreTypes`.

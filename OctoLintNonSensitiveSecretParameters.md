`OctoLintNonSensitiveSecretParameters` reports template parameters whose names suggest secrets, but that aren't sensitive.

**Severity:** Warning (15). Warning results are only shown when `octolint` is run with `-minSeverity 15` or lower. See [[Home]] for the severity levels.

# Recommendation

Template parameters define values that are filled in later:

* [Step template](https://octopus.com/docs/projects/custom-step-templates) parameters are filled in by each step that uses the template.
* Project variable templates are filled in by each tenant connected to the project.
* Library variable set variable templates define common variables, filled in by each tenant.

Each parameter's control type decides how every value entered for it is stored. A parameter with the Sensitive/password box control type stores its values as secrets: encrypted, never shown again, and masked in task logs. A parameter with the single-line or multi-line text control type stores its values in plain text, where anyone who can view the step or tenant can read them. Values in step properties are also copied into every release snapshot.

So a step template with an `ApiKey` parameter defined as text means every step that uses it, in every project, stores the API key in plain text. Fixing the template's control type fixes every use.

The check reads the parameters of step templates, project variable templates and library variable set variable templates. It reports single-line and multi-line text parameters whose name or label contains a word such as `password`, `secret`, `token`, `apikey`, `privatekey`, `accesskey`, `credential` or `connectionstring`. Parameters with other control types, such as checkboxes and drop-down lists, can't hold a secret and aren't reported.

Each finding says whether the parameter has a default value, which is also stored in plain text. The default value itself is never included in the report.

# Warning

The check is based on names, so it can report a parameter whose values aren't secret, such as a token type, and miss a secret with an ordinary name.

# Remediation

Change each reported parameter's control type to Sensitive/password box. Changing the control type doesn't change values that have already been entered, so re-enter the value in each step, or for each tenant, that uses the parameter. Remove any secret from the parameter's default value, and rotate secrets that were stored in plain text.

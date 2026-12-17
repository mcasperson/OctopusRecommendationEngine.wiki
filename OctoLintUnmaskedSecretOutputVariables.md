`OctoLintUnmaskedSecretOutputVariables` reports scripts that set an [output variable](https://octopus.com/docs/projects/variables/output-variables) that appears to hold a secret without marking it sensitive.

**Severity:** Error (20).

# Recommendation

Scripts pass values to later steps with output variables. A script that creates a password, requests a token, or reads a connection string often passes it on this way.

Octopus only treats an output variable as a secret when the script marks it sensitive. Otherwise, its value is stored in plain text with the deployment, where anyone who can view the deployment can see it, and it isn't masked in task logs, so any later step that prints it, or a debug log, shows the secret.

The check reads the inline scripts in each project's deployment process and runbooks, in step templates, and in script modules. It reports each call that sets an output variable without marking it sensitive, when the variable's name contains a word such as `password`, `secret`, `token`, `apikey`, `privatekey`, `accesskey`, `credential` or `connectionstring`. Each finding includes the variable's name and the line of the script.

The forms of the call, and how each marks the variable sensitive, are:

| Language | Not sensitive | Sensitive |
|---|---|---|
| PowerShell | `Set-OctopusVariable -name "Password" -value $value` | `Set-OctopusVariable -name "Password" -value $value -sensitive` |
| Bash | `set_octopusvariable "Password" "$value"` | `set_octopusvariable "Password" "$value" -sensitive` |
| Python | `set_octopusvariable("Password", value)` | `set_octopusvariable("Password", value, True)` |
| C# | `SetVariable("Password", value);` | `SetVariable("Password", value, true);` |

# Options

| Option | Default | Description |
|---|---|---|
| `-maxUnmaskedSecretOutputVariablesProjects` | 100 | The maximum number of projects whose scripts are checked. Set to 0 to check all projects. Step templates and script modules are always checked. |

The global `-excludeProjects` and `-excludeProjectsExcept` options also apply.

# Warning

The check is based on variable names, so it can report a variable whose value isn't secret, and miss a secret with an ordinary name. Variables whose name comes from another variable, such as `Set-OctopusVariable -name $name`, can't be checked.

Scripts loaded from packages or Git repositories aren't checked. The deployment process of a version-controlled project is read from its default branch. The runbooks of version-controlled projects are stored in Git, and aren't checked.

# Remediation

Mark each reported output variable sensitive, using the forms above. Then review past deployments that set the variable: their task logs and output variables may show the secret, so rotate it if anyone who shouldn't have seen it could have.

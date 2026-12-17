`OctoLintInsecureIntegrations` reports enabled integrations that connect over HTTP.

**Severity:** Error (20).

# Recommendation

Octopus integrates with change management and issue tracking services, and sends credentials with every request to them:

| Integration | Credentials |
|---|---|
| [ServiceNow](https://octopus.com/docs/approvals/servicenow) | Username and password, and OAuth client secret |
| [Jira Service Management](https://octopus.com/docs/approvals/jira-service-management) | API token |
| [Jira](https://octopus.com/docs/releases/issue-tracking/jira) | Password or API token |
| [Azure DevOps](https://octopus.com/docs/releases/issue-tracking/azure-devops) | Personal access token |

Over HTTP, anyone who can see or intercept the connection can read those credentials, and read or change what is sent and received. For ServiceNow and Jira Service Management, that includes the change requests that decide whether a deployment to production may proceed. Octopus accepts HTTP URLs for these integrations.

The check reads the settings of each integration from `/api/configuration/<integration>/values`, and reports each enabled integration, or integration connection, whose URL starts with `http://`. Credentials in a URL are replaced with `REDACTED` in the report.

# Warning

Integrations that aren't installed on the server are skipped. Integrations whose settings the API key used by `octolint` can't read are named in the result as not checked.

# Remediation

Change each reported URL to HTTPS. Because the credentials may have been sent in plain text, rotate them: the ServiceNow password and OAuth client secret, the Jira or Jira Service Management API token, or the Azure DevOps personal access token.

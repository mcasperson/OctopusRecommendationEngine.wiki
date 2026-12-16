`OctoLintGitHubApiKeys` reports API keys whose name or description suggests they are used by GitHub or GitHub Actions.

**Severity:** Error (20).

# Recommendation

An API key used by GitHub Actions is usually stored as a GitHub secret. It is a long-lived credential: anyone who can change a workflow, or read the repository's secrets, can use it, and it keeps working until it expires or is revoked.

GitHub Actions can instead authenticate to Octopus with [OpenID Connect (OIDC)](https://octopus.com/docs/api/authentication/openid-connect/github-actions). An Octopus [service account](https://octopus.com/docs/security/users-and-teams/service-accounts) is configured to trust the tokens GitHub issues to workflow runs from specific repositories, branches or environments. Each workflow run signs in with a short-lived token, and no API key is stored in GitHub.

The check searches the purpose of each API key, which Octopus uses as the key's name and description, for phrases that link it to GitHub or GitHub Actions. Phrases are matched regardless of case:

* `GitHub`, `Git Hub` or `Git-Hub`, which also matches `GitHub Actions`.
* `GHA` or `GH Actions`, as whole words.
* `.github/workflows`, the folder that contains GitHub Actions workflows.

`Actions` or `workflow` on their own are not matched, because they also describe Octopus runbooks and other CI systems.

Each finding includes the key's purpose, the user or service account that owns it, when the key was last used if Octopus knows, and when it expires. The key itself is never read or reported.

API keys owned by disabled users are not reported, because they can't be used.

# Warning

The check relies on the purpose entered when each key was created. A key used by GitHub Actions whose purpose doesn't mention GitHub is not reported, and a key that mentions GitHub for another reason is.

# Remediation

Replace each reported API key with GitHub Actions OpenID Connect, as described in [using OpenID Connect with GitHub Actions](https://octopus.com/docs/api/authentication/openid-connect/github-actions).

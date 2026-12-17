`OctoLintInsecureGitRepositories` reports Git repositories that projects use over HTTP, or that have credentials in their URL.

**Severity:** Error (20).

# Recommendation

Projects use Git repositories in two ways: [version-controlled projects](https://octopus.com/docs/projects/version-control) store their deployment process, runbooks and variables in a repository, and steps can pull scripts, manifests and other files from a repository when they run. Octopus doesn't check the scheme of these repository URLs.

Over HTTP, anyone who can see or intercept the connection can read the Git credentials, and read or change what is fetched: the deployment process itself, or the scripts and manifests that get deployed.

A user name and password, or an access token, in a URL such as `https://user:token@github.com/org/repo.git` bypasses [Git credentials](https://octopus.com/docs/infrastructure/git-credentials). It is shown in plain text to anyone who can view the project, and is copied into every release.

The check reads:

* The repository URL of each version-controlled project.
* The repositories each step pulls files from, in each project's deployment process and runbooks. The deployment process of a version-controlled project is read from its default branch. The runbooks of version-controlled projects are stored in Git, and aren't checked.

It reports URLs that:

* Start with `http://`.
* Have a user name and password in them.
* Have a user name in them. Services such as GitHub accept an access token as the user name.

SSH URLs, such as `git@github.com:org/repo.git`, always have a user name, and aren't reported. URLs that come from a variable, such as `#{GitRepositoryUrl}`, can't be checked.

Credentials are replaced with `REDACTED` in the report, so the report doesn't leak them.

# Options

| Option | Default | Description |
|---|---|---|
| `-maxInsecureGitRepositoriesProjects` | 100 | The maximum number of projects to check. Set to 0 to check all projects. |

The global `-excludeProjects` and `-excludeProjectsExcept` options also apply.

# Remediation

Change each repository URL to use HTTPS or SSH. Store credentials as Git credentials, or in the project's version control settings, rather than in the URL.

Revoke any password or access token that was in a URL, because it was visible to anyone who could view the project, and may be in old releases.

`OctoLintUnrestrictedGitCredentials` reports [Git credentials](https://octopus.com/docs/infrastructure/git-credentials) that can be used with any repository, because their repository restrictions are turned off.

**Severity:** High (50).

# Recommendation

A Git credential's repository restrictions list the repositories it can be used with. Octopus refuses to use a credential with any other repository. When the restrictions are turned off, the credential can be used with any repository URL.

That means anyone who can change the version control settings of a project could point a project that uses the credential at a Git server they control, and Octopus would send the credential to that server. Restricting each credential to the repositories that need it prevents this.

Each finding includes the type of credential, such as a username and password or an SSH key, and the projects that use it. The credential's secret is never read or reported.

A credential with restrictions turned on but no allowed repositories can't be used with any repository, so it is not reported.

# Remediation

Edit each reported credential in the Octopus web portal, turn on repository restrictions, and add the repositories it is used with. Each finding lists the projects that use the credential, to help identify those repositories. An allowed repository can be a single repository URL, or a URL ending in a `*` wildcard to match every repository under it, such as `https://github.com/example/*`. The wildcard can only appear at the end of the URL.

If a credential is not used by any project, consider deleting it.

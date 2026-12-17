`OctoLintBroadOidcIdentities` reports service account [OIDC identities](https://octopus.com/docs/octopus-rest-api/openid-connect) whose subjects use wildcards to match many workloads.

**Severity:** High (50).

# Recommendation

An OIDC identity lets a workload, such as a GitHub Actions workflow, sign in to Octopus as a [service account](https://octopus.com/docs/security/users-and-teams/service-accounts) with a token from an identity provider instead of an API key. Octopus accepts a token when its issuer, audience and subject match the identity. The subject, and the values of claim conditions, can use `*` to match any characters and `?` to match one character.

A subject with a wildcard in the wrong place matches far more than the workload that needs access. Anyone who can get a matching token, such as by running a workflow in any matching repository, can sign in as the service account and use the permissions of its teams.

The check reads the OIDC identities of every active service account, and reports subjects that:

* Are only wildcards, such as `*`, so they match any subject from the issuer.
* Start with a wildcard, such as `*:ref:refs/heads/main`, so they match subjects with any prefix.
* Are [GitHub Actions](https://octopus.com/docs/octopus-rest-api/openid-connect/github-actions) subjects with a wildcard in the repository owner or name, such as `repo:*` or `repo:my-org/*`, so they match many repositories.

A wildcard after the repository, such as `repo:my-org/my-repo:*`, matches any branch or environment of a single repository, and isn't reported.

An identity isn't reported if a claim condition on the `repository` or `repository_id` claim limits it to exact repositories. Claim conditions on other claims aren't taken into account, so review those findings to decide whether the conditions limit the identity enough.

Each finding includes the identity's issuer and audience. For issuers such as Google, the audience limits which client's tokens are accepted, but any account that can sign in to that client gets a matching token.

# Warning

Reading service accounts and their OIDC identities needs permission to view users. Service accounts whose identities the API key used by `octolint` can't read are skipped.

# Remediation

Make each subject match only the workload that needs access, such as `repo:my-org/my-repo:ref:refs/heads/main` or `repo:my-org/my-repo:environment:Production`. If a subject must use a wildcard, add a claim condition that limits it, such as on the `repository` claim. For [other issuers](https://octopus.com/docs/octopus-rest-api/openid-connect/other-issuers), use the subject of the specific workload or account, rather than `*`.

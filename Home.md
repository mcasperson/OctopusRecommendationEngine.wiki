Welcome to the Octopus Recommendation Engine (octolint) wiki!

Here you will find documentation on the checks performed by octolint, as well as suggested remediation steps.

## Severity

Each check reports a severity when it finds a problem. Results are included in the report when their severity is at least the `-minSeverity` option, which defaults to 20 (Error).

| Severity | Level |
|---|---|
| Critical | 100 |
| Severe | 80 |
| High | 50 |
| Error | 20 |
| Warning | 15 |
| Info | 10 |

Warning and Info results are hidden by default. Run `octolint` with `-minSeverity 15` to include warnings, or `-minSeverity 10` to include warnings and info. When nothing is reported at the minimum severity, `octolint` says how many checks reported warnings, and how to include them. In JSON output, this is the `message` field.

A check that finds no problems reports a severity of 0. A check that can't run because the API key doesn't have permission reports 5, and a check that fails to run reports Error (20).

## Security Checks

* [[OctoLintUnrotatedAccounts]]
* [[OctoLintDeploymentQueuedByAdmin]]
* [[OctoLintPerpetualApiKeys]]
* [[OctoLintSharedGitUsername]]
* [[OctoLintInsecureK8sTargets]]
* [[OctoLintInsecureFeedsTargets]]
* [[OctoLintInsecureWebhookUrls]]
* [[OctoLintSha1CertificatesCheck]]
* [[OctoLintStaticCloudCredentials]]
* [[OctoLintWebPortalSecurity]]
* [[OctoLintDebugVariablesEnabled]]
* [[OctoLintPotentialSecrets]]
* [[OctoLintPotentialPII]]
* [[OctoLintUnusedUsers]]
* [[OctoLintTentacleLocalAdmin]]
* [[OctoLintEveryoneTeamRoles]]
* [[OctoLintOutdatedTentacles]]
* [[OctoLintUnrestrictedGitCredentials]]
* [[OctoLintGitHubApiKeys]]
* [[OctoLintUnscopedAccounts]]
* [[OctoLintUnusedAccounts]]
* [[OctoLintUnscopedCertificates]]
* [[OctoLintTooManyAdministrators]]
* [[OctoLintSecretsInScripts]]
* [[OctoLintStaticFeedCredentials]]
* [[OctoLintUnrotatedFeedCredentials]]
* [[OctoLintUnscopedSensitiveVariables]]
* [[OctoLintDeprecatedSshAlgorithms]]
* [[OctoLintAuthProviderIgnoresTlsErrors]]
* [[OctoLintOAuthRedirectAllowlistDisabled]]
* [[OctoLintSha1TentacleCertificatesAllowed]]
* [[OctoLintBroadOidcIdentities]]
* [[OctoLintBuiltInWorkerEnabled]]
* [[OctoLintInsecureGitRepositories]]
* [[OctoLintOidcServiceAccountApiKeys]]
* [[OctoLintUnrestrictedDeploymentTeams]]
* [[OctoLintOidcAccountSubjectWithoutEnvironment]]
* [[OctoLintUnrestrictedManualInterventions]]
* [[OctoLintMutableContainerImages]]
* [[OctoLintSmtpCredentialsWithoutTls]]
* [[OctoLintInsecureIntegrations]]
* [[OctoLintAiAgentAdministrators]]
* [[OctoLintUnmaskedSecretOutputVariables]]
* [[OctoLintScriptRegex]]
* [[OctoLintRepeatedFailedLogins]]
* [[OctoLintNonSensitiveSecretParameters]]
* [[OctoLintProductionPromptedVariables]]

## Organization Checks

* [[OctoLintEnvironmentCount]]
* [[OctoLintDefaultProjectGroupChildCount]]
* [[OctoLintEmptyProject]]
* [[OctoLintUnusedVariables]]
* [[OctoLintDuplicatedVariables]]
* [[OctoLintTooManySteps]]
* [[OctoRecLifecycleRetention]]
* [[OctoLintUnusedTargets]]
* [[OctoLintProjectSpecificEnvs]]
* [[OctoLintDirectTenantReferences]]
* [[OctoLintProjectGroupsWithExclusiveEnvironments]]
* [[OctoLintUnhealthyTargets]]
* [[OctoLintUnusedProjects]]
* [[OctoLintUnusedTenants]]
* [[OctoLintOutdatedStepTemplateUsage]]
* [[OctoLintUnusedLibraryVariableSets]]

## Performance Checks

* [[OctoLintDeploymentQueuedTime]]

## Naming Checks

* [[OctopusProjectContainerImageRegex]]
* [[OctopusInvalidVariableNameCheck]]
* [[OctoLintInvalidTargetNames]]
* [[OctoLintInvalidTargetRoles]]
* [[OctoLintProjectReleaseTemplate]]
* [[OctoLintProjectWorkerPool]]
* [[OctoLintInvalidLifecycleNames]]
* [[OctoLintProjectDefaultStepNames]]
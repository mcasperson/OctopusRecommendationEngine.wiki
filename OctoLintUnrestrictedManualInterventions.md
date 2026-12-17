`OctoLintUnrestrictedManualInterventions` reports [Manual Intervention](https://octopus.com/docs/projects/built-in-step-templates/manual-intervention-and-approvals) steps that anyone, or any AI agent, can approve.

**Severity:** Warning (15). Warning results are only shown when `octolint` is run with `-minSeverity 15` or lower. See [[Home]] for the severity levels.

# Recommendation

A Manual Intervention step pauses a deployment or runbook run until someone approves it. It is often the control that stops a deployment reaching production without review. The check reports steps where that control is weaker than it looks:

* **No responsible teams.** Without responsible teams, anyone with permission to respond to manual interventions can approve the step, including the person who started the deployment. The approval then doesn't separate the person deploying from the person approving.
* **AI agents aren't blocked.** AI agents, such as those connected through MCP or the API, can respond to manual interventions unless the step's Block AI agents setting is on. It is off by default, so an AI agent can approve a deployment it started.

The check reads the enabled Manual Intervention steps in each project's deployment process and runbooks, and reports each step with either problem. The deployment process of a version-controlled project is read from its default branch. The runbooks of version-controlled projects are stored in Git, and aren't checked.

A Block AI agents value that comes from a variable blocks AI agents unless it is `False` at run time, so it isn't reported.

# Options

| Option | Default | Description |
|---|---|---|
| `-maxUnrestrictedManualInterventionsProjects` | 100 | The maximum number of projects to check. Set to 0 to check all projects. |

The global `-excludeProjects` and `-excludeProjectsExcept` options also apply.

# Warning

Steps that only run in development or test environments are reported too. Decide whether those approvals need the same controls.

# Remediation

In each reported step, choose the teams responsible for approving it, and don't include the people who start deployments, so that someone else approves each one. Turn on Block AI agents, so that a person approves each deployment.

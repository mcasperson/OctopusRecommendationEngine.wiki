`OctoLintRepeatedFailedLogins` reports usernames and IP addresses with many failed sign-ins in the audit log.

**Severity:** Error (20).

# Recommendation

Octopus records every failed sign-in in the audit log, with the username that was tried and the IP address it came from. Failed sign-ins with an API key are recorded too, with the key masked, such as `API-ABC123XXXXXXXXXXXXXXX`.

Octopus slows down repeated failures, and blocks them for 10 minutes at a time, but it doesn't alert anyone. Slow password guessing, spread out to stay under those limits, doesn't stand out in the Octopus web portal. Steady failures from one address usually mean a script, integration or agent still using a revoked, expired or leaked credential, which someone should find and fix.

The check reads the `LoginFailed` audit events from the last 7 days, and reports:

* Each username with more than 20 failed sign-ins, with the IP addresses they came from, most frequent first.
* Each IP address with more than 20 failed sign-ins, with the usernames tried from it, most frequent first.

Each finding includes how many failed sign-ins there were, and when the first and last happened. A single source trying a single username is reported both by username and by IP address.

# Options

| Option | Default | Description |
|---|---|---|
| `-maxFailedLogins` | 20 | The number of failed sign-ins for one username, or from one IP address, allowed before it is reported. |
| `-failedLoginsDays` | 7 | How many days of failed sign-ins are read from the audit log. |

# Warning

At most the latest 10,000 failed sign-ins are read. If there were more, the result says so.

Reading the audit log needs the EventView permission. Some failed sign-ins, such as those for the `system` username, may come from tools or services that sign in automatically, rather than from people.

# Remediation

For each reported username or IP address, find out where the sign-ins come from:

* If they come from a script, integration or agent, update it to use a valid credential, such as a new API key or an [OIDC identity](https://octopus.com/docs/octopus-rest-api/openid-connect), and revoke the old credential if it may have leaked.
* If they come from an address that shouldn't reach Octopus, block it at your firewall or reverse proxy.
* If they target a real user's account, make sure that user has a strong password, or signs in through a single sign-on provider with multi-factor authentication.

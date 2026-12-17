`OctoLintOAuthRedirectAllowlistDisabled` reports when the Octopus OAuth authorization server doesn't enforce its redirect URI allowlist.

**Severity:** High (50).

# Recommendation

Octopus includes an OAuth authorization server that tools, such as IDE extensions and AI agents, use to sign in to Octopus on a user's behalf. When a user approves a sign in, Octopus sends an authorization code to the client's redirect URI, and the client exchanges the code for access to Octopus.

The redirect URI allowlist limits the hosts that authorization codes can be sent to. With the allowlist turned off, a client can redirect to any host, so an attacker can send a user a sign in link that delivers the authorization code to a site the attacker controls, and then use it to act as that user.

The check reads `/api/configuration/authorization-server/values`, and reports if `IsRedirectUriAllowlistEnabled` is turned off. The allowlist is enforced by default, so a finding means someone turned it off.

Redirects to localhost are controlled by a separate setting, and aren't reported.

# Warning

Older versions of Octopus don't have an OAuth authorization server, and the check passes on them.

# Remediation

In the Authorization Server settings, add the hosts your OAuth clients redirect to under Allowed redirect URI hosts, then turn on Enforce the redirect URI allowlist. Each entry matches only that exact host, not its subdomains.

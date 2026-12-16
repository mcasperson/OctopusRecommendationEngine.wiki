`OctoLintWebPortalSecurity` reports web portal settings that weaken the browser protections Octopus sends in its [HTTP security headers](https://octopus.com/docs/security/http-security-headers).

**Severity:** High (50).

# Recommendation

Octopus sends response headers that tell browsers how to protect users of the web portal. The check reports these settings:

| Finding | Setting | Why it matters |
|---|---|---|
| `cors-allows-all-origins` | The CORS whitelist contains `*` | Any website can make API requests from a signed in user's browser and read the responses. |
| `framing-allowed-from-any-site` | X-Frame-Options is `None` and the allow-from value is `*` | Octopus sends no X-Frame-Options header, so any site can embed the portal in a page, which allows clickjacking. |
| `csp-disabled` | The Content-Security-Policy header is turned off | Removes a defense against cross-site scripting. It is on by default, but servers upgraded from old versions may have it off. |
| `hsts-disabled` | The Strict-Transport-Security (HSTS) header is turned off | Browsers can be downgraded from HTTPS to HTTP. It is off by default. |
| `hsts-max-age-too-short` | The HSTS max-age is less than six months | The protection lapses quickly. The default is one year. |
| `insecure-referrer-policy` | The Referrer-Policy is `unsafe-url` or `no-referrer-when-downgrade` | Full Octopus URLs are sent to other sites. The default is `no-referrer`. |

HSTS is only reported when Octopus is reached over HTTPS. If the HSTS setting is off but an Octopus response includes the header anyway, for example because Octopus Cloud or a reverse proxy adds it, HSTS is not reported.

# Warning

These are server-wide settings, so the API key used by `octolint` needs permission to view the server configuration. Without it, the check reports that it does not have permission to run.

# Remediation

Change the settings in the Octopus web portal under **Configuration > Settings > Web Portal**:

* Replace `*` in the CORS whitelist with the specific origins that need access, or leave it empty to turn CORS off.
* Set X-Frame-Options to `SameOrigin` or `Deny`.
* Turn on the Content-Security-Policy header.
* Turn on HSTS, with a max-age of at least six months, once you are sure the server will always be reached over HTTPS.
* Set the Referrer-Policy to `no-referrer`.

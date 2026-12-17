`OctoLintSmtpCredentialsWithoutTls` reports when the Octopus Server signs in to its SMTP server with a username and password without requiring TLS.

**Severity:** Error (20).

# Recommendation

Octopus sends email, such as [email notification steps](https://octopus.com/docs/projects/built-in-step-templates/email-notifications) and subscription digests, through the SMTP server in its SMTP settings. The Use SSL/TLS setting (`EnableSsl`) is off by default.

With it off, Octopus only encrypts the connection if the SMTP server offers STARTTLS. Anyone on the network path between Octopus and the SMTP server can remove that offer. And if the TLS handshake fails, Octopus deliberately retries with no encryption at all. Either way, the SMTP username and password, and the emails, which describe deployments and may contain variable values, are sent in plain text.

The check reads `/api/smtpconfiguration`, and reports when an SMTP host is set, `EnableSsl` is off, and Octopus signs in with a username and password.

These aren't reported:

* SMTP with Google or Azure OAuth credentials.
* SMTP without credentials.
* SMTP servers on the Octopus Server itself, such as `localhost`, because their traffic doesn't leave the machine.

# Remediation

Turn on Use SSL/TLS in the SMTP settings, and set the port to one the SMTP server supports with TLS, usually 465 or 587. Send a test email to confirm it works. If the SMTP password may have been sent in plain text, change it.

Where the email provider supports it, use OAuth credentials instead of a password.

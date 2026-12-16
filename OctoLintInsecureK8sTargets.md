`OctoLintInsecureK8sTargets` returns a warning about Kubernetes targets that call insecure (or HTTP) URLs or ignore certificate validation.

**Severity:** Error (20).

# Recommendation

Requests to HTTP URLs are insecure and may expose information to third parties.

# Remediation

Ensure all Kubernetes targets use secure HTTPS URLs and do not skip TLS validation.
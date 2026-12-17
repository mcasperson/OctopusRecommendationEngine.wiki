`OctoLintScriptRegex` reports lines of inline scripts that match a regular expression you supply. It only runs when the `-scriptRegex` option is set.

**Severity:** Error (20) for each matching line. The check also reports Error (20) if the supplied regular expression is not valid.

# Recommendation

Use this check to enforce rules about what scripts may contain, such as not turning off TLS certificate checks, or not running code downloaded from the internet. Each line that matches is reported, with where the script is and the line number.

The check reads the inline scripts in each project's deployment process and runbooks, in step templates, and in script modules. This includes the pre-deployment, deployment and post-deployment scripts of package steps. The regular expression is matched against each line of a script separately, so it can't match text that spans lines.

The regular expression uses [Go's syntax (RE2)](https://github.com/google/re2/wiki/Syntax). It is case sensitive unless it starts with `(?i)`, and it doesn't support lookahead or lookbehind. To check for several things at once, join regular expressions with `|`.

# Options

| Option | Default | Description |
|---|---|---|
| `-scriptRegex` | none | The regular expression matched against each line of each script. The check only runs when this is set. |
| `-maxScriptRegexProjects` | 100 | The maximum number of projects whose scripts are checked. Set to 0 to check all projects. Step templates and script modules are always checked. |

The global `-excludeProjects` and `-excludeProjectsExcept` options also apply.

Set the regular expression on the command line in single quotes:

```bash
octolint -url https://example.octopus.app -apiKey API-XXXX -space Spaces-1 -scriptRegex '(?i)\bcurl\b.*\s(?-i:-[a-zA-Z]*k[a-zA-Z]*)\b|--insecure\b'
```

Or in the `octolint.yaml` configuration file, also in single quotes:

```yaml
scriptRegex: '(?i)\bcurl\b.*\s(?-i:-[a-zA-Z]*k[a-zA-Z]*)\b|--insecure\b'
```

# Examples

These regular expressions are tested with the check. None of them contain quote characters, so each can be used in single quotes as shown above.

## Scripts that turn off TLS certificate checks

Deployment scripts carry sensitive variables and cloud credentials, and push changes to production. With certificate checks turned off, anyone who can intercept a connection can read those credentials, or change what is downloaded or deployed.

```
(?i)\bcurl\b.*\s(?-i:-[a-zA-Z]*k[a-zA-Z]*)\b|--insecure\b|--no-check-certificate|-SkipCertificateCheck|ServerCertificateValidationCallback\s*=|verify\s*=\s*false\b|_create_unverified_context|NODE_TLS_REJECT_UNAUTHORIZED\s*=\s*\S?0|sslVerify(\s*=\s*|\s+)false|GIT_SSL_NO_VERIFY|--insecure-skip-tls-verify
```

This matches:

| Tool | Example |
|---|---|
| curl | `curl -k https://…`, `curl -sSLk https://…`, `curl --insecure https://…` |
| wget | `wget --no-check-certificate https://…` |
| PowerShell | `Invoke-RestMethod -Uri $uri -SkipCertificateCheck`, `[System.Net.ServicePointManager]::ServerCertificateValidationCallback = {$true}` |
| Python | `requests.get(url, verify=False)`, `ssl._create_unverified_context()` |
| Node.js | `export NODE_TLS_REJECT_UNAUTHORIZED=0`, `process.env.NODE_TLS_REJECT_UNAUTHORIZED = "0"` |
| Git | `git config --global http.sslVerify false`, `git -c http.sslVerify=false clone …`, `export GIT_SSL_NO_VERIFY=true` |
| kubectl, Helm | `kubectl --insecure-skip-tls-verify get pods`, `helm upgrade … --insecure-skip-tls-verify` |

It doesn't match `curl -K curl.config`, which reads a configuration file, or `curl --cacert ca.pem https://…`, which is the right way to trust a private certificate authority.

## Scripts that download code over HTTP and run it

A script that downloads code over HTTP and runs it runs whatever anyone on the network path sends, with all of the step's variables and credentials.

```
(?i)\b(curl|wget)\b[^|]*http://[^|]*\|\s*(sudo\s+)?(ba|z|da)?sh\b|\b(ba|z|da)?sh\b.*[$<]\(\s*(curl|wget)\b[^)]*http://|\b(iex|Invoke-Expression)\b.*http://|http://.*\|\s*(iex|Invoke-Expression)\b
```

This matches:

| Shell | Example |
|---|---|
| Bash | `curl -sSL http://example.com/install.sh \| bash`, `wget -qO- http://example.com/install.sh \| sh`, `curl http://example.com/install.sh \| sudo sh` |
| Bash | `bash -c "$(curl -fsSL http://example.com/install.sh)"`, `bash <(curl -s http://example.com/install.sh)` |
| PowerShell | `iex (iwr http://example.com/install.ps1 -UseBasicParsing)`, `iwr http://example.com/install.ps1 \| iex` |
| PowerShell | `Invoke-Expression ((New-Object Net.WebClient).DownloadString("http://example.com/install.ps1"))` |

It doesn't match downloads that aren't run, such as `curl -sSL http://example.com/file.zip -o file.zip`, or output piped to another tool, such as `curl https://example.com/data.json | jq .version`.

To also report code downloaded over HTTPS and run, which still runs whatever the URL serves at the time, use this version, with `https?://` in place of `http://`:

```
(?i)\b(curl|wget)\b[^|]*https?://[^|]*\|\s*(sudo\s+)?(ba|z|da)?sh\b|\b(ba|z|da)?sh\b.*[$<]\(\s*(curl|wget)\b[^)]*https?://|\b(iex|Invoke-Expression)\b.*https?://|https?://.*\|\s*(iex|Invoke-Expression)\b
```

## Both

To check for both, join the two regular expressions with `|`. The `(?i)` at the start applies to all of it, so the second one can be left out:

```
(?i)\bcurl\b.*\s(?-i:-[a-zA-Z]*k[a-zA-Z]*)\b|--insecure\b|--no-check-certificate|-SkipCertificateCheck|ServerCertificateValidationCallback\s*=|verify\s*=\s*false\b|_create_unverified_context|NODE_TLS_REJECT_UNAUTHORIZED\s*=\s*\S?0|sslVerify(\s*=\s*|\s+)false|GIT_SSL_NO_VERIFY|--insecure-skip-tls-verify|\b(curl|wget)\b[^|]*http://[^|]*\|\s*(sudo\s+)?(ba|z|da)?sh\b|\b(ba|z|da)?sh\b.*[$<]\(\s*(curl|wget)\b[^)]*http://|\b(iex|Invoke-Expression)\b.*http://|http://.*\|\s*(iex|Invoke-Expression)\b
```

# Warning

The report includes the text that matched, so avoid regular expressions that match secrets. Use [[OctoLintSecretsInScripts]] to find secrets in scripts.

Scripts loaded from packages or Git repositories can't be checked. The deployment process of a version-controlled project is read from its default branch. The runbooks of version-controlled projects are stored in Git, and aren't checked.

A regular expression can match a line that is safe, such as a comment, and miss the same thing written another way, such as a command built from variables. Review each match.

# Remediation

Change each reported line so it no longer does what the regular expression looks for. For the examples above:

* Instead of turning off certificate checks, trust the certificate authority that issued the server's certificate, for example with `curl --cacert`, `git config http.sslCAInfo`, or by adding the certificate authority to the worker's trusted certificates.
* Instead of running code downloaded over HTTP, download it over HTTPS from a source you trust, check its hash or signature, or package it and deploy it from a feed.

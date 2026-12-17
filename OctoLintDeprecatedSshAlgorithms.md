`OctoLintDeprecatedSshAlgorithms` reports deprecated SSH algorithms that the Octopus Server still allows when connecting to [SSH targets](https://octopus.com/docs/infrastructure/deployment-targets/linux/ssh-target).

**Severity:** Warning (15). Warning results are only shown when `octolint` is run with `-minSeverity 15` or lower. See [[Home]] for the severity levels.

# Recommendation

Octopus is phasing out SSH algorithms that are considered weak, such as the Arcfour (RC4) ciphers, MD5 HMACs and DSA host keys. Each deprecated algorithm stays available behind its own feature toggle while it is being deprecated, so that SSH targets that still need it keep working. The toggles are enabled by default.

While an algorithm is allowed, a connection to an SSH target can be negotiated down to it, weakening the protection of the commands, scripts and files Octopus sends to the target.

The check reads the server's feature toggles from `/api/configuration/feature-toggles`, and reports every enabled toggle whose name starts with `allow-deprecated-ssh-`, for example `allow-deprecated-ssh-cipher-arcfour`. Toggles added in later versions of Octopus are reported too. Each finding includes the toggle name, the algorithm, and whether it is a cipher, an HMAC or a host key algorithm.

The deprecated algorithms include:

| Kind | Algorithms |
|---|---|
| Ciphers | Arcfour (RC4), Blowfish, CAST-128, Twofish |
| HMACs | MD5, RIPEMD-160, truncated SHA-1 and SHA-2 |
| Host key algorithms | DSA |

# Warning

The toggles are enabled by default, so a server where nobody has changed them reports every deprecated algorithm.

The check reads a server-wide setting, so the API key used by `octolint` needs permission to view the server configuration.

# Remediation

Make sure every SSH target supports modern algorithms, for example by updating its SSH server and replacing DSA host keys with Ed25519, ECDSA or RSA keys. Then turn off each deprecated algorithm's feature toggle, and confirm that health checks and deployments to your SSH targets still succeed.

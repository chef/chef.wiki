## Compliance Phase Improvements

### Reporter Updates

- Failures running the `audit-enforcer` reporter have been resolved.
- A new `compliance-enforcer` reporter has been introduced as an alias to the `audit-enforcer`. This forces the Infra Client run to fail if the Compliance Phase fails.

## Packaging

- Bundled OpenSSL on macOS updated to 1.1.1m to resolve minor bugs.
- Bundled cacerts updated to the 2022-02-01 release with new certificates.
- Resolved installation failures on older releases of Solaris 11.3

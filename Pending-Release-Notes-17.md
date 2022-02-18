## Bug Fixes

- Resource subscriptions syntax is now properly validated to provide better error messages.

## Compliance Phase Improvements

### Reporter Updates

- Resolved failures when running the `audit-enforcer` reporter.
- Introduced a new `compliance-enforcer` reporter as an alias to the `audit-enforcer`. This forces the Infra Client run to fail if the Compliance Phase fails.

## Packaging

- Updated the bundled OpenSSL on macOS to 1.1.1m to resolve minor bugs.
- Updated the bundled cacerts to the 2022-02-01 release with new certificates.
- Resolved installation failures on older releases of Solaris 11.3

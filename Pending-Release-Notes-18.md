
Release Date: 12 December, 2024.

## Security

- Updated REXML to 3.4.0 to address CVE-2024-49761. ([#14823](https://github.com/chef/chef/pull/14823))

## Improvements

- Updated `Chef::Util::Powershell::PSCredential` to avoid leaking credentials as plain text on inspect. ([#14897](https://github.com/chef/chef/pull/14897))
- Added a new `signed_by` option for `apt_repository` resource. ([#14131](https://github.com/chef/chef/pull/14131))
- Updated the `only_record_changes` option for `registry_key` resource to be `true` by default for cleaner reports. ([#14883](https://github.com/chef/chef/pull/14883))
- Improved manifest record search for `RemoteFileVendor`. ([#14829](https://github.com/chef/chef/pull/14829))
- Updated the `whatinstalled` action for `dnf_package` resource to target package by name in situations it was previously target providers. ([#14821](https://github.com/chef/chef/pull/14821))

### Licensing

- Updated the warning message for licensing with more information. ([#14795](https://github.com/chef/chef/pull/14795))

### Compliance phase

- Fixed the quiet mode in compliance phase that was failing to suppress CLI output when set to `true`. ([#14817](https://github.com/chef/chef/pull/14817))

## Bug Fixes

- Fixed missing Visual C++ dependency issue for windows habitat package when running Chef Client. ([#14906](https://github.com/chef/chef/pull/14906))
- Fixed licensing issue while running knife bootstrap in airgapped environments. ([#14777](https://github.com/chef/chef/pull/14777))
- Fixed gem installation on Windows which was failing due to long file names. ([#14780](https://github.com/chef/chef/pull/14780))

## Dependency updates

- Pinned `mixlib-log` to  >= 2.0.3, <= 3.1.1. ([#14905](https://github.com/chef/chef/pull/14905))
- Updated Chef Zero to 15.0.17. ([#14904](https://github.com/chef/chef/pull/14904))
- Updated Chef Foundation to v3.2.14. ([#14894](https://github.com/chef/chef/pull/14894))
- Removed the RDoc pin for ~> 6.4.1 since Ruby 3.1.6 already has the updated version. ([#14857](https://github.com/chef/chef/pull/14857))
- Updated train-winrm to ~> 0.2.17. ([#14842](https://github.com/chef/chef/pull/14842))
- Limit `ffi` gem to be no later than 1.17.0. ([#14809](https://github.com/chef/chef/pull/14809))

## Packages


## New Features

## Improvements

- We removed the EOL (End Of Life) warning because major Chef Infra Client releases are no longer scheduled. ([#14367](https://github.com/chef/chef/pull/14367))

## Bug Fixes

- We corrected a method name conflict in the Azure Secrets Manager. ([#14439](https://github.com/chef/chef/pull/14439))

- We updated the client.erb file to correctly process boolean properties. Previously, when properties with true/false values were set in the chef_client_config resource in a recipe, the client.erb template issued a no method error when generating a client.rb file. ([#14466](https://github.com/chef/chef/pull/14466))

- The chef_client_config resource now correctly handles boolean values in `policy_persist_run_list`, and `minimal_ohai` properties. Previously it returned an undefined method error. ([#14431](https://github.com/chef/chef/pull/14431))

## Dependency Updates

- Removed Ruby 2.7 support. ([#14260](https://github.com/chef/chef/pull/14260))

- Updated OpenSSL to 3.0.9 for most supported OSs. ([#14403](https://github.com/chef/chef/pull/14403))

- Updated the win32-process gem dependency. We were getting needless dependency errors in the verify pipeline. ([#14479](https://github.com/chef/chef/pull/14479))

- Updated support for the Vault gem to take advantage of new TLS security options. ([#14424](https://github.com/chef/chef/pull/14424))

- We constrained support for the FFI gem to prevent loading version 17, which is incompatible with Chef Infra Client 17. ([#14430](https://github.com/chef/chef/pull/14430))

- Updated omnibus software to include FFI gem version 17. ([#14422](https://github.com/chef/chef/pull/14422))

- Updated train-core to pin the version to one that supports Ruby 3.0.x. ([#14480](https://github.com/chef/chef/pull/14480))

- Updated the omnibus-software dependency to pull in a patch for the resolv.rb file. ([#14304](https://github.com/chef/chef/pull/14304))

- This update is the precursor to the one just above that patches the resolv.rb file. We're pulling in updated Omnibus and Omnibus-Software. ([#14300](https://github.com/chef/chef/pull/14300))

- Now loading the URI gem version 0.10.1 for Fedora. ([#14271](https://github.com/chef/chef/pull/14271))

- Updated Chef-PowerShell gem to version 18. ([#14274](https://github.com/chef/chef/pull/14274))

- Restricted kitchen-inspec to "~>2.5.2". ([#14273](https://github.com/chef/chef/pull/14273))

- Bumped inspec-core minimum version requirement to get past a CVE. ([#14276](https://github.com/chef/chef/pull/14276))

- We now support Artifactory 3.0.17 in omnibus. ([#14269](https://github.com/chef/chef/pull/14269))

## Packaging

Added support for the following platforms:

- Ubuntu 22.04
- Ubuntu 24.04
- FreeBSD 13
- Amazon Linux 2023

Removed support for the following platforms:

- Windows 8
- Windows 2012
- Windows 2012 R2
- Ubuntu 16
- FreeBSD 12
- macOS 10.15

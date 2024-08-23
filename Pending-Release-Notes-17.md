## New Features

## Improvements

- We removed the EOL (End Of Life) warning because major Chef Infra Client releases are no longer scheduled. ([#14367](https://github.com/chef/chef/pull/14367))

- Chef-17 Updated OpenSSL to 3.0.9 for most supported OSs. ([#14403](https://github.com/chef/chef/pull/14403))

- Updated OpenSSL support to include AIX as supported using 3.0.9. ([#14567](https://github.com/chef/chef/pull/14567))

- Added support to the openssl_helper for multiple versions of Openssl. ([#14558](https://github.com/chef/chef/pull/14558))

- Put an `install_if` on openssl to improve testing success on Macos. ([#14534](https://github.com/chef/chef/pull/14534))

## Bug Fixes

- We corrected a method name conflict in the Azure Secrets Manager. ([#14439](https://github.com/chef/chef/pull/14439))

- We updated the client.erb file to correctly process boolean properties. Previously, when properties with true/false values were set in the chef_client_config resource in a recipe, the client.erb template issued a no method error when generating a client.rb file. ([#14466](https://github.com/chef/chef/pull/14466))

- The chef_client_config resource now correctly handles boolean values in `policy_persist_run_list`, and `minimal_ohai` properties. Previously it returned an undefined method error. ([#14431](https://github.com/chef/chef/pull/14431))

- NTP/AppArmor tests were failing in testing for Ubuntu 22.04 but not production. We blocked the testing in Test-Kitchen. [#14556](https://github.com/chef/chef/pull/14556)

- Centos 7 and 8 are EOL but we still support them for a bit longer. We had to update the repositories they draw from to allow testing to complete. [#14552](https://github.com/chef/chef/pull/14552)

- We updated Freebsd testing to get past group_spec errors [#14528](https://github.com/chef/chef/pull/14528)

## Dependency Updates

- Removed Ruby 2.7 support. ([#14260](https://github.com/chef/chef/pull/14260))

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

- Updated our RDOC dependency to get past a CVE [#14548](https://github.com/chef/chef/pull/14548)

- Fix a regression in calling `choco --version` [#14523](https://github.com/chef/chef/pull/14523)

- Cosmetic and Testing update for the Yum package provider [#14536](https://github.com/chef/chef/pull/14536)

- We pulled in an update from Ohai that updates the FQDN properties for Windows nodes. [#1816](https://github.com/chef/ohai/pull/1816)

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

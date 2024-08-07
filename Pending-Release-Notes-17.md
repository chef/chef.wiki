## New Features

## Improvements
We updated Freebsd 13.3 tests to get past group_spec errors [#14528](https://github.com/chef/chef/pull/14528)\

## Bug Fixes
There was a method name conflict in the Azure Secrets Manager which we corrected [#14439](https://github.com/chef/chef/pull/14439)\
We updated the client.erb file to correctly process boolean properties. Previously 2 of the properties threw No Method Errors when used [#14466](https://github.com/chef/chef/pull/14466)\
This was a fix for a chef-client-config resource bug in client.rb when a listed property is a bool and the code checks for .empty?, it generates an undefined method error. [#14431](https://github.com/chef/chef/pull/14431)\

## Dependency Updates
Updated chef-client to OpenSSL 3.0.9 for most supported OS's [#14403](https://github.com/chef/chef/pull/14403)\
Updated the win32-process gem dependency. We were getting needless dependency errors in the Verify pipeline. [#14479](https://github.com/chef/chef/pull/14479)\
We updated support for the Vault gem to take advantage of new TLS security options [#14424](https://github.com/chef/chef/pull/14424)\
We constrained support for the FFI gem to prevent loading v17 which is incompatible with Chef-17 [#14430](https://github.com/chef/chef/pull/14430)\
We updated omnibus software to include v17 of the FFI gem [#14422](https://github.com/chef/chef/pull/14422)\
Updating train-core to pin the version to one that supports Ruby 3.0.x [#14480](https://github.com/chef/chef/pull/14480)\
Updating the omnibus-software dependency to pull in a patch for the resolv.rb file [#14304](https://github.com/chef/chef/pull/14304)\
This update is the precursor to the one just above that patches the resolv.rb file. We're pulling in updated Omnibus and Omnibus-Software [#14300](https://github.com/chef/chef/pull/14300)\
Updating to properly load a specific version of the URI gem for Fedora [#14271](https://github.com/chef/chef/pull/14271)\
Update the version of Chef-PowerShell to v18 [#14274](https://github.com/chef/chef/pull/14274)\
Restricting kitchen-inspec to "~>2.5.2" [#14273](https://github.com/chef/chef/pull/14273)\
Bumping inspec-core minimum version requirement to get past a CVE [#14276](https://github.com/chef/chef/pull/14276)\

## Packaging
We Updated build targets in the verify pipeline to remove support for Windows 8, 2012, 2012R2 and Ubuntu 16. We added support for Ubuntu 22.04, and 24.04 [#14501](https://github.com/chef/chef/pull/14501)\
We now support Artifactory 3.0.17 in /omnibus [#14269](https://github.com/chef/chef/pull/14269)
The EOL (End Of Life) warning was removed to allow for extended use [#14367](https://github.com/chef/chef/pull/14367)\
Updating Freebsd versions to remove v12 support and add v13 support [#14307](https://github.com/chef/chef/pull/14307)\
Remove macos10.15 support [#14292](https://github.com/chef/chef/pull/14292)\
Removing Ruby 2.7 support [#14260](https://github.com/chef/chef/pull/14260)\
Forcing bundle update to get the URI gem to load properly [#14270](https://github.com/chef/chef/pull/14270)\

## Other Things
Refactoring for Rubocop [#14261](https://github.com/chef/chef/pull/14261)\

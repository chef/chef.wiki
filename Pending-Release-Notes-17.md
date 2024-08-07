## New Features

## Improvements
We updated Freebsd 13.3 tests to get past group_spec errors [#14528](https://github.com/chef/chef/pull/14528)\




Updating the Vault gem [#14424](https://github.com/chef/chef/pull/14424)\
Updating the FFI gem [#14430](https://github.com/chef/chef/pull/14430)\
Update omnibus software [#14422](https://github.com/chef/chef/pull/14422)\
Backport: Chef-17 - Remove EOL warning [#14367](https://github.com/chef/chef/pull/14367)\
Revert backport PR14064 [#14335](https://github.com/chef/chef/pull/14335)\
Updating Freebsd versions [#14307](https://github.com/chef/chef/pull/14307)\
Updating train-core [#14480](https://github.com/chef/chef/pull/14480)\
Updating gems [#14303](https://github.com/chef/chef/pull/14303)\
Updating omnibus-software [#14304](https://github.com/chef/chef/pull/14304)\
Pulling in updated Omnibus and Omnibus-Software [#14300](https://github.com/chef/chef/pull/14300)\
Remove macos10.15 support [#14292](https://github.com/chef/chef/pull/14292)\
Amending URU to be more version specific [#14293](https://github.com/chef/chef/pull/14293)\
Refactoring for Rubocop [#14261](https://github.com/chef/chef/pull/14261)\
Removing Ruby 2.7 testing [#14260](https://github.com/chef/chef/pull/14260)\
Forcing bundle update to get the URI gem to load properly [#14270](https://github.com/chef/chef/pull/14270)\
Updating to properly load URI for Fedora [#14271](https://github.com/chef/chef/pull/14271)\
Restricting kitchen-inspec to "~>2.5.2" [#14273](https://github.com/chef/chef/pull/14273)\
Bumping inspec-core minimum version requirement [#14276](https://github.com/chef/chef/pull/14276)\
Chef-PowerShell to v18 [#14274](https://github.com/chef/chef/pull/14274)

## Bug Fixes
There was a method name conflict in the Azure Secrets Manager which we corrected [#14439](https://github.com/chef/chef/pull/14439)\
We updated the client.erb file to correctly process boolean properties. Previously 2 of the properties threw No Method Errors when used [#14466](https://github.com/chef/chef/pull/14466)\
This was a fix for a chef-client-config resource bug in client.rb when a listed property is a bool and the code checks for .empty?, it generates an undefined method error. [#14431](https://github.com/chef/chef/pull/14431)\

## Dependency Updates
Updated chef-client to OpenSSL 3.0.9 for most supported OS's [#14403](https://github.com/chef/chef/pull/14403)\
Updated the win32-process gem dependency. We were getting needless dependency errors in the Verify pipeline. [#14479](https://github.com/chef/chef/pull/14479)\

## Packaging
We Updated build targets in the verify pipeline to remove support for Windows 8, 2012, 2012R2 and Ubuntu 16. We added support for Ubuntu 22.04, and 24.04 [#14501](https://github.com/chef/chef/pull/14501)\
We now support Artifactory 3.0.17 in /omnibus [#14269](https://github.com/chef/chef/pull/14269)

## Other Things


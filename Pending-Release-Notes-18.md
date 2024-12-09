## Release Date: 12 December, 2024

## New Features

## CVE's
We got past CVE's for perl, cgi and curl by upgrading Ruby, and the Ruby Devkit for Windows. [138](https://github.com/chef/chef-foundation/pull/138), also [1939](https://github.com/chef/omnibus-software/pull/1939) \
Rake had a CVE, we updated that here. [14604](https://github.com/chef/chef/pull/14604) \
Webrick 1.8.1 has a CVE. We update to the correct version here. [14695](https://github.com/chef/chef/pull/14695) \
We updated the rdoc gem in Ruby to overcome a CVE. [14550](https://github.com/chef/chef/pull/14550)

## Improvements
We updated a number of tests to get the pipelines working. [14557](https://github.com/chef/chef/pull/14557) \
The Homebrew resource was updated for ARM processors. [14545](https://github.com/chef/chef/pull/14545) \
Updated GPG keys to sign rpm packages with SHA256. [14571](https://github.com/chef/chef/pull/14571) \
We updated the docker builders. [14564](https://github.com/chef/chef/pull/14564) \
Chef Infra added a conditional install of OpenSSL on MacOS to prevent conflicts [14584](https://github.com/chef/chef/pull/14584) \
We fixed a problem with Expeditor not auto-versioning the builds. [14610](https://github.com/chef/chef/pull/14610) \
The Resource Inspector was updated to understand LWRP files containing multiple resources. [14592](https://github.com/chef/chef/pull/14592) \
We updated testing on Linux systems. [14629](https://github.com/chef/chef/pull/14629) \
We improved Chocolatey support for the new client version. [14627](https://github.com/chef/chef/pull/14627) \
We updated the Habitat builder for Chef-18. [14665](https://github.com/chef/chef/pull/14665) \
Inspec was updated to v5.22.58. [14622](https://github.com/chef/chef/pull/14622) \
Bump Train-Core to 3.12.7. [14670](https://github.com/chef/chef/pull/14670) \
Backporting new licensing to Knife and Chef-18. [14669](https://github.com/chef/chef/pull/14669) \
We added an update to umask to allow Chef Infra to run uninterrupted on Hardened systems. [14699](https://github.com/chef/chef/pull/14699) \
Improve Fedora testing. [14715](https://github.com/chef/chef/pull/14715) \
Make the _snapd kitchen test work better. [14727](https://github.com/chef/chef/pull/14727) \
More improvements to the _snapd tests in Test Kitchen. [14732](https://github.com/chef/chef/pull/14732) \
Chef Infra improves performance during calls to remote_file_vendor. [14730](https://github.com/chef/chef/pull/14730)

## Bug Fixes
Chef Infra Client now correctly handles the chef_client_config resource. Previously, customers would get a NoMethodError when using the policy_persist_run_list property. [14465](https://github.com/chef/chef/pull/14465) \
We corrected an issue with deleting Windows users that would cause a converge error. [14575](https://github.com/chef/chef/pull/14575)

## Dependency Updates
Updated Ruby to 3.1.6 and updated OpenSSL to 3.0.9. [14627](https://github.com/chef/chef/pull/14627)\
Updated Ohai to 18.2. [14549](https://github.com/chef/chef/pull/14549) \
We also Updated Ohai to 18.2.4. [14619](https://github.com/chef/chef/pull/14619) \
Updated the Linter mechanism. [14566](https://github.com/chef/chef/pull/14566) \
Digi Cert was updated for Windows. [14600](https://github.com/chef/chef/pull/14600) \
License Scout needed an update. [14606](https://github.com/chef/chef/pull/14606) \
Bundler 2.5.23 was behaving poorly. [14714](https://github.com/chef/chef/pull/14714) \
Chef-18 Updated it's dependency on Chef-Foundation to v3.2.12. [14722](https://github.com/chef/chef/pull/14722)

## Packages
It was time to remove support for Chef-16, and Windows Server 2012 [14683](https://github.com/chef/chef/pull/14683)

## Other Things
We added a minor tweak for Windows logging. [14680](https://github.com/chef/chef/pull/14680) \
The Github builders needed to be updated for Chef-19 (main branch) and Chef-18 (new branch). [14686](https://github.com/chef/chef/pull/14686) \
Updated the macOS kitchen test to use a modern Homebrew cask. [14716](https://github.com/chef/chef/pull/14716)

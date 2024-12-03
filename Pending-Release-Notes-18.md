## New Features

## Improvements
We updated a number of tests to get the pipelines working. [14557](https://github.com/chef/chef/pull/14557) \
The Homebrew resource was updated for ARM processors. [14545](https://github.com/chef/chef/pull/14545) \
Updated GPG keys to sign rpm packages with SHA256. [14571](https://github.com/chef/chef/pull/14571) \
We updated the docker builders. [14564](https://github.com/chef/chef/pull/14564) \
Chef Infra added a conditional install of OpenSSL on MacOS to prevent conflicts [14584](https://github.com/chef/chef/pull/14584)

## Bug Fixes
Chef Infra Client now correctly handles the chef_client_config resource. Previously, customers would get a NoMethodError when using the policy_persist_run_list property. [14465](https://github.com/chef/chef/pull/14465) \
We corrected an issue with deleting Windows users that would cause a converge error. [14575](https://github.com/chef/chef/pull/14575)

## Dependency Updates
Updated Ruby to 3.1.6 and updated OpenSSL to 3.2.0. \
Updated Ohai to 18.2. [14549](https://github.com/chef/chef/pull/14549) \
We updated the rdoc gem in Ruby to overcome a CVE. [14550](https://github.com/chef/chef/pull/14550) \
Updated the Linter mechanism. [14566](https://github.com/chef/chef/pull/14566)

## Packages
Dropped support for Centos 6, 7, and 8. [14586](https://github.com/chef/chef/pull/14586) \
We removed support for FreeBSD. [14574](https://github.com/chef/chef/pull/14574)

## Other Things


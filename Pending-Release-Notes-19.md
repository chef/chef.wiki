## Improvements

## Bug fixes
* [Target Mode] Correcting missing guids [[#15467](https://github.com/chef/chef/pull/15467)]
* Fix JSON::GeneratorError if a large binary file fed to ResourceReporter [[#15332](https://github.com/chef/chef/pull/15332)](https://github.com/chef/chef/pull/15332)
* [[Chef::Property](https://github.com/chef/chef/wiki/Pending-Release-Notes-19/_edit#)][get_value,set_value,value_is_set?] Only call instance_variable_name once [[#15328](https://github.com/chef/chef/pull/15328)]
 

## Compliance Phase
* Fix handling of frozen_string_literals [#15363](https://github.com/chef/chef/pull/15363)

## Other Things
* Only run docker TKE and -fips builds if a non-forked repo [[#15487](https://github.com/chef/chef/pull/15487)]
* Enforce description content for PRs [[#15456](https://github.com/chef/chef/pull/15456)]

## Resource updates
* CHEF-20594: Add comprehensive documentation for REST resource [#15461](https://github.com/chef/chef/pull/15461)
* remove uuidtools from lockfile [[#15351](https://github.com/chef/chef/pull/15351)](https://github.com/chef/chef/pull/15351)

## Packages
* Catch accidental changes to the chef gems in Gemfile.lock [[#15446](https://github.com/chef/chef/pull/15446)]. Occasionally chef gem specs in the Gemfile.lock get modified to be out of sync with the current version. This will flag PRs that have that problem. Can be appeased by manual-update in the PR description.
* Updating the OpenSSL gem to 3.3.2 [[#15448](https://github.com/chef/chef/pull/15448)]
* Test recipes using test-kitchen-enterprise on docker containers [[#15401](https://github.com/chef/chef/pull/15401)]
* No longer supporting Intel-based Macs. Remove macos-15-intel due to corefoundation gem issue [[#15352](https://github.com/chef/chef/pull/15352)](https://github.com/chef/chef/pull/15352)

## Dependency Updates
* Rebased and squashed Ruby 3.4 Upgrade (from 15148) with unrelated/separable changes extracted to main [[#15379](https://github.com/chef/chef/pull/15379)]
* update chef-powershell gem to 18.6.6 [[#15426](https://github.com/chef/chef/pull/15426)]
* Updating chef-zero, and rest-client [[#15419](https://github.com/chef/chef/pull/15419)]

## Security
* CHEF-3854: Replace YAML.load_stream with regex for security [#15477](https://github.com/chef/chef/pull/15477)
* bundle update --conservative rack to 3.2.4 [[#15441](https://github.com/chef/chef/pull/15441)]


